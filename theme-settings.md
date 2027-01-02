# Theme settings

Open **Settings → Content → Themes & Modules**, pick Quarterbound Pro and open its theme settings. Every setting below
applies to the whole site. Leave a setting empty to keep the theme default.

## Branding

| Setting | What it does |
|---|---|
| **Color preset** | The accent colour for links, labels and the thin signature rule. Default: Claret. |
| **Paper tone** | Page background for the presets: **Warm** (soft ivory, default) or **Cool** (near-white). |
| **Accent color**, **Ink color**, **Paper color** | Used only with the **Custom** preset. |
| **Logo (dark)** | Your mark for light backgrounds. Falls back to the primary logo in your account's brand kit. |
| **Logo (light)** | A light or white mark for the dark footer. Falls back to the dark logo. |
| **Favicon** | Browser tab icon, a square PNG or SVG of at least 32×32. Empty by default: the favicon from your brand kit is used, and without one the theme's own mark. |
| **Default share image** | Used by social networks when a page has no featured image. 1200×630 recommended. Empty by default: the theme then uses its photo of a quiet office, so upload your own before launch. |

### Colour presets

A preset changes only the accent. Text (ink) and background (paper) stay the same, so text
contrast is safe in every preset.

| Preset | Accent | Contrast on warm paper (default) | Contrast on cool paper |
|---|---|---|---|
| Claret (default) | `#A4303F` | 6.2:1 | 6.6:1 |
| Navy ledger | `#1F3A5F` | 10.4:1 | 11.1:1 |
| Forest ledger | `#2F5D46` | 6.8:1 | 7.3:1 |
| Graphite (no accent) | `#16181D`, the same as the text | 16.0:1 | 17.1:1 |
| Oxide | `#8A4B2A` | 6.1:1 | 6.5:1 |

The paper is `#F6F3EE` (warm) or `#FBFBF9` (cool); the ink is `#16181D`.

### Custom colours

Choose **Custom (use colors below)** and set:

- **Accent color:** keep at least 4.5:1 contrast against the paper (check it with any
  contrast checker), because the accent is used for text links and labels.
- **Ink color:** the text colour. Keep it dark.
- **Paper color:** the page background. Keep it light.

Muted text, hairlines, tinted panels, the dark band and the footer colours are all mixed from
these three automatically, so the whole site follows your brand.

## Typography

| Setting | Default | What it does |
|---|---|---|
| **Heading font** | Newsreader 400 | Headings and display text. Size, not weight, carries the hierarchy. |
| **Body font** | Newsreader 400, 18px | Reading text, with 1.65 line height and about 68 characters per line. |
| **Interface font** | Inter 500 | Navigation, buttons, form fields and small labels. |
| **Type scale preset** | Editorial | **Editorial** is the full scale (display headings up to 120px). **Compact** sets display, H1 and H2 at 0.85× for denser pages. |
| **Display weight** | Light | Weight of the hero heading, page titles and the closing phrase. **Light** (300) loads one more cut of a Google heading font; other fonts use regular. |
| **Links → Color / Hover color** | empty | Override the link colours. Empty follows the preset. |
| **Headings → H1 font … H6 font** | Heading font (H6: Interface font) | A typeface per heading level, for example a sans for H3 card titles while H1 and H2 stay serif. Each level follows its base font until you pick another. Sizes and weights still come from the type scale. |

## Layout

| Setting | Default | What it does |
|---|---|---|
| **Container width** | 1200 | Maximum width of the content column, in pixels. |
| **Section spacing** | 128 | Vertical space around sections. At 128, each Quarterbound section gets 100px above and below on wide screens and 50px on phones and tablets; the value scales the same way when you move it. The hero and blog pages use up to the full value (at least 64px). |
| **Radius scale** | None (0px) | Corner radius of forms and fields, dropdown menus and icon buttons: None, Subtle (4px), Medium (10px), Rounded (16px). Buttons are always pills by design; avatars stay round. |
| **Photo treatment** | Mono | How photos look in Team grid, Testimonials, About intro, Story and Image + text. **Mono**: black and white. **Duotone**: tinted with the accent. **None**: original colour. Logos, the hero image and blog images always keep their colours. |

## Header

| Setting | Default | What it does |
|---|---|---|
| **Layout** | Logo left, nav + CTA | Five structures: *Logo left, nav right* · *Logo left, nav + CTA* · *Logo center, nav below* · *Split nav, logo center* · *Wordmark center, nav cells below* (menu items as equal cells between hairlines). |
| **Sticky header** | On | Keeps the header visible while scrolling. |
| **Logo** | empty | A header-only logo, if it differs from **Branding → Logo (dark)**. |

The menu, call to action and search icon are set in the header module itself (see
[Sections and modules → Header](sections-and-modules.md#quarterbound-header)).

## Footer

The footer is a dark (ink) band with light text. It follows the colour preset.

| Setting | Default | What it does |
|---|---|---|
| **Layout** | Mega, three columns | **Mega, three columns**: three columns (brand, offices, newsletter). **Brand left, links right**: brand and newsletter, offices hidden. **Centered minimal**: one centred column, offices hidden. |
| **Logo** | empty | A footer-only logo, if it differs from **Branding → Logo (light)**. Use a light version, since the footer is dark. |

## Buttons

Applies to theme buttons, HubSpot CTAs and form submit buttons, including **Style** and **Hover**. Colours always follow the
preset (ink fill, paper text) so the text on a button can never become unreadable.

| Setting | Default | What it does |
|---|---|---|
| **Style** | Solid | **Solid**: ink fill. **Outline**: 1px ink line. **Ghost**: no fill or line. **Text link**: underlined text. |
| **Size** | Medium | Minimum height of every button: Small 40px, Medium 48px, Large 56px. Outline, ghost and text buttons also get the padding (10×20, 14×28, 18×36px); solid buttons with the arrow keep their pill padding. |
| **Hover** | Darken | **Darken**: the fill shifts slightly. **Invert**: a solid button turns into an outline. |
| **Border** | width 0 | Border for solid buttons. |

## Forms

Applies to every HubSpot form on the site. Empty settings follow the preset.

| Setting | Empty means |
|---|---|
| **Background** | Transparent form wrapper |
| **Border** | No outline around the form |
| **Label color** | Muted ink |
| **Field border** | A mid-tone of ink and paper |
| **Field background** | Transparent |
| **Field text** | Ink |
| **Button background** | The Buttons settings (ink fill) |
| **Button text** | The Buttons settings (paper text), also on hover |
| **Button hover background** | A slightly lighter shade of the button background |

Two-column form rows (set in the HubSpot form editor) show side by side on desktop and stack
on phones.
