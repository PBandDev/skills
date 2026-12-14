# Text-to-image caption

The caption for a run with no reference image. It describes the whole picture. One JSON object, minified to a single line, non-ASCII characters kept as they are (never `\uXXXX`). In prose fields, quote embedded text with single quotes.

Sources: the [prompting guide](https://github.com/ideogram-oss/ideogram4.6/blob/main/docs/prompting.md) for the schema, the [text-to-image rewriter system prompt](https://github.com/ideogram-oss/ideogram4.6/blob/main/src/ideogram4/magic_prompt_system_prompts/text_to_image_v1.txt) for the writing rules.

## Schema

Three top-level keys, in this order:

| Key | Required | Holds |
| --- | --- | --- |
| `high_level_description` | No, strongly recommended | One sentence, two at most, 50 words at most. Starts with the subject. Names subject, medium and overall composition. |
| `style_description` | No | Look, light, medium, palette. Strict key order, below. |
| `compositional_deconstruction` | **Yes** | `background` (string), then `elements` (list). Both required. |

### `style_description`

Exactly one of `photo` or `art_style`. Key order is strict; `color_palette` is the only optional key and stays last.

| Caption kind | Key order |
| --- | --- |
| Photograph | `aesthetics`, `lighting`, `photo`, `medium`, `color_palette` |
| Anything else | `aesthetics`, `lighting`, `medium`, `art_style`, `color_palette` |

- `aesthetics`: mood keywords. `lighting`: direction, quality, contrast.
- `photo`: camera and lens ("35mm, f/1.4, shallow depth of field"), paired with `"medium":"photograph"`.
- `medium`: `photograph`, `illustration`, `3d_render`, `painting`, `graphic_design`.
- `art_style`: rendering technique ("flat vector illustration, bold outlines").
- `color_palette`: up to 16 colours, most dominant first, uppercase `#RRGGBB` only. Include the background colour and both the highlight and the shadow colour.

### Elements

Key order is strict. `bbox` and `color_palette` are optional and keep their place.

```json
{"type":"obj","bbox":[y1,x1,y2,x2],"desc":"...","color_palette":["#RRGGBB"]}
{"type":"text","bbox":[y1,x1,y2,x2],"text":"LINE ONE\nLINE TWO","desc":"...","color_palette":["#RRGGBB"]}
```

- `bbox` is `[y_min, x_min, y_max, x_max]`, normalized 0 to 1000 on **both** axes, origin top-left. A box that is square in numbers is square only on a square canvas: on a wide canvas, scale the spans so `(x2-x1)/(y2-y1)` matches width over height for round or square things.
- Box what must sit in an exact place: a portrait subject, a product, a sign, a headline. Leave boxes off dense groups such as a crowd or a starry sky.
- An element `color_palette` holds up to 5 colours.

## Writing rules

**Elements**

- **One subject, one element.** A person, animal, car or building is one `obj`; its parts go in its `desc`. Two dogs are two elements.
- `desc` runs 30 to 60 words: identity first, then the major attributes, then one distinguishing detail. Write it as a standalone entry ("Woman walking on the platform…"), not "the woman".
- People: skin tone, hair colour and style, each garment with its colour, expression, pose. Objects: shape, material, colour, distinctive parts.
- Anchor placements to a named landmark: "on the lower-right corner of the table in front of the laptop".
- Keep shadows, depth of field, grain and lighting out of element descs. Viewpoint ("from a low angle") is allowed once.
- Name real brands, characters and public figures by proper name when the user named them.

**Background**

- `background` is the scene **shell**: walls, ground and its state, sky, weather, ambient light, distant context. The ground is always background, wet patches and puddles included.
- Furniture, people, vehicles and decor are elements. Each thing lives in one field only.
- A wall-fixed object that defines the room (a chalkboard, a fireplace) gets both: a mention in `background`, and an `obj` placed first in `elements`.
- For a cutout, `background` is exactly `transparent background`, and `high_level_description` contains `on a transparent background`.

**Text**

- `text` holds the exact characters, diacritics and capitals kept. `desc` gives size, place, typeface (one category, one weight, one style), colour and effects, without repeating the characters.
- `\n` breaks lines inside one block. Separate blocks are separate elements. Stack long stylized titles at word breaks.
- Every quoted string, sign, label, number and price a viewer could read gets its own text element. Enumerable sets (a 12-item menu, numbered seats) list every item.
- Prose is English; only `text` follows the language of the requested copy.

**Commit to one value**

- One colour, one material, one time of day. No "or", "such as", "various", "implied", "suggested".
- For a photograph, default to plain daylight and a neutral white balance. Name a warm light **source** ("candle flame", "sodium streetlamp") instead of grading the scene "warm".
- A sparse request for a real place gets believable secondary props and signage, placed by depth: foreground, midground, background. A request that says minimal, empty or isolated stays sparse.

## Typography

In-image text is this model's strength. Put the words in the `text` field, say where they sit, and give hex codes for their colour. Per the [ComfyUI tutorial](https://docs.comfy.org/tutorials/image/ideogram/ideogram-4-6), two to four large words over a short second line is where the model performs best.

## Example

```json
{"high_level_description":"A golden retriever riding a skateboard down a sunny sidewalk.","style_description":{"aesthetics":"playful, vibrant","lighting":"bright afternoon sunlight, long soft shadows","photo":"shallow depth of field, eye-level, 85mm lens","medium":"photograph","color_palette":["#F5C542","#87CEEB","#4A4A4A","#FFFFFF","#2E8B57"]},"compositional_deconstruction":{"background":"A sun-drenched suburban concrete sidewalk lined with green hedges and a white picket fence. Dappled light filters through overhead trees.","elements":[{"type":"obj","bbox":[200,300,800,900],"desc":"A golden retriever with a fluffy coat, standing on a red skateboard with all four paws. Its tongue is out and its ears are flapping in the wind."},{"type":"obj","bbox":[750,250,950,750],"desc":"A worn red skateboard with black wheels rolling along the sidewalk."}]}}
```

Before returning a caption, check it: it parses as JSON, `compositional_deconstruction` holds `background` then `elements`, every key sits in its required order, every hex code is uppercase `#RRGGBB`, and every string the user quoted appears verbatim in a `text` field.
