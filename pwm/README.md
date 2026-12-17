# pwm — Cosmos3-Nano on AWS Trainium2

A native-PyTorch implementation of Cosmos3-Nano for AWS Trainium2: it loads the public weights (or the released
PWM-WROP fine-tune) and trains and samples on Neuron. `configs/wrop.yaml` is the PWM-WROP recipe of the paper;
`configs/example.yaml` is the 288×512 text-to-video geometry the throughput numbers below were measured at.

## 1. Machine

One trn2 instance (trn2.3xlarge for inference and small experiments, trn2.48xlarge for 36-layer training) on the
**Neuron SDK 2.34 DLAMI** (*Deep Learning AMI Neuron (Ubuntu 24.04) SDK 2.34.0*, multi-framework). It ships the
public release of the native-PyTorch runtime pwm needs (`device="neuron"`, `torch.compile(backend="neuron")`) as a
ready venv, `/opt/aws_neuronx_venv_torch_neuronx_2_14_3_1`: torch 2.14.0, torch-neuronx 2.14.3.1, neuronx-cc 2.29,
nki 0.8.0, host driver 2.32.6.0. The SDK 2.33 DLAMI works too (`/opt/aws_neuronx_venv_torch_neuronx_2_14_0`:
torch-neuronx 2.14.3, neuronx-cc 2.28, nki 0.7.0, driver 2.31.7.0). pwm runs in the venv directly; no container
is involved. Download the weights, install the pwm dependencies into the venv and check the host:

```bash
git clone https://github.com/hokindeng/object-permanence && cd object-permanence
huggingface-cli download nvidia/Cosmos3-Nano --local-dir ~/weights/Cosmos3-Nano   # transformer/ (7 shards), vae/, text_tokenizer/
huggingface-cli download Hokin/PWM-WROP --local-dir ~/weights/PWM-WROP             # optional: the released fine-tune, for sampling
bash pwm/launch.sh pip pwm          # install the pwm dependencies into the DLAMI venv (once)
bash pwm/launch.sh preflight        # read-only checks: driver, devices, venv, cache, weights, box idle
```

`launch.sh` finds the venv on its own, the 2.34 one first, then the 2.33 one (`PWM_VENV` overrides the path).
`pip` installs from PyPI with torch / torch-neuronx / neuronx-cc / nki / numpy pinned to the venv's own versions,
and fails if any of them changed or torchvision appeared. The commands below use the same paths in every mode: on first use `launch.sh`
links `/repo` → this repository, `/weights` → `$HOME/weights`, `/out` → `$HOME/out` and `/neff_cache` →
`$HOME/neff_cache` (`sudo ln -s`, once; the host paths are overridable by environment variables).
`bash pwm/launch.sh pwm -- <cmd>` runs `<cmd>` with the venv first on `PATH` and the runtime environment set,
and tees the log to `~/out/pwm/<UTC>.log`; `DETACH=1` runs it in the background. `DKMS_REQUIRED` is the driver
version `preflight` insists on; it defaults to the driver of the DLAMI the venv came from (2.32.6.0 for 2.34,
2.31.7.0 for 2.33). On 2.34 `TORCH_NEURONX_ENABLE_STREAMS` already defaults to 1 and
`TORCH_NEURONX_ENABLE_HOST_CC=1` (set by `launch.sh`) is optional: training without it is about 3% slower.

**Container mode.** Setting `PWM_IMAGE=<registry>/<image>@sha256:<digest>` to a Neuron Deep Learning Container
whose PyTorch runs natively on Trainium (`torch_neuronx` ≥ 2.11.3) runs everything inside a persistent container
named `<name>` instead, with the same host directories mounted at the same paths; `bash pwm/launch.sh pip <name>`
creates it. The host driver must match the image's runtime (`DKMS_REQUIRED`, default 2.30.2.0 in container
mode): 2.28.0.0 for the pre-release torch 2.11 image pwm was first developed on, 2.30.2.0 for the torch
2.12 / 2.13 builds on the SDK 2.32 DLAMI.

## 2. Data

Encode (video, caption) rows into fixed-shape clips, once, on CPU. The manifest and the videos must live under
`~/out` (`/out`) so every mode sees them at the same path. Renders from the data factory (Part 1 of the root README) become a
manifest with one command:

```bash
# renders under ~/out/renders = /out/renders; paths in the manifest are /out paths
bash pwm/launch.sh pwm -- sh -c 'python -m pwm.data.from_object_permanence /out/renders > /out/rows.jsonl'
# rows.jsonl: {"id": ..., "videos": [input_video.mp4, target_video.mp4], "caption": <prompt.txt>, "fps": 24.0,
#              "skip_frames": <input frames - 57>, "cond_latent_frames": 15}
#   -> the last 57 input frames are the clean prefix, the first 60 target frames are predicted (117 frames = latent_t 30)
# Any (video, caption) rows work: {"id": ..., "video": "/out/videos/clip.mp4", "caption": "..."} (t2v),
#   optional "fps", "native_fps" (resample), "skip_frames", "cond_latent_frames".
bash pwm/launch.sh pwm -- python -m pwm.cli encode --manifest /out/rows.jsonl \
    --out /out/data/clips_320x192_t30 --ckpt /weights/Cosmos3-Nano --latent-t 30 --height 192 --width 320 --text-len 128
```

`data.clips_dir` in the YAML is this output directory (`wrop.yaml` defaults to `/out/data/clips_320x192_t30`).
`encode` is one CPU process, about 10 s per 320×192×117 clip on a trn2.48xlarge (the VAE encode dominates); a clip
that already exists is skipped, so a large manifest is split into slices and one `encode` per slice runs into the
same `--out` (`split -n l/32 /out/rows.jsonl /out/rows.part.`). Before a large run, scan the clip files themselves (zip structure, CRC, `torch.load`):
`python -m pwm.data.preflight_scan /out/data/clips_320x192_t30 [--procs 32]` exits 1 on any bad file and writes
the list to `<clips_dir>/.preflight_bad.txt` (one corrupt row in a million-row corpus only surfaces when the
sampler draws it). A source shorter than the geometry needs (`--latent-t 30` reads 117 frames, plus
`skip_frames`) is rejected, never padded; a container frame rate that differs from `--fps` is rejected unless
the row declares `native_fps` (then it is resampled).

## 3. Training

Parallel degrees live only in the YAML's `parallel:` block (`tp`, `fsdp`); the CLI relaunches itself under
torchrun with `tp*fsdp` processes. `configs/wrop.yaml` is the paper recipe (36 layers, tp4×fsdp16 = 64 cores,
320×192, 57 + 60 frames, one epoch over 1.5M samples at batch 16); every key is commented. Copy it and change
what you need.

```bash
bash pwm/launch.sh pwm -- python -m pwm.cli train /repo/pwm/configs/wrop.yaml
# step time only:
bash pwm/launch.sh pwm -- python -m pwm.cli bench /repo/pwm/configs/example.yaml --warmup 3 --steps 20
```

Checkpoints are written per rank under the YAML's `training.ckpt_dir`; a rerun resumes from the last complete
step.

Everything that can go wrong is rejected before step one; there are no silent defaults. The YAML is
type-checked and validated at load (enums, positive degrees, `tp` dividing the head count, geometry that is a
whole number of patches); `train`/`infer` refuse an empty `checkpoint_dir` (only `bench` builds a random-init
model, and says so); `train` refuses `fsdp: 1` with a bf16 model (no fp32 master copy); a torchrun world that
does not equal `tp × fsdp` is an error, not an override; at start every clip in `clips_dir` is checked against
the YAML's `data:` geometry; a resume whose config differs from the checkpoint's (paths, save/log frequency and
performance switches excepted) is refused; before the first step `ckpt_dir` is checked for room for every
checkpoint of the run (a 36-layer save across all ranks is about 162 GiB, and nothing is ever deleted).
The only gate that stops a run in flight: `training.skip_step_abort_after` consecutive steps (default 50,
`null` disables) refused by the skip guard (gradient norm > `skip_step_grad_norm` or non-finite) count as
divergence — a checkpoint is saved, then `RuntimeError`, instead of skipping the remaining thousands of steps
(on a sibling model this caught a 2e-4 explosion at step 705 instead of idling all night). The clipping norm is
MAX-reduced over the whole world before use, so every rank applies the same coefficient; `gnorm_spread` in
each step's log is max−min of the ranks' pre-clip norms (normally 0 or 1e-6).
`parallel.reshard_after_forward_blocks: N` applies `reshard_after_forward: false` to the first N blocks only
(the rest, the island and the root keep the default), so the HBM-for-time trade can be dialled instead of
all-or-nothing (see Performance notes).
Runtime switches outside the YAML: `PWM_MEM_LOG=1` logs device memory per phase (adds syncs; off when
timing), `PWM_FSDP_COPYIN=chunk_cat` falls back to torch's own reduce-scatter copy-in, `PWM_PG_TIMEOUT_S` sets
the process-group timeout (`launch.sh` sets 6 hours), `PWM_FLAT_CHUNK` is the chunk size in elements for
`optimizer_mode: flat` (default 32M).

## 4. Sampling

`infer` runs on `tp` ranks only (`fsdp` is ignored) and loads the model in `model.dtype`: 36 layers in bf16 is
29 GB, 7.3 GB per core on a trn2.3xlarge (4 cores), the same on a 48xl; the production YAML works as is.
`--weights` (or `weights_dir` in the YAML) points at a directory of transformer weights to load instead of the
base — the released `Hokin/PWM-WROP` download works directly (its flat `model-*.safetensors` layout is renamed on
the fly by `model/convert.py`); `checkpoint_dir` still supplies `vae/` and `text_tokenizer/`.

```bash
bash pwm/launch.sh pwm -- python -m pwm.cli infer /repo/pwm/configs/wrop.yaml --weights /weights/PWM-WROP \
    --v2v /out/data/clips_320x192_t30/<id>.pt --prompt "..." --out /out/sample.mp4
# t2v with the base weights: drop --weights and --v2v, use configs/example.yaml
```

The prompt is padded to the training `data.text_len` (padding keeps its positions but is hidden from the
vision tokens), so every prompt compiles to the one training shape; a prompt longer than `text_len` is
rejected. Both attention backends support padding: `sdpa` hides the pads with `key_mask`; `nki_flash` reorders
the K/V slots so the pads become a key prefix and every row is one contiguous bound interval.

## 5. Exporting a trained checkpoint to the diffusers layout

```bash
bash pwm/launch.sh pwm -- python -m pwm.cli consolidate /repo/pwm/configs/wrop.yaml \
    --step 93750 --out /out/PWM-WROP-step93750 --dtype bf16
```

The shards carry the training config; `consolidate` refuses a YAML whose `tp`/`fsdp`/`layers` differ, and
every assembled tensor must match the base checkpoint's shape.

## Verified end to end

2026-09-16, trn2.48xlarge, native DLC `concourse-release-0461d3b@sha256:9d37a77…` (torch 2.11.0, torch_neuronx
2.11.3.0.1278), driver 2.28.0.0, this repository at `d3066d8`: every command in sections 1–5 above, in order, on
253 WROP training samples. `preflight` → `pip` → bridge (253 rows) → `encode` → `preflight_scan` → `bench
example.yaml --warmup 3 --steps 10` (median 6.10 s/step with the encode running alongside) → `train wrop.yaml`
cut to 20 steps with saves at 10 and 20 (loss 0.020 → 0.010, `gnorm_spread` 0, no skips, 4.5–5.1 s/step) → the
same command again (`resumed from step 20`, nothing re-run) → `infer --weights <PWM-WROP> --v2v <clip>` (35 UniPC
steps in 28 s, the continuation shows the hidden objects reappearing in place) → `consolidate --step 20`. The
four defects that run found are fixed in the commits after `1bc9889`.

### Neuron SDK 2.34 DLAMI (venv mode), 36 layers on 64 ranks

2026-12-16, trn2.48xlarge, *Deep Learning AMI Neuron (Ubuntu 24.04) SDK 2.34.0 20261203*, its
`/opt/aws_neuronx_venv_torch_neuronx_2_14_3_1` venv (torch 2.14.0, torch-neuronx 2.14.3.1, neuronx-cc 2.29, nki
0.8.0), driver 2.32.6.0, no container, this repository at `0ff12dd`. The `wrop.yaml` recipe unchanged (36 layers,
tp4 × fsdp16 = 64 ranks, 320×192, sdpa) except `save_every: 10`, on 24 clips from the published benchmark.
`launch.sh` at `0ff12dd` needed `PWM_VENV` and `DKMS_REQUIRED` set, and `</dev/null` on the `DETACH=1` launch;
the current `launch.sh` needs none of them.

| step | result |
|---|---|
| bridge → `encode` | 24 clips (`320x192`, latent_t 30) |
| `train wrop.yaml`, 20 steps, saves at 10 and 20 | loss 0.01657 → 0.00756, `gnorm_spread` 0 (3e-08 on step 1), no skips; **2.092 s/step** (median of 21 steady steps), **14,746 tok/s**; first step 93.6 s (compile) |
| same command to step 26 | `resumed from step 20`, steps 21–26, loss 0.00621 at step 26 |
| `consolidate --step 26` | 802 tensors (504 sharded, 298 replicated) to the diffusers layout |
| `parallel.compile: true` vs `--no-compile`, 12 steps | **2.153** vs **4.812** s/step (median of steps 3–12, step 7 excluded as a new sigma bucket): compile is **2.24x** faster |

These are 26 steps on an idle node cycling 24 cached clips, not a production run with a loaded data pipeline.

### Neuron SDK 2.33 DLAMI (venv mode)

2026-10-20, trn2.3xlarge, *Deep Learning AMI Neuron (Ubuntu 24.04) SDK 2.33.0 20261020*, its
`/opt/aws_neuronx_venv_torch_neuronx_2_14_0` venv (torch 2.14.0, torch-neuronx 2.14.3, neuronx-cc 2.28, nki
0.7.0), driver 2.31.7.0, no container. The `launch.sh` venv mode, plus the VAE-decode thread fix (#3) and
the nki_flash fixes (#4). Inference configs are the 4-core variants `example.yaml` / `wrop.yaml` with
`parallel.fsdp: 1`; `bench` is 2 layers at `wrop.yaml` geometry, because 36 layers at `fsdp: 1` does not fit
4 cores.

| step | result |
|---|---|
| `pip pwm`, `preflight` | OK, no `PWM_IMAGE` |
| bridge → `encode` → `preflight_scan` | 60 rows from the published benchmark → 60 clips (`320x192`, latent_t 30) → 60 clips OK |
| `infer` t2v, base weights, 288×512 | 35 UniPC steps in **67.0 s** cold / **41.6 s** warm cache; whole command incl. decode and mp4 **8 min 9 s** |
| `infer --weights PWM-WROP --v2v <clip>`, 320×192 | **35.3 s** cold / **15.2 s** warm; whole command **4 min 8 s**; clean prefix bit-identical to the source, prediction cos 0.995 vs the ground-truth continuation |
| `bench`, `parallel.compile: true` vs `false` | **0.248** vs **0.369** s/step (median of 2 runs, 5 warmup + 8 timed): compile is **1.48x** faster |
| `bench`, `attention_backend: sdpa` vs `nki_flash` | 0.248 vs **0.244** s/step (1.6% faster), matching the parity expected at this length |

**Not measured on 2.33:** the 36-layer tp4 × fsdp16 recipe on a trn2.48xlarge (measured on 2.34, above).

## Performance notes

- **foreach AdamW + FSDP2 prefetch (36 layers tp4×fsdp16, 64-rank A/B, `bench --warmup 3 --steps 10`):
  6.84 → 5.71 s/step (−16.5%), 10,404 → 12,454 tok/s, losses equal to 4 digits step by step.**
  `training.optimizer_mode: foreach` replaces the chunk-synchronised single-tensor AdamW (about 10 kernel
  launches and 22 syncs per parameter) with multi-tensor kernels and one sync per step; DTensor and plain
  parameters are grouped separately. `parallel.fsdp_{forward,backward}_prefetch: 2` issues the next blocks'
  all-gathers early. Both are set in the YAMLs; the code defaults stay `chunk_sync` / 0. The single-core
  micro-benchmark behind the switch: 126 ms versus 1,324 ms per optimizer step on a rank holding 662 tensors.
  The compiled MoTBlock itself has no degraded operators (per-operator compile checked against eager, bwd/fwd
  1.8).

- **First 24 blocks resident between forward and backward (`reshard_after_forward: false` +
  `reshard_after_forward_blocks: 24`), 64-rank interleaved A/B, `bench --warmup 3 --steps 20`: 5.69 → 5.20
  s/step (−8.6%), losses equal to 5 digits (the multi-tensor clipping kernel changes the summation order).
  Peak 13.1 GiB/rank; all 36 resident OOMs at the first clip (allocated peak 14.6 GiB, but the NRT pool had
  20.5 GiB reserved), hence the dial. The same round added `optimizer_mode: flat` (AdamW on one padded flat fp32
  buffer per group): 5.31 versus foreach's 5.20 s/step, **slower** (pwm has few tensors per rank; the copies
  outweigh the launches saved), kept opt-in and not used. Also from that round: the clipping norm MAX-reduced
  over the whole world (previously each tp position reduced within its own dp group only, relying on the
  rounding consistency of `sync_tp_replicated_grads`), the `gnorm_spread` observation, the consecutive-skip
  abort gate and `pwm.data.preflight_scan`.**

## Architecture diagrams

Every diagram below is derived from the code (module, function and file names are real identifiers); the files
it rests on are named under each heading.

### 1. Directory and package structure

From `git ls-files`. Six sub-packages plus a CLI and a host script; every library module carries a
hardware-free `__main__` self-check.

```mermaid
graph TD
  root["object-permanence/"] --> readme["README.md · LICENSE · pyproject.toml"]
  root --> op["object_permanence/  (data factory, Part 1)"]
  root --> pwm["pwm/"]
  pwm --> cli["cli.py<br/>train · bench · infer · encode · consolidate"]
  pwm --> launch["launch.sh<br/>preflight · pip · &lt;name&gt; -- cmd<br/>(DLAMI venv or container)"]
  pwm --> configs["configs/<br/>config.py · wrop.yaml · example.yaml"]
  pwm --> model["model/<br/>mot · block · attention · rope · diffusion · patchify · load · convert · consolidate"]
  pwm --> data["data/<br/>from_object_permanence · encode · dataset · pack · preflight_scan"]
  pwm --> parallel["parallel/<br/>mesh · tp · fsdp · grad"]
  pwm --> training["training/<br/>train.py"]
  pwm --> inference["inference/<br/>sample · unipc · decode"]
```

### 2. Module import dependencies

From an `ast` scan of every `from pwm... import` (including lazy imports inside functions). `configs.config` is
imported by almost every module; edges to it are omitted for clarity. `cli` is the only composition root;
`data.encode` depends on `inference.decode` for the VAE, the one "upward" edge.

```mermaid
graph LR
  subgraph sg_top["pwm"]
    cli["cli"]
  end
  subgraph sg_model["pwm.model"]
    attention["attention"]
    block["block"]
    consolidate["consolidate"]
    convert["convert"]
    diffusion["diffusion"]
    load["load"]
    mot["mot"]
    patchify["patchify"]
    rope["rope"]
  end
  subgraph sg_data["pwm.data"]
    dataset["dataset"]
    encode["encode"]
    pack["pack"]
  end
  subgraph sg_parallel["pwm.parallel"]
    fsdp["fsdp"]
    grad["grad"]
    mesh["mesh"]
    tp["tp"]
  end
  subgraph sg_training["pwm.training"]
    train["train"]
  end
  subgraph sg_inference["pwm.inference"]
    decode["decode"]
    sample["sample"]
    unipc["unipc"]
  end
  cli --> train
  cli --> sample
  cli --> decode
  cli --> encode
  cli --> consolidate
  cli --> load
  cli --> mot
  cli --> mesh
  cli --> tp
  cli --> fsdp
  train --> dataset
  train --> pack
  train --> mot
  train --> diffusion
  train --> patchify
  train --> grad
  train --> tp
  train --> mesh
  sample --> pack
  sample --> unipc
  sample --> mot
  sample --> patchify
  unipc --> diffusion
  encode --> pack
  encode --> decode
  dataset --> patchify
  pack --> diffusion
  pack --> patchify
  pack --> rope
  mot --> block
  mot --> attention
  mot --> patchify
  mot --> diffusion
  mot --> rope
  block --> attention
  block --> rope
  load --> convert
  load --> mot
  consolidate --> block
  consolidate --> convert
  consolidate --> load
  tp --> block
  tp --> mesh
  fsdp --> mesh
```

### 3. Entry point: the CLI and the torchrun relaunch

From `main`, `_maybe_relaunch` and `_under_torchrun` in `pwm/cli.py`. The config is validated once before the
relaunch; `encode` and `consolidate` are single-process CPU commands that never go through torchrun.

```mermaid
sequenceDiagram
  participant U as user / launch.sh
  participant M as pwm.cli.main
  participant C as Config.from_yaml + validate
  participant T as torch.distributed.run
  participant R as rank 0..world-1
  U->>M: python -m pwm.cli train cfg.yaml
  M->>C: read YAML, type-check, validate()
  C-->>M: cfg or TypeError / ValueError
  M->>M: train/infer with empty checkpoint_dir → exit
  alt tp*fsdp > 1 and not under torchrun
    M->>T: os.execv(torchrun --nproc_per_node=world -m pwm.cli same args)
    T->>R: every rank re-enters main
    R->>R: cmd_train / cmd_bench / cmd_infer
  else already under torchrun or world == 1
    M->>M: cmd_*(cfg, args)
  end
  Note over M: encode / consolidate do not relaunch — TORCH_DEVICE_BACKEND_AUTOLOAD=0
```

### 4. `build_model`: from a meta model to a runnable sharded model

From `pwm/cli.py::build_model`, `pwm/parallel/{mesh,tp,fsdp}.py` and `pwm/model/load.py`. With FSDP the weights
are streamed one unit at a time (load one block's TP shard → `fully_shard` → next), so the whole unsharded model
never exists on a device.

```mermaid
flowchart TD
  A["cfg.validate()"] --> B{"WORLD_SIZE == tp × dp ?"}
  B -->|no| E1["ValueError"]
  B -->|yes| C{"checkpoint_dir empty?"}
  C -->|"yes, random init not allowed"| E2["ValueError"]
  C -->|"yes, bench"| R["torch.manual_seed<br/>NanoMoT(mc).to_dtype(load_dtype)"]
  C -->|no| Mt["with torch.device('meta'): NanoMoT(mc)"]
  Mt --> W{"world > 1 ?"}
  R --> W
  W -->|yes| D["init_dist(neuron / gloo)<br/>build_mesh(dp, tp)"]
  W -->|no| P
  D --> P{"tp > 1 ?"}
  P -->|yes| TP["tp.parallelize(model, mesh.tp)<br/>Colwise q/k/v/gate/up · Rowwise o/down<br/>heads //= tp"]
  P -->|no| L
  TP --> L{"use_fsdp = dp > 1 ?"}
  L -->|no| L1["load_checkpoint(model, weights_dir or checkpoint_dir, dtype=model.dtype)"]
  L -->|yes| L2["apply_fsdp2(model, mesh.dp, mp_policy?)<br/>materialize(prefix) → load_checkpoint per unit<br/>units: blocks[i] → time_embedder(fp32) → root"]
  L2 --> PF["configure_fsdp_prefetch(fwd, bwd)"]
  L1 --> K
  PF --> K{"compile ?"}
  K -->|yes| CB["compile_blocks(model, backend=neuron / inductor)"]
  K -->|no| OUT["(model, ctx: rank, world, mesh, tp_group, dp_rank, dp_world)"]
  CB --> OUT
```

### 5. One training step

From `fit` and `training_step` in `pwm/training/train.py`, `pwm/data/pack.py::pack` and
`pwm/parallel/{tp,grad}.py`. Both "is it finite" and "skip this step" are decided after a world-wide MIN, so
every rank executes the same collectives.

```mermaid
flowchart TD
  S["ResumableSampler.next_index()<br/>seeded permutation sharded by dp_rank"] --> D["ClipDataset[i]<br/>latent [1,48,T,H,W] · text_ids [Lt]"]
  D --> G["sample_sigma(waver, shift) · eps = randn"]
  G --> PK["pack(text_ids, x0, sigma, eps, is_x0=True)<br/>x_t = eps·σ + x0·(1-σ) · target = eps - x0<br/>patches [Nv,192] · mRoPE cos/sin [N,hd] · t_freq [1,256]"]
  PK --> F["NanoMoT.forward → [Nv,192]"]
  F --> UP["unpatchify → pred [1,48,T,H,W]"]
  UP --> LS["flow_loss(pred, target, noisy_frame_mask) fp32"]
  LS --> FIN{"all_reduce MIN(isfinite)"}
  FIN -->|"some rank non-finite"| SKIP["whole step skipped, weights untouched"]
  FIN -->|all finite| BW["(loss / grad_accum).backward()"]
  BW --> ACC{"grad_accum reached?"}
  ACC -->|no| S
  ACC -->|yes| RP["reduce_tp_partial_grads<br/>q_norm/k_norm gains split by head → SUM"]
  RP --> SR["sync_tp_replicated_grads<br/>embed/norm/vae2llm/llm2vae/time_embedder → mean"]
  SR --> CL["clip_grad_norm(local shards)<br/>bucketed sum of squares by placement → global L2<br/>then world-wide MAX (MIN only for gnorm_spread)"]
  CL --> OK{"all_reduce MIN(norm ≤ skip_step_grad_norm)"}
  OK -->|yes| ST["opt.step() · sched.step()"]
  OK -->|no| SKIP
  SKIP --> AB{"consecutive skips ≥ skip_step_abort_after ?"}
  AB -->|yes| STOP["save_checkpoint → RuntimeError (diverged)"]
  ST --> CK{"step % save_every == 0 ?"}
  SKIP --> CK
  CK -->|yes| SV["save_checkpoint → step_NNNNNNNN/rankRRRR.pt"]
  CK -->|no| S
  SV --> S
```

### 6. Data encoding: mp4 → clip.pt

From `pwm/data/encode.py`, `pwm/data/pack.py::text_ids_and_valid` and `pwm/inference/decode.py::load_vae`. Every clip
has one static shape; too few frames or a wrong frame rate are errors. A caption shorter than `text_len` is padded
and the clip records `text_valid` (the pads are hidden from the vision rows, as at inference); a longer one is trimmed.

```mermaid
flowchart LR
  M["one rows.jsonl row<br/>id · video/videos · caption<br/>fps? native_fps? skip_frames? cond_latent_frames?"] --> FPS{"native_fps ?"}
  FPS -->|absent| PR["probe_fps(video) == --fps ?<br/>else ValueError"]
  FPS -->|"present and ≠ fps"| RS["read_frames all → nearest-neighbour time resample"]
  PR --> RF["read_frames(max_frames=4(T-1)+1+skip)"]
  RF --> FV
  RS --> FV["frames_to_video_tensor(frames[skip:])<br/>frames < 4(T-1)+1 → ValueError<br/>resize_center_crop → [-1,1]"]
  FV --> VAE["Wan2.2 VAE encode → (z - mean) / std<br/>latent [1,48,T,H/16,W/16] fp32"]
  M --> TK["text_ids_and_valid(tok, caption, text_len)<br/>short → pad + text_valid; long → trim to text_len"]
  VAE --> OUT["clip.pt: latent · text_ids · cond_latent_frames · caption · src · fps · real_px_frames"]
  TK --> OUT
  OUT --> AT["write .pt.tmp → rename (atomic) · clips.jsonl"]
```

### 7. Sequence layout and two-way attention

From `pwm/model/attention.py` (module docstring, `sdpa_two_way`, `pad_key_mask`) and
`pwm/data/pack.py::build_positions`. Text rows attend to text only, causally; vision rows attend to all N keys;
padding keys of a short caption or prompt are hidden from the vision rows by `key_mask` (`where(mask, -inf)`); the NKI path
expresses the same thing by reordering K/V to `[pad | text | vision]` so each row is one interval (`padded_two_way_bounds`).

```mermaid
graph LR
  subgraph seq["token sequence of one sample, N = Lt + Nv"]
    direction LR
    T["text 0..n-1<br/>positions t=h=w=i"] --- P["pad n..Lt-1<br/>inference only, positions continue"] --- V["vision Nv = T·h·w<br/>t = frame·6/(fps/4) + Lt + 15000"]
  end
  T -->|"causal_text_attention: sees text[0..i] only"| T
  V -->|"full_attention_explicit: sees text + vision"| T
  V --> V
  P -.->|"key_mask: invisible to vision rows"| V
  V -.->|"nki_flash: K/V reordered to [pad | text | vision], one bound interval per row"| NK["nki_two_way"]
```

### 8. Model structure `NanoMoT`

From `pwm/model/mot.py` and `pwm/model/block.py`. Each layer is two towers (`und` for text, `gen` for vision)
sharing one two-way attention; `time_embedder` is an fp32 island, everything else follows `model.dtype`.

```mermaid
classDiagram
  class NanoMoT {
    +Embedding embed
    +Linear vae2llm  PATCH_DIM→d
    +Sequential time_embedder  fp32 island
    +ModuleList~MoTBlock~ blocks
    +RMSNorm norm_gen
    +Linear llm2vae  d→PATCH_DIM
    +to_dtype(dtype)
    +forward(text_ids, patches, t_freq, noisy_mask, cos, sin, text_valid)
  }
  class MoTBlock {
    +Tower und
    +Tower gen
    +str backend  sdpa | nki_flash
    +forward(h, text_len, cos, sin, key_mask)
  }
  class Tower {
    +RMSNorm norm1
    +Linear q k v o
    +RMSNorm q_norm k_norm
    +RMSNorm norm2
    +SwiGLU mlp
    +int heads kv_heads head_dim
    +qkv(x, cos, sin)
  }
  class SwiGLU {
    +Linear gate
    +Linear up
    +Linear down
  }
  NanoMoT "1" *-- "layers" MoTBlock
  MoTBlock *-- "und" Tower
  MoTBlock *-- "gen" Tower
  Tower *-- SwiGLU
  MoTBlock ..> two_way_attention : expand_kv → q/k/v cat
```

### 9. Parallel topology: mesh, TP sharding, FSDP units

From `pwm/parallel/mesh.py` (`rank = dp_idx * tp + tp_idx`), `pwm/parallel/tp.py` (`COLWISE/ROWWISE`, the three
parameter classes) and `pwm/parallel/fsdp.py::apply_fsdp2`. Production is tp4×fsdp16 = 64 ranks.

```mermaid
graph TD
  subgraph mesh["DeviceMesh (dp, tp), rank = d·tp + t"]
    subgraph d0["dp group d=0"]
      r0["rank 0<br/>t=0"] --- r1["rank 1<br/>t=1"] --- r2["rank 2<br/>t=2"] --- r3["rank 3<br/>t=3"]
    end
    subgraph d1["dp group d=1"]
      r4["rank 4"] --- r5["rank 5"] --- r6["rank 6"] --- r7["rank 7"]
    end
    d1 -.- dN["… d=15"]
  end
  subgraph params["three parameter classes on every rank (tp.py)"]
    SH["tp_sharded: q/k/v/mlp.gate/mlp.up Colwise(dim0) · o/mlp.down Rowwise(dim1)<br/>then FSDP splits along dim0"]
    PA["tp_partial: q_norm/k_norm gains split by head → gradient SUM"]
    RE["tp_replicated: embed · norm1/norm2/norm_gen · vae2llm · llm2vae · time_embedder → gradient mean"]
  end
  subgraph units["FSDP2 fully_shard units (apply_fsdp2)"]
    U1["blocks[0..L-1], one unit per layer<br/>mp: fp32 shards · bf16 all-gather · fp32 reduce"]
    U2["time_embedder: fp32 unit"]
    U3["root: embed · vae2llm · norm_gen · llm2vae"]
  end
  r0 --> params
  params --> units
```

### 10. Checkpoint lifecycle

From `save_checkpoint`, `latest_step`, `load_checkpoint_dir`, `check_resume_cfg` and `check_ckpt_disk` in
`pwm/training/train.py`, and `pwm/model/consolidate.py::consolidate_dir`.

```mermaid
stateDiagram-v2
  [*] --> PreRunChecks
  PreRunChecks --> Training : check_ckpt_disk passes; ckpt_dir holds only step_NNNNNNNN/ and metrics.jsonl
  PreRunChecks --> [*] : not enough disk / stray files in the directory → error
  Training --> WritingShards : step % save_every == 0
  WritingShards --> OnDisk : every rank torch.save → .pt.tmp → rename
  OnDisk --> Complete : after the barrier rank 0 writes COMPLETE(step, world)
  Complete --> Training
  Training --> [*] : max_steps
  state Resume {
    [*] --> FindLatest
    FindLatest --> CompareConfig : check_resume_cfg(saved cfg, cfg)
    CompareConfig --> Load : only path / frequency / performance keys differ
    CompareConfig --> Refuse : any other key differs → ValueError
    Load --> [*] : model · opt(_relift DTensor) · sched · sampler · rng · gen
  }
  Complete --> Resume : fit again; latest_step = highest step with COMPLETE
  Complete --> Export : consolidate_dir(step_dir)
  Export --> DiffusersLayout : check the shards' cfg.parallel/layers and COMPLETE.world, assemble, shapes == base → safetensors
```

### 11. Inference: UniPC sampling

From `pwm/cli.py::cmd_infer`, `pwm/inference/sample.py`, `pwm/inference/unipc.py::FlowUniPC` and
`pwm/inference/decode.py`. The solver runs on CPU in fp32; two forwards per step with CFG.

```mermaid
sequenceDiagram
  participant I as cmd_infer
  participant P as pack.pad_text_ids
  participant S as unipc_sample
  participant Q as FlowUniPC
  participant N as NanoMoT (device)
  participant D as decode
  I->>P: text_ids_for(prompt), text_ids_for(neg) → pad to text_len
  P-->>I: Prompt(ids, valid) — too long → ValueError
  I->>S: initial_latent(shape, seed), optional v2v prefix
  S->>Q: FlowUniPC(steps, shift).sample(velocity_fn, x)
  loop every timestep (int64-truncated σ·1000)
    Q->>S: velocity_fn(x, t)
    S->>N: pack(cond, x_t, σ, text_valid) → forward
    S->>N: pack(uncond, x_t, σ, text_valid) → forward
    N-->>S: v_cond, v_uncond → v = v_uncond + guidance·(v_cond − v_uncond)
    S-->>Q: velocity (0 on the clean prefix)
    Q->>Q: x0_pred = x − σ·v · corrector · predictor (bh2, order ≤ 2)
  end
  Q-->>S: clean latent
  S-->>I: latent (v2v prefix restored bit for bit)
  I->>D: load_vae → decode_latent → to_uint8_frames → write_mp4
```

### 12. Config schema

From `pwm/configs/config.py`. A YAML is a partial override of the defaults: unknown keys, wrong types and
illegal values fail at load. Constants that no run changes (48 latent channels, patch 2, 256-wide time
embedding) are module constants, not config keys.

```mermaid
classDiagram
  class Config {
    +ModelConfig model
    +DataConfig data
    +DiffusionConfig diffusion
    +ParallelConfig parallel
    +TrainingConfig training
    +InferenceConfig inference
    +str checkpoint_dir
    +str weights_dir
    +str device  cpu | neuron
    +from_yaml(path) validate
    +from_dict(d) validate
    +validate()
  }
  class ModelConfig {
    layers dim heads kv_heads head_dim ffn_dim vocab_size
    rms_eps rope_theta mrope_section
    attention_backend  sdpa | nki_flash
    dtype  float32 | bfloat16
    rope_dtype  model | float32
    gradient_checkpointing
  }
  class DataConfig {
    clips_dir latent_t height width
    cond_latent_frames text_len fps temporal_margin
  }
  class DiffusionConfig {
    sigma_kind  waver | logitnormal | uniform
    train_shift
  }
  class ParallelConfig {
    tp fsdp compile reshard_after_forward
    reshard_after_forward_blocks
    fsdp_mixed_precision tp_sync_replicated_grads
    fsdp_forward_prefetch fsdp_backward_prefetch
  }
  class TrainingConfig {
    lr betas weight_decay eps
    optimizer_mode  chunk_sync | foreach | flat
    optimizer_sync_every warmup_steps max_steps grad_accum
    max_grad_norm skip_step_grad_norm skip_step_abort_after
    save_every ckpt_dir seed log_every
  }
  class InferenceConfig {
    steps guidance shift seed negative_prompt
  }
  Config *-- ModelConfig
  Config *-- DataConfig
  Config *-- DiffusionConfig
  Config *-- ParallelConfig
  Config *-- TrainingConfig
  Config *-- InferenceConfig
```

### 13. Failure gates: where the code refuses, and what

From `config.py::validate/_coerce`, `cli.py::main/build_model/cmd_train`, `dataset.py::_scan`,
`train.py::check_*`, `load.py`, `consolidate.py` and `encode.py`. Every gate sits before the first training step.

```mermaid
flowchart LR
  Y["YAML"] --> V1["wrong type / unknown key / bad enum / non-positive / tp does not divide heads / geometry not whole patches<br/>TypeError · ValueError"]
  V1 --> V2["train/infer: checkpoint_dir empty → exit<br/>train: fsdp=1 + bf16 → ValueError"]
  V2 --> V3["WORLD_SIZE ≠ tp×dp → ValueError<br/>--no-relaunch but multi-process needed → exit"]
  V3 --> V4["load_checkpoint: slice shape ≠ parameter shape → ValueError<br/>unknown checkpoint key → KeyError"]
  V4 --> V5["ClipDataset(expect=data): any clip off-geometry → ValueError (files listed)"]
  V5 --> V6["resume: cfg differs from the checkpoint's → ValueError<br/>stray files in ckpt_dir → ValueError"]
  V6 --> V7["check_ckpt_disk: remaining saves × size per save > free space → RuntimeError"]
  V7 --> RUN["first training step"]
  E["encode"] --> E1["too few frames / fps mismatch without native_fps / caption cannot fill text_len → ValueError"]
  C["consolidate"] --> C1["shards' tp/fsdp/layers or COMPLETE.world mismatch / assembled shape ≠ base → ValueError"]
  F["infer"] --> F1["prompt > text_len → ValueError"]
```

After training starts there is one gate: `skip_step_abort_after` consecutive steps refused by the skip guard →
checkpoint → `RuntimeError` (see §5). On the data side an optional pre-scan, `python -m pwm.data.preflight_scan
<clips_dir>` (§2), runs before that.
