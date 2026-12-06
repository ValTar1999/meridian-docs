# Questions and troubleshooting

## Design

### How do I change a section's colour?

Use the section's **Background** field: **Paper**, **Tone** (a quiet tinted panel) or **Band**
(a deep accent band with light text). Rich text+ offers Paper, Sunk and Accent wash, and the
CTA banner offers Ink or Paper. Modules deliberately have no free colour pickers. Every colour
comes from the theme's colour preset, so text stays readable and the site stays consistent.
To change the colours everywhere, change the preset or use **Custom** in
[theme settings](theme-settings.md#branding).

### Why are my photos black and white?

That is the default **Photo treatment** (Mono). Change it under **Theme settings → Layout →
Photo treatment** to **Duotone** (tinted with the accent) or **None** (original colour). It
affects Team grid, Testimonials, About intro, Story and Image + text. Logos, the hero image and
blog images always keep their colours.

### The footer shows a dark logo on the dark background

The footer is always a dark band. Upload a light or white version of your logo to
**Theme settings → Branding → Logo (light)** or to the footer's own **Logo** field.
Alternatively, type your firm's name into the footer's **Wordmark text** and it is set in
the heading font instead of an image.

### How do I make the header sit over the hero image?

Turn on **Theme settings → Header → Transparent on hero** and upload a **Logo (light)**. The
header then overlays the hero on pages that open with one.

### Can I use my own fonts?

Yes. Pick any font from the HubSpot font list for the heading, body and interface fonts under
**Theme settings → Typography**. If your heading font has no light (300) weight, set
**Display weight** to **Regular**.

### <a id="headings"></a>How should I use headings?

Each page should have exactly one H1, the page title. The Hero always uses H1. Contact band,
Image + text and Pricing table have a **Heading level** field: choose H1 only when that
section opens the page, and H2 otherwise. Section headings in the other modules are H2.

## Content

### How do I connect a form?

Create the form in **Marketing → Forms**, then choose it in the Contact band's **Form** field
or the footer's **Newsletter form**. In the form's own settings choose what happens after
submission: an inline thank-you message or a redirect. Meridian styles all HubSpot forms,
including two-column rows (side by side on desktop, stacked on phones), checkboxes, radio
buttons and consent text.

### The Contact band says to choose a form

That note is shown only in the editor until you pick a form in the module's **Form** field.
Visitors never see it.

### How do I show my latest blog posts on a page?

Add the **Publications** section, choose your blog in its **Blog** field and, optionally, a
**Tag** to show only posts with that tag.

### Can visitors search the site?

Turn on **Show search** in the header module. Results use the theme's Search results system
page.

### The stats don't count up

Counting is off by default. Turn on **Animate count** in the Stats module. Only plain whole
numbers count up; values like 98% or 10+ stay static, and visitors who prefer reduced motion
see the final numbers straight away.

### Some text is in English and I can't find it in the editor

Nearly all visible text lives in module fields. A few short labels are part of the templates:
the "Skip to main content" link for keyboard users, the "min read" note and the "Read on" heading
on blog posts, and the titles of the system pages. Change them in a
[child theme](#how-do-i-add-my-own-code).

## Pages and settings

### I can't choose the 404 or other system pages

Some HubSpot plans don't include the system page settings. HubSpot then uses its own default
pages. The Meridian system templates become available as soon as your plan allows choosing
them.

### Blog posts load slowly on phones

HubSpot's blog comments load an extra script. If you don't use comments, turn them off in the
blog settings; the post template works without them.

### There is a "Created on HubSpot" badge on my site

HubSpot adds it on free plans. It is not part of the theme and goes away on paid plans.

## Code and updates

### How do I add my own code?

Don't edit the theme's files directly: a theme update from the Marketplace would replace your
changes. Create a **child theme** instead (in the Design Manager, right-click the theme and
choose **Create child theme**) and make your changes there. The child inherits everything else
from Meridian, including future updates.

If you add custom CSS, note that colours mixed with the CSS `color-mix()` function stop
HubSpot from scoring your pages in its Lighthouse check. Use plain hex or `rgba()` colours.

### Is the theme accessible?

Meridian is built to WCAG 2.1 AA: text contrast of at least 4.5:1 in every preset, a skip
link, visible keyboard focus, an accessible mobile menu, accordion, tabs and carousel, and
reduced motion for visitors who ask for it. Keep it that way by adding alt text to every image,
using one H1 per page, and checking contrast if you use custom colours.
