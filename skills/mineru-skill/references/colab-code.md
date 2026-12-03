# Converting in Google Colab

Use this when a document is long, when there are many files, or when the student wants to repeat the conversion themselves. It runs in a free Colab notebook opened in the phone's browser; nothing is installed on the phone.

What it does:
- **Cell 2** checks whether the PDF has selectable text. Plain text extraction only works on such "born-digital" PDFs; a scan returns almost nothing (the original treats under 200 characters of text as "not born-digital").
- **Cell 3** converts the PDF to Markdown offline with a light extraction library (fast, keeps headings, lists and simple tables; weak on formulas, complex tables and scans).
- **Cell 4** splits a large PDF into smaller files of N pages, so each part can be attached to the chat (or given to another tool) separately.
- **Cell 5** cuts the Markdown into heading-aware chunks (rules in the conversion-rules reference) and saves them as JSON.

After running, the student can paste the Markdown (or a part of it) back into the chat to have it checked against the original pages and cleaned up (formulas, tables, reading order).

The library used in cells 2 and 3 is licensed AGPL (free for personal and school use; check the licence before building a commercial product on it). These cells have not been run in this exact form, so read the first error carefully if one appears.

## Cell 1: install and upload

```python
%pip install -q pymupdf4llm pypdf

from google.colab import files
uploaded = files.upload()            # choose the PDF from the phone
PDF_PATH = next(iter(uploaded))      # file name of the first uploaded file
print("Uploaded:", PDF_PATH)
```

## Cell 2: born-digital check

```python
import pymupdf

def text_chars(path, stop_at=200):
    """Count extractable characters, stopping early once there are enough."""
    total = 0
    with pymupdf.open(path) as doc:
        print("Pages:", doc.page_count)
        for page in doc:
            total += len(page.get_text().strip())
            if total >= stop_at:
                break
    return total

chars = text_chars(PDF_PATH)
if chars >= 200:
    print("Born-digital: text can be extracted directly (cell 3).")
else:
    print("Little or no text found: this is probably a scan. Use image reading (OCR) instead,"
          " for example by attaching the pages to the chat in parts (cell 4).")
```

## Cell 3: convert to Markdown offline

```python
import pathlib
import pymupdf4llm

PAGES = None            # None = all pages; or e.g. list(range(0, 10)) for the first 10 (counted from 0)
SAVE_IMAGES = True      # also save the pictures as image files

out_dir = pathlib.Path("output") / pathlib.Path(PDF_PATH).stem
out_dir.mkdir(parents=True, exist_ok=True)
if SAVE_IMAGES:
    images = out_dir / "images"
    images.mkdir(exist_ok=True)
    markdown = pymupdf4llm.to_markdown(PDF_PATH, pages=PAGES, write_images=True, image_path=str(images))
else:
    markdown = pymupdf4llm.to_markdown(PDF_PATH, pages=PAGES)

md_path = out_dir / f"{pathlib.Path(PDF_PATH).stem}.md"
md_path.write_text(markdown, encoding="utf-8")
print(f"Saved {md_path} ({len(markdown):,} characters)")
print(markdown[:1500])  # preview: paste this back into the chat to have it checked
```

## Cell 4: split a large PDF into parts

```python
import pathlib
from pypdf import PdfReader, PdfWriter

PAGES_PER_PART = 20

def split_pdf(path, max_pages, out_dir="parts"):
    reader = PdfReader(path)
    total = len(reader.pages)
    if total <= max_pages:
        print(f"{total} pages: no split needed.")
        return [pathlib.Path(path)]
    out = pathlib.Path(out_dir)
    out.mkdir(parents=True, exist_ok=True)
    stem = pathlib.Path(path).stem
    parts = []
    for number, start in enumerate(range(0, total, max_pages), start=1):
        writer = PdfWriter()
        for page in range(start, min(start + max_pages, total)):
            writer.add_page(reader.pages[page])
        part = out / f"{stem}__part{number:03d}.pdf"
        with open(part, "wb") as handle:
            writer.write(handle)
        parts.append(part)
        print(f"{part.name}: pages {start + 1}-{min(start + max_pages, total)}")
    return parts

parts = split_pdf(PDF_PATH, PAGES_PER_PART)
# To download the parts to the phone:
# for p in parts: files.download(str(p))
```

When the converted parts are joined again, put a line with `---` between them and check that heading levels are consistent across the joins.

## Cell 5: heading-aware chunks

```python
import json
import re

HEADING = re.compile(r"^(#{1,6})\s+(.*)$")
FENCE = "`" * 3                     # start of a fenced code block

def slug(text):
    text = (text or "doc").strip().lower()
    text = re.sub(r"[^a-z0-9]+", "-", text).strip("-")
    return text or "doc"

def split_by_size(text, max_chars):
    """Split at blank lines; cut a single paragraph only if it alone is too long."""
    if len(text) <= max_chars:
        return [text]
    pieces, current = [], ""
    for para in text.split("\n\n"):
        if len(para) > max_chars:
            if current:
                pieces.append(current)
                current = ""
            pieces += [para[i:i + max_chars] for i in range(0, len(para), max_chars)]
        elif not current:
            current = para
        elif len(current) + len(para) + 2 <= max_chars:
            current = current + "\n\n" + para
        else:
            pieces.append(current)
            current = para
    if current:
        pieces.append(current)
    return pieces

def chunk_markdown(markdown, max_chars=2000, source=""):
    chunks, stack, buf = [], [], []
    base = slug(source)
    in_code = False

    def flush():
        text = "\n".join(buf).strip()
        buf.clear()
        if not text:
            return
        heading = " > ".join(title for _, title in stack)
        for piece in split_by_size(text, max_chars):
            index = len(chunks)
            chunks.append({"id": f"{base}-{index}", "index": index, "heading": heading,
                           "text": piece, "chars": len(piece), "source": source})

    for line in markdown.replace("\r\n", "\n").split("\n"):
        if line.strip().startswith(FENCE):
            in_code = not in_code          # '#' lines inside code are not headings
        match = None if in_code else HEADING.match(line.strip())
        if match:
            flush()                        # close the previous section under its own path
            level = len(match.group(1))
            while stack and stack[-1][0] >= level:
                stack.pop()
            stack.append((level, match.group(2)))
        buf.append(line)
    flush()
    return chunks

chunks = chunk_markdown(markdown, max_chars=2000, source=PDF_PATH)
print(len(chunks), "chunks")
for c in chunks[:5]:
    print(c["index"], "|", c["heading"], "|", c["chars"], "chars")
with open("chunks.json", "w", encoding="utf-8") as handle:
    json.dump(chunks, handle, ensure_ascii=False, indent=1)
# files.download("chunks.json")
```
