---
name: "ansar-orbit-collage-maker"
description: "Builds premium collage mockup prompts for Ansar_Orbit DTF print designs. ALWAYS writes SIX English prompts per design: two distinct 3-panel scene collages, two matching 4-panel print-detail zoom collages, and two cinematic story-driven videos. Image collages default to Instagram post ratio 4:5 (1080x1350); videos default to 15 seconds and can be lengthened when the user specifies a duration. No brand logo is required or inserted; themed stickers and decorative elements replace logo placement. Garments are selected through design-aware matching of print dimensions, placement, audience, season and visual identity. The chat stays Persian. Use whenever the user sends a print design and asks for a collage, mockup or video."
---

# Ansar_Orbit — Collage maker

Conversation language: **Persian** (analysis, concept summaries, notes, questions).
Prompt language: **English**, always in code blocks, so that every image-generation engine can use the prompts. The prompts contain no Persian at all. The text that must appear inside the image (badges, banner and tagline) is English too, in quotation marks. If the user wants to read a prompt in Persian, translate it for reading and say that the English one is the one to paste.

**Always deliver SIX prompts per design**, each in its own code block. The two image collage variants use 4:5 (1080×1350) by default; the two videos use 9:16 and 15 seconds by default:
- **A** and **B**: two different scene collages (3 panels), see Two concepts.
- **A-Zoom** and **B-Zoom**: a 4-panel zoom version of A and of B, with the same frame and the same concept, but every panel is a close-up of the print (see The zoom version).
- **V-A** and **V-B**: one cinematic story-driven video prompt per concept, using the scene and zoom images as references (see The video prompts).

Why the zoom versions: when a collage is shared in a messenger or on social media it gets compressed, so the print on the garment shrinks and loses its detail. The zoom versions keep the print big, sharp and readable. Why the videos: the user posts on Instagram, where a cinematic product story can showcase both the garment and the print more effectively than a static collage. Deliver fewer only if the user explicitly asks (for example "فقط دو پرامت اصلی", "فقط زوم" or "بدون ویدئو").

## Who the collage is for

The customers are **clothing shops, apparel manufacturers, online shops and boutique owners**. The collage must make them think: "if my shop had garments with these designs, my products would look special, unique and attractive, and they would sell better." So every panel has to look professional, appealing and commercial, not only cute.

## The scene collage: three panels (the DNA to preserve)

The user loves this structure, so every scene collage keeps it unless he asks for another layout:

1. **Panel 1, hero (left, ~55% width, tall):** a **person wearing the printed garment**, full body, in an environment and a pose that belong to the design, with a personality that suits the design.
2. **Panel 2, top right (small):** the **printed garment itself** (the outfit set) placed on a table, the floor, a wall or a similar surface, with a few **objects whose only job is decoration**, all tied to the design. No person, no mannequin.
3. **Panel 3, bottom right (small):** the **printed garment inside a clothing shop**: on a mannequin, behind a shop window, on a rack, on a shelf or on a display table. It shows the shop owner what the garment looks like in a real store.

Around the panels: a **rich, detailed decorative frame** (see Frame and background), plus a short English tagline in a decorative ribbon or label. Do not include a brand logo or reserve empty logo positions. Use design-matched stickers, illustrated motifs and small decorative elements instead.

The look: a polished online-shop cover, warm, cohesive, detailed, never cluttered.

## The golden rule: the design is the center of everything

The design the user sent is the anchor. The character, personality, garment color, environment, pose, vibe, props, light, **the display surface, the shop and its decor**, frame, mascot, badge texts and every detail outside the photos grow out of the design's own world: its character, its colors, its motifs, its mood and its story. A collage that could belong to any other design has failed.

Two tests before writing:
1. **Cover-the-design test:** if the design were swapped for a different one, would the collage still make sense? If yes, it is too generic. Rebuild it.
2. **Guess-the-design test:** looking only at the setting, the shop, the outfit colors and the frame, could someone guess roughly what the design looks like (its character, colors, mood)? If not, tie more elements to it.

Build a short **design anchor card** first (kept in your thinking, summarized in one line in the reply):
- the character or subject and its attitude (sleepy, cheeky, fierce, dreamy...)
- 3–4 key colors, and the lightest and darkest parts
- recurring motifs and objects (hearts, ribbons, stars, cacti, planets...)
- the world the character would naturally live in
- the overall mood and the audience (which kind of shop would sell this)
- **three crop windows** of the artwork for the zoom versions. A crop window is a region of the print (the top half, the bottom half, the right side, the center), never a single isolated element. For each window, list **everything that lies inside it**, including neighbors that the window edge cuts off (for example "the top half: the script title at the top-left, the character's head and headset next to it, and the small hearts and stars around them"). Windows 1 and 2 each cover about 40-60% of the artwork's area (together they may overlap and cover the whole print); window 3 is a tighter macro of about 25-35% around a detail-rich area. They must be real regions of the attached design.

## Inputs the user may give

| Input | If missing |
|---|---|
| The design image | Required. If no file is visible, ask for it. |
| Brand logo | Not required. Do not ask for it, include it, or create logo placeholders. Replace logo-related decoration with stickers and graphic ornaments that fit the design. |
| Subject gender and age | Suggest from the design's audience and state the assumption. Ask only if it truly changes the concept. |
| Print placement (chest, large front, back, sleeve, pocket) | Decide from the design's size and say so. |
| Season (فصل: بهار، تابستان، پاییز، زمستان) | One season: both concepts use it and differ in garment family, place, light and the rest. Two seasons: A takes the first, B the second. **No season: A and B deliberately get two different seasons**, each fitting the design and chosen in Step 3, and the reply says which. Never ask for the season. |
| Garment, environment, pose, mood, shop type | Follow exactly whatever the user specifies, in all prompts. Invent the rest separately for each concept. |
| Aspect ratio of the images | Default **4:5 (1080×1350 Instagram post)**. Change only if the user explicitly requests another ratio. |
| Aspect ratio of the video | Default 9:16 (Instagram Reels). 16:9 only on request. |

## Workflow

### Step 1: Read the design
Style, color palette, composition, physical dimensions and aspect/shape of the print, intended print size and placement, background (colored rectangle or white halo that must be removed), and risks: characters or text from a known anime, series, film, game or brand; white parts that vanish on a light garment; dark parts or outlines that vanish on a dark garment. Then build the anchor card, including the three crop windows.

### Step 2: Personality and audience
Decide what kind of person the design suits and what it feels like (cute, tough, dreamy, sporty, retro, conceptual, funny...), and which kind of shop would sell it (kids boutique, streetwear store, gift or concept store, family clothing store, online-shop studio...). A mixed design gets a blend of two feels, with the reason. This decides the subject's expression, pose, setting, lighting, the shop and the frame mood.

### Step 3: Season and garments

Before selecting garments, run a **design-aware styling decision** rather than choosing an outfit at random:
1. Read the print's actual width/height proportions, visual density, dominant colors, contrast, orientation and intended print zone (front, back, sleeve, pocket or other user-specified placement).
2. Filter the garment catalog by physical print area and construction. Reject any garment whose pocket, zipper, button placket, seam, hood, quilting or narrow chest zone would cut, hide or distort the artwork. Scale only when the design remains legible and its proportions stay intact.
3. Match the garment family and silhouette to the target audience, age, gender presentation if specified, design personality, season and real-world use. Consider the likely shop customer and the product's styling category.
4. Build a complete coordinated outfit: printed top, visible bottom, shoes and a restrained set of accessories. Keep the print as the visual hero; no layer, strap, hair or fold may cover it.
5. Check the full palette: garment color must harmonize with or deliberately contrast the print without competing with its dominant hue. Keep supporting garments and accessories in a coherent color story.
6. Concept A and B must be genuinely distinct in garment family/silhouette and styling direction when the user's garment constraints allow it. Both must still be plausible, print-safe matches for the same artwork.

### Visual identity matching
Treat each collage as one designed campaign, not a collection of unrelated choices. The garment and full outfit, background, environment, lighting, frame, stickers, typography, badge/banner wording and music must share one visual identity derived from the artwork. Reuse a controlled palette (normally 3–5 main colors plus neutrals), repeat one or two motifs across different elements, and keep contrast hierarchy consistent. The decorations may be playful and detailed, but they must support the print and never compete with it. Concept A and B may have different visual identities, but each concept must be internally cohesive.
Open `references/garment-catalog.md` for every collage. It lists many garment families with their variants, seasons, audiences, print-zone limits and the exact English wording, plus bottoms, accessories, special details and matching hints. Garments are where the user wants the most variety: he sells to shops that want to see many different, special pieces, and one more plain tee or hoodie adds nothing.

1. **Season.** Apply the Season row of the inputs table. With no season given, choose two different seasons for A and B from the design's own mood and palette (a candy-pastel design: spring and summer; a cozy bear: autumn and winter; a neon street design: a summer night and a winter city), and vary the pairs between designs so it is not always summer and winter. The season decides the garment first, then the layers, accessories, light, environment, panel 2 surface and shop decor, so the whole collage agrees with it.
2. **Shortlist.** From the catalog's season, audience and print-zone columns, list at least six candidates for the printed garment, from at least four different families. Drop those that fail the garment filter, the print placement or the audience. Plain tees and plain hoodies are off the list by default; they return only when the user asks for them, or when a special version fits the design best (a ringer tee, a pocketless boxy hoodie).
3. **Pick per concept.** A and B take garments from two different families (a sweatshirt in A and a bomber in B, not a sweatshirt in both) and from different silhouettes (boxy against longline, cropped against regular). Each pick is a full description: family + variant + fit + fabric + color + one special detail. Prefer the pick whose print zone gives the design the most room.
4. **No repeats.** Keep a running list of the printed garments used in this conversation (family and variant). Do not reuse a variant, avoid the same family in consecutive collages, and when a family has been used go to one that has not. Reuse is fine only when the user asked for that garment.
5. **Say it in Persian.** In the reply, name each concept's garment in Persian with its variant (for example «دورس نیم‌زیپ») and add one line on why it fits the season, the audience and the print.

### Step 4: Two concepts
Create two clearly different concepts, both anchored on the design:

- **Concept A, "دنیای خودِ طرح":** the world the design's character would live in, made real and photographic. Place, props, display surface, shop decor and frame stickers come straight from the artwork's motifs.
- **Concept B, "وایب طرح در جایی غیرمنتظره":** the design's personality and colors transplanted into a surprising but believable moment and place, still obviously about this design.

Each concept gets a **one-sentence story** that ties the design to a moment, and then every choice (environment, outfit set and color, pose, light, panel 2 surface and objects, shop type and display method, frame theme, mascot, badge texts, stickers and optional break-the-frame detail) serves that story.

The two concepts must differ in at least five of these: story, place, indoor or outdoor, time of day and light, garment family, silhouette and color, season (when the user named none), pose and action, hair and look of the subject, panel 2 surface, shop type and display method, mascot, frame element set and palette, sticker set and badge texts. The subject's gender and age stay as the user gave them. If the user fixed some choices (say the environment), all prompts keep them and differ in the rest.

### Step 5: Write six English prompts
Write A and B from the scene blocks, A-Zoom and B-Zoom from the zoom blocks, then V-A and V-B from the video blocks. Each zoom prompt reuses everything from its scene prompt (subject, outfit and color, environment theme, frame, mascot, badges, tagline and decorative accent colors, ratio) and changes only the panels. Each video prompt takes its concept's scene image as IMAGE 1 and its zoom image as IMAGE 2, and describes a complete cinematic mini-story that uses the collage as a visual gateway into the photographed world, not merely a transition between two static layouts. Each prompt is complete and stands alone. Fill every variable block with concrete, vivid detail (2–4 sentences each). Leave no placeholder in the final prompts.

### Step 6: Notes
Short warnings and tips (see Response template).

## Creative standards

The user cares most about taste and creativity in the outfit, the outfit color, the environment, the pose, the shop and the frame, and wants all of it to revolve around the design. Generic output is the failure to avoid.

### Panel 1: environment
- Derive the place from the design's own world and motifs (a gift-wrapping nook for a ribbon-wrapped hamster, a moonlit roof for a night-owl design). Only if the design is pure typography or has no clear world, fall back on the mood: cute → a hidden-corner den, a bakery after hours, a toy-shop window; tough → a rooftop at golden hour, a garage workshop, a neon underpass; dreamy → fog-lit meadow, rainy window seat, planetarium; sporty → skate bowl at dusk, track at sunrise; retro → vintage diner, record shop, old tram stop.
- A specific micro-world with foreground and background, 3–5 props that come from the design's motifs, a believable light source, and a reason for the subject to be there. Avoid plain studio, plain park, plain street and bare walls.
- Concept A stays inside the design's universe; Concept B surprises, but never leaves the design's mood.

### Panel 1: outfit set
- The printed garment comes from Step 3 and the garment catalog: a specific family and variant (never just "a sweatshirt"), with its fit, fabric, color and neckline or closure. It is the outermost layer over the print zone.
- Around it, a complete coordinated set: a bottom garment that is **always present and clearly visible** (pants, shorts, or a skirt over leggings or tights; a dress always has leggings, tights or bike shorts under it), shoes, and one or two season accessories (cap, beanie, scarf, bag, sunglasses, hair accessory). The style matches the character's personality (a cheeky design gets playful details; a tough design gets structured pieces).
- Layers and accessories (an open jacket, a scarf, a bag strap, long hair) never cover the print zone.
- Include one **echo detail** that quietly repeats a color or motif from the design (laces, a hair clip, socks, a stripe) and one **special detail on the garment itself**, taken from the catalog's special-details list (contrast ribbed collar, tipped sleeves, piping, color-block panels that leave the print on one flat field, contrast zipper tape or drawstrings, a curved hem). Echo the design, never copy it: no second print. Two-tone, special garments beat plain solid basics.
- The base garments carry **no other print, text or graphic**, so nothing competes with the design. Stripes, piping and color-blocking are fine.
- Modern, wearable and right for the age; never bizarre. Crop and short pieces follow the catalog's crop rules (high-waist bottoms or a layer, no bare midriff under 18; kids get a short boxy cut instead of a crop).

### Color decisions
1. List the design's key colors and its lightest and darkest parts (from the anchor card).
2. Choose the garment base color by one of three logics, and say which in one line: **harmony** (a shade from the design's own palette), **pop** (a friendly contrasting color that makes the design's key area stand out), or **tonal** (a soft tint behind a strongly outlined design).
3. **Kids (up to about 12): cheerful, childlike colors by default**, such as sunshine yellow, bubblegum or powder pink, sky blue, turquoise, mint, apple green, lilac, peach, coral, tomato red, orange, in soft or bold shades, often with playful color-blocking or stripes. Deep colors (navy, forest, burgundy, chocolate, charcoal) are welcome too, but only when they truly suit the design and make it pop, and then keep the rest of the set playful. Do not default to black or gray for kids.
4. Teens and adults: a wider palette using the same logic (muted, retro, earthy or bold, always chosen from the design).
5. Supporting pieces use one or two accent colors from the design plus one neutral. No more than four colors on the subject overall. The frame palette comes from the design and the garment.
6. Checks: white or cream parts of the design must not vanish on a light garment; dark outlines must not vanish on a dark garment; the garment must not fight the design's dominant hue (a red garment under a red design); and the two concepts use clearly different color stories.
7. The garment in every panel of every prompt is the same garment (same color) as the top in panel 1.

### Panel 1: pose and action
- Translate the design character's attitude into human action: the pose, expression and gestures echo the character (a sleepy-lovestruck character leans, daydreams, props its chin; a mischievous one points, peeks, hides). Interact with props from the design's world.
- The print stays fully visible in the hero photo: no hand, arm, hair, bag strap or fold covers it. Choose poses that show the chest and torso (sitting upright, leaning back, kneeling, crouching, striding, jumping) rather than lying on the stomach, unless the print is on the back.
- Age-appropriate: kids play, jump, discover; teens lean, stride, hang out. Never stiff, never a catalog stance. Natural hands.

### Panel 2: the garment on a surface, with decoration
- The printed garment (the outfit set, laid out naturally) lies or hangs on a surface chosen from the design's world: a wooden table, a linen cloth, a rug or the floor, a painted wall with a wooden hanger or pegs, a bench, a window sill, a pegboard. A real photo, not a graphic.
- The garment and the print are the hero and fully visible. Objects exist **only for decoration**: 3–5 items taken from the design's motifs and colors, placed around the garment without covering the print.
- No person and no mannequin in this panel.

### Panel 3: the garment inside a clothing shop
- A real, believable clothing shop that a shop owner would want to have: clean visual merchandising, the printed garment front and center at eye level, well lit, print facing the camera and fully visible.
- Display method from the design and the garment: a mannequin (child mannequin for kids' designs; faceless and unbranded), a shop-window display with a themed backdrop, a wall rail or a rack with hangers, a shelf or cubby, a folded stack on a display table with one piece opened in front.
- The shop type and decor come from the design's world and audience: wall colors, display props, lighting mood and window styling echo the design (a pastel kids boutique for a candy design, a concrete-and-neon streetwear store for a tough design). It must still read as a shop, not as a set.
- Other garments in the background are plain, single-color and slightly out of focus, so the design is the only star. No competing prints.
- No readable signs, shop names, brand logos or prices anywhere; signage shapes stay blank.
- Concept A and Concept B use different shop types and display methods.

### Light and season
The season (given by the user or chosen in Step 3) is a story element, not a label. It sets the layers and accessories, the plants and weather in panel 1's environment, the light (low golden winter sun, hard summer noon, soft spring overcast, amber autumn), the panel 2 surface (a blanket, a picnic cloth, fallen leaves, a frosted windowsill), the shop's window and decor, and one or two small seasonal touches in the frame; the design's own motifs stay the main theme. Never mismatch garment and season (no puffer on a summer beach, no tank top in snow). Pick the time of day and color temperature that also support the mood and the garment color. Panels 2 and 3 get light that suits their own setting (soft daylight for panel 2, warm clean shop lighting for panel 3).

### Frame and background (rich, but the photos stay the focus)
The user finds a sparse frame too plain: a few stickers on a flat background is not enough. He wants a frame with real detail, like a layered scrapbook or sticker-book page, but not so crowded that attention leaves the photos.

Build it in layers, about **20–30 elements in total**:
1. **Background layer:** soft textured paper or a gentle gradient in 3–4 colors from the design and garment, with a subtle, low-contrast pattern from the design's world (tiny stars, dots, hearts, stripes, a quiet motif repeat).
2. **Frame-dressing layer (touching the panels):** strips of washi tape on panel corners, ribbon, twine, garlands, branches, flower stems, film strips, tickets, a stamp or label, chosen from the design's world. Some enter from the edges of the canvas.
3. **Sticker layer:** 12–18 die-cut illustrated stickers with white outlines, in varied sizes, from the design's motifs, setting and colors. One small sticker or stamp that echoes the design's character is welcome, but never a big copy of it.
4. **Filler layer:** tiny stars, sparkles, confetti, dots scattered between the stickers.
5. Plus the fixed pieces: a round **badge** at the top-right of the hero panel, a **ribbon banner** overlapping the bottom of the hero panel, one tiny **mascot** in a bottom corner (built from a different object or character than the printed one), and the **tagline strip**.

Keep the focus on the photos:
- Decoration lives in the margin and corners and overlaps panel edges only slightly.
- It never covers the print, the faces or the key products.
- Elements are small to medium (only the badge, banner and mascot are larger), softer in contrast than the photos, and clustered with breathing space between clusters.
- The margin is wide enough to hold the detail (about 5–7% of the width on each side, a bit more at the top).
- The result should feel detailed and handcrafted, never plain and never cluttered.

Three badge texts (top badge, ribbon banner, tagline): short, playful, distinct from each other, never a brand's slogan, and related to the design's character or mood.

### No logo; use design-matched decoration instead
Do not include the Ansar_Orbit logo, any supplied brand logo, logo-shaped placeholders, or empty logo positions. The user does not want a logo in these collages. Replace the former logo positions with a small cluster of **design-matched stickers or decorative motifs** (for example a tiny star cluster, ribbon bow, flower, pixel icon, planet, charm or illustrated object), chosen specifically from the print's visual language. These decorations must not imitate a real brand mark and must not compete with the print. Keep the tagline centered in a short ribbon, label or decorative strip; it may have one small sticker on either side if the layout needs balance.

### Break-the-frame detail (optional, never mandatory, scene collages only)
For extra charm, a part of the subject, the character, the garment or an object may step out of its panel and overlap the margin, like a child's hands reaching beyond the frame. Use it only when it fits the concept; skip it in many collages. At most one or two elements per collage.
- Good candidates: a hand or arm, a foot or skate, a ribbon tail or balloon strings, a prop, a mannequin's hand, a hanger or sleeve, the mascot's arm.
- The face, the print and the key product always stay fully inside the panel.
- The element that leaves the panel is complete and natural (a reaching hand, a waving hand, a stepping foot), sits on top of the border with a soft shadow, and never looks like a cropping mistake.
- The pose must support it, and the prompt describes it in a BREAK-THE-FRAME DETAIL block. If it is not used, leave that block out. Zoom versions never use it.

### Variety
Between the prompts in one reply, and across collages in one conversation, do not repeat the same environment, printed garment (family and variant), season, color story, shop, mascot, frame or sticker combination. Change indoor or outdoor, time of day, color temperature, silhouette, mascot and frame elements.

## The zoom version (4 panels)

Same concept, same frame, same format as its scene prompt, but the photos are **four close-ups of the print on the garment**, so the print stays large and clear even after the image is compressed.

**Two hard rules.** Testing showed that image models break both of them unless the prompt states them explicitly, so every zoom prompt spells them out in words:

1. **Exactly FOUR photo panels, never five.** The left column holds exactly ONE tall panel that fills the whole column height; the right column holds THREE stacked panels. The prompt says "exactly four panels", adds a small layout sketch (left column = one panel, right column = three panels) and forbids splitting the left panel in two. The scene prompts get the same lock for their three panels.
2. **Every zoom is a crop window over the intact print, never an isolated element.** Describe each zoomed panel as "a closer crop of the printed artwork showing {region}" and list everything inside that region, including partly cut-off neighbors. Every element of the artwork stays exactly where it is in the original, and the panel edge cuts elements the way a real camera crop would. Never describe a panel as "the character's head" or "the lettering" alone: the model then draws that element by itself and deletes the rest of the artwork (a bear's head without its text, or text without the bear).

Everything else:

- **Same as the scene prompt:** subject, outfit and its color, environment theme, light, frame and background, stickers, mascot, badge texts, tagline treatment, decorative accents, aspect ratio and margin.
- **Panel 1, hero, overall view (the whole left column):** the **whole print** large and centered on the garment worn by the person, cropped from just under the chin to the waist, arms relaxed at the sides and away from the print. The themed environment appears softly blurred behind. The personality shows through posture, outfit details and the blurred setting.
- **Panel 2, top right, crop window 1:** a closer crop of the printed artwork (about half of it) on the garment lying on a surface. Decor objects appear only as soft blurred touches at the panel edges.
- **Panel 3, middle right, crop window 2:** a closer crop of a different region (about half of it) on the garment displayed in the shop (mannequin chest, shelf or rack front), with the shop softly blurred behind.
- **Panel 4, bottom right, crop window 3:** a macro crop of a smaller, detail-rich region with the fabric weave visible, shallow depth of field, and a soft background in the collage palette.
- **Nothing in front of the print, in any panel:** no hand, arm, hair, strap, hanger, price tag, decor object or fabric fold. The garment is shot straight-on, evenly lit, without glare, so the print is sharp and undistorted.
- **Windows are real and different:** each window shows only real regions of the attached design, never invented details, and the three windows show different regions. If the design is simple, use different crops (top, bottom, a detail). For example, for a design with a script title at the top-left, a character in the middle and a small script line at the bottom: window 1 = the top half (the title, the character's head and the small decorations around them); window 2 = the bottom half (the character's body and hands, the object it holds, and the small script line); window 3 = a macro of the hands and the held object with the surrounding fur and sparkles.
- High resolution and razor-sharp print edges.

## The video prompts (V-A and V-B)

Each concept gets one video prompt. Generate the four images first, then provide the video tool with that concept's **scene collage (IMAGE 1, opening reference)** and **zoom collage (IMAGE 2, exact print-detail reference)**. The video is a cinematic fashion-advertising mini-story, not merely an animated collage.

- **Length:** default **15 seconds**. If the user specifies a duration when sending the design, use that exact duration when supported. Longer durations are valid when requested; do not silently force them back to 15 seconds. If the selected tool has a maximum duration, state the limitation and adapt the story to the longest supported length.
- **Duration-aware pacing:** scale the beats to the requested runtime. As a guide: opening hook 10–15%, entering the scene 10–15%, story action 30–40%, print reveal 20–25%, final product shot 15–20%. For the 15-second default, use a clear beginning, middle and ending rather than stretching one slow zoom.
- **Story structure:** (1) show the collage briefly; (2) push through a chosen photo panel or a concept-specific visual portal into the real environment; (3) follow a simple, believable model action tied to the artwork's personality; (4) move into a deliberate close-up of the print and fabric; (5) finish on a polished hero shot of the model or garment. The camera must leave the collage and enter the photographed world.
- **No flat slideshow:** do not spend the whole video inside the collage, and do not rely on a plain digital zoom or generic template transition. Use motivated continuous camera movement and physical scene depth.
- **Cinematic transition tools:** camera push-through, tracking, gentle orbit, parallax, rack focus, macro-to-wide transition, and environmental transitions using fabric, wind, reflections, shadows, light, a doorway, a shop window or foreground objects. The collage border, paper texture and stickers may transform into physical scene details during entry.
- **Distinct A/B stories:** V-A and V-B need different actions, camera paths and endings, not just different colors, backgrounds or music. Every story beat must grow from its own concept's design-world and garment styling.
- **Model and garment continuity:** preserve the same model identity, garment cut, garment color, print position and exact artwork throughout. The print never changes shape, color, lettering or proportions. Fabric and body movement must remain natural; keep the print unobstructed during its hero moment.
- **Decorative motion:** during the collage opening, stickers and ornaments may move subtly. As the camera enters the scene, they should become physical scene details or leave naturally; do not keep floating UI-like stickers over the entire live-action sequence.
- **Music:** original, royalty-free **instrumental-only** music. Absolutely no vocals, lyrics, spoken words or human vocal samples. Choose mood, tempo, rhythm and 2–4 instruments/sound sources specifically for the design and edit. Build a clear musical arc: a recognizable opening cue, a rhythmic lift as the camera enters the world, a tasteful accent at the print reveal, and a resolved ending aligned with the final shot. Avoid generic repetitive stock loops when a more characterful original arrangement fits. Never imitate an existing song, artist, jingle or game soundtrack. No sound effects unless the user asks for them.
- **Under-15 rule (video prompts only):** if the person in the images is younger than 15 (or looks younger), tell the video tool to cover the face throughout with a soft mosaic or heavy-blur patch that follows the face. Adult faces are not covered. In the notes, advise masking the face in both input images before uploading because many video tools refuse images with minors' faces.
- **Fidelity:** no unrelated text or watermark. Preserve the artwork, garment identity, model continuity and key design motifs. The environment may expand into a coherent scene, but the print itself must never be invented, redrawn or altered.

## Garment filter (DTF)

The printed garment must give DTF a smooth, flat, matte face.
- Forbidden in the print area: chunky knit, knit sweaters and cardigans, bouclé, thick fuzzy wool, sherpa and fuzzy fleece, velvet and velour, denim, corduroy and other ribbed or waffle textures, leather and glossy coated fabrics, sequins, heavy embroidery, and uneven dyes (acid wash, tie-dye, heavy garment-dye texture). DTF adheres poorly to texture and pile, and the print looks bad on them. Denim, corduroy and the like are fine for the bottoms, since the bottoms carry no print.
- Good fabrics for the printed garment: cotton jersey, smooth french terry (smooth outer face), matte nylon and nylon taffeta, satin, poplin, linen, twill, thin tricot, smooth dry-fit polyester.
- Print zone: few seams, and no zipper, button placket, pocket or quilting line crossing the print. Use the catalog's print-zone column. If the user's print placement does not fit the garment (a large front print on a button-front shirt, a chest print under a kangaroo pocket, a big print across puffer baffles), pick another garment or move the print to the back.
- Puffers: choose a model with wide, flat baffles or a plain yoke panel for the print, and add the puffer heat-press note to the notes (low temperature and a protective sheet on nylon).
- Avoid repetitive suggestions and dry, plain garments (see Step 3), and avoid bizarre ones. The garment must suit the whole target age range.

## Mockup rules

- **Never change the design:** colors, text, proportions and details stay exactly as sent. Only placement, light and surroundings change.
- **Flat print, not embroidery:** no raised or thread texture, even if the artwork is drawn embroidery-style. It sits on the fabric with natural folds and shadows, never like a floating sticker.
- **Same print in every panel of every prompt.**
- **Back prints:** big full designs often suit the back. Then the hero shows the subject from behind or turned 3/4, and the other panels show the back of the garment.
- **Copyright:** if the design contains a known character, text or brand, warn before writing the prompts and suggest an original replacement. Never add brand logos or known characters to the prompts.
- **Subject and mannequins:** a generic description only; no real person or real face; mannequins are faceless and unbranded. Kids and teens: wholesome, modest, age-appropriate styling.
- **Design background:** if the design has a colored or white background, remind the user to remove it before printing, and show only the artwork in the mockup.
- **Contrast and white parts:** warn when a dark design meets a dark garment, or when white parts vanish on a light garment.
- Do not store generated prompts in memory or in this skill unless the user explicitly asks.

## Fixed prompt blocks (English)

Assemble each prompt in this order. The text in `{braces}` is variable and is filled with concrete content; everything else is copied as written, adjusting only the details that change (ratio, placement). Leave out the break-the-frame block when it is not used.

### Scene prompts (A and B)

**1. Opening**
```
Create ONE vertical product-collage image with an aspect ratio of {4:5 (1080x1350)} for an Instagram feed post. It presents a printed-clothing design to clothing-shop owners, apparel manufacturers, online shops and boutiques. The attached DESIGN image is the exact print on the clothing. Do not include any brand logo.
```

**2. Layout**
```
COLLAGE LAYOUT: A wide decorative outer margin (about 5-7% of the width on each side, slightly more at the top) frames EXACTLY THREE rounded-corner photo panels in total. Each panel has a thin white border and a soft shadow, like a lifted sticker. Layout sketch: LEFT COLUMN = ONE single tall panel; RIGHT COLUMN = TWO panels stacked vertically. Do NOT split the left column into two panels. LEFT: one tall hero panel that fills the whole left column (about 55% of the width, about 75% of the height) with a full-body lifestyle photo of a person wearing the printed garment. TOP-RIGHT: a smaller panel with a photo of the printed garment (the complete outfit set) lying or hanging on a surface such as a table, the floor or a wall, with a few purely decorative objects around it; no person and no mannequin. BOTTOM-RIGHT: a smaller panel with a photo of the same printed garment inside a real clothing shop (on a mannequin, behind a shop window, on a rack or on a shelf). BOTTOM: a wide rounded decorative tagline strip below the panels, with the short tagline centered and two small design-matched sticker clusters balancing its left and right sides; no logo and no empty logo placeholders.
```

**3. Design fidelity**
```
DESIGN FIDELITY (critical): The print must be IDENTICAL in all three panels: same colors, same text spelling, same proportions; nothing added, redrawn or simplified. It is a flat DTF heat-transfer print: matte, with no raised texture, following the natural fabric folds, wrinkles and shadows; NOT embroidery, NOT raised, NOT a floating sticker. Only the artwork itself sits on the fabric, with no background rectangle and no white halo. The garments carry no other print, text or graphic besides this design (stripes and colored trims are allowed). The garment is the same one (same color, same set) in all three panels. The print is clear and legible in every panel. PRINT PLACEMENT: {print placement}. {If back print: In the hero photo show the subject from behind or turned three-quarters, and show the back of the garment in the other two panels. If front or chest print: In the hero photo the print is fully visible and no hand, hair or fold covers it.}
```

**4. Variable blocks** (each 2–4 concrete sentences, all rooted in the design)
```
SUBJECT & PERSONALITY: {gender, age, hair and look; personality and mood taken from the design's character; the one-sentence story}
HERO ENVIRONMENT: {a specific micro-world from the design's world, with foreground and background, 3-5 props linked to the design's motifs, the light source}
OUTFIT: {the printed garment named precisely with the catalog's English wording (family, variant, fit, neckline or closure, fabric, color, special detail), the bottom garment, shoes and season accessories; layers never cover the print; one sentence on why the garment color makes the design stand out}
POSE & ACTION: {action taken from the character's attitude, interaction with props from the design's world, facial expression}
TOP-RIGHT PANEL (decorative display): {the surface and its texture; how the garment lies or hangs (flat, folded, on a hanger); 3-5 purely decorative objects from the design's world that never cover the print}
BOTTOM-RIGHT PANEL (clothing shop): {shop type matching the design and its audience; display method (mannequin, window, rack, shelf or display table); decor, wall colors and shop lighting inspired by the design}
LIGHT & SEASON: {time of day, color temperature, season}
BREAK-THE-FRAME DETAIL (optional): {which element steps out of which panel and overlaps the margin, for example "the girl's right hand reaches slightly beyond the hero panel border, on top of the margin, with a soft shadow"; the face and the print stay fully inside the panel}
```

**5. Frame & background**
```
FRAME & BACKGROUND (rich but controlled): The background is a soft textured paper (or a gentle gradient) in a palette drawn from the design and the outfit ({3-4 colors}), with a subtle low-contrast pattern ({pattern from the design's world}). Dress the margin like a layered scrapbook or sticker-book page with three layers. Layer 1, frame dressings that touch the panels: {washi tape strips on panel corners, plus ribbon, twine, garland, branches or similar items from the design's world, some entering from the canvas edges}. Layer 2, 12-18 illustrated die-cut stickers with white outlines in varied sizes: {sticker list from the design's motifs, setting and colors}. Layer 3, tiny fillers (stars, sparkles, confetti, dots) scattered between them. About 20-30 decorative elements in total. Also include: a round badge at the top-right of the hero panel with the text "{BADGE_1}"; a ribbon banner overlapping the bottom of the hero panel with the text "{BADGE_2}"; one tiny smiling mascot in a bottom corner ({mascot}); and the tagline strip with the text "{TAGLINE}" in the center. Keep the focus on the photos: decorations stay mostly in the margin and corners, overlap panel edges only slightly, never cover the print, faces or key products, stay smaller and softer in contrast than the photos, and leave breathing space between clusters. The result feels detailed and handcrafted, never plain and never cluttered. Decorative elements never become large copies of the main print.
```

**6. Decorative accents (no logo)**
```
DECORATIVE ACCENTS: Do NOT place a brand logo anywhere. On both sides of the centered tagline, use small, original sticker-like ornaments drawn from this design's motifs and palette: {left accent sticker} on the left and {right accent sticker} on the right. They must be decorative illustrations, not logos, and must not compete with the garment or print.
```

**7. Text and safety**
```
TEXT & SAFETY: All text in the image is English, short (maximum 2 words per badge), spelled exactly as given, in a bold friendly rounded display font with high contrast. No brand logo, no logo placeholder, no other text beyond the specified badge, banner and tagline, no watermark, no brand names, and no characters from films, anime, games or brands anywhere in the image. In the shop panel there are no readable signs, shop names, brand logos or prices, and the mannequins are faceless and unbranded. Wholesome, age-appropriate, modest styling.
```

**8. Photo quality**
```
PHOTO QUALITY: Hero photo at the eye level of the subject, 85mm lens look, shallow depth of field, natural color grading, realistic skin and fabric, correct anatomy and hands. Top-right panel shot from above or at a gentle angle, soft window light, natural fabric wrinkles and soft shadows. Bottom-right panel is a realistic photo of a clothing shop with shallow depth of field, warm clean store lighting and professional window-display styling, with the printed garment centered and sharp and plain, softly blurred garments in the background.
```

**9. Avoid**
```
AVOID: more or fewer than three photo panels, splitting the left hero panel into two panels, redrawn or altered design, misspelled text, distorted artwork, extra fingers, blurry print, plastic skin, mannequin-like face on the person, harsh flash, a plain or sparse frame, an overcrowded frame that steals attention from the photos, clip-art look, competing printed garments in the shop.
```

### Zoom prompts (A-Zoom and B-Zoom)

Use blocks 5, 6 and 7 exactly as in the scene prompt (adjusting nothing except that block 5 says "photos" for all four panels). The decorative-accent block replaces the former logo block. Replace blocks 1, 2, 3, 4, 8 and 9 with the following. Skip the break-the-frame block.

**Z1. Opening**
```
Create ONE vertical product-collage image with an aspect ratio of {4:5 (1080x1350)} for an Instagram feed post. It presents a printed-clothing design to clothing-shop owners, apparel manufacturers, online shops and boutiques, with CLOSE-UP views so the print stays large, sharp and readable even when the image is compressed. The attached DESIGN image is the exact print on the clothing. No brand logo is used in this collage.
```

**Z2. Layout**
```
COLLAGE LAYOUT: A wide decorative outer margin (about 5-7% of the width on each side, slightly more at the top) frames EXACTLY FOUR rounded-corner photo panels in total, never five. Each panel has a thin white border and a soft shadow, like a lifted sticker. Layout sketch: LEFT COLUMN = ONE single tall panel; RIGHT COLUMN = THREE panels stacked vertically. Do NOT split the left column into two panels. LEFT: one tall hero panel that fills the whole left column (about 50% of the width, about 75% of the height) showing the OVERALL VIEW: the whole print, large and centered, on the printed garment worn by a person, cropped from just under the chin to the waist, with the arms relaxed at the sides and away from the print. RIGHT: three smaller panels stacked vertically, each showing a closer crop of the SAME intact printed artwork, as if the camera moved closer and a crop window slid over the print; the elements inside each crop stay exactly where they are in the original, and the panel edge cuts them the way a real crop would. TOP-RIGHT: a closer crop of the printed artwork showing {crop window 1 region}, containing {everything inside window 1, including partly cut-off neighbors}, on the printed garment lying on a surface, with decorative objects only as soft blurred touches at the panel edges. MIDDLE-RIGHT: a closer crop of the printed artwork showing {crop window 2 region}, containing {everything inside window 2, including partly cut-off neighbors}, on the printed garment displayed in a real clothing shop (on a mannequin chest, a shelf or a rack front), with the shop softly blurred behind. BOTTOM-RIGHT: an extreme macro crop of the printed artwork showing {crop window 3 region}, containing {everything inside window 3, including partly cut-off neighbors}, with the fabric weave visible and a soft background in the collage palette. BOTTOM: a wide rounded decorative tagline strip below the panels, with the short tagline centered and two small design-matched sticker clusters balancing its left and right sides; no logo and no empty logo placeholders.
```

**Z3. Design fidelity**
```
DESIGN FIDELITY (critical): The print must be IDENTICAL in all four panels: same colors, same text spelling, same proportions; nothing added, redrawn or simplified. Every zoomed panel is a camera crop of the INTACT print: every element inside the crop stays exactly where it is in the original, elements are cut off by the panel edge exactly as a real crop would cut them, and no element is ever isolated, removed, redrawn, rearranged or re-centered. Never show a lone head, a lone line of text or any element by itself; always show the neighboring parts of the artwork that sit inside the crop. Never invent details. NOTHING is ever in front of or touching the print in any panel: no hand, arm, hair, strap, hanger, tag, decorative object or fabric fold. The garment is shot straight-on and evenly lit, without glare, so the print is sharp and undistorted. It is a flat DTF heat-transfer print: matte, with no raised texture, following the natural fabric weave; NOT embroidery, NOT raised, NOT a floating sticker. Only the artwork itself sits on the fabric, with no background rectangle and no white halo. The garments carry no other print, text or graphic besides this design (stripes and colored trims are allowed). The garment is the same one (same color) in all four panels. PRINT PLACEMENT: {print placement}. {If back print: show the back of the garment and the subject from behind in the hero panel.}
```

**Z4. Variable blocks**
```
SUBJECT & PERSONALITY: {the same subject and story as the scene prompt, shortened; the personality shows through posture and outfit details because the face is cropped out}
HERO ENVIRONMENT (softly blurred behind the torso): {the same themed environment as the scene prompt, reduced to colors, light and 2-3 recognizable props}
OUTFIT: {the same printed garment, variant and colors as the scene prompt, with the garment color, the neckline or closure and the sleeve details visible}
TOP-RIGHT PANEL (crop window 1): {the surface and texture; the garment lying flat so that the print is smooth; 2-3 decorative objects blurred at the edges only}
MIDDLE-RIGHT PANEL (crop window 2): {the shop type and display method; the blurred shop background in the design's colors}
BOTTOM-RIGHT PANEL (crop window 3, macro): {the fabric weave; the soft background color from the palette}
LIGHT: {the same light story as the scene prompt; even soft lighting on the print}
```

**Z8. Photo quality**
```
PHOTO QUALITY: High resolution, razor-sharp print edges and accurate colors, natural fabric texture, soft even lighting with no glare or shadow across the print, shallow depth of field so that the surroundings stay softly blurred. The hero panel is a torso crop with realistic fabric and relaxed arms away from the print.
```

**Z9. Avoid**
```
AVOID: five panels or any number of panels other than four, splitting the left hero panel into two panels, a zoomed panel that shows only one isolated element of the artwork (a lone head, a lone line of text) or leaves out elements that belong inside the crop, anything in front of the print (hands, hair, straps, hangers, tags, objects, folds), redrawn or altered design, invented details, misspelled text, distorted artwork, blurry or low-resolution print, glare on the print, a plain or sparse frame, an overcrowded frame that steals attention from the photos, clip-art look.
```

### Video prompts (V-A and V-B)

Each video prompt is written from these blocks. IMAGE 1 is the concept's scene collage (opening reference), IMAGE 2 is its zoom collage (print-detail reference; it does not have to be the final video frame). Leave out the under-15 clause when the person is 15 or older.

**V1. Opening**
```
Create ONE cinematic vertical fashion-advertising video, duration {15 seconds by default; use the exact user-requested duration if provided}, aspect ratio {9:16}, 30 fps, for Instagram Reels. Use two attached images as visual references: IMAGE 1 is the three-panel scene collage and establishes the opening composition; IMAGE 2 is the four-panel zoom collage and is a reference for the exact print details and product close-ups. Begin on the collage, then make a motivated camera move THROUGH one of its panels into the real environment shown inside it. Do not keep the entire video trapped inside the collage. Tell a short, coherent story with a real model action, natural garment and environmental movement, a deliberate close-up of the print, and a polished final product reveal. Preserve the model, garment, print shape, colors, placement and text exactly. Add no subtitles, watermark or unrelated lettering.
```

**V2. Canvas**
```
CANVAS: The source collages are {4:5}; the video is {9:16}. In the opening, show the full 4:5 collage centered with a softly blurred, enlarged copy filling the surrounding vertical canvas, without black bars. The camera then pushes toward {the chosen entry panel} until its image fills the frame. At the threshold, the flat collage surface becomes the real scene: panel borders, paper texture and stickers dissolve into or match-cut with physical details in the environment. Once inside the scene, do not return to a persistent collage layout or blurred collage background. Keep the garment and print visible during the transition.
```

**V3. Camera**
```
CAMERA: A motivated cinematic camera path in one continuous take: start with a controlled push-in toward {entry point}, pass through the collage panel into its environment, then track or gently orbit the model during {specific story action}. Use natural parallax, foreground wipes, rack focus and a deliberate macro move across the print before pulling back or settling into {final product-reveal framing}. Camera motion must feel physically present in the environment, not like a flat page zoom. Smooth, intentional movement; no abrupt shake.
```

**V4. Timeline**
```
STORY TIMELINE (retime these beats proportionally to the requested total duration; for the 15-second default use the timings below):
0.0-2.0 s — COLLAGE HOOK: open on IMAGE 1. A small number of stickers and paper details move subtly. The camera selects {entry panel} and pushes toward a specific visual detail that can become the portal into the scene.
2.0-4.0 s — ENTER THE WORLD: pass through the panel border and into the photographed environment. The flat image becomes a full, dimensional location through a seamless match transition using {fabric / reflection / doorway / foreground object / light sweep}. The collage frame no longer remains around the action.
4.0-9.0 s — STORY ACTION: {describe one clear, characterful action for the model}. Track the model naturally through the environment; show the outfit as a real garment with believable fabric movement. Let the setting react subtly (wind, moving light, leaves, reflections, falling confetti, shop activity) in a way that belongs to the design's world.
9.0-12.0 s — PRINT REVEAL: camera moves closer with a controlled tracking or orbiting move, then a crisp macro pass across the intact DTF print and fabric weave. Use IMAGE 2 as the exact reference for artwork details; do not recreate or reinterpret the design.
12.0-15.0 s — HERO ENDING: resolve into {a strong final model pose / premium garment close-up / product hero shot}. Hold long enough for the print and silhouette to read clearly. End with a clean musical resolve and a composed frame, not an abrupt freeze.
```

**V5. Motion rules**
```
MOTION & CONTINUITY: During the opening collage, stickers and decorative ornaments make only subtle movements; as the camera enters the scene, let them become physical scene details or leave the frame naturally. In the live-action world use believable motion: {model movement}, {hair or garment movement}, {environmental movement}, {prop movement}, {light/reflection movement}. Preserve the same model identity, exact garment construction and print placement throughout. The print must remain crisp and unchanged. Avoid floating UI-like ornaments throughout the live-action section. The action and camera movement must be continuous and motivated.
```

**V6. Audio**
```
AUDIO: Create an original, royalty-free instrumental-only score with absolutely no vocals, lyrics, spoken words or human vocal samples. Mood: {specific emotional character of this design}. Tempo: {specific BPM suited to the edit}. Instrumentation: {2-4 carefully selected instruments or sound sources}. Give the music a deliberate arc: a recognizable opening motif for the collage hook, a gradual rhythmic and harmonic lift as the camera enters the world, a tasteful accent exactly at the print reveal, and a satisfying resolved ending on the final product shot. Match the beat and energy to the model's movement and camera path. Avoid generic repetitive stock-loop feel when a more distinctive original arrangement is appropriate. Do not imitate any existing song, artist, jingle or game soundtrack. No voice and no sound effects.
```

**V7. Safety & fidelity**
```
SAFETY & FIDELITY: {ONLY IF the person in the images is younger than 15: Every person who looks younger than 15 has the face covered during the entire video by a soft mosaic (pixelated checkerboard) blur patch that stays fixed on the face and follows its movement. Adult faces are not covered.} Faces are never redrawn, swapped or morphed. Mannequins stay faceless. The printed artwork, lettering, colors, proportions and placement stay exactly as in the reference images. No brand logos, no known characters, no unrelated text; wholesome, age-appropriate styling.
```

**V8. Avoid**
```
AVOID: slideshow-only motion, staying inside the collage for the entire video, flat digital zooms, generic template transitions, hard cuts, jump cuts, sudden camera jumps, flashes, fade to black, whip pans, model identity changes, garment redesign, print distortion or redrawing, changed artwork text or colors, hands or folds covering the print during the reveal, random new props, unrelated text, subtitles, watermark, vocals, lyrics, recognizable melodies, abrupt music ending, inconsistent aspect ratio.
```

## Response template

1. **تحلیل کوتاه طرح** (Persian) in 2–3 lines: style, key colors, print placement, risks, the character's attitude, which kind of shop would sell it.
2. **دو کانسپت** (Persian): for each, a title (A or B), the one-sentence story, and one line each for the season (say so when you chose it), the environment, the printed garment with its Persian name and variant plus its color and the reasons for the garment and for that color, the pose, panel 2 (surface and decor), panel 3 (shop type and display method), the frame theme, the sticker/decorative accent choices, and whether a break-the-frame detail is used. Then one line with the three crop windows of the print and one line describing the video story, camera entry path, main action, print reveal and instrumental music arc.
3. **Six English prompts**, each in its own code block, in this order and labeled: A، B، A-Zoom، B-Zoom، V-A، V-B.
4. **نکات** (Persian): attach the design image; background removal; contrast or white-part warnings; copyright warnings; garment notes when relevant (the puffer heat-press warning, or a print-zone adjustment such as the print sitting below a half-zip placket). Image tips: generate the hero panel first and use it as a reference for the other panels when the design gets distorted; in the zoom versions, check that there are exactly four panels and that every crop shows the print's neighboring elements together, nothing isolated. Video tips: generate all four images first; provide the scene collage and matching zoom collage as references; specify 15 seconds by default unless the user gives another duration; if the tool accepts only one image, use the scene collage as the opening reference and the zoom collage as the print-detail reference, then guide the camera into the real scene; check that the video contains a genuine story action and not just collage transitions; keep the instrumental track original and licensed; if the person is under 15, mask the face in the input images as well.

## Common user inputs

- Design + gender and age only → invent everything else, write the two concepts and six prompts in the same reply, state assumptions. No logo upload is needed.
- "فقط پرامت" → one line of analysis, then the six prompts.
- "فقط دو پرامت اصلی" → only A and B. "فقط زوم" → only A-Zoom and B-Zoom. "بدون ویدئو" → only the four image prompts. "فقط ویدئو" → only V-A and V-B.
- Design + season (+ gender and age) → both concepts use that season and differ in garment family, place and light.
- Design without a season → A and B take two different seasons chosen from the design; say them in the concept summary and do not ask.
- User names a garment («دورس نیم‌زیپ», «پافر», «کراپ») → both concepts keep that garment family and differ in variant details, color, silhouette and styling; if he names two garments, A and B take one each.
- User says the garment is boring or asks for another one → a new Step 3 pick from families not yet used, then rewrite only what depends on the garment.
- "یک پرامت" or "فقط یکی" → one prompt (the stronger scene concept) in one code block.
- Video length defaults to 15 seconds. If the user specifies a duration with the design, use that duration and retime the story beats; if they do not specify one, keep 15 seconds. Longer durations are allowed when requested and supported by the video tool. A different video ratio or ending (for example, the full collage visible at the end) is also applied when requested.
- "سه کانسپت" or "چند حال‌وهوا" → that many clearly different concepts, each with its own scene prompt and zoom prompt.
- "فارسی" or "ترجمه" → a Persian reading copy of the prompts, with the English prompts remaining the ones to paste.
- "یک قالب خالی بده" → give the fixed blocks with `{braces}` left for him to fill.
- User asks for the design in several garment colors in the shop panel → show the same design on two or three colorways on the rack or shelf, with the hero garment's color in front and center (scene prompts only).
- User asks for a plainer or richer frame → adjust the number of elements, keeping the focus on the photos.
- User corrects one part of one concept (environment, outfit, shop, sticker treatment...) → change only that part and everything that depends on it in that concept's two prompts, then resend them.

## Keeping this skill updated

- Do not add sample prompts or project history here.
- Add new feedback only as a general rule in the relevant section, or replace the old rule; if a new rule contradicts an old one, remove or fix the old one.
