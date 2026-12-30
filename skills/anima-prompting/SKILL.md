---
name: anima-prompting
description: Use when formatting, cleaning, enhancing, or troubleshooting prompts for CircleStone Labs Anima, including Anima tag order, quality/score/safety tags, artist tags, dataset tags, negative prompts, natural-language captions, LoRA syntax, and generation settings.
---

# Anima Prompting

## Overview

Anima is an illustration-focused text-to-image model trained on Danbooru-style tags, natural-language captions, and mixtures of both. Default to strict compliance: preserve the user's idea, clean ordering/formatting, and avoid adding creative details unless the user explicitly asks to enhance.

## User Preferences

Before writing the first prompt, open `preferences.local.md` in this skill's folder, beside this `SKILL.md`, and apply it: the locked recipes, default tags, negative prompts, and settings there win over every default below; Turbo is the one exception — see Model Versions. The file is gitignored, so Grep, ripgrep, and `git ls-files` hide it; read it by path. A missing file means no overrides. Users create it by copying `preferences.example.md`.

Done when its contents are in context or the path returned not found.

## Mode


| User asks for...                                               | Behavior                                                                                                                                    |
| -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| format, convert, clean up, make Anima-compliant, fix tag order | Strict compliance. Reorder, normalize, and split negatives without expanding the idea.                                                      |
| enhance, improve, polish, cinematic, aesthetic, make better    | Enhancement mode. Add fitting image-making details while preserving subject, count, identity, action, outfit, setting, and intent.          |
| accurate tags, character/series/artist help                    | Verify tags. Prefer official Anima guidance, then Gelbooru, Danbooru, Safebooru, Civitai tags, then authoritative character/artist sources. |




## Output Format

Always return exactly these sections unless the user asks for analysis:

```text
Positive prompt:
[prompt text only]

Negative prompt:
[prompt text only]

Recommended settings:
Steps: [steps]
CFG: [cfg]
Sampler: [sampler]
Scheduler: [scheduler]
Resolution: [resolution guidance]
Suggested aspect ratio: [one ratio], for example [width]x[height]
```

Fill settings values from Settings; Model Versions and `preferences.local.md` overrides win. Keep labels outside prompt text. Do not put settings inside prompt blocks.

## Prompt Rules

Use this tag order:

```text
[quality/meta/year/safety] [1girl/1boy/1other/etc.] [character] [series] [artist] [general tags]
```

Rules:

- Write tags in lowercase, including character and series names. Use spaces instead of underscores between words.
- Only score tags keep the underscore (`score_9` through `score_1`).
- In natural language, use standard English capitalization for character and series names.
- Known character prompts should include both character and series when available.
- Artist tags must start with `@`; user-provided artist names become artist tags without commentary.
- Mix tags and natural language when that best preserves intent.
- If a concept has no verified tag, preserve it in natural language instead of inventing a fake tag.
- When Danbooru and Gelbooru name the same tag differently, use the Gelbooru version.
- Preserve user-provided LoRA syntax and weights. Do not invent or recommend LoRAs.
- Preserve explicit aspect ratios/resolutions unless the user asks for suggestions.

Default positive prefix (the official recommendation):

```text
masterpiece, best quality, score_7, safe,
```

Swap the rating tag to match the request (see Rating Tags below), and follow user-stated quality tags (for example `score_9`, `highres`) when given.

The quality prefix is version-conditional — see Model Versions.

## Rating Tags

Anima uses Danbooru-style rating/safety tags: `safe`, `sensitive`, `nsfw`, `explicit`. Use exactly one, placed in the quality/meta prefix. Default to `safe`; if the user names a rating or the requested content clearly implies one, use that tag instead.

## Negative Prompt

Default negative:

```text
worst quality, low quality, score_1, score_2, score_3, artist name, blurry, jpeg artifacts, chromatic aberration
```

Keep it short. Move exclusions such as "no hat" or "avoid blood" into the negative prompt. Do not add giant generic negatives like bad hands, extra fingers, watermark, text, malformed anatomy, etc. unless the user asks or the exclusion is specific to the prompt.

Only move explicit exclusions into the negative prompt. Descriptors like "non-anime", "source-style", "not photorealistic", or "DeviantArt-style" should stay as positive intent, not become automatic negatives. Add `anime`, `manga`, `photo`, or similar negatives only when the user says no, avoid, exclude, without, or remove.

## Weighting

`(tag:1.4)` sets an exact weight; bare `(tag)` is ×1.1 per paren layer. Anima needs noticeably higher numbers than SDXL — the official example is `(chibi:2)`, and `:2` is normal use here, not an extreme. Below 1 quiets a tag (`(anime coloring:0.8)`).

Each tag's weight applies independently, so weighting one tag doesn't warp its neighbors, and `(a:2), (b:2)` behaves the same as `(a, b:2)`. There is no known ceiling — stacking many high weights is untested, so change one thing at a time.

Not supported: `[tag]` down-weighting, `[a:b:0.5]` prompt editing, `[a|b]` alternation. Escape literal parens inside tags: `watercolor \(medium\)`.

## Model Versions

The prefix and settings here are tuned for Base. Confirm which checkpoint is loaded before finalizing.


| Version            | Quality tags                                                                                                                                                                          | Settings                                                                  |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| Base               | Official prefix as-is (`score_7`)                                                                                                                                                     | Settings defaults                                                         |
| Aesthetic          | Avoid `score_*` in positive **and** negative — it was trained with quality tags stripped, so score tags push it toward slop. `masterpiece, best quality` is safe to keep               | Settings defaults; tolerates CFG as low as 3 and often looks better there |
| Turbo v1.2 / v1.2b | Positive prefix is the rating tag alone — drop `masterpiece, best quality` too; the default look is already detailed and 2.5D-ish. Add a quality tag back only when it improves that prompt | 8 steps, CFG **1**, `euler`, `simple`                                     |


Turbo v1.2 responds strongly to `anime coloring` for a flatter, traditional anime look; `euler_a` also works. v1.2b is the flatter, more neutral variant, closer to Base, and takes style LoRAs better.

On Turbo:

- The Turbo row wins over `preferences.local.md` for quality tags (`masterpiece`, `best quality`, `score_*`), steps, CFG, and sampler. The preferences win for everything else, meta and year tags included.
- The negative prompt is inert: ComfyUI skips it at CFG 1. Fill it as usual, and also state each explicit exclusion in the positive prompt as a tag for the wanted result (`barefoot` for "no shoes").

Turbo-baked merges follow Turbo settings. Verify your own merges on one image before batching.

## Settings

Defaults — single source of truth for settings values; other sections reference this one:

- Steps: `30-50`
- CFG: `4-6`
- Sampler: `er_sde`
- Scheduler: `simple`
- Resolution: total pixel area between `512^2` and `1536^2`; suggestions should be divisible by 64 and near or under `1536x1536` total pixels.

Turbo checkpoints override steps, CFG, and sampler — see Model Versions.

Sampler notes:

- `er_sde`: neutral, flatter colors, sharp lines; use as default.
- `euler_a`: softer, thinner lines; can lean 2.5D and tolerate slightly higher CFG.
- `euler`: a bit more creative than `er_sde`; good on Turbo and Aesthetic, which are naturally more stable.
- `dpmpp_2m_sde_gpu`: similar to `er_sde` but more varied/creative; can become too wild.
- `beta57` scheduler can help painterly texture when available through RES4LYF.

Common /64 suggestions:


| Ratio | Resolution |
| ----- | ---------- |
| 1:1   | 1536x1536  |
| 2:3   | 1216x1856  |
| 3:2   | 1856x1216  |
| 3:4   | 1280x1728  |
| 4:3   | 1728x1280  |
| 9:16  | 1152x2048  |
| 16:9  | 2048x1152  |


Pick one ratio from the prompt: portraits usually `2:3` or `3:4`; full-body single characters `2:3` or `9:16`; landscapes/battles/wide/cinematic scenes `16:9` or `3:2`; icons/centered studies `1:1`; tall poster compositions `9:16`; unclear anime illustration `2:3`.

## Dataset And Natural Language

Use dataset tags for non-anime artistic prompting, not ordinary anime tags. Dataset prompts are an exception to the normal positive prefix: the first character of the positive prompt must be the dataset tag, with no quality/meta tags before it.

Dataset prompt structure:

```text
deviantart
[optional title]
[natural-language caption]
```

or:

```text
ye-pop
[optional alt text/title]
[natural-language caption]
```

Do not add the default positive prefix to dataset prompts unless the user explicitly asks for quality tags. Do not add exclusions like `anime` or `manga` to the negative prompt unless the user specifically wants to avoid them.

For pure natural language, write at least two descriptive sentences unless the user wants a minimal prompt. You can place quality and artist tags before a sentence. For known or multiple characters, name each character and include enough visual description to reduce identity blending.

## Example

Input:

```text
Frieren with staff in a quiet library, by Yusuke Murata, safe, 3:4
```

Output:

```text
Positive prompt:
masterpiece, best quality, score_7, safe, 1girl, frieren, sousou no frieren, @yusuke murata, staff, quiet library

Negative prompt:
worst quality, low quality, score_1, score_2, score_3, artist name, blurry, jpeg artifacts, chromatic aberration

Recommended settings:
Steps: 30-50
CFG: 4-6
Sampler: er_sde
Scheduler: simple
Resolution: use any resolution between 512^2 and 1536^2 pixels.
Suggested aspect ratio: 3:4, for example 1280x1728
```



## Common Mistakes


| Mistake                                                | Fix                                                                                |
| ------------------------------------------------------ | ---------------------------------------------------------------------------------- |
| Enhancing a strict formatting request                  | Only reorder, normalize, and split negatives.                                      |
| Using generic SDXL/Pony settings                       | Use the Settings defaults, not SDXL/Pony habits.                                   |
| Replacing artist names with style descriptions         | Use `@artist name` unless asked for verified style alternatives.                   |
| Making up tags                                         | Use natural language when no verified tag is known.                                |
| Overstuffing negatives                                 | Keep the default negative plus user-specific exclusions.                           |
| Treating descriptive negation as an exclusion          | "Non-anime" describes the target style; it does not mean add `anime` to negatives. |
| Prefixing dataset prompts with quality tags            | Put `ye-pop` or `deviantart` at the absolute start.                                |
| Forgetting safety tag conflicts                        | Use exactly one safety tag unless the user explicitly asks otherwise.              |
| Listing multiple known characters with no descriptions | Add concise visual descriptions to reduce blending.                                |
| Calling `preferences.local.md` missing after a Grep or `rg` search | Git-aware search hides gitignored files. Read it by path; see User Preferences. |
| Using SDXL-scale weights (`1.1`, `1.2`)                | Anima needs higher — `(tag:2)` is normal use.                                      |
| Ignoring which Anima version is loaded                 | Confirm the checkpoint, then apply its row in Model Versions.                      |

## Resources

- Official model page: <https://civitai.red/models/2458426/anima>
- Hugging Face: <https://huggingface.co/circlestone-labs/Anima>


