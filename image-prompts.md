# Images for design 4 · Pop-up Storybook Palace

Almost everything in this design is drawn in code: the palace, spires, stepwell gates, elephant, parrot, banana plants, the five chapter motifs, the lace and the stars are all hand-built SVG cut-paper. Only three photos are used. They were made in Google Flow (Nano Banana 3, 2K), then resized and compressed into `images/`.

| File | Shape | Used for |
|---|---|---|
| `couple.jpg` | 4:5 | The one real photo, pasted with photo corners on the last page (bookplate). **Replace it with the couple's own photo** (same name, roughly 4:5). If it is missing, a paper-cut silhouette of a couple shows instead. |
| `kraft.jpg` | 9:16 | The table the book lies on. Keep it for every couple. |
| `cover-linen.jpg` | 3:4 | The bookcloth of the cover. Keep it, or regenerate in another plain colour to match a couple's palette. |
| `og-cover.jpg` | 1200×630 | WhatsApp / social link preview. Not generated: it is a screenshot of the page itself, taken with headless Chrome (see below). |

## Prompts used

**couple.jpg (4:5).** Candid photograph of a young Gujarati couple in their late twenties on a sunlit old rooftop terrace in Vadodara during Uttarayan, flying a paper kite together. She wears a soft lilac bandhani saree and laughs while holding the wooden kite spool; he wears a pale pista-green cotton kurta, holds the kite string and looks at her. Clear pale sky-blue sky behind them with two or three small paper kites far away. Soft natural daylight, real skin texture, 35mm documentary wedding photography, gentle true colours, slight film grain. No text, no logos, no frame or border, not a posed studio look, no heavy retouching, no glow.

**kraft.jpg (9:16).** Top-down flat photograph of a plain sheet of natural brown kraft paper filling the whole frame, as a tabletop surface. Visible paper fibres, very slight wrinkles, soft even daylight from the upper left, a gentle darker falloff toward the edges. Nothing on the paper: completely empty, no objects, no flowers, no text, no logos, no patterns, no border.

**cover-linen.jpg (3:4).** Extreme close-up flat photograph of plain pale sky-blue linen bookcloth, the kind used on hardcover book covers, filling the whole frame. Fine even woven texture with visible threads, soft matte finish, gentle even daylight. Completely plain: no print, no text, no logos, no pattern, no border, no objects.

## Remaking the link preview for a new couple

With the local server running (`python -m http.server 8768` in the repo folder):

```
"C:\Program Files\Google\Chrome\Application\chrome.exe" --headless=new --hide-scrollbars --window-size=1200,630 --virtual-time-budget=6000 --screenshot=og.png "http://localhost:8768/invitation-4-storybook/?lang=en&og"
```

Then save `og.png` as `images/og-cover.jpg`. The `?og` link opens the book instantly with the palace standing, for exactly this still frame.

## Handy links

- `?lang=gu`, `?lang=hi`, `?lang=en`: open in one language (for example, send elders the Gujarati link).
- `?demo`: the book opens by itself and turns every page, for screen-recording a sales reel. `?demo=5000` sets 5 seconds per page.
