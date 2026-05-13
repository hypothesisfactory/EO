# Assets

Logo files, fonts, and templates used across EO Brand Hub materials.

## Structure

```
assets/
├── logos/
│   ├── global/                 EO Global logos — Primary, Stacked, Short, Circle Icon
│   └── chapters/
│       ├── san-diego/          EO San Diego chapter logo (Primary + Stacked)
│       └── <chapter-slug>/     Other chapters as added
├── templates/                  PowerPoint templates from EO Global
├── fonts/                      Roboto family (planned — pull from Google Fonts)
└── elements/                   Brand elements / illustrations (planned)
```

## What's mirrored here today

| Folder | Contents |
|--------|----------|
| `logos/global/` | 38 files — 4 logo configurations × ~5 color variants × {PNG, EPS} |
| `logos/chapters/san-diego/` | 16 files — 2 configurations × 4 color variants × {PNG, EPS} |
| `templates/` | `eo-powerpoint-template.pptx` + `.potx` (EO Global template, file ID 7872G_v01) |

Each logo is provided as **PNG** (screen, web, slide decks) and **EPS** (vector source for print). The repo intentionally mirrors only the RGB subset to keep clone size manageable — for CMYK, Pantone, JPG, or TIFF, re-download from the official portal links below.

## Authoritative sources

The files in this directory are **convenience mirrors** for use by EO members and chapters. The **authoritative sources** are always the official EO Brand portal and member portal:

| Asset | Authoritative source |
|-------|---------------------|
| Global logos | [member.eonetwork.org → Brand Resources](https://member.eonetwork.org/Documents/Brand%20Resources/EO%20Global%20Logo%20Package.zip) |
| Chapter logos | [brand.eonetwork.org/chapter-resources](https://brand.eonetwork.org/chapter-resources/) |
| Roboto font | [Google Fonts](https://fonts.google.com/specimen/Roboto) |
| Templates | [brand.eonetwork.org/brand-templates](https://brand.eonetwork.org/brand-templates/) |
| Brand elements | [brand.eonetwork.org/brand-elements](https://brand.eonetwork.org/brand-elements/) |
| Photography (Asset Hub) | [brand.eonetwork.org/asset-hub](https://brand.eonetwork.org/asset-hub/) — login required, do not mirror |

If a file in this directory ever conflicts with the authoritative source, **the authoritative source wins.** Re-download from the official location.

## What gets mirrored here, what doesn't

**Mirrored** (because members benefit from one-click access):
- ✓ Global EO logos (all configurations and color variations)
- ✓ Chapter logos for chapters represented in this hub
- ✓ Roboto font files
- ✓ Public brand element files (illustrations, doodles)
- ✓ The Brand Guidelines PDF

**Not mirrored** (login-protected or sensitive):
- ✗ EO Asset Hub photography — the photo library is licensed for member use only
- ✗ Internal templates with member-specific or financial data
- ✗ Sponsor materials beyond what each chapter chooses to publish

## Adding chapter assets

When extending this hub for a new chapter:

1. Download your chapter's logo zip from the [official chapter resources page](https://brand.eonetwork.org/chapter-resources/).
2. Create a new directory: `assets/logos/chapters/<your-chapter-slug>/` (lowercase, hyphenated slug matching your `chapters/<slug>.md` file).
3. From the EO zip, pull only the **RGB** subset — both `RGB/<config>/PNG/*.png` and `RGB/<config>/EPS/*.eps`.
4. Rename each file to the pattern `eo-<slug>-<config>-<variant>.<ext>` — e.g.:
   - `EO_<Chapter>_RGB_primary.png` → `eo-<slug>-primary-color.png`
   - `EO_<Chapter>_RGB_stacked black.png` → `eo-<slug>-stacked-black.png`
5. Variants in the EO packages: `color` (the default — sometimes labeled "primary" in the source), `black`, `white`, `inverse`. Map "primary"/the default to `color` for consistency across chapters.
6. Skip CMYK and Pantone variants — point users to the official portal for print-quality assets.

## License & redistribution

The EO logo, chapter logos, brand elements, and Roboto are subject to their respective licenses:

- **EO logos and brand elements** are property of the Entrepreneurs' Organization. Use is permitted for authorized EO members, staff, vendors, and partners as governed by EO's Brand team. Do not redistribute outside that scope.
- **Roboto** is licensed under the Apache License 2.0 — free to use, modify, and distribute.

For any uncertainty about permitted use, contact `brand@eonetwork.org`.
