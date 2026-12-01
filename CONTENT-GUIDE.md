# What you can change without a Play release

Cairn 1.7.0 reads `audio/cairn-config.json` from the content repo. The file is listed in `manifest.json` like any other audio JSON, so Cairn 1.5 and 1.6 download it and ignore it. Do not add a new top-level folder to `manifest.files`. A path outside `courses/*.json` and `audio/*` makes those older apps reject the whole update.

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
- **Wardrobe.** A non-empty `shop` array replaces the catalog: id, name, slot (`base`, `wear`, `frame`), price in Pebbles, shape, colors, blurb. Include the current items when you add one, or they disappear. Shapes the app already draws: `peb`, `sprout`, `lantern`, `buddy`, `scarf`, `cap`, `glasses`, `bow`, `pack`, `ring`, `wreath`, `stars`, and the mastery shapes already shipped. Any other shape is a coloured pin. A remote image is not used as an avatar.
- **Update prompts.** `minSupportedVersion` blocks practice on older installs. `softUpdateVersion` shows a notice and leaves practice open. Both are version names such as `1.7.0`.

## Live, in course JSON

New units, lessons, phrases, accepted spellings, and mastery rewards already ship as course files. Cairn 1.7 also accepts an exercise with `"type": "template"` and `"input"` of `choose`, `tap-order`, `type`, `match`, `listen`, or `speak`. Prompt text can be `prompt` or `promptParts` (objects with `text`). Hints use `hint`. A template this install does not know becomes a skippable card and does not fail the course. Do not rewrite the existing lessons into templates. Cairn 1.6 skips an unknown `type` and those lessons would shrink.

## Still needs an app release

- A new input mode, a new avatar drawing, or a new decoration kind.
- A new subscription product id that this build was not told to query. You can point `productId` at another id only after that id exists in Play and this app is allowed to request it. 1.7.0 will request whatever id the config names. The price still comes from Play.
- Anything that is code: billing library, target SDK, the embedded public keys, fonts for a script the phone cannot draw, speech models.
- Downloaded code, or a WebView that loads the app from the network. Do not add those. Play policy does not allow them, and this app will not run them.

## Publish

```bash
python3 tools/publish_content.py --version 1.7.0 --content-version 7
```

Copy `dist/content/` onto the root of `bastionidle/cairn-content` (`manifest.json` at the repo root). Purge `manifest.json`, `audio/credits.json`, and `audio/cairn-config.json` on jsDelivr.
