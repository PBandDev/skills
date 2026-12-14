# User Preferences (example)

Copy this file to `preferences.local.md` (gitignored) and fill in your own defaults. Anything here overrides the skill's defaults.

## Workflow

- Rewriter: [off: the prompt is sampled as written | on: Magic Prompt rewrites it]
- Weights: [int8 | bf16], LoRAs and their strengths
- Default edit size: [for example 2 MP, or "keep the input size"]
- Where the workflows live, and how reference images reach the agent

## Default form

- Edits: [instruction caption | plain sentence] when both are possible
- Text-to-image: [with bounding boxes | without], [with `style_description` | without]

## Content rules

- What to always keep, add, or leave out of a prompt
- Wording rules for the kinds of pictures you make

## Hard rules

- e.g. "Always return the image-number mapping, even with one reference"
