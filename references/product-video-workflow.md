# Amazon Product Video Workflow

Use this reference when planning or producing a short Amazon product video from real product images and approved visual references.

## Intake And Scope

Collect or infer the product, target marketplace, desired duration, aspect ratio, resolution, video model, reference images, must-show actions, prohibited content, dialogue, visible text, music, and output folder. Use supplied product photos and product documentation as the source of truth. Do not invent accessories, materials, features, claims, ingredients, or package contents.

If the user already specifies the scenes and style, preserve those directions and begin prompt preparation. Ask only when a missing detail prevents a useful first version. When cost applies, read the current provider catalog rather than relying on old prices or availability.

## Product Reference Set

Prepare a short, ordered set of reference images. For a short product demo, a useful set is:

1. Closed or assembled product, when the video opens on that state.
2. Main functional surface or product geometry from the clearest angle.
3. Included parts and critical detail such as lid clips, controls, logo, or printed marks.
4. Optional approved style reference for palette and lighting only.

State the role of each image in the prompt. Keep geometry and styling references separate. A mood image must not override the real product's shape, color, proportions, material, labels, or included items.

Prefer the clearest, least distorted source photo for each product fact. Preserve original assets. Create resized or JPEG request copies in the run's `refs/` folder when needed to fit the API request limit.

## Prompt Structure

Write the complete video prompt before submitting a paid generation request. For a video up to 30 seconds, organize the prompt into these parts:

1. **Output** — total duration, 16:9 or requested aspect ratio, resolution, realism, and whether sound or visible text is allowed.
2. **Reference map** — identify each uploaded image and its single purpose.
3. **Continuity lock** — name the exact product geometry, colors, parts, accessory count, key markings, human model, countertop, room, lighting, and camera direction that must persist.
4. **Timestamped timeline** — assign every segment a start, end, camera position, visible action, motion, transition, and end state. Total segment durations must equal the requested video duration.
5. **Quality and exclusions** — preserve contact and causal motion, clear product edges, natural hands, material detail, exposure, and exclusions for unwanted text, props, duplication, deformation, flicker, and camera shake.

Describe physical actions in an order the viewer can follow. For an opening shot where a person uncovers a product, describe the closed product first, then how the hands support the base, grip the tab, lift the detachable lid, rotate it, and place it beside the stationary base. Keep the cold plate seated in the housing. Follow with a controlled camera move that reveals the actual working surface.

Give the most important mechanism a dedicated, uninterrupted interval. For rolled ice cream, describe the scraper contacting the set layer at a low angle, the sheet lifting, the first curl forming, the roll completing, and the brief hold. Make clear that the entire roll forms from material in front of the scraper and that the camera does not cut away mid-action.

For multiple recipes, describe a same-product continuity plan. Explain which elements persist across cuts and which food batch changes. Food may appear through a match cut or a time-compression transition, but do not imply that ingredients freeze instantly in real time.

## Single-Request Video Generation

Prefer the configured video-generation API when available. Read the selected service's documentation at runtime for the request fields, authentication method, reference formats, and task endpoints.

### Preflight

1. Resolve the service and model from the user's request or runtime configuration. Load credentials from the configured source and keep their values out of prompts, console output, and artifacts.
2. Confirm the destination matches the configured service before sending credentials or project assets.
3. Check the selected service's current model catalog and documentation. Confirm availability and support for the requested duration, ratio, resolution, and reference count. Check pricing and whether the service charges per request, second, or another unit.
4. If the user explicitly selects a model, use that model when compatible. If it cannot satisfy the duration or image-reference requirements, explain the limit and choose a compatible route only when the user authorizes it.
5. Calculate the total cost before starting. If the current run exceeds the user's approved amount, stop before submission and request approval.
6. Check the run record for an existing task for the same version. If submission previously had an uncertain outcome, look up recent jobs using the service's supported method before creating a task. Resume or poll the existing task when found.

### Prepare References

For each local reference image:

- Apply EXIF orientation, convert to JPEG when the provider needs a supported raster format, and resize only a copy.
- Keep enough resolution for geometry and printed details. A longest edge around 1,440 px and JPEG quality around 88 is a practical starting point for product references.
- Encode the copy as `data:image/jpeg;base64,...` in the ordered reference field if the API supports inline data URLs. Use the service's supported upload method when inline data is unavailable.
- Keep the serialized request within the service's documented size limit. If it exceeds the limit, recompress or reduce the number of references while preserving the product-truth image.
- Never put a user's local path into a prompt as though the remote model could open it.
- Prefer inline data URLs over public image hosting when the API accepts them.

### Submit Once

Submit one generation request through the selected service. Map the complete timed prompt, ordered references, model, duration, aspect ratio, and resolution to its documented fields and settings. If the service supports idempotency, assign and save one key per logical run before submitting.

When the selected model supports the entire requested timeline, one request avoids multiplying per-video charges across separately generated shots. Split generation into multiple paid calls only when the user requests separate clips or a provider limit makes one request impossible.

Persist a minimal run record next to the output. Record model, prompt-file path, reference-file paths, duration, ratio, task ID, returned status, actual charge, and eventual output path. Never record credentials or full base64 payloads.

### Retry And Track

- If submission returns a task ID, persist it immediately before further work.
- If submission times out, reconcile the existing task through the service's job list or status lookup. Retry the identical request with the same idempotency key only when the service documents that behavior. Otherwise, confirm that the first request did not create a task before resubmitting.
- For asynchronous jobs, poll the documented status endpoint at the service's recommended interval. Respect retry-after information and transient connection errors. Wait for an explicit success status before downloading.
- Save the completed video from the service's response, download endpoint, or returned media URL to a temporary file. Verify a nonzero file and a valid media container before renaming it to the final output name.
- If generation fails, record the provider error and actual charge. Do not silently change providers or generate a replacement paid task without the user's approval.

## Editing And Delivery

If one generated video contains the complete timeline, preserve it as the master and trim or remux only when the user requests an exact frame duration, codec, audio format, or file size. Keep any edited derivative alongside the original provider output.

If several clips were explicitly requested or required by a model limit, arrange them in the approved order, trim to the planned durations, normalize resolution and frame rate, and use clean cuts or restrained transitions. Preserve the user's exact total duration when feasible.

Keep the run folder organized:

```text
outputs/promo-runs/YYYY-MM-DD-product-video/
  01-brief.md
  02-video-prompt.md
  run-record.json
  refs/
  clips/
  final/
```

Technical checks should use metadata tools:

```powershell
ffprobe -v error -show_entries format=duration,size:stream=codec_type,codec_name,width,height,r_frame_rate -of json final\product-video.mp4
```

Confirm that the output exists, can be probed, has the requested dimensions and expected approximate duration, and uses a delivery-compatible video and audio stream. Clearly state whether anyone inspected the picture content. If the user says they will review the picture, do not open, extract, or visually inspect frames. Report the local output path, technical metadata, and actual provider charge.
