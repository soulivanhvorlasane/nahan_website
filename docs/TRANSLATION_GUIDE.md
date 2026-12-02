# Odoo 18 Module Translation Guide: Zero to Hero

A complete, practical, end-to-end guide for translating an Odoo 18 website module (`nahan_website`) into **Lao (`lo_LA`)** — or any other language — from zero setup to 100% verified production quality.

---

## Table of Contents

1. [How Odoo 18 Translations Work](#1-how-odoo-18-translations-work)
2. [Step 1: Activate Target Language in Odoo](#2-step-1-activate-target-language-in-odoo)
3. [Step 2: Make Your Code 100% Translatable](#3-step-2-make-your-code-100-translatable)
   - [QWeb / XML Templates](#31-qweb--xml-templates)
   - [Python (Models & Controllers)](#32-python-models--controllers)
   - [JavaScript (Odoo 18 ES Modules)](#33-javascript-odoo-18-es-modules)
   - [Typography & Icon Protection (Lao / Non-Latin Scripts)](#34-typography--icon-protection-lao--non-latin-scripts)
4. [Step 3: Export the Master `.pot` File](#4-step-3-export-the-master-pot-file)
5. [Step 4: Build & Translate `i18n/lo.po`](#5-step-4-build--translate-i18nlopo)
6. [Step 5: Validate PO & XML Syntax](#6-step-5-validate-po--xml-syntax)
7. [Step 6: Load & Overwrite Translations in Odoo](#7-step-6-load--overwrite-translations-in-odoo)
8. [Step 7: Translate Dynamic Database Records](#8-step-7-translate-dynamic-database-records)
9. [Step 8: Automated Live Audit & QA](#9-step-8-automated-live-audit--qa)
10. [Troubleshooting & Common Pitfalls](#10-troubleshooting--common-pitfalls)

---

## 1. How Odoo 18 Translations Work

Odoo 18 uses standard **GNU gettext** files stored inside your module's `i18n/` directory:

```text
your_module/
└── i18n/
    ├── your_module.pot   # Master template of all source (English) strings
    ├── lo.po             # Lao translations (loaded for language code lo_LA)
    └── en.po             # Optional English overrides
```

> **Naming Rule**: For Lao (`lo_LA`), name the file `lo.po` (or `lo_LA.po`). Odoo matches the ISO language prefix (`lo`) automatically when loading `lo_LA`.

### Where Odoo Stores Translations in Version 18
Unlike older Odoo versions (`ir.translation` table), **Odoo 18 stores model/view translations directly as JSONB columns** on the records themselves (e.g. `ir_ui_view.arch_db` stores `{"en_US": "...", "lo_LA": "..."}`), while Python and JavaScript runtime translations are loaded directly from `i18n/*.po` files on disk.

This has **two critical implications**:
1. **Exact `#:` reference matching matters**: A `model_terms:ir.ui.view,arch_db:nahan_website.homepage` entry ONLY translates `nahan_website.homepage` — it will NOT translate the same word inside `nahan_website.nahan_footer` unless `nahan_website.nahan_footer` is also listed in the `#:` comments.
2. **Exact `msgid` formatting matters**: Whitespace, line breaks, and inline HTML tags (`<i class="..."/>`, `<span>`) must match Odoo's exported `.pot` character-for-character.

**Golden Rule**: *Always export the `.pot` from Odoo first, then translate from that exact `.pot`.* Never guess or hand-write `msgid` blocks.

---

## 2. Step 1: Activate Target Language in Odoo

### Option A: Via Odoo UI
1. Enable Developer Mode (**Settings → Activate the developer mode**).
2. Go to **Settings → Translations → Languages**.
3. Search for **Lao / ພາສາລາວ (`lo_LA`)** and click **Activate**.
4. Go to **Website → Configuration → Settings → Website Info → Languages** and add **Lao / ພາສາລາວ**, then click **Save**.

### Option B: Via Command Line (CLI)
```bash
/path/to/venv/bin/python /path/to/odoo-bin \
  -c /path/to/odoo18.conf \
  -d odoo18local \
  --load-language=lo_LA \
  --stop-after-init
```

Once enabled, Odoo automatically serves:
- English at `http://localhost:8069/`
- Lao at `http://localhost:8069/lo`

---

## 3. Step 2: Make Your Code 100% Translatable

Before exporting strings, audit all 4 layers of your module.

### 3.1 QWeb / XML Templates

Odoo automatically extracts visible text inside XML templates (`views/*.xml`) as well as `title`, `placeholder`, and `alt` attributes.

**Best Practices:**
- Keep sentences together when possible. If you use inline styling spans (e.g. `<span class="text-gradient">...</span>`), Odoo exports the entire parent text fragment with its inline tags — that is fine as long as you preserve those tags in `msgstr`.
- **Beware of the `/` Homepage Link Quirk**: Odoo's internal `_url_for('/')` skips single-character URLs like `'/'`, so a hardcoded `href="/"` on a navbar logo resets a `/lo` visitor back to English (`en_US`)! Always compute language-aware links in custom headers/footers:
  ```xml
  <t t-set="is_lo" t-value="'lo' in (request.context.get('lang') or '') or (request.httprequest and request.httprequest.path.startswith('/lo'))"/>
  <t t-set="lang_prefix" t-value="'/lo' if is_lo else ''"/>
  <t t-set="home_url" t-value="'/lo' if is_lo else '/'"/>

  <a t-att-href="home_url">...</a>
  <a t-attf-href="#{lang_prefix}/services">...</a>
  ```
- Avoid putting `t-translation="off"` on elements that contain user-facing copy.

### 3.2 Python (Models & Controllers)

Import `_` from `odoo` and wrap every user-facing string:

```python
from odoo import http, _

# Controllers: page titles, descriptions, API responses, validation errors
values.update({
    'page_title': _("Our Services | Odoo 18 ERP & TaxRIS Solutions in Laos | Nahan.app"),
    'message': _("Thank you for your consultation request! Our Odoo 18 specialist will contact you within 24 hours."),
})
raise ValueError(_("Please provide your contact name or company name."))
```

In Models (`models/*.py`), Odoo automatically extracts `string=`, `help=`, and `selection=` labels on `fields.*` without needing `_()`:
```python
business_type = fields.Selection(
    selection=[
        ('retail', 'Retail / Supermarket'),
        ('wholesale', 'Wholesale & Distribution'),
    ],
    string="Business Type",
    help="Type of industry or business sector.",
)
```

### 3.3 JavaScript (Odoo 18 ES Modules)

In Odoo 18 frontend JS (`static/src/js/*.js`), import `_t` from `@web/core/l10n/translation`:

```javascript
/** @odoo-module **/

import { _t } from "@web/core/l10n/translation";

// GOOD: Standalone _t("...") call — extracted reliably by Odoo
const submittingText = _t("Submitting...");
submitBtn.innerHTML = `<span class="spinner-border spinner-border-sm me-2"></span> ${submittingText}`;

showAlert(responseBox, "danger", _t("Please enter your Contact Name or Company Name."));
```

> **CRITICAL GOTCHA**: Do **NOT** place `_t("...")` directly inside a JavaScript template literal like `` `<h4>${_t("Request Received!")}</h4>` ``. Odoo's JS string extractor can miss `_t()` calls embedded inside backtick template expressions! Always assign to a `const` first:
> ```javascript
> // BAD (may not be extracted into .pot)
> const html = `<h4>${_t("Request Received!")}</h4>`;
>
> // GOOD (always extracted into .pot as #. odoo-javascript)
> const receivedTitle = _t("Request Received!");
> const html = `<h4>${receivedTitle}</h4>`;
> ```

### 3.4 Typography & Icon Protection (Lao / Non-Latin Scripts)

Lao script has a smaller x-height than Latin script and needs a dedicated Unicode font (`Noto Sans Lao`), while icon fonts must never be overridden.

1. **Load Google Fonts in `<head>`**:
   ```xml
   <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Lao:wght@400;500;600;700;800&amp;family=Plus+Jakarta+Sans:wght@400;500;600;700;800&amp;display=swap" rel="stylesheet"/>
   ```
2. **Apply Lao Font Globally in SCSS (`static/src/scss/style.scss`)**:
   ```scss
   $nahan-font-lao: "Noto Sans Lao", "Phetsarath OT", "Saysettha OT", -apple-system, BlinkMacSystemFont, sans-serif;

   :lang(lo),
   html[lang*="lo"],
   html[lang*="lo"] body,
   html[lang*="lo"] .nahan-body,
   .nahan-lang-lo {
       --bs-body-font-family: #{$nahan-font-lao};
       font-family: $nahan-font-lao;
   }
   ```
3. **Protect Icon Fonts (Prevents `[ F0 95 ]` / `[ ⌧ ]` Missing Glyph Boxes)**:
   ```scss
   // Exclude .oi so classes like "oi oi-search fa-stack" are NOT forced to FontAwesome
   .fa, .fas, .far, .fal, .fab, .fad,
   [class^="fa-"]:not(.oi),
   [class*=" fa-"]:not(.oi),
   i.fa:not(.oi),
   span.fa:not(.oi) {
       font-family: FontAwesome !important;
       font-style: normal !important;
       font-weight: normal !important;
   }

   // Note the UNDERSCORE in 'odoo_ui_icons' (NOT dashes!)
   .oi,
   [class^="oi-"],
   [class*=" oi-"] {
       font-family: 'odoo_ui_icons' !important;
       font-style: normal !important;
       font-weight: normal !important;
   }
   ```

---

## 4. Step 3: Export the Master `.pot` File

Make sure your module changes are saved, then run Odoo's official translation exporter:

```bash
/Users/soulivanh/Development/odoo18/venv18/bin/python \
  /Users/soulivanh/Development/odoo18/odoo/odoo-bin \
  -c /Users/soulivanh/Development/odoo18/conf/odoo18.conf \
  -d odoo18local \
  --i18n-export=/Users/soulivanh/Development/odoo18/custom_addons/nahan_website/i18n/nahan_website.pot \
  --modules=nahan_website \
  --stop-after-init
```

*(Alternatively, via UI: **Settings → Translations → Export Translation** → Format: `PO File`, Language: `New Language (Empty translation template)`, Apps To Export: `nahan_website`.)*

### Verify What Was Exported
Check that Python, XML, and JavaScript entries are all present:
```bash
# Count total translation blocks
grep -c '^msgid ' i18n/nahan_website.pot

# Confirm JS strings were extracted
grep -c 'odoo-javascript' i18n/nahan_website.pot

# Confirm Python strings were extracted
grep -c 'odoo-python' i18n/nahan_website.pot
```

---

## 5. Step 4: Build & Translate `i18n/lo.po`

Copy `i18n/nahan_website.pot` to `i18n/lo.po` (or generate `i18n/lo.po` from `i18n/nahan_website.pot`) and configure the PO header for Lao:

```po
# Translation of Odoo Server.
# This file contains the translation of the following modules:
# 	* nahan_website
#
msgid ""
msgstr ""
"Project-Id-Version: Odoo Server 18.0\n"
"Report-Msgid-Bugs-To: \n"
"POT-Creation-Date: 2026-12-02 08:37+0000\n"
"PO-Revision-Date: 2026-12-02 08:37+0000\n"
"Last-Translator: Nahan.app Lao Team\n"
"Language-Team: Lao\n"
"Language: lo\n"
"MIME-Version: 1.0\n"
"Content-Type: text/plain; charset=UTF-8\n"
"Content-Transfer-Encoding: 8bit\n"
"Plural-Forms: nplurals=1; plural=0;\n"
```

### Rules While Translating Entries

1. **Preserve ALL HTML Tags, Classes & Attributes Exactly**:
   ```po
   #. module: nahan_website
   #: model_terms:ir.ui.view,arch_db:nahan_website.homepage
   msgid "<i class=\"fa fa-paper-plane me-2\"/>Request Consultation"
   msgstr "<i class=\"fa fa-paper-plane me-2\"/>ຂໍຄຳປຶກສາ"
   ```
   ```po
   #. module: nahan_website
   #: model_terms:ir.ui.view,arch_db:nahan_website.homepage
   msgid ""
   "<span>ERP Odoo 18 for</span> <span class=\"text-gradient\">SMEs and "
   "Startups</span> <span>in Laos</span>"
   msgstr ""
   "<span>ERP Odoo 18 ສຳລັບ</span> <span class=\"text-gradient\">SMEs ແລະ "
   "Startups</span> <span>ໃນລາວ</span>"
   ```

2. **Preserve `<select>` Values — Only Translate `<option>` Labels**:
   ```po
   msgid ""
   "<select name=\"employee_count\" class=\"form-select\">\n"
   "    <option value=\"1-10\">1 - 10 Employees</option>\n"
   "</select>"
   msgstr ""
   "<select name=\"employee_count\" class=\"form-select\">\n"
   "    <option value=\"1-10\">1 - 10 ພະນັກງານ</option>\n"
   "</select>"
   ```
   Never translate `value="1-10"` or `name="employee_count"`, or form submissions will break!

3. **Keep XML Entities Escaped**:
   - Keep `&amp;` as `&amp;` (not bare `&`) inside XML `model_terms` entries.
   - Keep `&amp;copy;` as `&amp;copy;`.

4. **Leave Non-Translatable Tokens Untouched**:
   - Code payloads (`POST /api/v1/einvoice/issue ...`), brand names (`Nahan.app`, `Odoo 18`, `TaxRIS`), phone numbers (`+8562052746767`), emails (`vorlasanedev@gmail.com`), and avatar initials (`BA`, `CA`, `SV`, `AA`).

5. **Escape Double Quotes & Newlines in PO Strings**:
   - Every `"` inside a PO string must be escaped as `\"`.
   - Multiline strings end each line with `\n"`.

### Recommended Editing Tools
- **Poedit** (desktop GUI for `.po` files — highlights syntax errors and missing strings automatically).
- **VS Code** with the *gettext* extension.
- **Python script** mapping `msgid -> msgstr` directly from `.pot` (ideal for maintaining large catalogs cleanly and guaranteeing 0 missed entries).

---

## 6. Step 5: Validate PO & XML Syntax

Before loading `i18n/lo.po` into Odoo, validate two things:

### 1. Validate PO Syntax (if `gettext` / `msgfmt` is installed)
```bash
msgfmt --check --output-file=/dev/null i18n/lo.po
```

### 2. Validate All HTML/XML Fragments Inside `lo.po`
Run this Python check to verify that no `msgstr` has broken tags or unescaped `&`:
```bash
python3 -c "
import re, xml.etree.ElementTree as ET

with open('i18n/lo.po', encoding='utf-8') as f:
    blocks = f.read().strip().split('\n\n')[1:]

def extract(block, key):
    m = re.search(rf'^{key} (\"(?:[^\"\\\\]|\\\\.)*\"(?:\n\"(?:[^\"\\\\]|\\\\.)*\")*)', block, re.M)
    if not m: return ''
    parts = re.findall(r'\"((?:[^\"\\\\]|\\\\.)*)\"', m.group(1))
    return ''.join(parts).replace('\\\\n', '\n').replace('\\\\\"', '\"').replace('\\\\\\\\', '\\\\')

empty, bad_xml = 0, 0
for b in blocks:
    mid = extract(b, 'msgid')
    mstr = extract(b, 'msgstr')
    if not mstr:
        empty += 1
        print('EMPTY:', repr(mid[:80]))
    if '<' in mid and 'model_terms:' in b:
        try:
            ET.fromstring('<r>' + mid + '</r>')
            mid_ok = True
        except Exception:
            mid_ok = False
        if mid_ok:
            try:
                ET.fromstring('<r>' + mstr + '</r>')
            except Exception as e:
                bad_xml += 1
                print('BAD XML:', repr(mid[:60]), '->', e)

print(f'Total: {len(blocks)}, Empty: {empty}, Bad XML: {bad_xml}')
"
```
Expected result: `Empty: 0, Bad XML: 0`.

---

## 7. Step 6: Load & Overwrite Translations in Odoo

Upgrade the module with **`--i18n-overwrite`** so Odoo updates existing translated records in PostgreSQL:

```bash
/Users/soulivanh/Development/odoo18/venv18/bin/python \
  /Users/soulivanh/Development/odoo18/odoo/odoo-bin \
  -c /Users/soulivanh/Development/odoo18/conf/odoo18.conf \
  -u nahan_website \
  -d odoo18local \
  --i18n-overwrite \
  --stop-after-init
```

Confirm in the terminal log:
```text
INFO odoo18local odoo.addons.base.models.ir_module: module nahan_website: loading translation file .../nahan_website/i18n/lo.po for language lo_LA
INFO odoo18local odoo.modules.loading: Module nahan_website loaded in 0.49s
```

> **Note**: If your Odoo server is running separately while you run `--stop-after-init`, Odoo signals the registry change through PostgreSQL automatically. For JS `_t()` changes, do a hard browser refresh (`Cmd+Shift+R` / `Ctrl+Shift+R`) so the browser fetches the refreshed translation bundle.

---

## 8. Step 7: Translate Dynamic Database Records

Some content comes from **database records**, not XML templates — so it is translated in the Odoo UI (not `lo.po`):

| Record | Where to Translate in Odoo |
|---|---|
| **Company Address** (`street`, `city`) | **Settings → Companies → Your Company** (click the language globe icon next to translatable fields, or set Lao address) |
| **Website Menus** | **Website → Site → Menu Editor** (switch language to Lao `/lo` and edit if needed; `menu.xml` menus are also translated via `lo.po`) |
| **Website Pages SEO** (`website.page`) | Visit page in `/lo` → **Site → Properties → Optimize SEO** |
| **Live Stats Labels** | Already translated via `lo.po`; numeric values (`20+`, `15+`, `24/7`) are edited in **Website → Configuration → Nahan Statistics** |

---

## 9. Step 8: Automated Live Audit & QA

After upgrading, run a quick live audit across every Lao route to verify **zero untranslated English strings or placeholders** remain:

```bash
python3 -c "
import urllib.request, re
from html.parser import HTMLParser

class AuditParser(HTMLParser):
    def __init__(self):
        super().__init__()
        self.skip = False
        self.texts, self.placeholders = [], []
    def handle_starttag(self, tag, attrs):
        if tag in ('script', 'style', 'pre', 'code'):
            self.skip = True
        for k, v in attrs:
            if k == 'placeholder' and v:
                self.placeholders.append(v)
    def handle_endtag(self, tag):
        if tag in ('script', 'style', 'pre', 'code'):
            self.skip = False
    def handle_data(self, data):
        if not self.skip:
            t = ' '.join(data.split())
            if t:
                self.texts.append(t)

for path in ['/lo', '/lo/services', '/lo/about-us', '/lo/blog', '/lo/contactus']:
    html = urllib.request.urlopen('http://localhost:8069' + path).read().decode('utf-8')
    p = AuditParser()
    p.feed(html)
    non_lao = sorted(set(t for t in p.texts if re.search(r'[A-Za-z]{2,}', t) and not re.search(r'[\u0E80-\u0EFF]', t)))
    ph = sorted(set(x for x in p.placeholders if re.search(r'[A-Za-z]{2,}', x) and not re.search(r'[\u0E80-\u0EFF]', x)))
    print(f'{path} -> non-Lao text: {non_lao} | non-Lao placeholders: {ph}')
"
```

### Final Visual Checklist
- [ ] Visit `http://localhost:8069/` — all pages display cleanly in English.
- [ ] Switch to **ພາສາລາວ** (`http://localhost:8069/lo`) — all 5 pages (`/lo`, `/lo/services`, `/lo/about-us`, `/lo/blog`, `/lo/contactus`) display in Lao with `Noto Sans Lao`.
- [ ] Click the brand logo in `/lo` — stays on `/lo` (does not kick back to English `/`).
- [ ] Open the Search modal in `/lo` — placeholder shows `ຄົ້ນຫາ...` and form posts to `/lo/website/search`.
- [ ] Test Consultation Form validation in `/lo` — JS alerts display in Lao.
- [ ] Check all icons (phone, search magnifying glass, FontAwesome cards, chevron dropdowns) — no broken `[ ⌧ ]` or `[ F0 95 ]` glyph boxes.

---

## 10. Troubleshooting & Common Pitfalls

| Problem | Root Cause | Fix |
|---|---|---|
| **String is in `lo.po` but still shows English on the website** | Missing `#: model_terms:ir.ui.view,arch_db:<xml_id>` reference, OR whitespace/inline tags don't match Odoo's exported `.pot`, OR `--i18n-overwrite` was not passed. | Re-export `.pot` with `--i18n-export`, copy exact `#:` + `msgid` into `lo.po`, then upgrade with `-u <module> --i18n-overwrite`. |
| **JS `_t("...")` string didn't appear in `.pot`** | `_t()` was called inside a backtick template literal `` `${_t("...")}` ``. | Extract to a standalone variable: `const msg = _t("...");`. |
| **Icons turn into `[ F0 95 ]` or `[ ⌧ ]` when switching to Lao** | Lao `font-family` overrode `FontAwesome` or `odoo_ui_icons`, OR `[class*=" fa-"]` matched `.oi-search.fa-stack`, OR font name used dashes (`odoo-ui-icons`) instead of underscores (`odoo_ui_icons`). | Use `:not(.oi)` on FontAwesome selectors, use `'odoo_ui_icons'`, or use inline SVGs for critical navbar icons. |
| **Clicking the logo on `/lo` switches language back to English** | Hardcoded `href="/"` resets `frontend_lang=en_US` because Odoo's `_url_for('/')` ignores `'/'`. | Dynamically compute `home_url = '/lo' if is_lo else '/'` and bind `t-att-href="home_url"`. |
| **Lao menu font looks much smaller than English** | Lao script has smaller optical x-height than Latin capitals. | Scale Lao navbar text (`font-size: 1.08rem; font-weight: 600;`) under `.nahan-lang-lo` / `html[lang*="lo"]`. |
| **Odoo fails to load `lo.po` with XML error** | Unescaped `&` or mismatched HTML tag inside a `model_terms` `msgstr`. | Run the XML fragment validator in [Step 5](#6-step-5-validate-po--xml-syntax) and replace bare `&` with `&amp;`. |
