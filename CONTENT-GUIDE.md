# What you can change without a Play release

Cairn 1.7.0 reads `audio/cairn-config.json` from the content repo. The file is listed in `manifest.json` like any other audio JSON, so Cairn 1.5 and 1.6 download it and ignore it. Cairn 1.7.1 also accepts `wardrobe/*.png` and `wardrobe/*.webp` in that file list. A path outside `courses/*.json`, `audio/*.{ogg,json}`, and those wardrobe pictures makes older apps reject the whole update and keep the lessons they already have. Do not add any other folder.

`languages-queue.json` and this guide stay next to `manifest.json` and are **not** listed in `files`.

Raise `contentVersion` on every publish. Set `latestAppVersion` to the newest app you want to mention. Cairn 1.7 also checks an optional Ed25519 `signature` over the manifest. A missing signature is still accepted. A wrong signature is dropped and the phone keeps the lessons it already has.

Unknown JSON fields are ignored. Leave out a field to keep the built-in default.

## Live, in `audio/cairn-config.json`

- **Economy.** `economy.dailyPebbles`, `lessonPebbles`, `unitPebbles`, `streakPebbles` (day count to pebbles), `xpFirst`, `xpRetry`, `lessonFinishXp`.
- **Mastery.** `mastery.questions`, `mastery.seconds`, `mastery.passPercent`.
- **Daily goals.** `goals`, a list of XP targets.
- **Free units.** `gating.freeUnits`. Unit 0 is the first unit. `1` means only that unit is free.
- **Feature flags.** `features` is a map of names to booleans. `wardrobe` hides the wardrobe button when false. Unknown flags are stored and ignored until an app build reads them.
- **Paywall copy and which Play offer to show.** `paywall.title`, `paywall.body`, `paywall.priceHint`, `paywall.productId`, `paywall.basePlanId`, `paywall.offerId`. The hint is only a fallback. The price the learner pays is the one Google Play returns for that product, base plan, and offer. Do not put a checkout price in this file and expect the app to charge it.
- **Home order.** `home.sections` is a list of `banners`, `announcements`, `events`, `notice`, `appearance`, `stats`, `pebbles`, `goals`, `courses`, `review`, `footer`. Unknown names are skipped. An empty list uses the default order.
- **Banners, announcements, events.** Each needs an `id`. Banners and events may set `start` and `end` as `YYYY-MM-DD` (inclusive). An event can name `courseId`, `unitTitle`, and `rewardId` as text. The app shows the card. It does not invent a new lesson from that text.
- **Theming.** `home.decoration` is `snow`, `lanterns`, `leaves`, `none`, or an `https://` image URL. `home.accent` and `home.accentNight` are hex colours for the tide accent. A banner may include `image: { "url": "https://…", "sha256": "…" }`. The app downloads the image, checks the hash when you set one, and draws it. It does not run anything inside the file.
- **Wardrobe.** A non-empty `shop` array replaces the catalog: id, name, slot (`base`, `wear`, `frame`), price in Pebbles, shape, colors, blurb. Include the current items when you add one, or they disappear. Optional `start` and `end` (`YYYY-MM-DD`, inclusive) hide the item outside that window. Someone who already owns it can keep wearing it. Shapes the app already draws: `peb`, `sprout`, `lantern`, `buddy`, `scarf`, `cap`, `glasses`, `bow`, `pack`, `ring`, `wreath`, `stars`, and the mastery shapes already shipped. `shape` `none` draws no built-in picture, which is what you want when `parts` supplies the art. Any other shape name is a coloured pin.
- **Update prompts.** `minSupportedVersion` blocks practice on older installs. `softUpdateVersion` shows a notice and leaves practice open. Both are version names such as `1.7.0`.

## Live, in course JSON

New units, lessons, phrases, accepted spellings, and mastery rewards already ship as course files. Cairn 1.7 also accepts an exercise with `"type": "template"` and `"input"` of `choose`, `tap-order`, `type`, `match`, `listen`, or `speak`. Prompt text can be `prompt` or `promptParts` (objects with `text`). Hints use `hint`. A template this install does not know becomes a skippable card and does not fail the course. Do not rewrite the existing lessons into templates. Cairn 1.6 skips an unknown `type` and those lessons would shrink.

## Adding an avatar, a hat, clothes, or a frame

Cairn 1.7.1 draws extra art from `parts` on a shop item. The same list works for a whole character (`slot` `base`), clothes and hats (`wear`), and a frame. Built-in items leave `parts` out and keep their old drawing.

Each part is either a picture or a small shape. Pictures:

- PNG or WebP, transparent background, square, 256×256 or 512×512. Keep the file under about 200 KB. The app refuses anything over 1.5 MB, and it refuses SVG files.
- Put the file at `wardrobe/<name>.png` in the app assets (and so in the published bundle). One folder level only: `wardrobe/winter-scarf.png`, not `wardrobe/hats/scarf.png`.
- The publish step lists it in `manifest.json` with its sha256. The app checks that hash, stores the file for offline use, and fetches it when the wardrobe is opened if the copy is missing. The picture shipped inside the app is the fallback.
- Design the picture on the full avatar square if you want it to line up with Peb: `anchor` `center`, `scale` 1, offsets 0. The head of the built-in Peb sits in the upper middle, the neck just below the middle.
- Or draw a tight sprite and place it with `anchor` (`head`, `face`, `neck`, `body`, `frame`, or `center`), `offsetX` and `offsetY` (fractions of the avatar, added to the anchor), and `scale` (fraction of the avatar width, from 0.05 to 3). Positive `offsetY` moves the picture down.

Shapes are numbers the app draws itself. They are not code and not SVG documents. Coordinates are fractions of the avatar, from 0 to 1.

- `{"kind":"circle","cx":0.3,"cy":0.08,"r":0.025,"fill":"#F4C542"}`
- `{"kind":"oval","x":0.28,"y":0.42,"w":0.44,"h":0.12,"fill":"#C10500"}`
- `{"kind":"roundRect","x":0.2,"y":0.2,"w":0.6,"h":0.2,"radius":0.04,"fill":"#FFFFFF"}`
- `{"kind":"path","d":"M 0.3 0.3 L 0.7 0.3 L 0.5 0.12 Z","fill":"#6B3A1F"}`

Path commands are only `M`, `L`, `H`, `V`, `C`, `Q`, `Z`, and the lowercase relatives. Anything else is ignored. A path longer than 4000 characters is dropped. Do not put a `<svg>` document, a script, or a URL in `d`.

Example, the December scarf:

```json
{
  "id": "winter-scarf",
  "name": "Winter scarf",
  "slot": "wear",
  "price": 16,
  "shape": "none",
  "colors": ["#C10500", "#FFFBF6"],
  "blurb": "A December scarf, drawn from a picture so it sits on any Peb.",
  "start": "2026-12-01",
  "end": "2026-12-31",
  "parts": [
    {"kind": "image", "src": "wardrobe/winter-scarf.png", "anchor": "center", "offsetX": 0, "offsetY": 0, "scale": 1}
  ]
}
```

A frame uses the same `parts` with `"slot": "frame"`. A new character uses `"slot": "base"`. Layers are drawn in order, so put the back piece first.

Clients older than 1.7.1 treat `wardrobe/` as an unsafe path and skip the whole content update. They keep the previous lessons. Ship the app update before you rely on a manifest that contains those pictures.

## Still needs an app release

- A new input mode, a new decoration kind, or a picture format other than PNG and WebP.
- A new subscription product id that this build was not told to query. You can point `productId` at another id only after that id exists in Play and this app is allowed to request it. 1.7.0 will request whatever id the config names. The price still comes from Play.
- Anything that is code: billing library, target SDK, the embedded public keys, fonts for a script the phone cannot draw, speech models.
- Downloaded code, or a WebView that loads the app from the network. Do not add those. Play policy does not allow them, and this app will not run them.

## Publish

```bash
python3 tools/publish_content.py --version 1.7.1 --content-version 8
```

Copy `dist/content/` onto the root of `bastionidle/cairn-content` (`manifest.json` at the repo root). Purge `manifest.json`, `audio/credits.json`, and `audio/cairn-config.json` on jsDelivr.
