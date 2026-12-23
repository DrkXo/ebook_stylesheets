# Ebook Stylesheet & Calibre CLI (`ebook-convert`) Guide

A cross-platform, dark/sepia-mode-safe EPUB stylesheet (`stylesheet.css`) designed for **Kindle (KFX/KF8)**, **Kobo (EPUB/KePub)**, **Apple Books**, **Google Play Books**, **ADE/RMSDK**, **KOReader**, **Thorium**, **Moon+ Reader**, and **Calibre Viewer**.

## What `stylesheet.css` Does

- **Preserves reader controls:** Sets the serif `font-family` preference and `1.1em` baseline on `body` without `!important`, and leaves `body` `line-height` unset so e-reader font pickers and line-spacing sliders stay unlocked.
- **Theme-safe (Light / Sepia / Dark):** Uses `color: inherit`, `currentColor` borders (with `#888888` fallbacks for EPUB 2 / ADE), and a translucent `rgba(128, 128, 128, 0.08)` tint for `pre` blocks.
- **Clean headings & pagination:** Defines `h1`–`h6` sizing, disables heading hyphenation, adds multi-column break-avoid guards, and puts a hairline underline under `h1` and `h2` (using `h1:has(+ h2)` so adjacent `h1` + `h2` headers show one underline beneath `h2`).
- **Safe media, links, tables & footnotes:** Prevents tall image clipping (`max-height: 92vh`), keeps inline images inline, protects `sup`/`sub` line height, scopes link styles to `a[href]`, and supports common Calibre helper classes (`.italic`, `.bold`, `.underline`, `.center`, `.indent`, `.noindent`, `div.img_container_c`, `div.svg_outer`, `div.svg_inner`, `div.linegroup`, `div.mbp_pagebreak`).

---

## Prerequisites

Install [Calibre](https://calibre-ebook.com/) and confirm the CLI is available:

```bash
ebook-convert --version
```

---

## Recommended Conversion Command

Run `ebook-convert` against your **original (unconverted)** EPUB whenever possible:

```bash
ebook-convert "input.epub" "output.epub" \
  --extra-css "./stylesheet.css" \
  --disable-font-rescaling \
  --minimum-line-height 0 \
  --filter-css "line-height" \
  --preserve-cover-aspect-ratio
```

### Flag Breakdown

| Flag | Purpose |
| :--- | :--- |
| `--extra-css` | Appends `stylesheet.css` to the book's styles. |
| `--disable-font-rescaling` | Stops Calibre from rescaling chapters unevenly (e.g., `1.29167em` vs `0.77419em`). |
| `--minimum-line-height 0` | Disables Calibre's `120%` minimum `line-height` floor. |
| `--filter-css "line-height"` | Strips locked `line-height` rules from source CSS so your e-reader's spacing slider works freely. |
| `--preserve-cover-aspect-ratio` | Prevents SVG cover wrappers from stretching (`preserveAspectRatio="none"`). |

> [!CAUTION]
> Avoid adding `font-size` or `font-family` to `--filter-css` — `--filter-css` strips matching properties from `--extra-css` too, which would wipe out heading/footnote sizes and font stacks.

---

## Useful Optional Flags

- **Verbose terminal output:** Add `-v` (medium verbosity) or `-v -v` (full debug verbosity).
- **Large cover / HTML `SplitError` fix:** If Calibre fails with `SplitError: Could not find reasonable point at which to split` (e.g., an inline-image cover larger than 260 KB), disable size-based splitting:
  ```bash
  --flow-size 0
  ```
- **Switch indented paragraphs to block spacing:** For Western novels that use first-line indents (`text-indent`) with `0` paragraph gap, convert them cleanly to `0.6em` block spacing:
  ```bash
  --insert-blank-line --insert-blank-line-size 0.6
  ```
- **Target a specific device / avoid downscaling art:**
  ```bash
  --output-profile tablet
  ```
  *(Other common choices: `kobo`, `kindle_pw3`, `kindle_scribe`, `default`.)*
- **Direct Kobo KePub output:** Use `.kepub.epub` as the output extension (and optionally `--kepub-prefer-justification` if you read justified on Kobo):
  ```bash
  ebook-convert "input.epub" "output.kepub.epub" \
    --extra-css "./stylesheet.css" \
    --disable-font-rescaling \
    --minimum-line-height 0 \
    --filter-css "line-height" \
    --preserve-cover-aspect-ratio \
    --kepub-prefer-justification
  ```

---

## Fixing Previously Flattened or Rescaled EPUBs

If an input EPUB was already converted once before with font rescaling enabled, use `--transform-css-rules` to repair baked-in ratios without stripping heading or footnote sizes.

### 1. Fix Tiny `0.83333em` Body Text
Save as `fix-small-body.txt`:

```text
property: font-size
match_type: is
query: 0.83333em
action: change
action_data: 1.1em
```

### 2. Fix Mismatched Omnibus Ratios (`15.5 / 12`)
Save as `fix-fonts.txt`:

```text
property: font-size
match_type: is
query: 1.29167em
action: change
action_data: 1em

property: font-size
match_type: is
query: 0.77419em
action: change
action_data: 1em

property: font-size
match_type: is
query: 0.58065em
action: change
action_data: 0.75em

property: font-size
match_type: is
query: 1.54839em
action: change
action_data: 1.8em

property: font-size
match_type: is
query: 1.29032em
action: change
action_data: 1.5em
```

Pass the rules file alongside the standard flags:

```bash
ebook-convert "input.epub" "output.epub" \
  -v \
  --transform-css-rules "./fix-fonts.txt" \
  --extra-css "./stylesheet.css" \
  --disable-font-rescaling \
  --minimum-line-height 0 \
  --filter-css "line-height" \
  --preserve-cover-aspect-ratio
```

> [!TIP]
> If an already-flattened EPUB sets `font-size: 1em` on `<body class="calibre">` (which has higher CSS specificity than bare `body`), change `body {` to `body, body[class] {` in `stylesheet.css` so `1.1em` overrides class-based body rules without using `!important`.

---

## Batch Converting a Folder (Safe Copy)

Convert every `.epub` in `./input` into `./output` without modifying the originals:

```bash
mkdir -p ./output
for f in ./input/*.epub; do
  name="$(basename "$f")"
  ebook-convert "$f" "./output/$name" \
    -v \
    --extra-css "./stylesheet.css" \
    --disable-font-rescaling \
    --minimum-line-height 0 \
    --filter-css "line-height" \
    --preserve-cover-aspect-ratio
done
```

---

## Updating Book Metadata (`ebook-meta`)

Calibre also includes `ebook-meta` for reading or updating metadata without reconverting the book.

### Inspect metadata

```bash
ebook-meta "book.epub"
```

### Update common fields (in place)

```bash
ebook-meta "book.epub" \
  --title "New Title" \
  --authors "Author One & Author Two" \
  --tags "fiction,classic,drama" \
  --comments "Short description / synopsis." \
  --language en \
  --publisher "Publisher Name" \
  --series "Series Name" \
  --index 1
```

- `--title`: book name/title.
- `--authors`: separate multiple authors with `&`.
- `--tags`: comma-separated.
- `--comments`: description/synopsis (plain text or HTML).
- `ebook-meta` edits the file **in place**; keep a copy if you need the original.

### OPF round-trip (bulk / precise edits)

```bash
ebook-meta "book.epub" --to-opf "meta.opf"
# edit meta.opf
ebook-meta "book.epub" --from-opf "meta.opf"
```

### Set metadata during conversion

If you are already running `ebook-convert`, you can set metadata in the same command (this rewrites the book):

```bash
ebook-convert "input.epub" "output.epub" \
  --title "New Title" \
  --authors "Author One" \
  --tags "tag1,tag2" \
  --comments "Description" \
  --extra-css "./stylesheet.css" \
  --disable-font-rescaling \
  --minimum-line-height 0 \
  --filter-css "line-height" \
  --preserve-cover-aspect-ratio
```
