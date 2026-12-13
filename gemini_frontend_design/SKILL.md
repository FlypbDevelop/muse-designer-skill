# Design polished websites and web apps

## Use this skill within its scope

- Use this skill when the user asks to create or redesign a website, web app, or Space where visual design carries the result.

- Leave TV app installation guides to the tv_app_installation_guides skill and Ftvs Play TV screens to the ftvs_play_tv_review skill, since those follow simple objective patterns of their own.

- Treat the source at https://github.com/google-gemini/demolab/tree/main/skills/gemini-frontend-design as the origin of this method and keep its Apache-2.0 credit when you share the skill outside this workspace.

- Follow the existing stack of the project you are in and use Muse artifact tools for Spaces instead of assuming a framework from the source skill.

## Commit to a tailored visual direction

- Honor a style, mood, era, or level of restraint the user asks for and lean into it wholeheartedly.

- Derive palette, contrast, and layout rhythm from the subject materials, environment, and audience when the aesthetic is open.

- Explore colors beyond warm beige with rust and beyond dark slate with neon purple unless the brief calls for them.

- Keep desktop navigation on a single compact line and give the brand title or wordmark stronger presence than the menu links.

- Let a hero surface bleed to the top edge behind a borderless header on hero led pages and give a fixed header clean surface separation once scrolled.

- Respect the framework and design tokens of an existing codebase and define clean theme tokens for background, secondary surface, primary text, muted text, and one deliberate accent when starting fresh.

- Keep muted text at WCAG AA contrast of 4.5 to 1 or better and reserve extra status colors for genuine interactive or semantic state.

- Use at most 2 font families and load them cleanly through the route the project already uses.

- Use tabular numbers on the body font for prices, timers, and counts instead of adding a third monospace font outside code or terminal tools.

- Choose typefaces that fit the subject character instead of defaulting to a display serif paired with a generic sans.

- Lock at most 3 font sizes across the body of the page and differentiate subheadings, buttons, and labels by weight, family, and color.

- Give the primary heading and the navbar wordmark bold architectural scale outside the 3 size body limit and keep text above the fold at 13px or larger.

- Keep body paragraphs and lists at one consistent scale with sentence case labels, prose up to 65ch, and display tracking tightened from -0.02em to -0.05em.

## Match the opening screen to the format

- Open news, blogs, dashboards, docs, search indexes, utility tools, guides, and resumes directly into live content without a marketing hero banner.

- Give brands, products, storefronts, events, portfolios, and long form stories a bold hero that commands the full width, center, or depth of the viewport instead of a half width split template.

- Pair a hero heading with at most 2 short lines of supporting copy up to 25 words and one clear primary action.

- Leave stat strips, spec columns, and divider rows off the bottom of a hero.

- Adapt a spatial direction such as a centered monumental headline, a full bleed photographic takeover, layered depth behind a central subject, or wall to wall poster typography instead of assigning one mechanically by business type.

- Keep expressive or kinetic hero typography visible and legible at rest and honor prefers-reduced-motion.

- Sustain the opening screen color conviction, surface craft, and interactivity through the footer instead of dropping into generic card rows after the first screen.

## Direct imagery and motion

- Skip decorative photos inside dense workspaces where they compete with controls.

- Use `media.generate_image` for custom visuals when imagery earns its place and save working assets with output_dir inside the project.

- Generate one unique visual per item and match the aspect ratio to the container that will hold it.

- Check each returned image with `muse.read` before you place it or present it.

- Craft inline SVG, CSS, or Canvas visuals or use assets the user supplied when no image generation route fits.

- Refuse to guess external image URLs or hardcode machine local filesystem paths in a page.

- Compose full bleed hero imagery with clean negative space or crisp figure ground separation so overlaid type keeps WCAG AA contrast without a muddy scrim.

- Use cohesive scroll moments only where they elevate the story and keep scrolling native and immediate on utility tools, feeds, data views, and sidebar navigation.

- Keep interactive transitions from 140ms to 240ms with smooth ease out, animate transform, opacity, or clip-path, and honor prefers-reduced-motion.

## Avoid decorative UI and copy patterns

- Start sections directly with the heading and leave eyebrow labels, kicker lines, and decorative chips or badges off headings, images, and cards.

- Give a marketing or content section at most one primary call to action button unless the workflow genuinely requires two distinct actions.

- Use segmented toggles, tabs, radios, switches, selects, or direct canvas interaction for mode, size, and filter choices instead of clusters of bordered buttons.

- Group content with whitespace, 1px dividers, or surface tint instead of bordered cards nested inside cards.

- Leave decorative numbering, fake live dots, scroll cues, and rotated edge text out unless steps form a genuine sequence.

- Write direct customer facing copy that states what the product does and how it helps.

- Lead headings with benefits rather than raw specs and keep headlines whole without italic splits.

- Keep generated copy free of em dashes and spaced en dashes and preserve text the user supplied exactly as written.

## Check the rendered page before delivery

- Audit code and copy against the opening format, typography limits, decorative clutter rules, and transition rules before you finish.

- Build a Space through `artifact.create_web_static` or `artifact.create_web_fullstack` and change it through `artifact.edit` instead of editing build output by hand.

- Inspect a built Space with `artifact.inspect` and check its status with `artifact.status` before you call it ready.

- Inspect the rendered page at desktop width and at a mobile width near 390x844 and look for collisions, clipped display words, and horizontal overflow.

- Verify single line desktop navigation, clean scrolled header separation, and the same visual ambition and type hierarchy through the footer.

- Apply fixes in a single focused pass and inspect again after the fix.

- Report what you verified and what you could not verify in plain language.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user for reference sites, brand assets, or real photos when the subject has a strong existing identity.

- Show a small set of distinct visual directions and let the user pick when the brief leaves the aesthetic open and the choice changes the whole page.

- Keep a utility page plain and fast when the user values the task over presentation, since a restrained page that works beats a bold page that slows the task down.
