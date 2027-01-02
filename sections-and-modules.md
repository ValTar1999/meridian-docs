# Sections and modules

**Modules** are the building blocks: a hero, a stats row, a testimonial. **Sections** are
ready-made page sections, each holding one module (or a few) with sample content filled in.
Add a section from the **Sections** tab in the page editor, then edit its module.

## Sections

All 22 sections are in the editor's **Sections** tab.

| Section | Module inside | Used in templates |
|---|---|---|
| About intro | [About intro](#about-intro) | About |
| Accordion | [Accordion](#accordion) | Services |
| Contact band | [Contact band](#contact-band) | Home, About, Services, Contact, Landing page |
| Call to action | [Call to action](#call-to-action) | Home, Services |
| Goal grid | [Goal grid](#goal-grid) | — |
| Hero | [Hero](#hero) | Home (Landing page uses the Hero module directly) |
| How we work | [Process](#process) | Home, Services |
| Image + text | [Image + text](#image--text) | About, Services (as the page title) |
| Industries | [Industries](#industries) | Landing page |
| Logo bar | [Logo bar](#logo-bar) | Services |
| Pricing | [Pricing card](#pricing-card) ×3 with HubSpot payment links | — |
| Pricing table | [Pricing table](#pricing-table) | Services, Pricing |
| Publications | [Publications](#publications) | Home |
| Rich text+ | [Rich text+](#rich-text) | — |
| Services index | [Cards grid](#cards-grid) | Home, Services |
| Stats | [Stats](#stats) | Services |
| Story | [Story](#story) | About |
| Team grid | [Team grid](#team-grid) | — |
| Technologies | [Technologies](#technologies) | — |
| Testimonials | [Testimonials](#testimonials) | Home, About |
| Timeline | [Timeline](#timeline) | About |
| Why clients stay | [Why choose us](#why-choose-us) | Home |

### Composing a page

- **One H1 per page.** The Hero always uses H1. Contact band and Image + text have a
  **Heading level** field: set it to H1 only when that section opens the page. The Pricing
  table has one too.
- **One Band per page.** The Band background is a deep accent panel; used once, it gives the
  page a single strong moment. Tone is the quiet alternative and can repeat.
- **Alternate surfaces.** Paper, Tone and Band (and the Call to action's Ink surface) read best
  when neighbouring sections differ.

## Shared fields

Most section modules have these:

- **Label**: the small uppercase line that sits in the left margin on wide screens and above
  the heading on phones. Leave it empty to hide it.
- **Background** *(Paper / Tone / Band)*: **Paper** is the page background. **Tone** is a quiet
  tinted panel. **Band** is a deep accent band with light text; use one per page.
- **Padding top** and **Padding bottom** *(Style tab)*: the space above and below the section,
  set by **Layout → Section spacing** in theme settings (100px on desktop and 50px on phones at
  the default). Turn one off to butt two sections together.

Fields described as *repeatable* are lists: add, remove and drag items to reorder them.

## Modules

Fields are listed as they appear in the editor.

### Quarterbound header

Part of the global header or footer; edit it there, not on a page.

- **Logo** *(image)* — Header logo. Use a dark version: the header bar is always light. Leave empty for the logo from Theme settings → Header or Branding, then the logo in your brand kit.
- **Wordmark text** *(text)* — Your firm's name set in the display serif in place of the logo. Clear it to show the logo image instead.
- **Home link label** *(text)* — Screen-reader name for the logo link, used only when no alt text or company name is available. Not shown visually.
- **Organization name** *(text)* — Your company name for search engines (schema.org Organization markup on every page with this header). Leave empty to skip the markup.
- **Menu** *(menu)* — HubSpot navigation menu. Edit items under Settings → Content → Navigation menus.
- **Max levels** *(number)* — How deep the menu tree expands. 2 is typical for a header; 3 for a dense professional sitemap.
- **Show CTA** *(on/off)* — Adds a button slot after the nav (and inside the mobile drawer). Turn off for a nav-only header.
- **CTA text** *(text)* — Label of the header link or button.
- **CTA link** *(link)* — Where the header CTA goes. Point this at a contact or meeting page.
- **Call to action style** *(choice, Text link / Small button)* — Text link: underlined, quiet. Small button: a compact ink button.
- **Show search** *(on/off)* — A search icon that opens a search field. Results use the theme's search results page.
- **Search label** *(text)* — Screen-reader name of the search icon and the field placeholder.
- **Skip link text** *(text)* — First link on every page: hidden until a keyboard user presses Tab, then jumps past the header to the content. Read by screen readers.
- **Navigation label** *(text)* — Accessible name for the primary nav. Screen readers announce this; it is not shown visually.
- **Mobile menu title** *(text)* — Visible heading at the top of the mobile menu panel.
- **Open menu label** *(text)* — Accessible name for the mobile menu button.
- **Close menu label** *(text)* — Accessible name for the drawer close button.
- **Submenu label prefix** *(text)* — Prefix for submenu toggle buttons, e.g. “Show submenu for Services”.
- **Background** *(choice, Paper / Tone; Style tab)* — Paper = page background. Tone = the quiet warm surface used for tone sections. Both keep dark text and the dark logo.

### Footer

Part of the global header or footer; edit it there, not on a page.

- **Logo** *(image)* — Footer logo. The footer is dark, so use a light version of your logo. Leave empty for the logo from Theme settings → Footer, or Branding → Logo (light).
- **Wordmark text** *(text)* — Your firm's name set in the display serif in place of the logo, in the wordmark row (or the first column when the row is off). Clear it to show the logo image.
- **Show wordmark row** *(on/off)* — A large wordmark over a full-width rule at the top of the footer: the wordmark text, or the logo when the text is empty. Off: it sits in the first column.
- **Tagline** *(text)* — One line under the wordmark. Leave empty to hide.
- **Email** *(text)* — Underlined accent link under the logo.
- **Social links** *(group, repeatable)* — Social icons shown in the footer (up to 8). Add your profile URL to each; a network without a URL is hidden.
  - **Network** *(choice, Instagram / WhatsApp / Facebook / LinkedIn / X / YouTube)* — Icon style for this social item.
  - **Link** *(link)* — Profile URL. Opens in a new tab by default.
  - **Accessible name** *(text)* — Screen-reader name for the icon link (required).
- **Social list label** *(text)* — Accessible label for the social links list.
- **CTA text** *(text)* — Footer button label next to the email.
- **CTA link** *(link)* — Destination for the footer CTA.
- **Offices heading** *(text)* — Small label above the office columns.
- **Offices** *(group, repeatable)* — Office contacts shown in the footer (up to 6); remove all to hide the block.
  - **City** *(text)* — City or region label for this office.
  - **Phone** *(text)* — Phone shown under the city. Use a dialable format.
  - **Address** *(text)* — Street address line for this office.
- **Newsletter heading** *(text)* — Line above the newsletter field. Shown only when a form is chosen.
- **Newsletter form** *(HubSpot form)* — A HubSpot form with a single email field reads best.
- **Copyright line** *(text)* — Shown after © and the current year, which are added automatically.
- **Legal links** *(group, repeatable)* — Links in the bottom bar, e.g. Privacy, Terms, Cookies.
  - **Text** *(text)* — Link label, e.g. Privacy.
  - **Link** *(link)* — The page this label opens. Create the page first: /privacy, /terms and /cookies are examples and show a 404 until those pages exist.
- **Disclaimer** *(rich text)* — Small print under the bottom bar: regulatory disclosures, registration details. Leave empty to hide.
- **Background** *(choice, Ink / Accent band; Style tab)* — Ink = the dark ink band. Accent band = the deep accent colour used for band sections. Both use light text and the light logo.

### Quarterbound menu

- **Menu** *(menu)* — HubSpot navigation menu to display. Edit menus under Settings → Content → Navigation menus.
- **Max levels** *(number)* — Determines the number of menu tree children that can be expanded in the menu
- **Navigation label** *(text)* — Accessible name of the menu for screen readers, e.g. Main menu.
- **Submenu button label** *(text)* — Screen-reader text for the submenu toggle; the menu item name is added after it.
- **Styles** *(group, Style tab)* — Colors and borders for the menu and its drop-downs.
  - **Text** *(group)* — Top-level menu link styling.
    - **Color** *(colour)* — Color of top-level menu links; hover and active shades are derived from it. Leave empty to use the theme color.
  - **Drop downs** *(group)* — Styling for submenu drop-downs.
    - **Text** *(group)* — Drop-down link text styling.
      - **Color** *(colour)* — Color of links inside drop-downs; leave empty to use the theme color.
    - **Background** *(group)* — Drop-down panel background.
      - **Color** *(colour)* — Background color and opacity of drop-down panels; leave empty to use the theme color.
    - **Border** *(group)* — Drop-down panel border.
      - **Border** *(border)* — Border around drop-down panels; leave empty for no custom border.

### Social follow

- **Social links** *(group, repeatable)* — Social profile icons to show (1-8); drag to reorder.
  - **Social account** *(choice, Instagram / WhatsApp / Facebook / LinkedIn / X / YouTube / Pinterest / Email / Website / Custom icon)* — Network whose icon is shown; pick Custom icon to choose your own.
  - **Custom icon** *(icon)* — Icon used when Social account is set to Custom icon.
  - **Social link** *(link)* — Profile URL or email address the icon links to.
  - **Accessibility options** *(group)* — Accessibility settings for this icon link.
    - **Title** *(text)* — Screen-reader name for the icon link, e.g. Follow us on Instagram (required).
- **Styles** *(group, Style tab)* — Visual settings for the social icons.
  - **Alignment** *(group)* — Horizontal position of the icon row.
    - **Alignment** *(alignment)* — Aligns the icons left, center or right within the column.

### Quarterbound button

- **Button text** *(text)* — Text shown on the button; keep it short (1-3 words).
- **Button link** *(link)* — Where the button goes: a page, URL, file, email address or CTA. With no link the button shows only in the editor, not on the live page.
- **Style** *(choice, Solid / Outline / Round)* — Solid: a filled button. Outline: a 1px line. Round: a large 280px circle for one standout call to action.
- **Show arrow** *(on/off)* — Arrow (→) after the label. On the round CTA it appears on hover.
- **Styles** *(group, Style tab)* — Visual settings for this button.
  - **Alignment** *(group)* — Horizontal position of the button inside its column.
    - **Alignment** *(alignment)* — Aligns the button left, center or right within its column.

### Hero

- **Label** *(text)* — Small uppercase label. Sits in the left margin on wide screens and above the heading on mobile. Leave empty to hide.
- **Heading** *(text)* — The page heading (H1). Aim for 2–5 words per line; it wraps at about 16 characters on desktop.
- **Heading emphasis** *(text)* — A word or phrase from the heading to set in italics. Must match the heading text exactly; ignored if it doesn't. Leave empty for no italics.
- **Description** *(text)* — Supporting line under the heading, about 52–60 characters per line. Leave empty to hide.
- **Button text** *(text)* — Hero CTA label. Leave empty to hide the button.
- **Button link** *(link)* — Where the hero button goes, e.g. a contact page or the #contact section.
- **Show button icon** *(on/off)* — Arrow (→) after the button label. Off by default: the primary button reads cleaner without it.
- **Secondary text** *(text)* — Optional second button with an outline, next to the main one. Leave empty to hide.
- **Secondary link** *(link)* — Where the secondary text link goes. The link is hidden when its text or URL is empty.
- **Image** *(image)* — Optional. Shown across the full width below the text, cropped to a wide 21:9 frame — not as a background. A wide landscape photo works best; clear it to show the hero as text only.
- **Image caption** *(text)* — Optional small caption under the image.
- **Padding top** *(on/off, Style tab)* — On: space between the header and the hero heading. Off: the heading sits close under the header.
- **Padding bottom** *(on/off, Style tab)* — Desktop 100px, mobile 50px. Turn off to remove bottom spacing.

### Image + text

- **Image position** *(choice, Image right / Image left)* — Place the image to the left or right of the copy on desktop. On mobile the image stacks under the text.
- **Label** *(text)* — Small uppercase label above the heading. Leave empty to hide.
- **Heading** *(text)* — Main title for this row. Keep it to one idea.
- **Heading level** *(choice, H1 (page title) / H2 / H3)* — Use H1 when this is the first section of the page, so the page has exactly one H1.
- **Copy** *(text)* — Supporting paragraph. One or two sentences work best.
- **CTA text** *(text)* — Underlined text link under the text. Leave empty to hide.
- **CTA link** *(link)* — Destination for the CTA button. Hidden when CTA text is empty.
- **Image** *(image)* — Optional. Without an image the text spans the full width.
- Also: **Padding top** and **Padding bottom**, as described under [Shared fields](#shared-fields).

### About intro

- **Label** *(text)* — Small uppercase label in the left margin. Leave empty to hide.
- **Heading** *(text)* — Main heading of the about intro section.
- **Copy** *(text)* — Intro paragraph shown next to the heading; plain text, keep it to a few sentences.
- **Stats** *(group, repeatable)* — Key figures shown under the intro (up to 8); remove all items to hide the row.
  - **Value** *(text)* — The number or short figure, e.g. 10 or 200+.
  - **Caption** *(text)* — Short label explaining the figure, e.g. years in industry.
- **Figure style** *(choice, Two-tone / Classic)* — Two-tone: figure and caption at the same size, the caption in grey, each under a hairline. Classic: a large figure with a small caption, columns divided by hairlines.
- **Avatars** *(group, repeatable)* — Team photos shown as a row of round avatars (up to 16); leave empty to hide them.
  - **Photo** *(image)* — Portrait photo; square images crop best. Add alt text with the person's name.
- **More label** *(text)* — Screen-reader text for the arrow link next to the avatars, e.g. Meet the team.
- **More link** *(link)* — Page the arrow link opens; leave empty to hide the link.
- Also: **Padding top** and **Padding bottom**, as described under [Shared fields](#shared-fields).

### Why choose us

- **Label** *(text)* — Small uppercase label in the left margin. Leave empty to hide.
- **Heading** *(text)* — Section heading. Leave empty to hide.
- **Intro** *(text)* — Optional line under the heading.
- **Layout** *(choice, Prose (text) / Tabs)* — Prose: one block of rich text. Tabs: text tabs with a panel each.
- **Body** *(rich text)* — Prose layout only. Two or three short paragraphs read best.
- **Tab list label** *(text)* — Tabs layout only. Screen-reader name for the tab list; not shown. If empty, the heading is used.
- **Tabs** *(group, repeatable)* — Used only in the Tabs layout. Up to 8; the first tab is open by default.
  - **Tab** *(text)* — Short label on the tab button, e.g. Team.
  - **Title** *(text)* — Title shown in the panel when the tab is active.
  - **Body** *(text)* — Text shown in the panel when the tab is active.
- **Anchor ID** *(text)* — Lets other buttons link here with #anchor (default #approach, used by the hero link). Must be unique on the page; leave empty to omit.
- Also: **Background** (Paper / Tone / Band), **Padding top** and **Padding bottom**, as described under [Shared fields](#shared-fields).

### Cards grid

- **Label** *(text)* — Small uppercase label. Sits in the left margin on wide screens and above the heading on mobile. Leave empty to hide.
- **Heading** *(text)* — Section heading. Leave empty to show the list only.
- **Intro** *(text)* — Optional line under the heading.
- **Layout** *(choice, Accordion (large titles) / Index (rows) / Grid (columns))* — Accordion: large serif titles with a + that opens the description, link and what is included. Index: one row per item with a hairline on top. Grid: three columns divided by hairlines; shows item images.
- **Numbered** *(on/off)* — Adds 01, 02, 03… before each item. An item's own Number overrides it.
- **Items** *(group, repeatable)* — Three to six items read best.
  - **Number** *(text)* — Optional. Replaces the automatic number, e.g. A or 10+.
  - **Title** *(text)* — A few words.
  - **Body** *(text)* — One or two sentences.
  - **What is included** *(rich text)* — Optional, Accordion layout only. A short bulleted list shown when the item is open.
  - **Link** *(link)* — Optional. Makes the whole item clickable.
  - **Link text** *(text)* — Shown under the body when the item has a link. Leave empty to hide.
  - **Image** *(image)* — Shown only in the Grid layout, above the number. Optional.
- Also: **Background** (Paper / Tone / Band), **Padding top** and **Padding bottom**, as described under [Shared fields](#shared-fields).

### Process

- **Label** *(text)* — Small uppercase label in the left margin. Leave empty to hide.
- **Heading** *(text)* — Section heading. Leave empty to hide.
- **Intro** *(text)* — Optional line under the heading.
- **Steps** *(group, repeatable)* — Steps in order (up to 8); numbers are added automatically. Three or four read best.
  - **Title** *(text)* — Short name of this step.
  - **Body** *(text)* — One or two sentences describing the step.
- Also: **Background** (Paper / Tone / Band), **Padding top** and **Padding bottom**, as described under [Shared fields](#shared-fields).

### Stats

- **Label** *(text)* — Small uppercase label in the left margin. Leave empty to hide.
- **Heading** *(text)* — Section heading. Leave empty for a bare row of figures.
- **Intro** *(text)* — Optional line under the heading.
- **Stats** *(group, repeatable)* — Short values (12, 140, 98%). Put any suffix in Value (10+, 8–10).
  - **Value** *(text)* — The big number or figure shown first. Keep under ~6 characters when possible.
  - **Caption** *(text)* — Short label under the value.
- **Figure style** *(choice, Two-tone / Classic)* — Two-tone: figure and caption at the same size, the caption in grey, each under a hairline. Classic: a large figure with a small caption, columns divided by hairlines.
- **Columns** *(choice, 2 columns / 3 columns / 4 columns)* — Figures per row on desktop. On phones they stack.
- **Source** *(text)* — Where the figures come from. Shown in small type under the row. Leave empty to hide.
- **Animate count** *(on/off)* — Off by default. When on, plain whole numbers count up once when the row comes into view; values with symbols stay static. Skipped for visitors who prefer reduced motion.
- Also: **Background** (Paper / Tone / Band), **Padding top** and **Padding bottom**, as described under [Shared fields](#shared-fields).

### Logo bar

- **Label** *(text)* — Small uppercase label. Leave empty to hide.
- **Heading** *(text)* — Optional. Leave empty to show only the logo row (common for partner bars).
- **Intro** *(text)* — Optional supporting line under the heading.
- **Logos** *(group, repeatable)* — Client or partner marks. Use SVG or PNG with transparent background. Aim for 5–8 logos for a balanced row.
  - **Company name** *(text)* — Used as image alt text when Alt is empty, and for editor sorting.
  - **Logo** *(image)* — Logo file; shown monochrome at reduced opacity. Without a logo the company name is shown as text.
  - **Alt text** *(text)* — Accessibility label. Defaults to Company name if empty.
  - **Link** *(link)* — Optional. Makes the logo clickable.
- **Layout** *(choice, Centered row / Left-aligned row)* — Row wraps on small screens. Center keeps a balanced partner strip; start aligns left with the content column.
- **Logo max height** *(number, Style tab)* — Pixel height cap for each mark (width stays auto). Typical range 24–48.
- Also: **Padding top** and **Padding bottom**, as described under [Shared fields](#shared-fields).

### Industries

- **Label** *(text)* — Small uppercase label in the left margin. Leave empty to hide.
- **Heading** *(text)* — Section heading. Leave empty to hide.
- **Industries** *(group, repeatable)* — Industry cards (up to 9); drag to reorder.
  - **Title** *(text)* — Name of the industry.
  - **Body** *(text)* — Short description of what you offer this industry.
- **Columns** *(choice, 2 columns / 3 columns)* — Columns on desktop. Tablets use 2; phones use 1.
- Also: **Background** (Paper / Tone / Band), **Padding top** and **Padding bottom**, as described under [Shared fields](#shared-fields).

### Goal grid

- **Heading** *(text)* — Heading shown above the goal grid.
- **Items** *(group, repeatable)* — Tiles in the grid (up to 12); a tile with only an image becomes a photo tile.
  - **Index** *(text)* — Small number shown above the title, e.g. 01; leave empty to hide it.
  - **Title** *(text)* — Title of this goal tile.
  - **Body** *(text)* — Short description of the goal, ideally two lines.
  - **Image** *(image)* — Optional image; with no index, title or body it fills the tile as a photo.
  - **Width** *(choice, Third / Half / Wide)* — Tile width on desktop: a third, half or two thirds of the row.
- Also: **Padding top** and **Padding bottom**, as described under [Shared fields](#shared-fields).

### Story

- **Label** *(text)* — Small uppercase label in the left margin. Leave empty to hide.
- **Heading** *(text)* — Main heading of the story section.
- **Intro** *(text)* — Intro paragraph telling the company story; plain text.
- **Image** *(image)* — Optional wide image above the values.
- **Values** *(group, repeatable)* — Company values listed under the intro (up to 6); remove all to hide.
  - **Index** *(text)* — Optional. Replaces the automatic number (01, 02…).
  - **Title** *(text)* — Name of the value, e.g. Honesty.
  - **Copy** *(text)* — One sentence explaining the value.
- Also: **Background** (Paper / Tone / Band), **Padding top** and **Padding bottom**, as described under [Shared fields](#shared-fields).

### Timeline

- **Label** *(text)* — Small uppercase label in the left margin. Leave empty to hide.
- **Heading** *(text)* — Heading shown above the timeline.
- **Milestones** *(group, repeatable)* — Milestones in chronological order (up to 12).
  - **Year** *(text)* — Year or date label of the milestone, e.g. 2013.
  - **Copy** *(text)* — Short description of what happened.
- Also: **Background** (Paper / Tone / Band), **Padding top** and **Padding bottom**, as described under [Shared fields](#shared-fields).

### Team grid

- **Label** *(text)* — Small uppercase label in the left margin. Leave empty to hide.
- **Heading** *(text)* — Optional section title. Leave empty to show only the people grid.
- **Intro** *(text)* — Optional supporting line under the heading.
- **People** *(group, repeatable)* — Team members. Photo optional; name and role should always be set for accessibility.
  - **Photo** *(image)* — Portrait, cropped to 4:5 and shown in black and white (Theme settings → Layout → Photo treatment). Optional: without a photo the name and role still read as a list.
  - **Name** *(text)* — The person's name as it should appear.
  - **Role** *(text)* — Job title or specialty.
  - **Bio** *(text)* — Optional one-line blurb under the role.
  - **Profile link** *(link)* — Optional. Wraps the card (LinkedIn, bio page, email).
- **Columns** *(choice, 2 columns / 3 columns / 4 columns)* — Desktop columns. Tablet uses 2; mobile uses 1.
- **Show bios** *(on/off)* — When off, bio fields are hidden even if filled.
- Also: **Padding top** and **Padding bottom**, as described under [Shared fields](#shared-fields).

### Technologies

- **Label** *(text)* — Small uppercase label in the left margin. Leave empty to hide.
- **Heading** *(text)* — Heading shown above the technologies list.
- **Intro** *(text)* — Short intro text under the heading; leave empty to hide.
- **Technologies** *(group, repeatable)* — Tools or platforms. Logos are shown monochrome; without a logo the name is shown.
  - **Title** *(text)* — Name of the tool.
  - **Logo** *(image)* — Logo shown in black and white instead of the name. Leave empty to show the name.
- Also: **Padding top** and **Padding bottom**, as described under [Shared fields](#shared-fields).

### Testimonials

- **Label** *(text)* — Small uppercase label in the left margin. Leave empty to hide.
- **Heading** *(text)* — Optional heading above the quote. Leave empty to let the quote stand alone.
- **Layout** *(choice, Single quote / List / Carousel)* — Single: the first quote, large. List: all quotes under hairlines. Carousel: one at a time with arrows.
- **Show photos** *(on/off)* — Shows a small portrait next to the name when one is uploaded.
- **Quotes** *(group, repeatable)* — Single shows the first quote. List shows all quotes. Carousel shows one at a time with arrows.
  - **Photo** *(image)* — Optional portrait, shown only when Show photos is on. Square crop.
  - **Quote** *(text)* — The client's words, one to three sentences. No quotation marks: they are added.
  - **Author** *(text)* — Person’s display name under the quote.
  - **Role** *(text)* — Title and company, e.g. Managing director, Harwell & Co.
  - **CTA text** *(text)* — Optional underlined link under the name, e.g. Read the case. Leave empty to hide.
  - **Project link** *(link)* — URL for the quote CTA (case study or site).
- **Previous button label** *(text)* — Carousel only. Screen-reader label for the carousel’s previous button. Not shown visually.
- **Next button label** *(text)* — Carousel only. Screen-reader label for the carousel’s next button. Not shown visually.
- **Pager format** *(text)* — Carousel only. Page counter between the arrows. {current} and {total} are replaced with numbers; translate the text around them.
- Also: **Background** (Paper / Tone / Band), **Padding top** and **Padding bottom**, as described under [Shared fields](#shared-fields).

### Accordion

- **Label** *(text)* — Small uppercase label. Leave empty to hide.
- **Heading** *(text)* — Section title above the accordion. Leave empty to show only the items.
- **Intro** *(text)* — Optional supporting line under the heading.
- **Items** *(group, repeatable)* — Each item is one question/answer pair. First open item expands on load if Allow multiple open is off.
  - **Question** *(text)* — Visible trigger text for the accordion button.
  - **Answer** *(rich text)* — Expanded content. Keep paragraphs short; links are allowed.
  - **Open by default** *(on/off)* — Opens this item on first load. If Allow multiple open is off, only the first marked item stays open.
- **Allow multiple open** *(on/off)* — On: several panels can stay open. Off: opening one closes the others (classic FAQ).
- **Layout** *(choice, Stacked / Split (intro | accordion))* — Split: label and heading in a left column, questions on the right. Stack: heading above the questions.
- Also: **Background** (Paper / Tone / Band), **Padding top** and **Padding bottom**, as described under [Shared fields](#shared-fields).

### Rich text+

- **Eyebrow** *(text)* — Optional small label above the heading. Leave empty to hide.
- **Heading** *(text)* — Optional section title above the rich text. Leave empty for body-only blocks.
- **Content** *(rich text)* — Main body. Use headings, lists, and links. Avoid pasting huge images here — use Image+text or Cards instead.
- **Width** *(choice, Narrow (prose) / Default / Wide / Full content width)* — Controls max measure of the text column. Narrow is best for long reading; wide suits feature lists.
- **Columns** *(choice, One column / Two columns)* — Two columns splits the rich text flow on desktop. On mobile it always stacks.
- **Text alignment** *(choice, Start / Center)* — Alignment for heading and body.
- **Surface** *(choice, Paper / Sunk / Accent wash; Style tab)* — Paper = page background. Sunk = subtle filled band. Accent wash = light tint for callouts.
- Also: **Padding top** and **Padding bottom**, as described under [Shared fields](#shared-fields).

### Call to action

- **Label** *(text)* — Small uppercase label above the heading. Leave empty to hide.
- **Heading** *(text)* — One short line. Shown large; about 20 characters per line.
- **Copy** *(text)* — Optional sentence under the heading.
- **Primary button text** *(text)* — Main call to action. Shown in the theme button style.
- **Primary button link** *(link)* — Destination for the primary button.
- **Secondary button text** *(text)* — Optional underlined text link next to the button. Leave empty to hide.
- **Secondary button link** *(link)* — Destination for the secondary button.
- **Layout** *(choice, Phrase (one large link) / Stacked / Split (copy | buttons))* — Phrase: the heading becomes one large link to the primary action, across the full width on paper; the buttons and Surface are not used. Stacked and Split show the buttons.
- **Surface** *(choice, Ink / Paper; Style tab)* — Ink: dark band with a light button. Paper: light band with the ink button. Keep one ink section between paper ones. Not used by the Phrase layout, which is always on paper.
- **Padding top** *(on/off, Style tab)* — Outer section spacing above the banner. Desktop 100px, mobile 50px.
- **Padding bottom** *(on/off, Style tab)* — Outer section spacing below the banner. Desktop 100px, mobile 50px.

### Contact band

- **Label** *(text)* — Small uppercase label in the left margin. Leave empty to hide.
- **Heading** *(text)* — Large heading of the contact band.
- **Heading level** *(choice, H1 (page title) / H2 / H3)* — Use H1 when this is the first section of the page, so the page has exactly one H1.
- **Copy** *(text)* — Plain text. The email is shown on its own line below, so don't repeat it here.
- **Email** *(text)* — Shown as a large link under the text. Leave empty to hide.
- **Brief text** *(text)* — Optional underlined text link, e.g. a PDF of your services. Leave empty to hide.
- **Brief link** *(link)* — Where the secondary button goes; the button is hidden if this is empty.
- **Form** *(HubSpot form)* — HubSpot form shown in the band. Choose what happens after submit: inline thank-you message or redirect.
- **Layout** *(choice, Two columns (Home) / One column (About))* — Two columns: heading and email left, form right. One column: everything stacked.
- **Surface** *(choice, Paper / Paper, sunk)* — Sunk is a slightly darker paper, to set the section apart from its neighbours.
- **Anchor ID** *(text)* — Lets other buttons link here with #anchor (default #contact). Must be unique on the page; leave empty to omit.
- Also: **Padding top** and **Padding bottom**, as described under [Shared fields](#shared-fields).

### Pricing table

- **Label** *(text)* — Small uppercase label in the left margin. Leave empty to hide.
- **Heading** *(text)* — Optional section title above the plans.
- **Heading level** *(choice, H2 / H1 (page title))* — Use H1 when this section is the top of the page.
- **Intro** *(text)* — Optional supporting line under the heading.
- **Plans** *(group, repeatable)* — One column per plan. Mark one plan as Featured.
  - **Plan name** *(text)* — Short plan name, shown as a small label at the top of the column.
  - **Description** *(text)* — One short line under the plan name.
  - **Price** *(text)* — Price as shown, e.g. £1,200 or On request.
  - **Price note** *(text)* — Period or condition, e.g. per month.
  - **Features** *(text, repeatable)* — One item per line. Short lines read best.
  - **Button text** *(text)* — Button label for this plan.
  - **Button link** *(link)* — Where the button goes.
  - **Featured** *(on/off)* — Marks the recommended plan: an accent-coloured label above the column and a 2px accent line on top. Use on one plan.
  - **Featured label** *(text)* — Text of the accent label above the featured plan.
- **Columns** *(choice, 2 columns / 3 columns / 4 columns)* — Columns on desktop. Tablets use 2; phones stack.
- **Note** *(text)* — Small print under the table. Leave empty to hide.
- Also: **Padding top** and **Padding bottom**, as described under [Shared fields](#shared-fields).

### Pricing card

- **Product tier** *(rich text)* — Plan name, shown as a small label. A single short line.
- **Product description** *(rich text)* — Short description of who the plan is for.
- **Features** *(text, repeatable)* — One item per line, separated by hairlines.
- **Price** *(text)* — Price as displayed, including currency, e.g. £29.
- **Price timeframe** *(text)* — Billing period shown after the price, e.g. / mo; leave empty to hide.
- **Featured** *(on/off, Style tab)* — Marks the recommended plan: an accent-coloured label above the card and a 2px accent line on top. Use on one card.
- **Featured label** *(text)* — Text of the accent label above a featured card.
- **Button text** *(text)* — Label of the card's call-to-action button.
- **Button target** *(choice, Use a payment link / Other)* — Use a HubSpot payment link (opens checkout), or link the button to any page.
- **Button link** *(link)* — Page or URL the button opens when Button target is Other. With no link the button shows only in the editor, not on the live page.
- **Payment link** *(payment link)* — HubSpot payment link used for checkout; required when Button target is a payment link.
- **Checkout behavior** *(choice, Open in a new tab / Sliding overlay)* — Open checkout in a new tab or in a sliding overlay on the same page.
- **Default text** *(group)* — Screen-reader and button labels used by the checkout overlay.
  - **Close checkout** *(text)* — Label for the buttons that close the payment overlay.

### Publications

- **Label** *(text)* — Small uppercase label in the left margin (above the heading on mobile). Leave empty to hide.
- **Heading** *(text)* — Section heading (H2). Leave empty to hide.
- **Blog** *(blog)* — Blog to pull posts from.
- **Tag** *(tag)* — Optional. Only show posts with this tag. Leave empty to show the newest posts.
- **Number of posts** *(number)* — How many of the newest posts to show (3–6).
- **Show thumbnails** *(on/off)* — Show the featured image as a small thumbnail on the right.
- **Show authors** *(on/off)* — Show the author name under the summary.
- **All posts link text** *(text)* — Link to the blog's main page, under the list. Leave empty to hide.
- Also: **Background** (Paper / Tone / Band), **Padding top** and **Padding bottom**, as described under [Shared fields](#shared-fields).

### Quarterbound post list

- **Show thumbnails** *(on/off, Style tab)* — Show the featured image as a small 3:2 thumbnail on the right. Rows without an image keep the same layout.
- **Show authors** *(on/off)* — Show the author name under the summary.
- **Feature the first post** *(on/off, Style tab)* — On the first page, show the newest post larger, with its image on half the width.
- **Show tag filter** *(on/off)* — Show the blog's tags as text links above the list. The current tag is underlined.
- **All posts label** *(text)* — First link of the tag filter, back to every post.
- **Tag filter label** *(text)* — Read aloud by screen readers for the tag filter; not shown on the page.
- **Newer posts label** *(text)* — Pagination link to the previous (newer) page.
- **Older posts label** *(text)* — Pagination link to the next (older) page.
- **Pagination label** *(text)* — Read aloud by screen readers for the page links; not shown on the page.
- **Empty message** *(text)* — Shown when the listing has no posts.

### Related posts

Global module in the blog post template. In the post editor click it under **Static modules**, then **Open in global content editor**; one change applies to every post.

- **Label** *(text)* — Small uppercase label above the related posts under each blog post.
- **Heading** *(text)* — Heading of the related posts block: up to three newer posts that share the post's first tag.
- **Reading time text** *(text)* — Follows the minutes in the post's byline, e.g. 4 min read. Leave empty to hide the reading time.
- **Show images** *(on/off, Style tab)* — An image beside each related post; a post without a featured image gets a typographic cover.
- **Show authors** *(on/off, Style tab)* — The author's name under each related post.

### Blog labels

Global module in the blog templates. In the blog listing or post editor click it under **Static modules**, then **Open in global content editor**; one change applies to the whole blog.

- **Blog label** *(text)* — Small uppercase label above the title of the blog's main page. Leave empty for "Blog".
- **Author label** *(text)* — Label above the author's name on an author page. Leave empty for "Author".
- **Topic label** *(text)* — Label above the tag name on a tag page. Leave empty for "Topic".
- **Author box label** *(text)* — Read aloud by screen readers for the author box under each post; not shown on the page. Leave empty for "About the author".
- **Show author photo** *(on/off, Style tab)* — The round photo in the author box under each post. Off: the box shows the name and bio only.

