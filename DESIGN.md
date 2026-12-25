# ZAISEN Storefront Design Contract

## Brand overview
ZAISEN presents handcrafted wooden home décor, kitchen and dining pieces, lighting, sculptures, clocks and gifts to UK shoppers. The storefront should feel warm, considered and trustworthy, with the material and the care behind each piece doing the talking.

## Design thesis
Let natural wood, careful craftsmanship and clear service lead the story — expressed through calm editorial layouts, confident serif typography and restrained walnut details.

## Colors
- Ivory — #FFFFFF — `--zaisen-ivory` — primary page surface.
- Espresso — #28221D — `--zaisen-espresso` — primary text and dark contrast surfaces.
- Walnut — #77523A — `--zaisen-walnut` — primary interactive accent and links.
- Green — #39463A — `--zaisen-green` — supporting brand color.
- Brass — #B69A6A — `--zaisen-brass` — restrained rules and small accents, not small body text.
- Linen — #EBE6DE — `--zaisen-linen` — secondary surface and quiet panels.
- Rule — #DCD6CD — `--zaisen-rule` — separators and borders.

Use the semantic theme variables rather than introducing new page-wide colors. Keep text contrast strong; brass is an accent, not a small-text color.

## Typography
- Body: the active theme body font, currently Inter via `--font-body--family`. Use for paragraphs, controls, captions and metadata.
- Headings: the active theme heading font, currently Cormorant via `--font-heading--family`. Use for editorial headlines and section titles.
- Use the theme's font loading mechanism only. Do not add an external font provider.
- Headings use a tight line-height and fluid sizes; prose uses a comfortable readable measure and line-height.

## Spacing and composition
- Follow the theme's centered page-width rhythm and responsive gutters.
- Use generous but controlled whitespace, a clear 12-column editorial grid and intentional section separation.
- Prefer fine rules and restrained borders over heavy shadows. Keep radii subtle and consistent with the page's editorial treatment.
- Let product and workshop imagery carry the visual story. Crop deliberately and preserve clear mobile stacking.

## Components
- Primary actions: walnut fill, ivory text, simple rectangular shape and clear hover/focus states.
- Secondary actions: text links or quiet outlined controls with walnut color.
- Editorial panels: ivory or linen surfaces with rule borders.
- Dark contrast panels: espresso surface with ivory text and brass used sparingly for dividers.
- Trust content: link to real public customer feedback; do not invent review counts, shop-wide ratings, guarantees or service hours.
- Contact details: show only the approved public email and phone number on the Why Trust page.

## Dos and Don'ts
- Do use the theme's existing color and font variables.
- Do use real ZAISEN product and workshop imagery.
- Do keep customer-facing copy clear, human and specific.
- Do keep UK delivery information consistent with the Shipping Policy.
- Do use one approved email address and one approved phone number on the Why Trust page.
- Do not show the LLC/legal entity name, registered office, Colorado registration or a US business mailing address on the Why Trust page.
- Do not claim 24/7 support or imply a verified aggregate Etsy rating.
- Do not label natural wood variation as a defect or claim every product is made from wood alone when a design uses functional fittings.
- Do not add external Google Fonts, generic gradients, decorative badges or unnecessary animation.

## Motion philosophy
Use motion only to add a little depth to imagery and help the page feel considered. Keep interactions subtle, avoid motion that hides essential copy, and fully respect reduced-motion preferences.
