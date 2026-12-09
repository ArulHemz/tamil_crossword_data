# Tamil Crosswords Content

Static puzzle content for the Tamil Crosswords Flutter app, hosted with GitHub
Pages. No server, database, Firebase or login is involved: the app downloads
`manifest.json`, then the puzzle files it lists.

## Layout

```
tamil_crossword_data/
├── index.html
├── manifest.json            index of every published puzzle
├── puzzles/
│   └── YYYY/MM/DD.json      one file per puzzle, by publication date
                         (several a day: DD_01.json, DD_02.json, ...)
├── categories/              daily, easy, medium, hard definitions
└── README.md
```

Keep the `YYYY/MM/DD.json` structure. Start a new year or month by creating
the folder.

## Base URL

All URLs in `manifest.json` are relative to the base URL, so the content can
move without editing any file:

```
https://<github-user>.github.io/tamil_crossword_data/
```

Replace `<github-user>` with your own GitHub username (or organisation). The
Flutter app receives this value as its **content base URL** setting; it is not
stored in this repository. The manifest is then
`<base-url>/manifest.json` and a puzzle is `<base-url>/<url from manifest>`.

## One-time GitHub Pages setup

1. On GitHub, create a **public** repository named `tamil_crossword_data`.
2. Upload the contents of this folder to the repository root (including the
   hidden `.nojekyll` file), then commit to the `main` branch.
3. Open **Settings → Pages**.
4. Under *Build and deployment*, set **Source** to *Deploy from a branch*,
   choose branch **main** and folder **/ (root)**, then Save.
5. Wait one to a few minutes until the Pages page shows
   "Your site is live at ...".
6. Open the shown Pages URL in a browser; you should see the index page.
7. Open `<base-url>/manifest.json` and confirm the JSON (with Tamil text)
   displays.
8. Open one puzzle, for example `<base-url>/puzzles/2026/12/06.json`.

## Manifest format (`manifest.json`)

```json
{
  "content_version": 1,
  "schema_version": 1,
  "latest_date": "2026-12-06",
  "timezone": "Asia/Kolkata",
  "puzzles": [
    {
      "id": "puzzle_20261206",
      "date": "2026-12-06",
      "title": "இன்றைய புதிர்",
      "category": "daily",
      "url": "puzzles/2026/12/06.json",
      "description": "optional"
    }
  ]
}
```

| Field | Rule |
|---|---|
| content_version | Integer. Increase by 1 on every publish so the app can detect updates. |
| schema_version | Integer, currently `1`. Changes only when the file format changes. |
| latest_date | `yyyy-MM-dd`, the newest `date` in `puzzles`. |
| timezone | `Asia/Kolkata`. Dates are Indian calendar dates. |
| puzzles[].id | Unique, equals the `id` inside the puzzle file. Format `puzzle_yyyyMMdd`. |
| puzzles[].date | `yyyy-MM-dd`, equals the `date` inside the puzzle file. |
| puzzles[].title | Non-empty. |
| puzzles[].category | One of the ids in `categories/`. |
| puzzles[].url | Relative path, no leading `/`, no `..`, no `http`. Must be `puzzles/YYYY/MM/DD.json`, or `DD_NN.json` when a day has several puzzles, matching `date`. |
| puzzles[].description | Optional. |
| puzzles[].version | Optional integer, default `1`. Raise it when you change an already published puzzle so apps download it again. |

## Puzzle format (`puzzles/YYYY/MM/DD.json`)

```json
{
  "id": "puzzle_20261206",
  "date": "2026-12-06",
  "title": "இன்றைய புதிர்",
  "rows": 10,
  "cols": 10,
  "schema_version": 1,
  "words": [
    { "direction": "ltr", "row": 2, "col": 1, "answer": "உரம்", "clue": "பயிர் நன்றாக வளர போடப்படுவது." }
  ]
}
```

This is exactly the format of the Flutter models `PuzzleContentModel` and
`PuzzleWordModel`; there is no second format. Full field rules are in
`docs/puzzle_json_schema.md` of the app repository. In short:

- `direction` is `ltr`, `rtl`, `ttb` or `btt`; `row` and `col` are zero-based.
- A word starts at `row`/`col` and runs in its direction; every cell must be
  inside `rows` x `cols`.
- Cells no word covers are blocked. Clue numbers are assigned by the app.
- Answers are plain Tamil text, at least 2 cells long (a consonant with its
  vowel sign is one cell).

## Categories

`categories/<id>.json` defines a category (`id`, `title`, `description`,
`sort_order`). Supported now: `daily`, `easy`, `medium`, `hard`.

- Add a category by adding a new file in `categories/`.
- Only use a category in `manifest.json` once at least one puzzle of that
  category is published. Unused categories stay out of the manifest.
- A date may have several puzzles, in any category. Name them `DD_01.json`, `DD_02.json` with ids `puzzle_YYYYMMDD_01`, `_02`; the app lists them in id order.

## Validation checklist

Before publishing, confirm every item:

- [ ] Puzzle `id` is unique across the manifest and equals the manifest `id`.
- [ ] Puzzle `date` equals the manifest `date`.
- [ ] File path is `puzzles/YYYY/MM/DD.json` (or `DD_NN.json`) matching `date`.
- [ ] JSON syntax is valid (no trailing commas, straight quotes).
- [ ] File is saved as **UTF-8** and Tamil is written as readable Tamil, not
      `\uXXXX` escapes.
- [ ] `rows` and `cols` are positive.
- [ ] Every `direction` is one of `ltr`, `rtl`, `ttb`, `btt`.
- [ ] Every word fits inside the grid from its start cell to its last cell.
- [ ] Every `answer` and `clue` is non-empty; answers are Tamil only.
- [ ] Crossing words share the same letter; no two same-axis words overlap;
      no two words have the same direction and start cell.
- [ ] Manifest `url` is relative and the file exists at that path.
- [ ] If an existing puzzle was edited, its `version` in the manifest is raised.
- [ ] `latest_date` is the newest date in the manifest, and `content_version`
      is increased.
- [ ] Categories used in the manifest exist in `categories/`.

## Verifying before you publish

1. **JSON syntax:** open the file in VS Code (it flags errors), or run
   `python -m json.tool puzzles/2026/12/06.json`.
2. **UTF-8:** VS Code status bar must say *UTF-8* (not "UTF-8 with BOM" or
   ANSI). Search the file for `\u`; there must be no matches.
3. **Puzzle rules and manifest consistency:** from the Flutter app repository run

   ```powershell
   flutter test test/features/crossword/data/content_repository_test.dart
   ```

   It checks every rule above using the same validator the app uses.

## Manual publishing workflow

1. Create the puzzle JSON file (copy an existing file and edit it).
2. Validate the JSON (step 1-2 above).
3. Save it in the right folder, e.g. `puzzles/2026/12/09.json`.
4. Add an entry to `manifest.json`; update `latest_date` and increase
   `content_version`.
5. Verify every `url` in the manifest points to an existing file, and run the
   validation test.
6. Commit and push to `main`:

   ```powershell
   git add .
   git commit -m "Add puzzle 2026-12-09"
   git push
   ```
7. Wait for GitHub Pages to redeploy (see the Actions/Pages deployment status;
   usually under two minutes).
8. Open `<base-url>/manifest.json` and the new puzzle URL in a browser and
   confirm both show the new content. A hard refresh (Ctrl+F5) avoids a stale
   cached copy.

No GitHub Actions or scripts are required; Pages deploys the branch directly.

## Troubleshooting

- Manifest or puzzle URL shows 404: Pages is not enabled yet, or the file path
  does not match the manifest `url`. Check Settings > Pages (`main`, `/ (root)`).
- Change not visible: hard refresh (Ctrl+F5) and wait a few minutes.
- App ignores a new puzzle: its `date` is in the future (India time), it is
  missing from `manifest.json`, or the 15 minute sync interval has not passed
  (use the app's refresh button).
- App keeps an old copy of an edited puzzle: raise that entry's `version`.
- Tamil appears as backslash-u codes: re-save the file as UTF-8 with real
  Tamil text.

More: `docs/content_delivery.md` in the app repository.

## Values the Flutter app needs

| Value | Example |
|---|---|
| Content base URL | `https://<github-user>.github.io/tamil_crossword_data/` |
| Manifest path | `manifest.json` |
| Supported schema_version | `1` |
| Timezone | `Asia/Kolkata` |
