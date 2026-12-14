---
name: link-previews
description: Design, publish and manage branded link previews with Preview Lab (the card that shows when a link is texted in iMessage, WhatsApp, Slack, Discord, Telegram or X). Use to make a custom card (colours, layout, badge, logo, photo, or a piece from the art library), add motion (MP4 for iMessage, GIF for Discord), change or pause a link that was already sent, find links, or check what each app will show. The user wants a promo or message card for their own (fictional or approved) brand, wants to change, pause, animate or check a published link, or asks what a link looks like in a given app. Drafts need no key; publishing and changing links need a Preview Lab key. For jokes and surprises for friends, use make-surprise instead.
---

# Link previews with full control

Preview Lab draws the card, hosts the short link, sends taps straight to the destination (no page to click through; an offer code shows for 1 second on the way) and counts them. `try_looks`, `preview_card` and `study_brand` work for anyone; on their preview links a tap opens a page that names the destination with a Continue button; it goes on by itself only when the server checks destinations with Google Web Risk, and nothing is counted. Publishing, motion, uploads and link changes need the owner's key.

`show_link` (no key) draws any Preview Lab link (`/l/`, `/p/` or `/s/`) as the card a phone shows when it's texted: the picture, the title and the site. Chat apps with MCP Apps (ChatGPT, claude.ai) draw it as a card; others get the text and the picture. A tap opens the link itself, so a tracked link still counts the tap and goes to its current destination. Showing the card counts nothing.

## Design it yourself: HTML cards

Write the card as HTML/CSS at 1200×630 and Preview Lab draws it, hosts the link and counts taps.

1. **Read the guide once:** `html_card_guide` (no key). It has the design rules, the CSS that works (flexbox, absolute positioning, gradients, shadows, `filter: blur()`, inline SVG; no grid), the bundled fonts with what each suits, and three worked examples.
2. **Draft:** `preview_card` with `title`, `description`, `targetUrl` and `html`. You get the picture back. Look at it as a 300 px thumbnail, the size it shows in iMessage. Fix it and draw again until it's right. Show the person.
3. **Publish:** `create_card` with the same fields (needs the key). Later, `update_link { id, html }` changes the picture on the same link.

What makes a card worth tapping:
- **One message.** A second sentence goes in `description`, not on the picture.
- **Show the actual thing:** the product (cut-out objects from `list_art`, or the brand's own photo by https URL), the place, the person, the number. With no picture, make the type the picture.
- **Huge type, three elements at most:** a brand mark, the headline, one fact. Nothing important under 22 px.
- **No fake buttons, no repeated brand name, one accent colour, 64 px margins.**
- Keep numbers with their units (`3&nbsp;PM`, `$420`); `text-wrap: balance` evens headline lines.

Use the template flow below when the person wants speed over craft, or a look test.

## Brand-first: you don't need to describe the look

Pass the brand's website as `targetUrl` (or the promo's `url`) and leave the look out. Preview Lab studies that page first: its colours, logo, best photos (people and products over screenshots), the nearest bundled font and the tone of its copy. Then it art-directs the card: a full-bleed photo, the product cut out on the brand colour, an editorial split, a poster with one oversized word, or a sticker collage for playful brands. Each layout has its own looping motion (`signature`).

- The answer's `brand` field says what it saw and why it chose that layout. Tell the person in a sentence ("I used Rotten's lime and black, their wordmark and the sour-worms packshot").
- `try_looks` with a `targetUrl` and no `looks` returns 4 directions from the brand itself. Pick one with `design.template` (`hero`, `cutout`, `editorial`, `poster`, `collage`).
- Your own design fields always win. `studyBrand: false` skips the study; a `look` or `theme` skips it too.
- If the site refuses crawlers or blocks us in robots.txt, the answer says so and the card uses the default design: ask for colours, a logo URL or a photo URL.
- `study_brand` shows the study on its own (with a sample card), if the person wants to see it first.

## The flow

1. **Show options first.** `try_looks` draws the card in 4 art directions and returns the pictures: show them and let the person pick. It needs no key. `list_card_options` lists the 19 layouts (and the words each shows), palettes, looks, themes, icons, limits and motion presets. For promos, `list_promos`; for reminders and updates, `list_message_types`.
2. **Draft with `preview_card`** (or `create_card` with `dryRun: true`). You get the picture back: fix the words before you publish.
3. **Publish with `create_card`.** Start from what fits:
   - `from: { promo, brand, offer, code, ends }` for a sale,
   - `from: { messageType, brand, details }` for an appointment, delivery, live-now…,
   - `from: { cardId }` to copy a link,
   - or no `from` and a `title` for a blank card.
   With a `targetUrl`, the brand study does the rest. Otherwise add the chosen `look` (and `motion: "look"` for its own motion), and any `design` field (`template`, `font`, `colors` or `palette`, `badge`, `cta`, `big`, `fields`, `logoUrl`, `photo`), `motion` and `targetUrl`.
4. **Send `text`** (the message plus the link) exactly as returned.
5. **Check it:** `check_preview` with the cardId shows each app's title, image, size and warnings.

## Changing a link that was already sent

- `update_link` keeps the same short link. A change the apps can see (words, design, photo, motion) returns a **new `?v=N` url: send that one from now on.** Old texts keep working; their preview updates when the app fetches it again.
- A destination change (`targetUrl`) keeps the version, so texts already sent follow it.
- `paused: true` stops taps (a "paused" page, nothing counted) but keeps the preview. `paused: false` turns it back on.
- `delete_link` is for good. Prefer pausing.
- `search_links` finds links by words, paused, motion or test.

Someone without an agent? Send them to `https://getpreviewlab.com/looks?t=<their words>`: every look on one page.

## Motion

- `list_motion_presets` says what each preset needs. **Count** needs a number (`number: "50%"`); **Strike** needs the old price (`was: "$40"`). Without it, the preset falls back to Slam and says so. Never invent a number or an old price.
- `set_motion` adds, changes or removes it (`preset: null`). Then `motion_status` with `wait: 30` returns the MP4, GIF, WebP and still URLs, and the GIF itself so you can see it move.
- **Signature** is each photo layout's own choreography (a slow push on the photo, a product that rises into place, stickers that pop in turn, a panel that slides in). Brand-led cards get it by default; its GIF loops, resting on the still between plays.
- **Impact** is a 16-frame hit on the whole card: charge-up (the world dims, energy gathers on the focus), an inverted frame and a white flash, a hard shake with a shock ring, then the still. It loops.
- **Sequence** plays frames you write: `{ "preset": "sequence", "frames": [ { "ms": 120, "dark": 0.5, "lines": 0.6 }, { "ms": 70, "invert": true, "zoom": 1.12 }, { "ms": 60, "x": -28, "y": 12, "ring": 0.3 }, … ] }`. Each frame has `ms` (40–1000) and any of: `zoom`, `x`, `y`, `tilt`, `pop` (the focus element's size), `invert`, `flash`, `dark`, `glow`, `lines`, `ring`, `split`. Up to 32 frames and 2.5 s; then the still holds for `rest` ms (default 1600). `focus: { x, y }` (fractions of the card) moves the centre of the hit; `loop: false` plays once. More than 3 flashes a second is refused.
- HTML cards take only impact or sequence (the card is one picture).
- iMessage gets the MP4, Discord the GIF, everyone else the still JPEG. Until the render is ready, everyone gets the still.
- `create_motion_test` makes two links (still and motion) from one card; `pick_test_message` picks which to send to each person.
- Can't choose between looks? `create_look_test` with 2–4 looks makes one link per look, and clicks decide.

## Art library: real art with no photo of your own

`list_art` (no key) lists 184 original, text-free pieces: backgrounds (1200×630, subject to one side), photo-style scenes, transparent objects, heroes, textures, icons and loops. Each has an id, a URL, a medium (photo, print, scan, 3d), a glossy flag for chrome/glass/glowing CGI, and a note on its mood.

- No key: `preview_card` with `art: "set-01/background-07"` draws the card over that piece in a layout that suits it (backgrounds → `hero`, objects → `cutout`). `try_looks` with `art` shows the card in every layout that suits the piece. Set `design.template` to choose one yourself.
- With the key: `create_card` takes the piece's `url` in `design.photo`.
- Pick by the note: a dark piece for a moody announcement, a pale one for a calm invitation, an object for a product. Keep the headline short so it sits in the calm side.
- Browsers and fetch-only assistants: `GET /looks?t=…&art=<id>` and `GET /surprise?art=<id>` do the same by URL.

## Photos and logos

- `upload_media` with `base64` or `svg` (no key needed for PNG, JPEG, WebP and SVG; 8 MB; kept 30 days as a draft unless a keyed link uses it), or with the key a public `url`. It returns `{ id, url }`: the `url` works as `<img src>` in an HTML card, and the `id` as `design.photo` (drawn under the card's colours; `photoDim` 0–0.9 sets how much). With the key, a GIF or MP4 becomes `motion.background`.
- Limits: 8 MB, at least 200 px a side, GIF/MP4 up to 15 s.
- A logo is `design.logoUrl` (we shrink it) or a small `design.logo` data URL. No SVG.

## Documents (the library)

- `upload_document` with a public `url` or `base64` of a PDF, PowerPoint, Word, Excel, image or text file. Show the person the card that comes back. `urls.viewer` is the link to send to everyone.
- For one person, `share_document` with `recipient` (and `company`): their card says "For Dana · Forkful", and their opens count on their own. Send the returned `text` exactly. Opens show which link was opened, not who: never tell the user a named person read it.
- New documents open only from live share links. `update_share` pauses, resumes, revokes (final) or re-dates one link; `expiresAt` on `share_document` sets an end.
- `search_library` finds a word on any page; use it to answer "which deck covers pricing?" with the page number.
- `document_engagement` says who opened it and how long they spent on each page. Seconds count only while the tab is visible.

## Never

- A brand's look for someone who doesn't make links for it. The study is for the person's own site (or one they make links for). In examples, use the fictional brands (Kinetic, Pulse, Northside Health, Relay Mail, Ledger, Forkful, Wander, Atelier, Rally FC).
- Made-up facts: prices, dates, codes, doctors, times. If a detail is missing, ask. `allowSampleDetails` is for drafts only.
- Texts to people who didn't opt in, or outside 8 AM–9 PM their time. Add "Reply STOP to opt out" to marketing texts.
