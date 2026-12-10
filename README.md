# CS Department Website

Website for the Computer Science Department, built with Astro. This README only
covers cloning the repo and adding a new weekly timetable PDF.

The repo has one Git submodule: `timetable-parser/` (the Python PDF parser). You
need it to turn a timetable PDF into the JSON the site reads.

## 1. Clone and set up

You need:

- [Git](https://git-scm.com/)
- [Bun](https://bun.sh) (recommended) or Node.js 20+
- Python 3.10 or newer (tested with 3.14)

Clone the repo **including the submodule**:

```bash
git clone --recurse-submodules https://github.com/Ta1al/cs-dept-website.git
cd cs-dept-website
```

If you already cloned without `--recurse-submodules`, run:

```bash
git submodule update --init --recursive
```

Install the site dependencies and start the dev server:

```bash
bun install
bun dev
```

Open http://localhost:4321. The timetable is at `/academics/timetable` and the
room finder is at `/tools/room-finder`.

## 2. Add a new timetable PDF

### 2.1 Put the PDF in `public/pdfs/`

Save the PDF as `public/pdfs/week<N>.pdf`, for example `week11.pdf`.

Naming rules (the site relies on them):

- lowercase, no spaces
- `week` followed by the week number, e.g. `week11.pdf`
- the parsed file must match: `week11.pdf` → `public/parsed/week11.json`

The timetable page lists every `public/parsed/*.json` file and shows the name as
"Week N"; the room finder reads the week number from the filename. A file named
anything else (e.g. `newweek.pdf`) will not show up correctly.

### 2.2 Set up the parser (once)

```bash
cd timetable-parser
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cd ..
```

`.venv` is git-ignored, so activating it will not dirty the repo. You can also run
everything without activating by calling `timetable-parser/.venv/bin/python`.

### 2.3 Parse the PDF

Run this from the repo root:

```bash
python timetable-parser/parse_timetable.py public/pdfs/week11.pdf \
  -o public/parsed/week11.json \
  --report /tmp/week11-report.json
```

- `-o` is the output file. **Always write to `public/parsed/`.** Without `-o` the
  JSON is written next to the PDF (`public/pdfs/week11.json`), which the site does
  not read.
- `--report` writes a diagnostics report (page count, rooms, warnings, status).
  It is only written when you pass it, and it should stay outside the repo.

Check the report before going further:

- `"status": "clean"` and `"warnings": 0` — good
- `"status": "partial"` or any warnings — find out which sessions/rooms are
  affected before continuing

The generated JSON gets a `timestamp`. The timetable page defaults to the file
with the newest timestamp, and the room finder defaults to the highest week
number, so the week you just parsed becomes the default on both.

## 3. Check the JSON output — do not skip this

**The parser is heuristic and the output is often not fully correct.** PDFs are
visual documents, not data, and timetable PDFs are especially messy: text wraps
across lines, rows split across pages, cells merge, and the room column does not
always line up cleanly. The parser guesses, and guesses can be wrong.

Open `public/parsed/week<N>.json` and compare it against the PDF. At minimum:

- **Count sessions per day.** Every column (`Monday` … `Saturday`) is an object of
  rooms, each holding a list of sessions. Do the totals match the PDF?
- **Check the first and last session of every day.** Wrapped text at the top or
  bottom of a column is where splitting/merging goes wrong most often.
- **Check wrapped entries.** A course/program/teacher written over several lines
  must stay in one session. If you see half a title, or an extra session with no
  time, the stitching failed.
- **Check sessions split across page breaks.** The last row of a page often
  continues at the top of the next page (usually Saturday, under `Online`). It
  should appear once, with one time range.
- **Check the room of every session.** The room comes from the row the session
  sits in, not from nearby text. A wrong room is the most common silent error, and
  it also breaks the room finder.
- **Check `Online` columns.** Sessions in the `Online` column must have
  `"room": "Online"`, not a physical room.
- **Check times.** `start_time` / `end_time` are 24-hour `HH:MM`. Make sure start
  is before end and the range matches the PDF.
- **Check truncated fields.** If `course_truncated`, `program_truncated` or
  `teacher_truncated` is `true`, the PDF's text was cut off (shown as `…`). The
  value you see may be incomplete.
- **Check for duplicates and missing sessions.** Compare against the PDF page by
  page if the counts do not match.

Then load the site locally and confirm in the UI:

1. `bun dev` → `/academics/timetable`
2. Select "Week N" in the timetable selector and scan each day.
3. Open `/tools/room-finder` and look up a few rooms; the sessions and times must
   match the PDF.

If something is wrong:

- Fix the JSON by hand (fine for a one-off bad room or time), or
- Fix the parser in `timetable-parser/`, commit it in that repo, and then update
  the submodule pointer here (`git add timetable-parser`).

Never commit a PDF whose JSON you have not checked.

## 4. Open the pull request

Create a branch:

```bash
git checkout -b timetable/week11
```

Add the PDF and its parsed JSON, then format the repo:

```bash
git add public/pdfs/week11.pdf public/parsed/week11.json
bun run format
git add -A
git commit -m "timetable: add week 11"
git push origin timetable/week11
```

Open the PR against `master` and include in the description:

- the week number and where the PDF came from
- session count per day, and the report `status` / warning count
- what you checked manually (rooms, `Online` rows, page-break splits, times)
- screenshots of the timetable page and room finder for the new week
- anything the parser got wrong and how you corrected it

CI runs one check on your PR:

- **Code quality** (`bun run format:check`, `bun run lint`, `bun run build`) — run
  `bun run format` and `bun run lint:fix` locally until these pass.

Parsing is not done by CI. The parsed JSON must be in your PR, because it needs a
human to check it against the PDF.

Do not commit the diagnostics report, your virtualenv, or any file outside
`public/pdfs/` and `public/parsed/`.
