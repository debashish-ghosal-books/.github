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
| `launch_day` | optional day of the month, such as `4`, once the exact date is set; shown in the text, not on the images |
| `spine` | the cover's main colour, used on the banner shelf |
| `amazon` | needed once `release` is `"out"` |
| `details` | the bullet lines on the book's page |

**When a picture changes** (a cover, the banner, the author photo): run the build, commit and push, then run the build again and commit and push the README it changes. The second build points each image at the commit that holds it, so GitHub's image cache can't show the old picture. With only one build, the new picture links to `main`, and in the first minutes after a push GitHub can cache the old picture under that link.

**Publish a book:** set `release` to `"out"`, add `amazon`, and add the detail lines (formats, ASIN, ISBN, Amazon link, companion repository). Then run the build and commit everything it changed.
