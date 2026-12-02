# Nahan.app Corporate Website (`nahan_website`)

A modern, bilingual (English & Lao) SaaS corporate website module built for **Odoo 18**, tailored for **Nahan.app** — an ERP Odoo 18 consulting firm serving SMEs and startups in Laos.

---

## Features

- **Modern SaaS Header & Responsive Mobile Drawer**:
  - Dynamic company logo (`res.company.logo` with SVG brand fallback) linking to the active language home (`/` or `/lo`).
  - Smooth hoverable **Services** dropdown (`All Services`, `ERP Solutions`, `API Integration`) with grace delay and collapsible mobile accordion.
  - Native Odoo live autocomplete **Search Modal** (`#o_search_modal`) with crisp inline SVG trigger icons and mobile drawer search input.
  - Click-to-call phone badge (`+8562052746767`), native Odoo **Language Switcher** (`English (US)` / `ພາສາລາວ`), **Sign in / User Profile** dropdown, and primary **Contact Us** CTA button.
- **Complete Pages & Sections**:
  - **Homepage (`/`, `/lo`)**: Hero banner, live animated statistics bar, 10 service cards, Why Choose Nahan, 12 Odoo 18 modules grid, 8 industries served, 5-step implementation roadmap, client testimonials, interactive consultation form, 5-item FAQ accordion, and CTA banner.
  - **Services (`/services`)**: Detailed breakdowns of ERP Implementation, Lao TaxRIS & API Integration (with JSON payload sample), and POS & Retail Solutions.
  - **About Us (`/about-us`)**: Company mission, metrics, and core commitments.
  - **Blog & Insights (`/blog`)**: Guides on TaxRIS e-invoicing, Odoo 18 implementation roadmaps, and multi-currency Lao GAAP accounting.
  - **Contact Us (`/contactus`, `/contact-us`)**: Vientiane headquarters details (dynamically pulled from `res.company`), WhatsApp direct chat, and consultation form.
- **Automated CRM Lead Generation**:
  - AJAX consultation form (`POST /api/consultation/submit` with standard HTTP fallback `POST /consultation/submit`) automatically creates enriched `crm.lead` records tagged with `Website Lead`, `Nahan Consultation`, and `TaxRIS Inquiry`.
- **Backend-Managed Live Statistics**:
  - Editable under **Website → Configuration → Nahan Statistics** (`nahan.website.stats`) for Projects Completed, Happy Clients, Odoo Modules, and Support Hours.
- **100% Bilingual (English `en_US` & Lao `lo_LA`)**:
  - Full PO translation coverage (`i18n/lo.po`, 408 entries) across QWeb templates, Python controllers/models, backend views, and frontend JavaScript (`_t`).
  - Optical Lao typography scaling using Google Font **Noto Sans Lao** with global protection for FontAwesome and Odoo UI Icons (`odoo_ui_icons`).
- **SEO & Structured Data**:
  - Localized `<title>`, Open Graph, Twitter Card meta tags, and Schema.org `ProfessionalService` JSON-LD structured data.

---

## Directory Structure

```text
nahan_website/
├── __init__.py
├── __manifest__.py
├── README.md
├── docs/
│   └── TRANSLATION_GUIDE.md      # Zero-to-Hero Odoo 18 Translation Guide
├── controllers/
│   ├── __init__.py
│   └── main.py                   # Website routes, SEO localization & CRM API
├── data/
│   └── website_data.xml          # Default CRM tags, stats & menu cleanup hook
├── i18n/
│   ├── nahan_website.pot         # Master translatable string catalog (408 entries)
│   ├── lo.po                     # Complete Lao (lo_LA) translations
│   └── en.po                     # English catalog
├── models/
│   ├── __init__.py
│   ├── crm_lead.py               # Consultation fields on crm.lead
│   └── website_stats.py          # Live homepage counters & menu management
├── security/
│   └── ir.model.access.csv       # Access control for nahan.website.stats
├── static/
│   ├── description/
│   │   ├── icon.png
│   │   └── index.html
│   └── src/
│       ├── img/                  # Brand logos, flags, TaxRIS badge, hero SVG
│       ├── js/
│       │   └── main.js           # Counters, AJAX form (_t), nav, search modal
│       └── scss/
│           └── style.scss        # SaaS theme, Lao font scaling, icon protection
└── views/
    ├── menu.xml                  # Website navigation menus
    ├── page_templates.xml        # Services, About, Contact, Blog templates
    ├── stats_views.xml           # Backend list/form views & menu
    └── website_templates.xml     # Homepage, Header, Footer, SEO head templates
```

---

## Requirements & Dependencies

- **Odoo Version**: `18.0`
- **Odoo Dependencies**: `website`, `website_sale`, `website_crm`, `crm`, `mail`
- **Languages**: English (`en_US`) and Lao (`lo_LA`)

---

## Installation & Upgrade

### 1. Install the Module
```bash
/path/to/venv/bin/python /path/to/odoo-bin \
  -c /path/to/odoo18.conf \
  -d <your_database> \
  -i nahan_website \
  --stop-after-init
```

### 2. Upgrade the Module
```bash
/path/to/venv/bin/python /path/to/odoo-bin \
  -c /path/to/odoo18.conf \
  -d <your_database> \
  -u nahan_website \
  --stop-after-init
```

### 3. Upgrade & Overwrite Lao Translations
Whenever `i18n/lo.po` is updated, include `--i18n-overwrite` so existing database translations are refreshed:
```bash
/path/to/venv/bin/python /path/to/odoo-bin \
  -c /path/to/odoo18.conf \
  -d <your_database> \
  -u nahan_website \
  --i18n-overwrite \
  --stop-after-init
```

---

## Configuration

1. **Company Profile (`Settings → Companies`)**:
   - Upload your **Company Logo** (automatically displayed in header, mobile drawer, and footer).
   - Fill in **Address**, **Phone**, **Email**, **Tax ID (VAT/TIN)**, **Company ID**, and **Social links** — all are rendered dynamically on the Contact page and Footer.
2. **Languages (`Website → Configuration → Settings`)**:
   - Ensure both **English (US)** and **Lao / ພາສາລາວ (`lo_LA`)** are installed and enabled on your website.
3. **Live Homepage Statistics (`Website → Configuration → Nahan Statistics`)**:
   - Update `Projects Completed`, `Happy Clients`, `Odoo Modules`, and `Support Availability` directly from the backend.

---

## Website Routes

| English URL | Lao URL | Template / Handler | Purpose |
|---|---|---|---|
| `/` (or `/home`) | `/lo` | `nahan_website.homepage` | Corporate Homepage |
| `/services` | `/lo/services` | `nahan_website.services_page` | ERP, TaxRIS API & POS Services |
| `/about-us` | `/lo/about-us` | `nahan_website.about_page` | Company Profile & Mission |
| `/blog` | `/lo/blog` | `nahan_website.blog_page` | ERP & TaxRIS Insights |
| `/contactus` (`/contact-us`) | `/lo/contactus` | `nahan_website.contact_page` | Contact Details & Consultation Form |
| `POST /api/consultation/submit` | — | `api_consultation_submit` | JSON endpoint creating `crm.lead` |

---

## Translations (Zero to Hero)

Want to translate this module (or any Odoo 18 module) into Lao or another language from scratch?

See the complete step-by-step guide: **[docs/TRANSLATION_GUIDE.md](docs/TRANSLATION_GUIDE.md)**

Quick export & reload workflow:
```bash
# 1. Export latest translatable strings from Odoo
/path/to/venv/bin/python /path/to/odoo-bin \
  -c /path/to/odoo18.conf \
  -d <your_database> \
  --i18n-export=nahan_website/i18n/nahan_website.pot \
  --modules=nahan_website \
  --stop-after-init

# 2. Update translations in nahan_website/i18n/lo.po

# 3. Reload & overwrite translations into Odoo
/path/to/venv/bin/python /path/to/odoo-bin \
  -c /path/to/odoo18.conf \
  -d <your_database> \
  -u nahan_website \
  --i18n-overwrite \
  --stop-after-init
```

---

## License

LGPL-3 — Copyright © 2026 Nahan.app.
