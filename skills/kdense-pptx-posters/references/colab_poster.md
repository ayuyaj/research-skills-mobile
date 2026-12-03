# Colab cells: check the manifest, audit images, build and inspect the PPTX

These cells run in Google Colab (open colab.research.google.com in the phone's browser, add a code cell, paste, run). They work on one folder, here called `poster`, that holds `poster.json` (the manifest) and the poster's PNG or JPEG images. Create the folder and upload files with the Files panel (folder icon), or mount Google Drive. Cells 2, 3 and 5 were tested on synthetic inputs; Cell 4 follows the original generator's python-pptx 1.0.2 calls but was not run for this version, so its output must pass Cell 5 and the manual checks before anyone relies on it.

Do not upload unpublished data, patient information or images you are not allowed to share to a cloud notebook without permission.

## Cell 1: install the exact versions

```python
%pip -q install "python-pptx==1.0.2" "Pillow==12.3.0" "lxml==6.1.3"
from pathlib import Path
base = Path("poster")
base.mkdir(exist_ok=True)
print(sorted(p.name for p in base.iterdir()))
```

If Colab says the session must restart (Pillow was already loaded), restart it and run the cells again from Cell 2; the install is kept. The generator expects exactly these versions.

## Cell 2: validate the manifest and get the content hash

```python
import json, re, math, hashlib, datetime
from pathlib import Path, PurePosixPath

TOP_KEYS = {"schema_version", "document", "canvas", "physical_output", "requirements",
            "quality", "palette", "sources", "assets", "elements", "approval"}
SOURCE_KINDS = {"author_content", "publication", "dataset", "asset_license",
                "conference_rule", "printer_rule", "institutional_rule", "other"}
TEXT_ROLES = {"title", "authors", "affiliation", "heading", "body", "caption", "reference",
              "acknowledgement", "contact", "qr_fallback", "other"}
BASES = {"heuristic", "source_specific", "conference_requirement", "printer_requirement"}
THRESHOLDS = {"normal_text": 4.5, "large_text": 3.0, "non_text": 3.0}
ID = re.compile(r"^[A-Za-z][A-Za-z0-9_.-]{0,63}$")
SHA = re.compile(r"^[0-9a-f]{64}$")
HEX = re.compile(r"^#[0-9A-Fa-f]{6}$")
LANG = re.compile(r"^[A-Za-z]{2,3}(-[A-Za-z0-9]{1,8})*$")
PLACEHOLDERS = (
    re.compile(r"\b(?:TODO|TBD|TBC|FIXME|LOREM\s+IPSUM|REPLACE(?:[_ -]?ME)?(?:[_ -][A-Z0-9]+)*|"
               r"PLACEHOLDER|INSERT[_ -]HERE|YOUR[_ -](?:TITLE|NAME|TEXT|URL))\b", re.I),
    re.compile(r"(?:<|\[)\s*(?:title|author|affiliation|content|citation|source|url|doi|path|value)\s*(?:>|\])", re.I),
)

def load_manifest(path):
    """Read JSON, refusing duplicate keys and NaN/Infinity."""
    def no_duplicates(pairs):
        keys = [k for k, _ in pairs]
        dupes = sorted({k for k in keys if keys.count(k) > 1})
        if dupes:
            raise ValueError(f"duplicate JSON keys: {dupes}")
        return dict(pairs)
    def no_constants(name):
        raise ValueError(f"non-finite number {name} is not allowed")
    text = Path(path).read_text(encoding="utf-8")
    return json.loads(text, object_pairs_hook=no_duplicates, parse_constant=no_constants)

def content_hash(m):
    """SHA-256 of canonical sorted UTF-8 JSON of everything except 'approval'."""
    body = {k: v for k, v in m.items() if k != "approval"}
    payload = json.dumps(body, ensure_ascii=False, allow_nan=False, sort_keys=True, separators=(",", ":"))
    return hashlib.sha256(payload.encode("utf-8")).hexdigest()

def sha256_file(path):
    h = hashlib.sha256()
    with open(path, "rb") as f:
        for block in iter(lambda: f.read(1 << 20), b""):
            h.update(block)
    return h.hexdigest()

def luminance(hex_color):
    def lin(c):
        c = c / 255
        return c / 12.92 if c <= 0.04045 else ((c + 0.055) / 1.055) ** 2.4
    r, g, b = (lin(int(hex_color[i:i + 2], 16)) for i in (1, 3, 5))
    return 0.2126 * r + 0.7152 * g + 0.0722 * b

def contrast(fg, bg):
    a, b = sorted((luminance(fg), luminance(bg)), reverse=True)
    return (a + 0.05) / (b + 0.05)

def lightness(hex_color):
    """CIE L* (0 black to 100 white): a rough grayscale-separation screen."""
    y = luminance(hex_color)
    return 116 * y ** (1 / 3) - 16 if y > 0.008856 else 903.3 * y

def validate_manifest(m, base_dir=".", require_approval=True, check_files=True):
    """Return (errors, info). Every rule mirrors the strict manifest 2.0 checks."""
    E = []
    def num(v, where, lo, hi):
        if isinstance(v, bool) or not isinstance(v, (int, float)) or not math.isfinite(v):
            E.append(f"{where} must be a number"); return None
        if not lo <= v <= hi:
            E.append(f"{where} must be between {lo} and {hi}, got {v}"); return None
        return float(v)
    def text(v, where, hi=2000, empty_ok=False):
        if not isinstance(v, str) or (not empty_ok and not v.strip()) or len(v) > hi:
            E.append(f"{where} must be a non-empty string of at most {hi} characters"); return None
        return v
    def ident(v, where):
        if not isinstance(v, str) or not ID.match(v):
            E.append(f"{where} must be an ID starting with a letter (letters, digits, _ . -)"); return None
        return v
    def keys(obj, where, required):
        if not isinstance(obj, dict):
            E.append(f"{where} must be an object"); return False
        extra, missing = set(obj) - required, required - set(obj)
        if extra: E.append(f"{where} has unknown keys {sorted(extra)}")
        if missing: E.append(f"{where} is missing keys {sorted(missing)}")
        return not missing
    def walk(item, path):
        if isinstance(item, str):
            if any(p.search(item) for p in PLACEHOLDERS):
                E.append(f"placeholder content at {path}: {item[:60]!r}")
        elif isinstance(item, list):
            for i, child in enumerate(item): walk(child, f"{path}[{i}]")
        elif isinstance(item, dict):
            for k, child in item.items(): walk(child, f"{path}.{k}")

    if not keys(m, "manifest", TOP_KEYS):
        return E, {}
    if m["schema_version"] != "2.0":
        E.append("schema_version must be '2.0'")
    walk(m, "manifest")
    used = set()

    d = m["document"]
    if keys(d, "document", {"id", "title", "subject", "language", "authors", "source_ids"}):
        ident(d["id"], "document.id"); text(d["title"], "document.title", 255)
        text(d["subject"], "document.subject", 255)
        if not isinstance(d["language"], str) or not LANG.match(d["language"]):
            E.append("document.language must be a BCP 47 tag such as en-GB")
        if not isinstance(d["authors"], list) or not d["authors"] or not all(isinstance(a, str) and a.strip() for a in d["authors"]):
            E.append("document.authors must be a non-empty list of names")
        elif len("; ".join(d["authors"])) > 255:
            E.append("document.authors joined by '; ' exceed 255 characters (never shorten silently)")
        if not isinstance(d["source_ids"], list) or not d["source_ids"]:
            E.append("document.source_ids must list at least one source")
        else:
            used |= set(d["source_ids"])

    c = m["canvas"]; cw = ch = None
    if keys(c, "canvas", {"width_in", "height_in", "background_color"}):
        cw = num(c["width_in"], "canvas.width_in", 1, 56)
        ch = num(c["height_in"], "canvas.height_in", 1, 56)
        if not isinstance(c["background_color"], str) or not HEX.match(c["background_color"]):
            E.append("canvas.background_color must be #RRGGBB")

    p = m["physical_output"]; tw = th = bleed = margin = None; orientation = None
    if keys(p, "physical_output", {"trim_width_in", "trim_height_in", "bleed_in", "safe_margin_in", "orientation"}):
        tw = num(p["trim_width_in"], "physical_output.trim_width_in", 1, 200)
        th = num(p["trim_height_in"], "physical_output.trim_height_in", 1, 200)
        bleed = num(p["bleed_in"], "physical_output.bleed_in", 0, 2)
        margin = num(p["safe_margin_in"], "physical_output.safe_margin_in", 0, 10)
        if None not in (tw, th):
            orientation = "square" if abs(tw - th) <= 1e-6 else ("landscape" if tw > th else "portrait")
            if p["orientation"] != orientation:
                E.append(f"physical_output.orientation should be {orientation!r} for these trim dimensions")
            if margin is not None and 2 * margin >= min(tw, th):
                E.append("physical_output.safe_margin_in consumes the trim area")

    scale = None
    if None not in (cw, ch, tw, th, bleed):
        aw, ah = tw + 2 * bleed, th + 2 * bleed
        sx, sy = aw / cw, ah / ch
        if abs(sx - sy) > max(1e-6, sx * 0.001):
            E.append(f"canvas and artboard ({aw:.3f} x {ah:.3f} in) have different aspect ratios; "
                     f"scale_x {sx:.4f} differs from scale_y {sy:.4f}")
        else:
            scale = (sx + sy) / 2

    sources = {}
    if not isinstance(m["sources"], list) or not 1 <= len(m["sources"]) <= 500:
        E.append("sources must list 1 to 500 records")
    else:
        for i, s in enumerate(m["sources"]):
            w = f"sources[{i}]"
            if not keys(s, w, {"id", "kind", "citation", "locator", "author_verified"}): continue
            sid = ident(s["id"], f"{w}.id")
            if sid in sources: E.append(f"duplicate source id {sid}")
            if s["kind"] not in SOURCE_KINDS: E.append(f"{w}.kind must be one of {sorted(SOURCE_KINDS)}")
            text(s["citation"], f"{w}.citation"); text(s["locator"], f"{w}.locator")
            if s["author_verified"] is not True: E.append(f"{w}.author_verified must be true (a person checked it)")
            if sid: sources[sid] = s

    r = m["requirements"]; conf_id = printer_id = None; color_mode = None; delivery = None
    if keys(r, "requirements", {"conference", "printer"}):
        cf = r["conference"]
        if keys(cf, "requirements.conference", {"confirmed", "source_id", "max_width_in", "max_height_in",
                                                "orientation", "required_delivery_format", "notes"}):
            if cf["confirmed"] is not True: E.append("requirements.conference.confirmed must be true")
            conf_id = ident(cf["source_id"], "requirements.conference.source_id")
            mw = num(cf["max_width_in"], "requirements.conference.max_width_in", 1, 200)
            mh = num(cf["max_height_in"], "requirements.conference.max_height_in", 1, 200)
            if cf["orientation"] not in {"portrait", "landscape", "square", "either"}:
                E.append("requirements.conference.orientation must be portrait, landscape, square or either")
            elif orientation and cf["orientation"] != "either" and cf["orientation"] != orientation:
                E.append("trim orientation breaks the conference rule")
            if None not in (mw, mh, tw, th) and (tw > mw + 1e-6 or th > mh + 1e-6):
                E.append("trim size exceeds the conference maximum")
            delivery = cf["required_delivery_format"]
            if delivery not in {"PDF", "PPTX", "PDF_AND_PPTX", "OTHER"}:
                E.append("requirements.conference.required_delivery_format must be PDF, PPTX, PDF_AND_PPTX or OTHER")
            text(cf["notes"], "requirements.conference.notes", empty_ok=True)
        pr = r["printer"]
        if keys(pr, "requirements.printer", {"confirmed", "source_id", "trim_width_in", "trim_height_in", "bleed_in",
                                             "safe_margin_in", "accepted_color_mode", "scaling_allowed", "notes"}):
            if pr["confirmed"] is not True: E.append("requirements.printer.confirmed must be true")
            printer_id = ident(pr["source_id"], "requirements.printer.source_id")
            for key, actual, hi in (("trim_width_in", tw, 200), ("trim_height_in", th, 200), ("bleed_in", bleed, 2), ("safe_margin_in", margin, 10)):
                want = num(pr[key], f"requirements.printer.{key}", 0 if key in ("bleed_in", "safe_margin_in") else 1, hi)
                if None not in (want, actual) and abs(want - actual) > 1e-6:
                    E.append(f"physical_output does not match the printer's {key}")
            color_mode = pr["accepted_color_mode"]
            if color_mode not in {"RGB", "CMYK", "PRINTER_MANAGED"}:
                E.append("requirements.printer.accepted_color_mode must be RGB, CMYK or PRINTER_MANAGED")
            if not isinstance(pr["scaling_allowed"], bool):
                E.append("requirements.printer.scaling_allowed must be true or false")
            elif scale is not None and not pr["scaling_allowed"] and abs(scale - 1) > 1e-6:
                E.append("the printer forbids scaling but canvas and artboard differ (scale must be 1)")
            text(pr["notes"], "requirements.printer.notes", empty_ok=True)
    used |= {x for x in (conf_id, printer_id) if x}

    q = m["quality"]; min_font = min_dpi = None
    if keys(q, "quality", {"minimum_font_pt_final", "font_guidance_basis", "font_guidance_source_id",
                           "minimum_raster_dpi_final", "raster_dpi_basis", "raster_dpi_source_id"}):
        min_font = num(q["minimum_font_pt_final"], "quality.minimum_font_pt_final", 1, 200)
        min_dpi = num(q["minimum_raster_dpi_final"], "quality.minimum_raster_dpi_final", 1, 2400)
        for prefix in ("font_guidance", "raster_dpi"):
            basis, sid = q[f"{prefix}_basis"], q[f"{prefix}_source_id"]
            if basis not in BASES:
                E.append(f"quality.{prefix}_basis must be one of {sorted(BASES)}")
            elif basis == "heuristic" and sid is not None:
                E.append(f"quality.{prefix}_source_id must be null for a heuristic")
            elif basis != "heuristic":
                if sid is None:
                    E.append(f"quality.{prefix}_source_id is required for basis {basis}")
                else:
                    used.add(sid)
                    want = {"conference_requirement": "conference_rule", "printer_requirement": "printer_rule"}.get(basis)
                    if want and sources.get(sid, {}).get("kind") != want:
                        E.append(f"quality.{prefix}_source_id must point to a {want} source")

    pal = m["palette"]; colors = {}; pairs = {}
    if keys(pal, "palette", {"colors", "contrast_pairs", "data_series_redundant_encoding"}):
        if not isinstance(pal["colors"], dict) or not 2 <= len(pal["colors"]) <= 64:
            E.append("palette.colors must hold 2 to 64 named colours")
        else:
            for cid, val in pal["colors"].items():
                if ident(cid, f"palette.colors.{cid}") and isinstance(val, str) and HEX.match(val):
                    colors[cid] = val.upper()
                else:
                    E.append(f"palette.colors.{cid} must be #RRGGBB")
        for i, pair in enumerate(pal["contrast_pairs"] if isinstance(pal["contrast_pairs"], list) else []):
            w = f"palette.contrast_pairs[{i}]"
            if not keys(pair, w, {"id", "foreground_color_id", "background_color_id", "usage"}): continue
            pid = ident(pair["id"], f"{w}.id")
            if pid in pairs: E.append(f"duplicate contrast pair id {pid}")
            fg, bg = colors.get(pair["foreground_color_id"]), colors.get(pair["background_color_id"])
            if fg is None or bg is None:
                E.append(f"{w} names an unknown colour"); continue
            if pair["usage"] not in THRESHOLDS:
                E.append(f"{w}.usage must be normal_text, large_text or non_text"); continue
            ratio = contrast(fg, bg)
            if ratio + 1e-9 < THRESHOLDS[pair["usage"]]:
                E.append(f"{w} contrast {ratio:.2f}:1 is below {THRESHOLDS[pair['usage']]}:1 for {pair['usage']}")
            if pid: pairs[pid] = pair
        if not pairs: E.append("palette.contrast_pairs must declare at least one valid pair")
        if pal["data_series_redundant_encoding"] is not True:
            E.append("palette.data_series_redundant_encoding must be true (colour is never the only cue)")

    assets = {}; asset_paths = {}; seen_paths = set()
    if not isinstance(m["assets"], list) or len(m["assets"]) > 100:
        E.append("assets must be a list of at most 100 records")
    else:
        for i, a in enumerate(m["assets"]):
            w = f"assets[{i}]"
            if not keys(a, w, {"id", "path", "role", "sha256", "source_id", "license", "provenance",
                               "alt_text", "author_approved", "qr_target"}): continue
            aid = ident(a["id"], f"{w}.id")
            if aid in assets: E.append(f"duplicate asset id {aid}")
            path = a["path"]
            parts = PurePosixPath(path).parts if isinstance(path, str) else ()
            if (not isinstance(path, str) or not re.match(r"^[^:/\\][^:\\]*$", path) or ".." in parts
                    or PurePosixPath(path).suffix.lower() not in {".png", ".jpg", ".jpeg"}):
                E.append(f"{w}.path must be a relative local .png/.jpg path inside the project folder")
            elif path in seen_paths:
                E.append(f"{w}.path repeats another asset (use one record per file)")
            seen_paths.add(path)
            if a["role"] not in {"figure", "logo", "qr_code"}: E.append(f"{w}.role must be figure, logo or qr_code")
            if not isinstance(a["sha256"], str) or not SHA.match(a["sha256"]): E.append(f"{w}.sha256 must be 64 lowercase hex characters")
            sid = ident(a["source_id"], f"{w}.source_id")
            if sid: used.add(sid)
            text(a["license"], f"{w}.license", 500); text(a["provenance"], f"{w}.provenance")
            text(a["alt_text"], f"{w}.alt_text", 1000)
            if a["author_approved"] is not True: E.append(f"{w}.author_approved must be true")
            if a["role"] == "qr_code":
                t = a["qr_target"]
                host = t[len("https://"):].split("/", 1)[0] if isinstance(t, str) else ""
                if not isinstance(t, str) or not t.startswith("https://") or not host or "@" in host or any(ch.isspace() for ch in t):
                    E.append(f"{w}.qr_target must be an absolute https:// URL without credentials or spaces")
            elif a["qr_target"] is not None:
                E.append(f"{w}.qr_target must be null for non-QR assets")
            if check_files and isinstance(path, str) and f"{w}.path" not in " ".join(E):
                full = Path(base_dir) / path
                if not full.is_file() or full.is_symlink():
                    E.append(f"{w}: file {path} not found (or is a link)")
                elif full.stat().st_size > 128 * 1024 * 1024:
                    E.append(f"{w}: file {path} is larger than 128 MiB")
                elif sha256_file(full) != a["sha256"]:
                    E.append(f"{w}: SHA-256 of {path} does not match (file changed: re-hash and re-approve)")
                else:
                    asset_paths[aid] = full
            if aid: assets[aid] = a

    elements = {}; orders = []; title_hits = 0; used_assets = set(); el_list = m["elements"]
    common = {"id", "type", "reading_order", "x_in", "y_in", "width_in", "height_in", "source_ids", "author_approved", "allow_in_bleed"}
    text_keys = common | {"role", "text", "font_size_pt_design", "font_face", "bold", "align", "vertical_align",
                          "contrast_pair_id", "line_color_id", "line_width_pt", "margin_in"}
    image_keys = common | {"asset_id", "fit", "fallback_text_element_id", "long_description_element_id"}
    inset = (bleed + margin) / scale if None not in (bleed, margin, scale) else None
    if not isinstance(el_list, list) or not 1 <= len(el_list) <= 250:
        E.append("elements must list 1 to 250 items"); el_list = []
    for i, e in enumerate(el_list):
        w = f"elements[{i}]"
        if not isinstance(e, dict) or e.get("type") not in {"text", "image"}:
            E.append(f"{w}.type must be text or image"); continue
        if not keys(e, w, text_keys if e["type"] == "text" else image_keys): continue
        eid = ident(e["id"], f"{w}.id")
        if eid in elements: E.append(f"duplicate element id {eid}")
        w = f"element {eid!r}"
        orders.append(e["reading_order"])
        x = num(e["x_in"], f"{w}.x_in", 0, 56); y = num(e["y_in"], f"{w}.y_in", 0, 56)
        bw = num(e["width_in"], f"{w}.width_in", 0.01, 56); bh = num(e["height_in"], f"{w}.height_in", 0.01, 56)
        if None not in (x, y, bw, bh, cw, ch):
            if x + bw > cw + 1e-6 or y + bh > ch + 1e-6:
                E.append(f"{w} extends beyond the canvas")
            if e["allow_in_bleed"] is not True and inset is not None and (
                    x < inset - 1e-6 or y < inset - 1e-6 or x + bw > cw - inset + 1e-6 or y + bh > ch - inset + 1e-6):
                E.append(f"{w} crosses the safe margin (canvas inset {inset:.3f} in)")
        if not isinstance(e["source_ids"], list) or not e["source_ids"]:
            E.append(f"{w}.source_ids must list at least one source")
        else:
            used |= set(e["source_ids"])
        if e["author_approved"] is not True: E.append(f"{w}.author_approved must be true")
        if not isinstance(e["allow_in_bleed"], bool): E.append(f"{w}.allow_in_bleed must be true or false")
        if e["type"] == "text":
            if e["allow_in_bleed"] is True: E.append(f"{w}: text must never sit in the bleed")
            if e["role"] not in TEXT_ROLES: E.append(f"{w}.role must be one of {sorted(TEXT_ROLES)}")
            text(e["text"], f"{w}.text", 20000)
            if e["role"] == "title" and e["text"] == (d.get("title") if isinstance(d, dict) else None): title_hits += 1
            elif e["role"] == "title": E.append(f"{w} has role title but does not match document.title exactly")
            size = num(e["font_size_pt_design"], f"{w}.font_size_pt_design", 1, 500)
            final = size * scale if None not in (size, scale) else None
            if None not in (final, min_font) and final + 1e-6 < min_font:
                E.append(f"{w} final font {final:.1f} pt is below the {min_font} pt minimum")
            text(e["font_face"], f"{w}.font_face", 100)
            if not isinstance(e["bold"], bool): E.append(f"{w}.bold must be true or false")
            if e["align"] not in {"left", "center", "right"}: E.append(f"{w}.align must be left, center or right")
            if e["vertical_align"] not in {"top", "middle", "bottom"}: E.append(f"{w}.vertical_align must be top, middle or bottom")
            pair = pairs.get(e["contrast_pair_id"])
            if pair is None:
                E.append(f"{w} uses unknown contrast pair {e['contrast_pair_id']!r}")
            elif pair["usage"] == "non_text":
                E.append(f"{w} must use a text contrast pair")
            elif pair["usage"] == "large_text" and final is not None and not (final >= 18 or (e["bold"] is True and final >= 14)):
                E.append(f"{w} uses a large_text pair but is under 18 pt final (or 14 pt bold)")
            if e["line_color_id"] is not None and e["line_color_id"] not in colors:
                E.append(f"{w} uses unknown line colour")
            lw = num(e["line_width_pt"], f"{w}.line_width_pt", 0, 72)
            if e["line_color_id"] is None and lw not in (None, 0.0):
                E.append(f"{w}.line_width_pt must be 0 when line_color_id is null")
            mg = num(e["margin_in"], f"{w}.margin_in", 0, 5)
            if None not in (mg, bw, bh) and 2 * mg >= min(bw, bh):
                E.append(f"{w}.margin_in consumes the text box")
        else:
            a = assets.get(e["asset_id"])
            if a is None:
                E.append(f"{w} uses unknown asset {e['asset_id']!r}")
            else:
                used_assets.add(e["asset_id"])
                if isinstance(e["source_ids"], list) and a["source_id"] not in e["source_ids"]:
                    E.append(f"{w}.source_ids must include the asset's source_id {a['source_id']!r}")
                if a["role"] == "qr_code":
                    if None not in (bw, bh) and abs(bw - bh) > 1e-6: E.append(f"{w}: a QR box must be square")
                    if e["fallback_text_element_id"] is None: E.append(f"{w} needs fallback_text_element_id")
                    if e["long_description_element_id"] is not None: E.append(f"{w}: QR images use the fallback text, not a long description")
                elif e["fallback_text_element_id"] is not None:
                    E.append(f"{w}.fallback_text_element_id must be null for non-QR images")
            if e["fit"] != "contain": E.append(f"{w}.fit must be 'contain'")
        if eid: elements[eid] = e

    boxes = [(k, [float(v[f]) for f in ("x_in", "y_in", "width_in", "height_in")]) for k, v in elements.items()
             if all(isinstance(v[f], (int, float)) and not isinstance(v[f], bool) for f in ("x_in", "y_in", "width_in", "height_in"))]
    for i, (k1, b1) in enumerate(boxes):
        for k2, b2 in boxes[i + 1:]:
            if min(b1[0] + b1[2], b2[0] + b2[2]) - max(b1[0], b2[0]) > 1e-6 and min(b1[1] + b1[3], b2[1] + b2[3]) - max(b1[1], b2[1]) > 1e-6:
                E.append(f"elements {k1!r} and {k2!r} overlap")
    if orders != list(range(1, len(orders) + 1)):
        E.append("reading_order must run 1, 2, 3 ... with no gaps, in the order the elements are listed")
    if title_hits != 1:
        E.append("exactly one text element with role 'title' must match document.title verbatim")
    elif el_list and el_list[0].get("role") != "title":
        E.append("the title element must be first (reading_order 1): it becomes the native slide title")
    for eid, e in elements.items():
        if e["type"] != "image" or e["asset_id"] not in assets: continue
        a = assets[e["asset_id"]]
        ld = e["long_description_element_id"]
        if ld is not None:
            t = elements.get(ld)
            if t is None or t["type"] != "text" or t["role"] not in {"body", "caption", "other"}:
                E.append(f"long description of {eid!r} must be a body, caption or other text element")
            elif t["reading_order"] <= e["reading_order"]:
                E.append(f"long description of {eid!r} must come after the image in reading order")
            elif not set(e["source_ids"]) <= set(t["source_ids"]):
                E.append(f"long description of {eid!r} must cite every source the image cites")
        if a["role"] == "qr_code" and e["fallback_text_element_id"] is not None:
            t = elements.get(e["fallback_text_element_id"])
            if t is None or t["type"] != "text" or t["role"] != "qr_fallback":
                E.append(f"QR {eid!r} needs a visible text element with role 'qr_fallback'")
            elif isinstance(a["qr_target"], str) and a["qr_target"] not in t["text"]:
                E.append(f"QR fallback for {eid!r} must contain the exact URL {a['qr_target']}")
    unused_assets = sorted(set(assets) - used_assets)
    if unused_assets: E.append(f"unused assets: {unused_assets}")
    unknown = sorted(s for s in used - set(sources) if isinstance(s, str))
    if unknown: E.append(f"unknown source ids: {unknown}")
    unused_sources = sorted(set(sources) - used)
    if unused_sources: E.append(f"unused source records: {unused_sources}")
    for sid, kind in ((conf_id, "conference_rule"), (printer_id, "printer_rule")):
        if sid in sources and sources[sid]["kind"] != kind:
            E.append(f"source {sid!r} must have kind {kind}")

    digest = content_hash(m)
    ap = m["approval"]
    if keys(ap, "approval", {"status", "approved_by", "approved_at", "content_sha256"}):
        if ap["status"] not in {"draft", "approved"}:
            E.append("approval.status must be draft or approved")
        elif ap["status"] == "approved":
            text(ap["approved_by"], "approval.approved_by", 200)
            try:
                when = datetime.datetime.fromisoformat(str(ap["approved_at"]).replace("Z", "+00:00"))
                if when.tzinfo is None: raise ValueError
            except ValueError:
                E.append("approval.approved_at must be ISO 8601 with a UTC offset, e.g. 2026-03-01T14:05:00+00:00")
            if ap["content_sha256"] != digest:
                E.append("approval.content_sha256 does not match the current content: approval must be renewed")
        else:
            if any(ap[k] is not None for k in ("approved_by", "approved_at", "content_sha256")):
                E.append("approved_by, approved_at and content_sha256 must be null while status is draft")
            if require_approval:
                E.append("approval.status must be 'approved' before generating")

    info = {"content_sha256": digest, "print_scale": scale, "safe_inset_canvas_in": inset,
            "artboard_in": (tw + 2 * bleed, th + 2 * bleed) if None not in (tw, th, bleed) else None,
            "color_mode": color_mode, "delivery": delivery, "asset_paths": asset_paths}
    return E, info

def show(errors, info):
    print("PASS" if not errors else f"FAIL: {len(errors)} problem(s)")
    for e in errors:
        print(" -", e)
    print("content hash:", info.get("content_sha256"))
    if info.get("print_scale"):
        print(f"print scale {info['print_scale']:.4f} ({info['print_scale'] * 100:.1f}%), "
              f"safe inset on canvas {info['safe_inset_canvas_in']:.3f} in")
```

Use it in three steps:

```python
# 1. Hash every image, then copy each value into its asset's "sha256" field.
for f in sorted(base.glob("*")):
    if f.suffix.lower() in {".png", ".jpg", ".jpeg"}:
        print(f.name, sha256_file(f))

# 2. Draft check: every rule except approval. Fix problems until it says PASS.
m = load_manifest(base / "poster.json")
errors, info = validate_manifest(m, base, require_approval=False)
show(errors, info)

# 3. After the approver has read the exact manifest and agreed to the printed hash,
#    fill "approval" (status "approved", approved_by, approved_at with offset, content_sha256) and re-check:
m = load_manifest(base / "poster.json")
errors, info = validate_manifest(m, base)
show(errors, info)
```

The hash covers everything except `approval`. Any later edit (a word, a coordinate, a colour, an image) changes it, and the check then fails until the content is approved again. The draft check also refuses placeholders (TODO, TBD, REPLACE_ME, Lorem ipsum, bracketed fields such as `[author]`), unverified sources, unapproved elements, unused or unknown source IDs, overlapping boxes, text outside the safe area, low final font size and failing contrast pairs.

## Cell 3: palette, images and export plan

```python
from PIL import Image

def palette_check(m):
    colors = {k: v.upper() for k, v in m["palette"]["colors"].items()}
    for pair in m["palette"]["contrast_pairs"]:
        fg, bg = colors[pair["foreground_color_id"]], colors[pair["background_color_id"]]
        ratio = contrast(fg, bg)
        need = THRESHOLDS[pair["usage"]]
        gap = abs(lightness(fg) - lightness(bg))
        print(f"{pair['id']:<24} {fg} on {bg}  {ratio:5.2f}:1  needs {need}:1  "
              f"{'ok' if ratio + 1e-9 >= need else 'TOO LOW'}  grayscale L* gap {gap:4.1f}")
    print("Ratios use WCAG 2.2 sRGB maths as a design target; print proofs decide the real result.")

def image_inventory(m, base_dir=".", scale=1.0):
    """Effective DPI = pixels / final placed inches (contain fit x print scale)."""
    problems = []
    min_dpi = float(m["quality"]["minimum_raster_dpi_final"])
    assets = {a["id"]: a for a in m["assets"]}
    for e in m["elements"]:
        if e["type"] != "image": continue
        a = assets[e["asset_id"]]
        path = Path(base_dir) / a["path"]
        with Image.open(path) as im:
            im.verify()                                    # refuses truncated or corrupt files
        with Image.open(path) as im:
            fmt, mode, (wpx, hpx) = im.format, im.mode, im.size
            frames = getattr(im, "n_frames", 1)
            im.load()
            exif = len(im.getexif())
            markers = ("comment", "description", "exif", "iptc", "photoshop", "software", "xmp", "xml")
            meta = sorted({k for k in map(str, im.info) if any(x in k.lower() for x in markers)} | set(map(str, getattr(im, "text", {}))))
            icc = bool(im.info.get("icc_profile"))
        if frames != 1: problems.append(f"{a['id']}: animated or multi-frame images are not allowed")
        if fmt not in {"PNG", "JPEG"}: problems.append(f"{a['id']}: format {fmt} is not PNG or JPEG")
        if mode not in {"RGB", "RGBA", "L", "LA"}: problems.append(f"{a['id']}: mode {mode} needs conversion and review")
        if exif or meta: problems.append(f"{a['id']}: hidden metadata (EXIF entries {exif}, other {meta}); strip it, re-hash, re-approve")
        fit = min(e["width_in"] / wpx, e["height_in"] / hpx)
        final_w, final_h = wpx * fit * scale, hpx * fit * scale
        dpi = min(wpx / final_w, hpx / final_h)
        ok = dpi + 1e-6 >= min_dpi
        print(f"{e['id']:<16} {wpx}x{hpx}px  placed {final_w:.2f}x{final_h:.2f} in final  "
              f"effective {dpi:.0f} DPI  {'ok' if ok else 'TOO LOW'}  ICC profile: {icc}")
        if not ok: problems.append(f"{e['id']}: {dpi:.0f} DPI is below the {min_dpi:.0f} DPI final-output threshold")
        if a["role"] == "qr_code": print("   test this QR code on the final proof with several phones")
    print("PASS" if not problems else "FAIL"); [print(" -", p) for p in problems]
    return problems

def strip_metadata(src, dst_png):
    """Save only the pixels as a new PNG (no EXIF, XMP, text chunks or ICC profile).
    Check the colours afterwards, then hash the new file and get it re-approved."""
    with Image.open(src) as im:
        im.load()
        if im.mode not in {"RGB", "RGBA", "L", "LA"}:
            im = im.convert("RGBA" if "A" in im.getbands() or im.mode == "P" else "RGB")
        Image.frombytes(im.mode, im.size, im.tobytes()).save(dst_png, format="PNG")
    return sha256_file(dst_png)

def export_plan(m, info):
    c, p, pr = m["canvas"], m["physical_output"], m["requirements"]["printer"]
    s = info["print_scale"]; aw, ah = info["artboard_in"]
    print(f"PowerPoint canvas  {c['width_in']} x {c['height_in']} in = {c['width_in'] * 72:.0f} x {c['height_in'] * 72:.0f} pt")
    print(f"Final artboard     {aw:.3f} x {ah:.3f} in = {aw * 72:.0f} x {ah * 72:.0f} pt (trim + 2 x {p['bleed_in']} in bleed)")
    print(f"Uniform scale      {s:.4f} ({s * 100:.1f}%)   safe margin {p['safe_margin_in']} in inside trim")
    blockers, actions = [], []
    if info["color_mode"] == "CMYK":
        blockers.append("Printer requires CMYK: PowerPoint authors in RGB. Get the printer's conversion/profile and an approved proof before calling the file print-ready.")
    elif info["color_mode"] == "PRINTER_MANAGED":
        actions.append("Printer converts colour: obtain its profile/process and approve a proof.")
    else:
        actions.append("Printer accepts RGB: approve a colour proof.")
    if info["delivery"] == "OTHER":
        blockers.append("The conference wants a format other than PDF/PPTX: review the delivery rule by hand.")
    if abs(s - 1) > 1e-6:
        actions.append("Canvas is scaled: confirm whether the printer scales the PDF or needs a full-size PDF, and check that derivative again.")
    else:
        actions.append("Output at 100% with no fit-to-page rescaling.")
    if float(p["bleed_in"]) > 0:
        actions.append("The slide maps to the artboard including bleed; confirm trim and crop handling with the printer.")
    fonts = sorted({e["font_face"] for e in m["elements"] if e["type"] == "text"})
    actions.append(f"Fonts requested (not embedded by the generator): {', '.join(fonts)}. Check they are installed and licensed where the PDF is made.")
    print("READY for manual export" if not blockers else "BLOCKED")
    for b in blockers: print(" BLOCKER:", b)
    for a in actions: print(" -", a)
```

```python
palette_check(m)
problems = image_inventory(m, base, scale=info["print_scale"])
export_plan(m, info)
```

`image_inventory` reports effective DPI at the final printed size (pixels divided by final placed inches after contain fitting and scaling, never the DPI number stored in the file) and refuses images with EXIF, XMP, comments or text chunks, which can leak location, software or personal details. To clean one, run `strip_metadata(base / "photo.jpg", base / "photo_clean.png")`, look at the result, point the asset at the new file, update its hash and get it approved again. That function also drops any colour profile, so check the colours.

## Cell 4: generate the PPTX

```python
from lxml import etree
from pptx import Presentation
from pptx.dml.color import RGBColor
from pptx.enum.text import MSO_ANCHOR, MSO_AUTO_SIZE, PP_ALIGN
from pptx.oxml.ns import qn
from pptx.util import Inches, Pt
import zipfile

def _rgb(h):
    return RGBColor(int(h[1:3], 16), int(h[3:5], 16), int(h[5:7], 16))

def strip_printer_settings(src, dst):
    """Copy the package without python-pptx's default printer-settings binary."""
    parser = etree.XMLParser(resolve_entities=False, no_network=True)
    with zipfile.ZipFile(src) as zin, zipfile.ZipFile(dst, "w", zipfile.ZIP_DEFLATED) as zout:
        for info in zin.infolist():
            name = info.filename
            if name.startswith("ppt/printerSettings/"):
                continue
            data = zin.read(name)
            if name == "[Content_Types].xml" or name.endswith(".rels"):
                root = etree.fromstring(data, parser)
                for node in list(root):
                    if node.get("ContentType", "").endswith(".printerSettings") or node.get("Type", "").endswith("/printerSettings"):
                        root.remove(node)
                data = etree.tostring(root, xml_declaration=True, encoding="UTF-8", standalone=True)
            zout.writestr(name, data)

def build_poster(m, info, out_path):
    out = Path(out_path)
    if out.suffix.lower() != ".pptx": raise ValueError("output must end in .pptx")
    if out.exists(): raise FileExistsError(f"{out} exists: choose a new name (files are never overwritten)")
    prs = Presentation()                                   # new blank presentation; no template loaded
    prs.slide_width = Inches(m["canvas"]["width_in"])
    prs.slide_height = Inches(m["canvas"]["height_in"])
    slide = prs.slides.add_slide(prs.slide_layouts[5])     # built-in "Title Only" layout
    title_ph = slide.shapes.title
    slide.background.fill.solid()
    slide.background.fill.fore_color.rgb = _rgb(m["canvas"]["background_color"])
    doc = m["document"]
    core = prs.core_properties
    core.title, core.subject, core.author, core.language = doc["title"], doc["subject"], "; ".join(doc["authors"]), doc["language"]
    when = datetime.datetime.fromisoformat(m["approval"]["approved_at"].replace("Z", "+00:00"))
    core.created = core.modified = when.astimezone(datetime.timezone.utc).replace(tzinfo=None)
    colors = {k: v.upper() for k, v in m["palette"]["colors"].items()}
    pairs = {p["id"]: p for p in m["palette"]["contrast_pairs"]}
    assets = {a["id"]: a for a in m["assets"]}
    for e in m["elements"]:
        name = f"R{e['reading_order']:03d}_{'TEXT' if e['type'] == 'text' else 'IMAGE'}_{e['id']}"
        x, y, w, h = (float(e[k]) for k in ("x_in", "y_in", "width_in", "height_in"))
        if e["type"] == "text":
            if e["role"] == "title":
                shape = title_ph
                shape.left, shape.top, shape.width, shape.height = Inches(x), Inches(y), Inches(w), Inches(h)
            else:
                shape = slide.shapes.add_textbox(Inches(x), Inches(y), Inches(w), Inches(h))
            shape.name = name
            tf = shape.text_frame
            tf.clear()
            tf.text = e["text"]
            tf.word_wrap = True
            tf.auto_size = MSO_AUTO_SIZE.NONE             # never shrink text silently
            tf.margin_left = tf.margin_right = tf.margin_top = tf.margin_bottom = Inches(e["margin_in"])
            tf.vertical_anchor = {"top": MSO_ANCHOR.TOP, "middle": MSO_ANCHOR.MIDDLE, "bottom": MSO_ANCHOR.BOTTOM}[e["vertical_align"]]
            pair = pairs[e["contrast_pair_id"]]
            shape.fill.solid()
            shape.fill.fore_color.rgb = _rgb(colors[pair["background_color_id"]])
            if e["line_color_id"] is None:
                shape.line.fill.background()
            else:
                shape.line.color.rgb = _rgb(colors[e["line_color_id"]])
                shape.line.width = Pt(e["line_width_pt"])
            for para in tf.paragraphs:
                para.alignment = {"left": PP_ALIGN.LEFT, "center": PP_ALIGN.CENTER, "right": PP_ALIGN.RIGHT}[e["align"]]
                for run in para.runs:
                    run.font.name = e["font_face"]
                    run.font.size = Pt(e["font_size_pt_design"])
                    run.font.bold = bool(e["bold"])
                    run.font.color.rgb = _rgb(colors[pair["foreground_color_id"]])
        else:
            a = assets[e["asset_id"]]
            path = info["asset_paths"][e["asset_id"]]
            with Image.open(path) as im:
                wpx, hpx = im.size
            fit = min(w / wpx, h / hpx)                    # contain: keep aspect ratio, centre, never crop or stretch
            pw, ph = wpx * fit, hpx * fit
            pic = slide.shapes.add_picture(str(path), Inches(x + (w - pw) / 2), Inches(y + (h - ph) / 2),
                                           width=Inches(pw), height=Inches(ph))
            pic.name = name
            cnv = pic._element.nvPicPr.cNvPr
            cnv.set("descr", a["alt_text"])                # alt text read by screen readers
            cnv.set("title", name)
    lang = doc["language"]
    tree = slide.shapes._spTree
    for r in tree.iter(qn("a:r")):
        r.get_or_add_rPr().set("lang", lang)
    for node in tree.iter(qn("a:endParaRPr"), qn("a:defRPr")):
        node.set("lang", lang)
    tmp = out.with_name(out.stem + ".tmp.pptx")
    prs.save(str(tmp))
    try:
        strip_printer_settings(tmp, out)
    finally:
        tmp.unlink(missing_ok=True)
    print("wrote", out, "sha256", sha256_file(out))
    return out
```

```python
errors, info = validate_manifest(m, base)              # approved manifest only
assert not errors, "fix the manifest first"
assert not image_inventory(m, base, scale=info["print_scale"]), "fix the images first"
out = build_poster(m, info, base / "poster_v1.pptx")    # use a new name for every build
```

What it does: a new blank presentation (no template is ever loaded); the slide size is set before anything is added; the approved title goes into the native title placeholder; every other text is a native text box with word wrap on and auto-shrink off; pictures keep their aspect ratio (contain fit, centred, never cropped or stretched); shapes are added and named in reading order (`R001_TEXT_title`, `R002_...`); alt text goes into each picture's description; every text run gets the document language; the default printer-settings binary is removed. It adds no hyperlinks, fonts, audio, video, OLE or ActiveX. It writes the approved text exactly as given and never rewrites content.

## Cell 5: package and layout checks

```python
import zipfile, posixpath
from lxml import etree

NS = {"p": "http://schemas.openxmlformats.org/presentationml/2006/main",
      "a": "http://schemas.openxmlformats.org/drawingml/2006/main",
      "r": "http://schemas.openxmlformats.org/officeDocument/2006/relationships",
      "rel": "http://schemas.openxmlformats.org/package/2006/relationships",
      "ct": "http://schemas.openxmlformats.org/package/2006/content-types"}
MAIN_TYPE = "application/vnd.openxmlformats-officedocument.presentationml.presentation.main+xml"
FORBIDDEN_DIRS = ("_xmlsignatures/", "customxml/", "customui/", "ppt/activex/", "ppt/comments/", "ppt/ctrlprops/",
                  "ppt/embeddings/", "ppt/externallinks/", "ppt/fonts/", "ppt/model3d/", "ppt/notesmasters/",
                  "ppt/notesslides/", "ppt/persons/", "ppt/vba/", "ppt/webextensions/", "webextensions/")
FORBIDDEN_REL_WORDS = ("activex", "attachedtemplate", "control", "customui", "externallink", "relationships/hyperlink",
                       "notesmaster", "notesslide", "oleobject", "person", "relationships/package",
                       "relationships/audio", "relationships/media", "relationships/video", "webextension", "vbaproject")
FORBIDDEN_TYPE_WORDS = ("activex", "macroenabled", "oleobject", "vba", "vnd.ms-package")
BINARY_SUFFIXES = {".7z", ".app", ".applescript", ".bat", ".bin", ".class", ".cmd", ".com", ".doc", ".docm", ".docx",
                   ".dll", ".dylib", ".exe", ".hta", ".htm", ".html", ".jar", ".js", ".lnk", ".msi", ".pdf", ".ppt",
                   ".pptm", ".pptx", ".ps1", ".py", ".rar", ".rb", ".sh", ".so", ".svg", ".vbs", ".xls", ".xlsm",
                   ".xlsx", ".zip"}
ALLOWED_PARTS = [re.compile(x) for x in (
    r"\[Content_Types\]\.xml", r"_rels/\.rels", r"docProps/(?:app|core)\.xml", r"docProps/thumbnail\.jpeg",
    r"ppt/(?:presentation|presProps|tableStyles|viewProps)\.xml", r"ppt/_rels/presentation\.xml\.rels",
    r"ppt/theme/theme[1-9][0-9]*\.xml", r"ppt/slideMasters/slideMaster[1-9][0-9]*\.xml",
    r"ppt/slideMasters/_rels/slideMaster[1-9][0-9]*\.xml\.rels", r"ppt/slideLayouts/slideLayout[1-9][0-9]*\.xml",
    r"ppt/slideLayouts/_rels/slideLayout[1-9][0-9]*\.xml\.rels", r"ppt/slides/slide[1-9][0-9]*\.xml",
    r"ppt/slides/_rels/slide[1-9][0-9]*\.xml\.rels", r"ppt/media/image[1-9][0-9]*\.(?:jpeg|jpg|png)")]
SAFE_PARSER = etree.XMLParser(resolve_entities=False, no_network=True, load_dtd=False, huge_tree=False)

def _xml(z, name):
    data = z.read(name)
    if len(data) > 8 * 1024 * 1024: raise ValueError(f"{name}: XML part too large")
    if b"\x00" in data or b"<!DOCTYPE" in data or b"<!ENTITY" in data:
        raise ValueError(f"{name}: NUL bytes, DTD or entity declarations are forbidden (expect UTF-8 XML)")
    return etree.fromstring(data, SAFE_PARSER)

def inspect_pptx(path):
    """Read ZIP metadata and XML only; never extracts or opens the presentation."""
    F = []
    path = Path(path)
    if path.suffix.lower() != ".pptx": F.append("FILE_EXTENSION: only .pptx is accepted (never .pptm)")
    if path.stat().st_size > 512 * 1024 * 1024: return ["file larger than 512 MiB"], {}
    if not zipfile.is_zipfile(path): return ["NOT_ZIP: not a ZIP package"], {}
    acc = {}
    with zipfile.ZipFile(path) as z:
        infos = z.infolist()
        if len(infos) > 4096: return ["ZIP_MEMBER_LIMIT: more than 4096 members"], {}
        names, total = set(), 0
        for info in infos:
            n = info.filename
            parts = n.split("/")
            if n.startswith("/") or "\\" in n or ":" in n or ".." in parts or "" in parts[:-1]:
                F.append(f"ZIP_TRAVERSAL/UNSAFE_NAME: {n}")
            if n.lower() in names: F.append(f"ZIP_DUPLICATE_NAME: {n}")
            names.add(n.lower())
            if info.flag_bits & 0x1: F.append(f"ZIP_ENCRYPTED: {n}")
            if (info.external_attr >> 16) & 0o170000 == 0o120000: F.append(f"ZIP_SYMLINK: {n}")
            if info.compress_type not in (zipfile.ZIP_STORED, zipfile.ZIP_DEFLATED): F.append(f"ZIP_COMPRESSION_METHOD: {n}")
            total += info.file_size
            if info.file_size > 128 * 1024 * 1024: F.append(f"ZIP_MEMBER_SIZE: {n}")
            if info.file_size and (info.compress_size == 0 or info.file_size / info.compress_size > 100):
                F.append(f"ZIP_COMPRESSION_RATIO: {n} expands more than 100:1")
            low = n.lower()
            if low.startswith(FORBIDDEN_DIRS): F.append(f"FORBIDDEN_PACKAGE_PART (active, external or embedded content): {n}")
            if low == "docprops/custom.xml": F.append("FORBIDDEN_CUSTOM_PROPERTIES")
            if PurePosixPath(low).suffix in BINARY_SUFFIXES: F.append(f"FORBIDDEN_BINARY_PART: {n}")
            if not any(p.fullmatch(n) for p in ALLOWED_PARTS): F.append(f"UNKNOWN_PACKAGE_PART (outside the one-slide poster profile): {n}")
        if total > 1024 ** 3: F.append("ZIP_TOTAL_SIZE: expands beyond 1 GiB")
        for req in ("[Content_Types].xml", "_rels/.rels", "ppt/_rels/presentation.xml.rels", "ppt/presentation.xml"):
            if req.lower() not in names: F.append(f"MISSING_REQUIRED_PART: {req}")
        if F: return F, acc
        bad_crc = z.testzip()                              # reads every member in memory; nothing is extracted
        if bad_crc: return [f"ZIP_READ_ERROR: CRC check failed for {bad_crc}"], acc
        real = {i.filename for i in infos}
        for n in real:
            if n.startswith("ppt/media/"):
                head = z.read(n)[:8]
                png_ok = head.startswith(b"\x89PNG\r\n\x1a\n")
                jpeg_ok = head.startswith(b"\xff\xd8\xff")
                if not (png_ok if n.endswith(".png") else jpeg_ok):
                    F.append(f"IMAGE_SIGNATURE: {n} bytes do not match its extension")
        ct = _xml(z, "[Content_Types].xml")
        main = [o.get("ContentType") for o in ct.findall("ct:Override", NS) if o.get("PartName") == "/ppt/presentation.xml"]
        if main != [MAIN_TYPE]: F.append("PRESENTATION_CONTENT_TYPE: not the standard macro-free presentation type")
        for node in ct:
            if any(wd in node.get("ContentType", "").lower() for wd in FORBIDDEN_TYPE_WORDS):
                F.append(f"FORBIDDEN_CONTENT_TYPE: {node.get('ContentType')}")
        for rels in sorted(n for n in real if n.endswith(".rels")):
            base = posixpath.dirname(posixpath.dirname(rels))
            for rel in _xml(z, rels).findall("rel:Relationship", NS):
                rtype, target = rel.get("Type", "").lower(), rel.get("Target", "")
                if rel.get("TargetMode") is not None:
                    F.append(f"RELATIONSHIP_TARGET_MODE_INVALID (external link): {rels} -> {target}")
                    continue
                if any(wd in rtype for wd in FORBIDDEN_REL_WORDS): F.append(f"FORBIDDEN_RELATIONSHIP_TYPE: {rtype}")
                resolved = target.lstrip("/") if target.startswith("/") else posixpath.normpath(posixpath.join(base, target))
                if resolved not in real: F.append(f"RELATIONSHIP_TARGET_MISSING: {rels} -> {target}")
        slides = sorted(n for n in real if re.fullmatch(r"ppt/slides/slide[0-9]+\.xml", n))
        if len(slides) != 1: F.append(f"SLIDE_COUNT: expected 1 slide, found {len(slides)}")
        for s in slides:
            root = _xml(z, s)
            pics = root.findall(".//p:pic", NS)
            no_alt = [p.find("p:nvPicPr/p:cNvPr", NS).get("name") for p in pics if not (p.find("p:nvPicPr/p:cNvPr", NS).get("descr") or "").strip()]
            titles = [ph for ph in root.findall(".//p:nvSpPr/p:nvPr/p:ph", NS) if ph.get("type") in ("title", "ctrTitle")]
            runs = root.findall(".//a:r", NS)
            no_lang = [r for r in runs if r.find("a:rPr", NS) is None or not r.find("a:rPr", NS).get("lang")]
            acc = {"pictures": len(pics), "pictures_missing_alt_text": no_alt, "native_title_placeholders": len(titles),
                   "text_runs": len(runs), "text_runs_missing_language": len(no_lang)}
            if no_alt: F.append(f"pictures without alt text: {no_alt}")
            if len(titles) != 1: F.append(f"expected exactly 1 native slide title, found {len(titles)}")
            if no_lang: F.append(f"{len(no_lang)} text runs have no language")
    return F, acc

def check_layout(path, m, scale):
    """Bounds, overlaps, final font size and reading order, read from the slide XML (EMU: 914400 per inch)."""
    issues = []
    with zipfile.ZipFile(path) as z:
        pres = _xml(z, "ppt/presentation.xml")
        sz = pres.find("p:sldSz", NS)
        cw, ch = int(sz.get("cx")) / 914400, int(sz.get("cy")) / 914400
        if abs(cw - m["canvas"]["width_in"]) > 1e-3 or abs(ch - m["canvas"]["height_in"]) > 1e-3:
            issues.append(f"CANVAS_MISMATCH: slide is {cw:.3f} x {ch:.3f} in")
        root = _xml(z, "ppt/slides/slide1.xml")
    tree = root.find("p:cSld/p:spTree", NS)
    shapes = []
    for node in tree:
        tag = etree.QName(node).localname
        if tag in ("nvGrpSpPr", "grpSpPr"): continue
        if tag == "grpSp":
            issues.append("GROUP_REQUIRES_MANUAL_REVIEW"); continue
        cnv = node.find("./*/p:cNvPr", NS)
        name = cnv.get("name") if cnv is not None else tag
        xfrm = node.find("p:spPr/a:xfrm", NS)
        if xfrm is None or xfrm.find("a:off", NS) is None or xfrm.find("a:ext", NS) is None:
            issues.append(f"MISSING_TRANSFORM: {name}"); continue
        off, ext = xfrm.find("a:off", NS), xfrm.find("a:ext", NS)
        box = [int(off.get("x")) / 914400, int(off.get("y")) / 914400, int(ext.get("cx")) / 914400, int(ext.get("cy")) / 914400]
        if box[0] < -1e-6 or box[1] < -1e-6 or box[0] + box[2] > cw + 1e-6 or box[1] + box[3] > ch + 1e-6:
            issues.append(f"OUT_OF_BOUNDS: {name}")
        for r in node.findall(".//a:r", NS):
            rpr = r.find("a:rPr", NS)
            if rpr is None or rpr.get("sz") is None:
                issues.append(f"FONT_SIZE_UNSPECIFIED: {name}")
            elif int(rpr.get("sz")) / 100 * scale + 1e-6 < float(m["quality"]["minimum_font_pt_final"]):
                issues.append(f"FONT_TOO_SMALL: {name} is {int(rpr.get('sz')) / 100 * scale:.1f} pt final")
        shapes.append((name, box))
    for i, (n1, b1) in enumerate(shapes):
        for n2, b2 in shapes[i + 1:]:
            ow = min(b1[0] + b1[2], b2[0] + b2[2]) - max(b1[0], b2[0])
            oh = min(b1[1] + b1[3], b2[1] + b2[3]) - max(b1[1], b2[1])
            if ow > 1e-6 and oh > 1e-6:
                issues.append(f"SHAPE_OVERLAP: {n1} and {n2}")
    expected = [f"R{e['reading_order']:03d}_{'TEXT' if e['type'] == 'text' else 'IMAGE'}_{e['id']}" for e in m["elements"]]
    if [n for n, _ in shapes] != expected:
        issues.append(f"READING_ORDER_MISMATCH: file order {[n for n, _ in shapes]}")
    return issues
```

```python
findings, accessibility = inspect_pptx(out)
print("package:", "PASS" if not findings else findings)
print(accessibility)
layout = check_layout(out, m, info["print_scale"])
print("layout:", "PASS" if not layout else layout)
```

`inspect_pptx` reads the ZIP directory and selected XML only: it never extracts members or opens the presentation. It rejects other extensions (including `.pptm`), unsafe or duplicate ZIP names, links, encryption, oversized or highly compressed members, macro, ActiveX, OLE, embedded, custom UI, notes, comments, fonts and other parts outside the one-slide poster profile, any external relationship (including ordinary hyperlinks and linked images), missing internal targets, image bytes that do not match their extension, and XML with DTD or entity declarations. It also reports pictures without alt text, the number of native titles (must be 1) and text runs without a language. `check_layout` reports shapes outside the slide, overlapping boxes, text with no size or below the final-size minimum, and any difference between the file's shape order and the approved reading order. Any finding blocks release.

When both pass, download the file (`from google.colab import files; files.download(str(out))`) and do the manual PowerPoint, accessibility, export and print checks. A clean report does not show rendered overflow, font substitution, or whether the alt text is any good.

Never use these cells to "check" a presentation someone else sent you by opening it in PowerPoint first; inspect first, and treat any finding as a reason not to open it.

## A demo manifest to copy the shape from

Every field below is demonstration content for testing the cells, not a real poster: the hashes are zeros (Cell 2 will report the mismatch until you hash real files) and the rules, sources and text must all be replaced with the author's verified records before anything is approved. Canvas 36.25 × 24.25 in is a 36 × 24 in trim plus 0.125 in bleed on each edge, so the print scale is 1.

```json
{
  "schema_version": "2.0",
  "document": {
    "id": "demo-poster",
    "title": "Demo layout test: leaf area and light",
    "subject": "Layout test only; swap in your approved content",
    "language": "en-GB",
    "authors": ["A. Student", "B. Teacher"],
    "source_ids": ["abstract"]
  },
  "canvas": {"width_in": 36.25, "height_in": 24.25, "background_color": "#FFFFFF"},
  "physical_output": {"trim_width_in": 36, "trim_height_in": 24, "bleed_in": 0.125,
                      "safe_margin_in": 0.5, "orientation": "landscape"},
  "requirements": {
    "conference": {"confirmed": true, "source_id": "fair-rules", "max_width_in": 36, "max_height_in": 24,
                   "orientation": "landscape", "required_delivery_format": "PDF",
                   "notes": "Science fair instruction sheet, poster section"},
    "printer": {"confirmed": true, "source_id": "print-shop", "trim_width_in": 36, "trim_height_in": 24,
                "bleed_in": 0.125, "safe_margin_in": 0.5, "accepted_color_mode": "RGB",
                "scaling_allowed": false, "notes": "Email from the print shop"}
  },
  "quality": {"minimum_font_pt_final": 24, "font_guidance_basis": "heuristic", "font_guidance_source_id": null,
              "minimum_raster_dpi_final": 150, "raster_dpi_basis": "heuristic", "raster_dpi_source_id": null},
  "palette": {
    "colors": {"black": "#000000", "white": "#FFFFFF", "navy": "#1F3A5F"},
    "contrast_pairs": [
      {"id": "black_on_white", "foreground_color_id": "black", "background_color_id": "white", "usage": "normal_text"},
      {"id": "white_on_navy", "foreground_color_id": "white", "background_color_id": "navy", "usage": "large_text"}
    ],
    "data_series_redundant_encoding": true
  },
  "sources": [
    {"id": "abstract", "kind": "author_content", "citation": "Approved abstract, version 3",
     "locator": "abstract_v3.docx", "author_verified": true},
    {"id": "fig1-data", "kind": "dataset", "citation": "Leaf measurements spreadsheet",
     "locator": "leaves.csv, sheet 1", "author_verified": true},
    {"id": "fair-rules", "kind": "conference_rule", "citation": "Science fair poster rules",
     "locator": "rules page 2", "author_verified": true},
    {"id": "print-shop", "kind": "printer_rule", "citation": "Print shop specification email",
     "locator": "email of 3 March", "author_verified": true},
    {"id": "project-page", "kind": "other", "citation": "Project page", "locator": "school site",
     "author_verified": true}
  ],
  "assets": [
    {"id": "fig1", "path": "figure1.png", "role": "figure", "sha256": "0000000000000000000000000000000000000000000000000000000000000000",
     "source_id": "fig1-data", "license": "Made by the authors from their own data",
     "provenance": "Plotted in Colab from leaves.csv", "alt_text": "Bar chart: leaf area is larger in the bright group than the shaded group.",
     "author_approved": true, "qr_target": null},
    {"id": "qr", "path": "qr.png", "role": "qr_code", "sha256": "0000000000000000000000000000000000000000000000000000000000000000",
     "source_id": "project-page", "license": "Generated by the authors",
     "provenance": "QR made by the authors", "alt_text": "QR code linking to the project page at example.org/leaf-project",
     "author_approved": true, "qr_target": "https://example.org/leaf-project"}
  ],
  "elements": [
    {"id": "title", "type": "text", "reading_order": 1, "x_in": 1, "y_in": 1, "width_in": 34.25, "height_in": 3,
     "source_ids": ["abstract"], "author_approved": true, "allow_in_bleed": false, "role": "title",
     "text": "Demo layout test: leaf area and light", "font_size_pt_design": 72, "font_face": "Arial",
     "bold": true, "align": "left", "vertical_align": "middle", "contrast_pair_id": "white_on_navy",
     "line_color_id": null, "line_width_pt": 0, "margin_in": 0.3},
    {"id": "authors", "type": "text", "reading_order": 2, "x_in": 1, "y_in": 4.2, "width_in": 34.25, "height_in": 1.3,
     "source_ids": ["abstract"], "author_approved": true, "allow_in_bleed": false, "role": "authors",
     "text": "A. Student, B. Teacher", "font_size_pt_design": 36, "font_face": "Arial",
     "bold": false, "align": "left", "vertical_align": "middle", "contrast_pair_id": "black_on_white",
     "line_color_id": null, "line_width_pt": 0, "margin_in": 0.2},
    {"id": "fig1-image", "type": "image", "reading_order": 3, "x_in": 1, "y_in": 6, "width_in": 16, "height_in": 12,
     "source_ids": ["fig1-data"], "author_approved": true, "allow_in_bleed": false, "asset_id": "fig1", "fit": "contain",
     "fallback_text_element_id": null, "long_description_element_id": null},
    {"id": "result", "type": "text", "reading_order": 4, "x_in": 18, "y_in": 6, "width_in": 17.25, "height_in": 12,
     "source_ids": ["fig1-data", "abstract"], "author_approved": true, "allow_in_bleed": false, "role": "body",
     "text": "Result sentence copied exactly from the approved abstract.", "font_size_pt_design": 32,
     "font_face": "Arial", "bold": false, "align": "left", "vertical_align": "top",
     "contrast_pair_id": "black_on_white", "line_color_id": "navy", "line_width_pt": 2, "margin_in": 0.3},
    {"id": "qr-image", "type": "image", "reading_order": 5, "x_in": 1, "y_in": 18.75, "width_in": 4, "height_in": 4,
     "source_ids": ["project-page"], "author_approved": true, "allow_in_bleed": false, "asset_id": "qr", "fit": "contain",
     "fallback_text_element_id": "qr-text", "long_description_element_id": null},
    {"id": "qr-text", "type": "text", "reading_order": 6, "x_in": 5.5, "y_in": 18.75, "width_in": 29.75, "height_in": 4,
     "source_ids": ["project-page"], "author_approved": true, "allow_in_bleed": false, "role": "qr_fallback",
     "text": "Project page: https://example.org/leaf-project", "font_size_pt_design": 28, "font_face": "Arial",
     "bold": false, "align": "left", "vertical_align": "middle", "contrast_pair_id": "black_on_white",
     "line_color_id": null, "line_width_pt": 0, "margin_in": 0.2}
  ],
  "approval": {"status": "draft", "approved_by": null, "approved_at": null, "content_sha256": null}
}
```
