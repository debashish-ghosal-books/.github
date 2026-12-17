# How the profile page is built

`books.json` in the repository root is the only place to edit book details. `profile/README.md`, `books/`, and `profile/img/` are generated from it, so hand edits there are lost.

```bash
python3 tools/build.py   # needs Pillow and the Lato fonts
```

**Add a book:** put its cover (400 x 640 JPEG, no "coming" badge) in `profile/covers/<slug>.jpg`, add an entry to `books.json`, and run the build.

| Field | Value |
|---|---|
| `shelf` | `work` or `everyday` |
| `release` | `"out"`, a month such as `"2027-01"`, or `null` for in the works |
| `spine` | the cover's main colour, used on the banner shelf |
| `amazon` | needed once `release` is `"out"` |
| `details` | the bullet lines on the book's page |

**Publish a book:** set `release` to `"out"`, add `amazon`, and add the detail lines (formats, ASIN, ISBN, Amazon link, companion repository). Then run the build and commit everything it changed.
