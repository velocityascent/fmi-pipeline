# RunPod Cityscape Factory Plan

## Objective

Build an auditable automated image-generation run on RunPod using the approved canonical path:

`local repo -> SSH into active RunPod pod -> submit ComfyUI payload inside pod -> POST to http://127.0.0.1:8188/prompt -> ComfyUI writes under /workspace/ComfyUI/output/{output_subdir} -> local downloader preserves subtree -> validator gates outputs`

Target batch:

- 36 variants
- 3 versions per variant
- 108 total outputs
- Keyword family applied across the full matrix:
  - `Cityscape at Dusk`
  - `Building Facade`
  - `Reflected Glass`
  - `Emerging City Skyline`
  - `Corporate Architecture`
  - `Residential Tower`
  - `Balcony View`
  - `Roofline Pattern`

## Recommended Architecture

Use a single-pod audited factory first. Do not introduce multi-pod routing until the single-pod state machine, queue control, validation, and downloads are stable.

Core components:

1. `factory_create_run.py`
   - Creates `run_id`
   - Loads approved LoRA profile and inspiration set
   - Expands the 36-variant matrix into a manifest
   - Derives 3 versions per variant by seed schedule
   - Writes `run_summary.json`, `dispatch_manifest.csv`, `prompts_manifest.csv`

2. `factory_graph_safety.py`
   - Validates every ComfyUI payload before dispatch
   - Rejects any workflow containing image-ingestion or source-preserving nodes

3. `factory_dispatch.py`
   - SSHes into pod
   - Reads ComfyUI auth token if present
   - Checks `/queue` on `127.0.0.1:8188`
   - Submits only when queue depth is below limit
   - Records `prompt_id`, transitions state to `COMFYUI_ACCEPTED`

4. `factory_monitor.py`
   - Polls queue and remote output tree
   - Detects completion or timeout
   - Classifies transient vs final failures

5. `factory_download.py`
   - Copies only expected output files
   - Preserves remote subtree locally

6. `factory_validate_outputs.py`
   - Opens every file
   - Checks size, dimensions, path contract, and filename contract
   - Marks only passing outputs `VALIDATED_OUTPUT`

7. `factory_gallery_prep.py`
   - Includes only `VALIDATED_OUTPUT`
   - Marks promoted images `GALLERY_READY`

## Best Batch Strategy

Treat this as one run with one governed preset and one stable graph, not as 108 ad hoc prompts.

Recommended breakdown:

1. One `run_id` for the full cityscape collection.
2. One approved LoRA profile for the run.
3. One approved inspiration set for the run.
4. Thirty-six semantic variants.
5. Three versions per variant generated only by seed/version logic, not by changing the graph.

This keeps auditability clean:

- variant defines art direction intent
- version defines seed-derived exploration
- graph stays fixed
- LoRA stays fixed unless explicitly approved otherwise

## Variant Matrix Design

Use the 8 supplied keyword anchors as controlled prompt tokens present across the entire run. The 36 variants should come from orthogonal production variables rather than swapping those anchors in and out.

Recommended 36-variant matrix:

- `camera_perspective` (3): street-level, elevated, balcony
- `building_program` (3): corporate, mixed-use residential, skyline-dominant
- `light_condition` (4): blue-hour dusk, warm dusk, overcast dusk, post-rain dusk

Matrix: `3 x 3 x 4 = 36`

Keep the anchor phrases in every prompt, then vary composition through the matrix dimensions above.

Example variant id pattern:

`cp01-bp02-lc04`

Example human-readable variant title:

`balcony-mixeduse-postrain-dusk`

## Versioning Strategy

Generate 3 versions for each variant:

- `v1`
- `v2`
- `v3`

Version should only change:

- seed
- optional minor sampler noise offsets if already supported by the approved FLUX Klein path

Version should not change:

- prompt structure
- LoRA selection
- output dimensions for the preset
- governance metadata

Recommended seed policy:

- `seed_base + variant_index * 100 + version_index`

Example:

- variant 1, version 1 -> `910101`
- variant 1, version 2 -> `910102`
- variant 1, version 3 -> `910103`

## Prompt Construction

Prompt structure should be templated, not hand-written job by job.

Recommended prompt layers:

1. Global anchor layer
   - always includes all eight required phrases

2. Variant composition layer
   - perspective
   - program emphasis
   - light condition

3. Style/governance layer
   - references approved LoRA and approved inspiration-set roles
   - records provenance in metadata only

Example prompt shape:

`Cityscape at Dusk, Building Facade, Reflected Glass, Emerging City Skyline, Corporate Architecture, Residential Tower, Balcony View, Roofline Pattern, {camera_perspective} composition, {building_program} emphasis, {light_condition}, premium commercial architectural photography, clean structural rhythm, controlled reflections, realistic urban atmosphere`

Negative prompt should be stable and governance-safe, focused on obvious defects:

- malformed geometry
- duplicate structures
- warped windows
- illegible signage
- people in foreground if undesired
- brand marks or logos

## Approved FLUX Klein Execution Path

Use one approved ComfyUI workflow template built around the allowed node pattern from the working doc:

- `EmptyFlux2LatentImage`
- `VAELoader`
- `UNETLoader`
- `CLIPLoader`
- `LoraLoader`
- `Flux2KleinSectionedTextEncoder`
- `ConditioningZeroOut`
- `Flux2KleinKSamplerExperimental`
- `VAEDecode`
- `SaveImage`

Do not allow:

- `LoadImage`
- `ControlNet`
- `IPAdapter`
- `img2img`
- latent injection
- any source-preserving graph path

## RunPod Operational Settings

Start with conservative queue-aware settings for stability:

```yaml
max_parallel_ssh_submissions: 4
max_comfy_queue_depth: 8
max_retry_attempts: 2
ssh_timeout_seconds: 30
job_timeout_minutes: 20
poll_interval_seconds: 10
```

This is deliberately below the sample upper bound from the working doc. Increase only after one clean audited run completes.

## File and Output Contract

Required remote output prefix:

`{output_subdir}/{variant_id}/{filename_prefix}`

Recommended filename prefix:

`city-dusk-arch-{variant_id}-{version_id}`

Example:

`fresh_cityscape_dusk_klein_v01/balcony-mixeduse-postrain-dusk/city-dusk-arch-balcony-mixeduse-postrain-dusk-v2`

This gives deterministic mapping:

- one variant folder per variant
- one or more files per version if ComfyUI numbering increments
- easy downstream validation

## Audit Model

Every job record should include:

- `job_id`
- `run_id`
- `variant_id`
- `version_id`
- `prompt_id`
- `seed`
- `status`
- `lora_profile_id`
- `inspiration_set_id`
- `model_family`
- `remote_output_path`
- `local_output_path`
- `attempt_count`

Every state transition should be written to `job_events`.

Recommended `job_id` pattern:

`{run_id}__{variant_id}__{version_id}`

## Rollout Plan

Phase 1: Factory scaffold

- create config folders and schemas
- create LoRA profile JSON
- create inspiration set JSON
- create SQLite schema and audit helpers

Phase 2: Stable single-graph templating

- define one approved FLUX Klein workflow template
- parameterize prompt, seed, filename prefix, and output subdir
- add graph safety validator

Phase 3: Run creation

- implement manifest expansion for 36 variants x 3 versions
- generate run artifacts before any paid dispatch

Phase 4: Queue-aware dispatch

- implement SSH submit path
- implement pod-local `/queue` polling
- record `prompt_id` and transitions

Phase 5: Completion, download, validation

- monitor outputs
- download subtree
- validate dimensions, size, and path contracts

Phase 6: Gallery gate

- promote only validated outputs
- emit run audit report

## First Production Run Recommendation

Do not start with all 108 jobs.

Recommended sequence:

1. Dry-run validation only
   - generate manifests
   - validate graph safety
   - validate filenames, paths, and audit inserts

2. Canary run
   - 4 variants x 1 version = 4 jobs
   - verify queue control, remote outputs, local downloads, validation rules

3. Small scale run
   - 12 variants x 2 versions = 24 jobs

4. Full production run
   - 36 variants x 3 versions = 108 jobs

This is the fastest safe path because it protects against bad graph assumptions, naming drift, queue overload, and missing-model errors before the full paid batch.

## Immediate Next Build Targets

Implement these first:

1. `factory_create_run.py`
2. `factory_graph_safety.py`
3. `factory_dispatch.py`
4. `factory_monitor.py`
5. `factory_download.py`
6. `factory_validate_outputs.py`
7. `factory_audit_report.py`

## Open Inputs Still Needed

To complete implementation cleanly, the build needs:

- the exact approved FLUX Klein 4B workflow JSON template
- the approved LoRA file name and target strengths
- the final 36-variable naming scheme if you already have a specific matrix in mind
- the target aspect ratio and pixel dimensions for this cityscape run
- the active RunPod SSH host and port for this collection
