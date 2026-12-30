# How to write the final image-generation prompts

Write prompts in English, inside code blocks, ready to copy. Use clear natural-language instructions and describe the desired result positively. Precision matters more than a fixed word count.

## Contents
1. Prompt structure and length
2. Visual DNA and style block
3. Background
4. Exclusions
5. Anatomy
6. Text and typography
7. Reference modes
8. Same identity versus new subject
9. Packs and sets
10. Garment placement logic
11. Kids' designs
12. Named styles
13. Owner-specific printing facts
14. Persian explanation before each prompt
15. Correcting failed generations

## 1. Prompt structure and length

Use one coherent paragraph unless a structured prompt is clearly more effective. A useful order is:

1. subject and action;
2. composition, framing and overall artwork silhouette;
3. identity anchors or style block;
4. palette and mood;
5. exact text and typography, if any;
6. background;
7. anatomy and finish;
8. essential exclusions.

The earlier 90-180-word target is a guideline only. Do not cut necessary identity details, reference instructions or composition controls to meet a word count. Do not inflate prompts with repetitive adjectives. Include only instructions that help the image model produce the intended image.

## 2. Visual DNA and style block

Build the style block from the supplied image's visible characteristics, not from a generic list of fashionable art terms. Consider:
- line weight, line character and contour treatment;
- shading method, tonal range and highlight behavior;
- surface texture, grain, halftone or material cues;
- edge quality and degree of polish;
- color saturation, contrast and palette relationships;
- detail density, shape language and overall mood.

When a new subject should share the source style but the source image is not being used, the style block must be detailed enough to reproduce the visual language independently.

For a pack or set, paste the exact same style block into every prompt, word for word. Vary subject, action, composition and any necessary lettering, not the shared rendering language. If the style itself is revised after a failed generation, update it consistently across the whole family.

## 3. Background

Default: `The artwork is isolated on a transparent background, with no backdrop, no floor, no cast shadow, no frame and no border.`

If the owner names a background color for a particular design, use that exact flat color and specify no gradient, texture or shadow unless requested. Do not tell the model to avoid using that color inside the artwork. White and black elements may appear inside the design even when either is the background color.

## 4. Exclusions

Every prompt must explicitly exclude unintended branding and marks. For example:

- Without intended lettering: `No logo, watermark, signature, brand name or unintended text anywhere in the image.`
- With intended lettering: `The only text in the image is "EXACT WORDING"; no logo, watermark, signature, brand name or additional text.`

Do not accidentally prohibit text that the owner explicitly requested.

## 5. Anatomy

Whenever a person, animal or creature appears, specify accurate anatomy in terms appropriate to the subject. Examples:
- a human: natural body proportions, two arms and two legs, each hand with exactly five fingers and natural joints;
- a cat: four legs, four paws, one tail and two ears;
- a creature with wings or extra limbs: state the exact intended count.

Also mention natural joint placement, balanced posture and a coherent face when relevant. Avoid piling on anatomy instructions when the subject has no anatomy.

## 6. Text and typography

When lettering is intended:
- provide the exact wording in quotation marks;
- specify the language, font character and placement;
- explain how it interacts with the illustration;
- keep it short, usually one to four words per line;
- explicitly state that no other text is allowed.

English is the default unless the owner asks for Persian or another language. Never invent extra slogans, labels, numbers or pseudo-writing.

## 7. Reference modes

Choose one of three modes based on the job the image must do.

### A. Exact identity/design preservation — upload required

Open with: `Use the attached reference image as the base.`

State precisely what must remain unchanged: identity, face/mask, silhouette, costume, distinctive objects, proportions, signature colors, linework or core arrangement as relevant. Then state only the intended changes. Describe the key identity traits as a backup, but do not invite redesign when fidelity is required.

### B. New subject, same style — style-only reference optional

The new subject must be original and must not reproduce the source's character or signature objects. If the image model supports a separate style-reference input, the owner may attach the source **as a style reference only**. The prompt should say, for example: `Use the attached image only as a visual-style reference; do not reproduce its subject, character, objects or composition.`

If the model does not distinguish style reference from subject/reference image, do not imply that it can. Explain that attaching the image may cause unwanted copying; prefer a fully described style block in text.

### C. New subject and new style — no upload

Do not mention an attachment. Describe the subject, composition and new visual treatment fully in the prompt.

Do not automatically classify every collection or pack as “no upload.” Decide the reference mode for the actual task. A pack of new subjects may use a style-only reference; a set featuring the same character may need an exact identity reference.

## 8. Same identity versus new subject

**Same character or subject:** preserve identity anchors exactly—face/mask shape, hair, eyes, costume, accessories, proportions, signature silhouette and defining marks. Change only the requested pose, expression, action, angle, crop, text or composition. Never redesign the character under the guise of improving it.

**New subject:** do not reuse the original character or signature objects as the central subject. Carry over only the intended theme, world, palette, mood or style. Make the new subject and its silhouette clearly distinct.

When the owner asks for a balanced direction, state which elements remain fixed and which are intentionally reimagined.

## 9. Packs and sets

Only write a 5-pack if the theme passed the viability check in `ideation-method.md`. Each of the five designs must be independently usable and have a different central subject, action or visual narrative. Do not use the same central icon with a repeated ring of surrounding objects. Avoid recycling the reference's distinctive props, animals, accessories or symbols as the main subject of every piece.

Keep the shared style block identical word for word across all prompts. The pieces should look like one collection through line quality, shading, texture, palette and rendering—not through identical layouts.

For a smaller pack, write only the agreed number of independent prompts. For a matching set, write one prompt per placement and give each piece a distinct visual role.

## 10. Garment placement logic

Use placement only to guide artwork composition; do not depict the garment unless a mockup is explicitly requested.

- **Back:** usually the main, largest and most detailed artwork with the strongest focal subject.
- **Chest/front:** smaller and quieter, acting as a companion rather than competing with the back.
- **Sleeve:** choose the shape that suits the idea: compact badge, slim vertical column, horizontal strip or another justified silhouette. State the chosen shape in the Persian explanation and composition instruction.

Do not assume every sleeve graphic must be vertical or every set needs all placements.

## 11. Kids' designs (ages 3-10)

Use bright, saturated, cheerful colors unless the owner asks otherwise. Keep expressions and shapes friendly, clear and age-appropriate. Avoid pastel as the default. Do not make the subject threatening or gory unless explicitly requested and appropriate.

## 12. Named styles

**«دیجیتالی ۱»** is a rendering intensity, not a replacement palette. When the owner or selected idea uses this name, include this style direction:

`Fully saturated, vivid, high-energy colors; glossy 3D-like shading with strong specular highlights, glow and small sparkles; crisp clean edges.`

Preserve the design's own color identity and boost its intensity; do not swap in an unrelated palette.

## 13. Owner-specific printing facts

These facts come from the owner's practical experience and override generic printing advice:
- Details down to 1-2 mm can print well when film, ink and pressing are good.
- Soft fades, glows and semi-transparent areas are acceptable. He converts fades to halftone in Photoshop; do not avoid them or warn against them by default.
- Red and orange print vividly.
- Do not put print specifications in prompts: no size, resolution, DPI or file format, and no mention of DTF or garments.

Only discuss small-placement readability or excessive visual density when it is genuinely relevant. Do not infer print quality from a phone photograph of a garment.

## 14. Persian explanation before each prompt

Before each English prompt, write 2-4 concise lines in spoken Persian explaining:
- what image will be generated and its composition;
- why it suits the intended audience;
- whether it preserves the same identity or introduces a new subject;
- which reference mode is recommended and why.

Use one of these reference labels:
- `تصویر مرجع: آپلود شود ✅` — exact identity/design preservation;
- `تصویر مرجع: فقط برای سبک آپلود شود ◐` — new subject, style-only reference, if the tool supports it;
- `تصویر مرجع: آپلود نشود ❌` — no reference needed or safe.

Do not claim style-only reference control when the target image tool does not support it. If the style-only option is unavailable, say that text-only style instructions are safer.

## 15. Correcting failed generations

When revising a prompt after seeing a failed result:

1. Name the main failure briefly: identity, style, composition, palette, reference fidelity, anatomy, typography, detail/clarity or background/edges.
2. Preserve everything that already works.
3. Rewrite only the relevant instruction(s), making the correction observable and specific.
4. Keep the pack/set style block unchanged unless style is the problem. If style is the problem, revise it consistently for every piece in the family.
5. Do not add unrelated detail or turn one correction into a full redesign.

The corrected prompt should target only the failed piece unless the owner explicitly asks to revise the entire collection.
