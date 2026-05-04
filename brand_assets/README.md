# brand_assets/

Drop owner-supplied real assets here BEFORE running `lsb-build`.

## What goes here
- **Logo:** any file matching `logo*` (e.g. `logo.png`, `logo-dark.svg`) — auto-detected as the logo and rendered in the topbar + footer.
- **Photos:** real photography of the team, trucks, finished projects, before/after shots. These replace `placehold.co` URLs in the hero, service cards, and about section.
- **Brand color guide:** if the owner sent a one-pager with hex codes, drop a `colors.md` or `brand-guide.pdf` here. The build skill will read hex values from it instead of picking custom colors.

## What does NOT go here
- Reference designs (competitor sites, layouts you want to match) — those go in `../reference_images/`.
- Stock photos you found yourself — only use real photos the owner supplied. Stock images go in the build via `placehold.co` placeholders or, if the brief specifies, Unsplash queries.

## What happens if this folder is empty
The build skill falls back to `https://placehold.co/WIDTHxHEIGHT` placeholders. The page still renders and looks reasonable, but real photography always converts better — push the owner for at least 1-2 photos before sending the preview to the client.
