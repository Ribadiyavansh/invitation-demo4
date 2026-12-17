# Images for design 4 · Pop-up Storybook Palace

Almost everything in this design is drawn in code: the palace, spires, stepwell gates, elephant, parrot, banana plants, the five chapter motifs, the lace and the stars are all hand-built SVG cut-paper. Three photos and seven printed pictures are used. They were made in Google Flow (Nano Banana 3, 2K), then resized and compressed into `images/`.

| File | Shape | Used for |
|---|---|---|
| `couple.jpg` | 4:5 | The one real photo, pasted with photo corners on the last page (bookplate). **Replace it with the couple's own photo** (same name, roughly 4:5). If it is missing, a paper-cut silhouette of a couple shows instead. |
| `kraft.jpg` | 9:16 | The table the book lies on. Keep it for every couple. |
| `cover-linen.jpg` | 3:4 | The bookcloth of the cover. Keep it, or regenerate in another plain colour to match a couple's palette. |
| `flat-palace.jpg`, `flat-contents.jpg`, `flat-1.jpg` … `flat-5.jpg` | 4:3 | Linocut-style prints lying flat on the bottom page: palace page, contents page, then one per event in order (Mandvo, Pithi, Garba, Jaan & Hast Melap, Reception). Paths live in `DATA.flat`; a missing file simply hides its print. |
| `og-cover.jpg` | 1200×630 | WhatsApp / social link preview. Not generated: it is a screenshot of the page itself, taken with headless Chrome (see below). |

## Prompts used

**couple.jpg (4:5).** Candid photograph of a young Gujarati couple in their late twenties on a sunlit old rooftop terrace in Vadodara during Uttarayan, flying a paper kite together. She wears a soft lilac bandhani saree and laughs while holding the wooden kite spool; he wears a pale pista-green cotton kurta, holds the kite string and looks at her. Clear pale sky-blue sky behind them with two or three small paper kites far away. Soft natural daylight, real skin texture, 35mm documentary wedding photography, gentle true colours, slight film grain. No text, no logos, no frame or border, not a posed studio look, no heavy retouching, no glow.

**kraft.jpg (9:16).** Top-down flat photograph of a plain sheet of natural brown kraft paper filling the whole frame, as a tabletop surface. Visible paper fibres, very slight wrinkles, soft even daylight from the upper left, a gentle darker falloff toward the edges. Nothing on the paper: completely empty, no objects, no flowers, no text, no logos, no patterns, no border.

**cover-linen.jpg (3:4).** Extreme close-up flat photograph of plain pale sky-blue linen bookcloth, the kind used on hardcover book covers, filling the whole frame. Fine even woven texture with visible threads, soft matte finish, gentle even daylight. Completely plain: no print, no text, no logos, no pattern, no border, no objects.

**flat-*.jpg (7 images, 4:3, one Flow request, Nano Banana 3, 2K).** Generate 7 separate images, each 4:3 landscape. All seven share one style: a hand-carved linocut block print, like a plate in an old illustrated storybook, printed in two or three muted inks on warm ivory cotton paper. Visible carving gouges, slightly uneven ink coverage, flat shapes, no gradients, no glow, no 3D, no photo realism, no text, no letters, no border, no frame, no watermark. People are simple and dignified, Gujarati, in traditional dress, faces simplified. Then one line per image: (1, lilac + charcoal) Vadodara old city at dusk across a lake, palace domes, temple spires, paper kites; (2, lilac + clay) looking down the steps of a Gujarati stepwell; (3, sage + charcoal) hands tying mango leaves and red thread to a bamboo pole in a courtyard; (4, clay + mustard) women putting turmeric paste on a laughing bride; (5, lilac + charcoal) garba circle with dandiya sticks at night under small lights; (6, powder blue + charcoal) the groom's procession on a white horse arriving at a gate; (7, charcoal + clay) evening lawn reception under string lights. Originals: `~/Downloads/invitation-4-flow-originals`.

## Remaking the link preview for a new couple

With the local server running (`python -m http.server 8768` in the repo folder):

```
"C:\Program Files\Google\Chrome\Application\chrome.exe" --headless=new --hide-scrollbars --window-size=1200,630 --virtual-time-budget=6000 --screenshot=og.png "http://localhost:8768/invitation-4-storybook/?lang=en&og"
```

Then save `og.png` as `images/og-cover.jpg`. The `?og` link opens the book instantly with the palace standing, for exactly this still frame.

## Handy links

- `?lang=gu`, `?lang=hi`, `?lang=en`: open in one language (for example, send elders the Gujarati link).
- `?page=4`: opens the book straight at page 4 (1 = palace), to send someone one chapter.
- `?demo`: the book opens by itself and turns every page, for screen-recording a sales reel. `?demo=5000` sets 5 seconds per page.
