---
name: ideogram-46-prompting
description: Use when writing or fixing a prompt for Ideogram 4.6 Dev open weights — an edit instruction for one or more reference images, an instruction caption (JSON), a text-to-image JSON caption with bounding boxes, palettes or exact in-image text — or its ComfyUI sampler, size and Snapback settings. Triggers on "Ideogram 4.6". Not for Ideogram 4.0 or the hosted Ideogram API.
---

# Ideogram 4.6 Dev Prompting

Ideogram 4.6 Dev is an open-weights image model built for precise edits: describe one change, and the rest of the picture stays. Without a reference image it generates from text. It reads plain sentences, and it reads **captions** better: one line of JSON in the schema it was trained on.

Written for Ideogram 4.6 Dev and the native nodes of ComfyUI 0.48. Every rule here comes from the official sources under Resources.

## Preferences

Before writing the first prompt, open `preferences.local.md` in this skill's folder, beside this `SKILL.md`, and apply it: its workflow facts, default form, and content rules win over the defaults below. The file is gitignored, so Grep, ripgrep, and `git ls-files` hide it; read it by path. A missing file means no overrides. Users create it by copying `preferences.example.md`.

Done when its contents are in context or the path returned not found.

## Pick the form

| The request | Write |
| --- | --- |
| An edit, and you can see the reference images or the user described them | An **instruction caption** |
| An edit, and the images are unseen and undescribed | A **plain edit sentence** |
| No reference image | A **text-to-image caption**: read [references/text-to-image.md](references/text-to-image.md) |
| The workflow runs the Magic Prompt rewriter | A short plain brief; the rewriter writes the caption |

A caption sent through the rewriter gets rewritten. Ask which path the workflow uses when preferences do not say; the default is no rewriter, prompt sampled as written.

## Edit rules

These hold for the plain sentence and for every `desc` in an instruction caption.

- **One change per run.** The user reviews the result and uses it as the source for the next edit.
- **Name the delta, then name what stays.** "Change the coat to deep green. Keep the face, the pose and the background the same."
- **Refer to images by position**: `image 1`, `image 2`, in the order the workflow passes them. Image 1 is the picture being edited. Every `desc` that takes something from a reference names that image by number.
- **Introduce each carried-over person with their image attached, at first mention**: "the man from image 2, wearing a tweed jacket". Appearance says how to draw someone; only the image says whom. A newly added person comes from no reference and gets no image.
- **Fix what a new thing looks like**: colour, material or kind, and size against something already in the frame. "A short-haired brown and white dog", never "a dog". Pick something ordinary when the user left it open.
- **Quote visible text exactly**, in double quotation marks, untranslated.
- **Name both ends of a colour, material, tone or lighting change**: "from brushed steel to pale oak".
- **State position in words from the viewer's side**: top-left, center, bottom-right. Edit captions carry no bounding boxes.
- **Commit to one reading.** Active voice ("add a woman"), no "or", no "appears to be".
- **Describe the shape change in visual terms** ("wider horizontal layout"); the output size is set in the workflow, and numeric ratios stay out of the caption.

## Instruction caption

One JSON object, minified to a single line, non-ASCII characters kept as they are. One top-level key, `instruction_caption`, holding five keys in this order:

| Key | Holds |
| --- | --- |
| `high_level_instruction` | One concrete sentence: how the output relates to the references. "The dog from image 1 wearing the bowtie from image 2." |
| `content_change_instructions` | One entry per requested content change. Only what the user asked for. |
| `content_that_stay_the_same` | Everything visible that the user did not ask to change. |
| `style_change_instructions` | Requested lighting, colour, material or art-style changes. `[]` when none. |
| `style_that_stay_the_same` | Style carried over from a reference. `[]` when none. |

The spelling is `stay`, not `stays`. Every list entry is `{"type":"...","desc":"..."}`, `type` first, 1 to 5 sentences of `desc`.

**The partition is the point**: the change lists hold the delta, and an element sits in exactly one of change or stay-the-same. Describe the references from what is visible, with colour and material for every physical thing: "her cream ribbed sweater", not "her top".

A recolour, material swap or relight of one object is a content change **and** a style change: give it an entry in both lists.

### Types

Use these values exactly; `general_edits` covers anything else.

| List | Allowed `type` |
| --- | --- |
| `content_change_instructions` | `object_reference:object_modify`, `object_reference:object_move`, `object_add`, `object_remove`, the same four with `character` and with `text` (`character_reference:character_modify`, `text_add`, …), `style_reference`, `perspective_shift`, `spot_change`, `background_variation`, `color_palette`, `layout_reference`, `background_removal`, `ui_change`, `inpainting`, `upscale`, `resolution_changes`, `aspect_ratio_changes`, `general_edits` |
| `content_that_stay_the_same` | `object_reference:object_same`, `character_reference:character_same`, `text_reference:text_same`, `background_reference`, `layout_reference`, `style_reference` |
| `style_change_instructions` | `style_reference`, `style_transfer`, `color_palette` |
| `style_that_stay_the_same` | `style_reference`, `color_palette` |

- `_modify` changes appearance, pose, expression, outfit or state; `_move` changes position or viewpoint; `_add` introduces something no reference contains.
- `_remove` types work with a single reference only. With several references, describe what is present in the result.
- `spot_change`: one element changed in an otherwise identical scene. `inpainting`: a clearly bounded region edited. `background_variation`: same subject, new background. `perspective_shift`: viewpoint only.
- An `_add` entry describes the added thing and where it sits. Style-matching clauses ("blends with the lighting") belong in the style lists.

### Example

Request: "put him on a beach", one reference showing a golden retriever on a lawn.

```json
{"instruction_caption":{"high_level_instruction":"The same golden retriever from image 1 on a sandy beach instead of the lawn","content_change_instructions":[{"type":"background_variation","desc":"Replace the green lawn behind the golden retriever from image 1 with a wide beach of pale sand, low blue-green surf across the top third of the frame, and a clear blue sky."}],"content_that_stay_the_same":[{"type":"character_reference:character_same","desc":"The golden retriever from image 1, sitting in the center of the frame, with its fluffy golden coat, red collar and open-mouthed expression."}],"style_change_instructions":[{"type":"color_palette","desc":"From the cool green shade of image 1 to bright midday sunlight."}],"style_that_stay_the_same":[{"type":"style_reference","desc":"The shallow depth-of-field photographic look of image 1."}]}}
```

## Output

Return the prompt alone in one fenced block: a plain sentence, or one line of minified JSON. With several references, add one line that maps each `image N` to the picture it stands for, so the wiring matches the text. Add a settings line only when the user asks or a setting must change for this prompt (see Snapback).

Before returning a caption, check it: it parses as JSON, the five keys are present in order, every `type` is in the table for its list, every `desc` that uses a reference names its image, and nothing the user did not ask for sits in a change list.

## Settings

The model is distilled: 12 steps, one pass per step, no classifier-free guidance, so a negative prompt has no effect. State exclusions as what the result shows instead.

| Setting | Value |
| --- | --- |
| Steps and sampler | 12, `euler` |
| Schedule (`Ideogram 4 Scheduler`) | `mu` 1.25, `std` 2.25, `alpha` 0.25 |
| Text encoder | Qwen3-VL-8B, `CLIP Loader` type `ideogram4` |
| VAE | FLUX.2 VAE |
| Output size | Each side 256 to 8192 px and a multiple of 16, at most 4096×4096 px in total, aspect ratio up to 6:1 |
| Edit output size | The size of image 1 when the workflow keeps the reference resolution |
| Reference images | Resized to a 32 px grid. All references together fit 20480 tokens, one token per 32×32 px tile, so a 2048×2048 image costs 4096 |
| Prompt length | 2048 text tokens |

**Snapback** (`Ideogram 4.6 Snapback`, defaults 15 / 8 / 60, shade match on) restores from image 1 every pixel the edit left nearly unchanged, so untouched regions stay exact across repeated edits. It can undo part of an edit that shifts the whole image slightly, such as a subtle restyle or relight: say so and suggest bypassing it for that run.

**Several references in ComfyUI**: wire every image into `Set Reference Multi Latent` in prompt order, connect its `vae` input (without it the references are silently ignored), and give Snapback image 1 only.

## Limits

- The edit is described blind: the model cannot be told what the result looks like, only what to change. Regions outside the request can still drift slightly; Snapback covers that.
- The official safety document states that the training data was filtered for NSFW categories and that the model was tuned further to reduce such output, including when a prompt asks for it. The weights carry a non-commercial license with a usage policy. A user's own content rules live in `preferences.local.md`.
- The hosted Ideogram product applies extra processing and a different rewriter, so the same prompt gives different results there.

## Common mistakes

| Mistake | Fix |
| --- | --- |
| Describing the whole picture for an edit | The prompt is the edit. What stays goes in the stay-the-same lists or one "keep …" sentence. |
| Three changes in one run | One change, then edit the result. |
| "The man in the tweed jacket" | "The man from image 2, wearing a tweed jacket". |
| A recolour listed only under content | Add the style entry with both ends named. |
| `object_remove` with two references | Describe what the result contains. |
| `bbox` or "16:9" inside an instruction caption | Position and shape in words. |
| An unchanged element filed as a change so it gets mentioned | It belongs in `content_that_stay_the_same`. |
| A negative prompt | No guidance pass reads it. Say what the result shows. |
| Pretty-printed or fenced JSON pasted into the workflow | One minified line, no fences inside the prompt field. |
| Calling `preferences.local.md` missing after a Grep or `rg` search | Git-aware search hides gitignored files. Read it by path. |

## Resources

- Code and docs: <https://github.com/ideogram-oss/ideogram4.6>
- Prompting guide (both caption schemas): <https://github.com/ideogram-oss/ideogram4.6/blob/main/docs/prompting.md>
- Inference reference (sampler preset, sizes, reference limits, Snapback): <https://github.com/ideogram-oss/ideogram4.6/blob/main/docs/inference.md>
- Edit rewriter system prompt (full type list and rules): <https://github.com/ideogram-oss/ideogram4.6/blob/main/src/ideogram4/magic_prompt_system_prompts/image_to_image_v1.txt>
- Text-to-image rewriter system prompt: <https://github.com/ideogram-oss/ideogram4.6/blob/main/src/ideogram4/magic_prompt_system_prompts/text_to_image_v1.txt>
- Caption checker: <https://github.com/ideogram-oss/ideogram4.6/blob/main/src/ideogram4/caption_verifier.py>
- Safety document: <https://github.com/ideogram-oss/ideogram4.6/blob/main/docs/safety.md>
- License: <https://github.com/ideogram-oss/ideogram4.6/blob/main/model_licenses/LICENSE-IDEOGRAM-4-6-NON-COMMERCIAL>
- Weights: <https://huggingface.co/ideogram-ai/Ideogram-4.6-dev>, ComfyUI single files: <https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy>
- ComfyUI tutorial and templates: <https://docs.comfy.org/tutorials/image/ideogram/ideogram-4-6>
- ComfyUI nodes (`Ideogram 4 Scheduler`, `Ideogram 4.6 Magic Prompt`, `Ideogram 4.6 Snapback`): <https://github.com/Comfy-Org/ComfyUI/blob/master/comfy_extras/nodes_ideogram4.py>
