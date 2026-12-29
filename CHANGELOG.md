# Changelog

Versions follow semver. A **major** bump means a child theme may need changes: renamed or removed blocks, field names,
template parts, SCSS variables / mixins, CSS custom properties, or filters. Note the migration under the version.

## 3.9.1 — 2026-12-29

- **Fixed: the select caret 404'd on child-theme sites.** `_forms.scss` pointed at `../images/select-caret-down.svg`, which resolves into the child theme once the CSS compiles into the child's `css/`. The caret is an inline data URI now, and `images/select-caret-down.svg` is removed; a child that referenced that file directly needs its own copy.

## 3.9.0 — 2026-11-24

Specificity cleanup and tokenized page-template styles. The blog, footer, search, contact and CPT single templates look slightly different after this update; check them on each site.

- **No `!important` in the form, button and blog styles** (14 removed). A layered `!important` beats unlayered CSS, so a child theme could not override these at all. A child rule that sets the font size or line height of form submit buttons was ignored before and applies now.
- **Form controls:** the chained `input:not():not()…` filters are one `:not()` selector list, which drops their specificity from 0,9,2 to 0,3,2. Nothing renders differently; rules in the same layer no longer need `!important` to beat them.
- **Block partials:** flatter selectors in Tabbed Content (`.asen-tabbed-content .tab`), FAQs and Icon Grid, so a child rule that wins on the front end also wins in the editor, where there are no layers.
- **Page-template partials use the tokens:** `_blog`, `_footer`, `_contact`, `_search` and the new `_singles` take colors, font sizes, spacing and max widths from theme.json and the component variables, with selectors rooted on the template's own class. Gone: the "trevor" font, black text, the navy category select and the orange hovers (text is the theme text color, hovers are `--link-hover-color`). Sizes moved to the nearest preset: footer top padding 80px → `spacing-lg` (100px on desktop), footer bottom bar 50px → `spacing-sm` on tablets and phones (22px), post title → `heading-h4`, teaser title 29px → `font-size-lg`, max widths 1280 / 1024 / 1420px → 1270 / 1000 / 1400px.
- **Fixed: service and product singles were unstyled.** Their rules targeted `body.single-services` / `body.single-products`; the post types are `service` and `product`. They share the team single's two columns now.
- **Fixed:** the theme's product single picked up the WooCommerce wrapper rule (85% width, 100px padding), because both use `body.single-product`. That rule now needs `body.woocommerce` too.
- **Fixed:** the Contact template's right column collapsed into one row below 1024px; it stacks.
- **Removed:** rules for markup the templates no longer print (`.asen-blog-sharing-container`, `article.blog-post header …`, `.headshot-container`, the footer's `li.email` / `li.phone`, the contact `.form-container`), about half of those partials. `_team.scss`, `_services.scss` and `_products.scss` are merged into `_singles.scss`: a child that imported one of them by name imports `singles` instead.

## 3.8.1 — 2026-11-13

- Local Novamira (`includes/mu-plugins/asen-local-novamira.php`): the active state now lives only in the marker file (`app/.asen-novamira-active`). Novamira is added to `active_plugins` on read while the marker exists and stripped from every write, so the local database never lists it and a database pushed to the server no longer activates it there (3.5.0 re-activated it in the database after a pull). Activate / Deactivate still work normally, a database that still lists it is migrated on the next local request, and after a pull it is active on the first request. A server that already has it active needs it deactivated once by hand.

## 3.8.0 — 2026-11-04

Mobile performance.

- **Phone image sizes:** below 640px, collection cards, CPT archive grids and the Icon Grid tell the browser their image is `86vw` wide (the 7% side gutters), and carousel cards `86vw` minus the arrow padding, instead of `100vw`. On a 3× phone a grid card downloads the 1024px file instead of the 1536px one, and a carousel card the 768px one. The alternating layout's stacked rows (below 768px) are `86vw` too.
- **Location Map:** Leaflet's script and the map tiles load only when the map comes within 500px of the viewport, instead of on page load. The map's box keeps its size meanwhile. Leaflet is no longer a dependency of the block's view script; `view.js` loads the registered `leaflet` script itself, so a child theme that re-registers `leaflet` still gets its own copy.

## 3.7.0 — 2026-11-04

Front-end performance pass (ported from a v2 site audit). See AGENTS.md → Performance.

- **Hero priority:** the header logo renders through the new `asen_image_without_priority()`, so a logo over 50,000px² no longer takes the page's one `fetchpriority="high"` from the banner image. Banner slideshow slides after the first get `fetchpriority="low"`.
- **Image sizes:** collection cards (team, services, products, featured blogs, the blog CTA tile), CPT archive grids and the Icon Grid pass a `sizes` attribute for their actual slot width instead of WP's 1024px default, so browsers pick a smaller srcset file. Item templates receive it as `$args['image_sizes']`.
- **WebP:** JPEG uploads are stored as WebP (full size and sub-sizes) at quality 75, via `image_editor_output_format`; WP keeps the uploaded JPEG as the original. Existing images convert when their sizes are regenerated. Falls back to JPEG where the server can't write WebP.
- **YouTube embeds:** a core Embed block with a YouTube URL renders a thumbnail + play button (`includes/embeds.php`, `js/youtube-facade.js`); the youtube-nocookie iframe, with the URL's start time, loads on click. The 1280px thumbnail is used when the video has one (checked once per video, cached).
- **Carousel layout shift:** before Splide mounts, collection carousels show their first page in one row at Splide's slide width (instead of every slide in a multi-row grid that collapsed on mount), plus a pagination placeholder where the dots will appear (`has-pages-lg|md|sm` classes). They and banner slideshows are visible before mount instead of hidden by Splide's CSS, so a slideshow banner image can paint before the footer scripts run. The editor preview shows the carousel's first page the same way.
- **Head:** preconnect hints for the Font Snippets' Typekit and Font Awesome kit hosts are added automatically; WP's emoji detection script and styles are removed.
- **Fewer render-blocking requests:** small stylesheets from wp-content / wp-includes (plugin CSS, core block CSS, Splide, Leaflet) print inline inside `@layer vendor` instead of as `@import`s, capped at 20KB per file and 50KB per page (filter `asen/inline_vendor_css_limits`).
- **Leaflet** (Location Map) is self-hosted in `js/vendor/leaflet` (1.9.4, verified against the previous SRI hashes) instead of loaded from unpkg.

## 3.6.0 — 2026-10-29

- Room for the Asen Pop-Ups announcement banner (plugin 1.8.0+): `--asen-announcement-bar-height` (default `0px` in `_component-vars.scss`) is added to the fixed header's `top` and the body's `padding-top` / `.site-container` min-height in every header position mode, including the admin-bar offsets. The plugin sets it on `<html>` while its banner is pinned above the header and clears it on dismiss, so the header slides down under the bar and back up without theme JS. New CSS custom property, hence minor.

## 3.5.1 — 2026-10-28

- Docs only: AGENTS.md (Dev environment) documents the Local by Flywheel PHP OpenSSL config fix for Novamira key generation. Local's PHP 8.1.x and 8.2.23 builds look for `openssl.cnf` in `/opt/homebrew/etc/openssl@1.1`, which Homebrew no longer ships, so `openssl_pkey_new()` fails and Novamira authorization reports "could not create the OAuth signing keys for this site". The entry covers the one-time per-Mac fix, how to check which bundled PHP builds are affected, and a per-site WP-CLI fallback. No code changes.

## 3.5.0 — 2026-10-27

- Local sites keep Novamira across a WP Engine pull: `includes/mu-plugins/asen-local-novamira.php` (copied into `wp-content/mu-plugins/` by `asen_install_local_mu_plugins()` in `includes/development.php`, only when `wp_get_environment_type()` is `local`) remembers that Novamira was active in a marker file outside the web root (`app/.asen-novamira-active`) and re-activates it on the first request after a pull whose database no longer lists it. A normal Deactivate clears the marker; sites where it was never activated are untouched. Nothing runs on production.

## 3.4.0 — 2026-10-26

- Asen - Banner: new Poster Image field (`video_poster`, shown when Background is Video) renders as the `<video>` element's `poster`, so the frame shows while the video loads and stays in its place where autoplay is blocked (Low Power Mode, data saver). Templates that build the banner with `asen_banner_defaults()` can pass `video_poster` (attachment ID).

## 3.3.2 — 2026-10-26

- Asen - Dynamic Color SVG: the uploaded file's own `width` and `height` on the root `<svg>` are stripped, so the theme's CSS and the block's max width size it instead of the export's fixed pixel size. A file with no `viewBox` gets one from those values first so it still scales.

## 3.3.1 — 2026-10-26

- Builders Only → Page Banners → Default Overlay Opacity is a percentage (0–100, empty = 50%) to match the banner's Overlay field. A value saved as a 0–1 decimal still works: it reads as the percentage it rendered at (so 1 is 100%, not 1%), in the option's field and on the front end, until it is re-saved.

## 3.3.0 — 2026-10-22

- Asen - Banner: Overlay is a percentage (0–100) instead of Site default / None / Light / Medium / Heavy, so the tint can be tuned per banner. Empty is still the site default (Builders Only → Page Banners → Default Overlay Opacity) and 0 is none. Saved radio values keep rendering at the strength they had (light 25%, medium 50%, heavy 75%) and load into the field as that number. The wrapper carries `has-overlay` plus `--banner-overlay-opacity` as an inline custom property instead of the `has-overlay-{default,light,medium,heavy}` classes; `.banner-overlay` always reads the variable.

## 3.2.3 — 2026-10-21

- Off-canvas: the `ul.sub-menu` rules (hidden until toggled, 25px / 20px links, no text-transform) apply only inside `.off-canvas-menu` instead of to every `.sub-menu` on the site, so a child theme's own menus with sub-menus are no longer hidden or restyled by the parent.

## 3.2.2 — 2026-10-19

- Block editor: the content canvas renders at 70% (`zoom` on `.editor-styles-wrapper`, factor in `--asen-editor-zoom`), so text and spacing read closer to their front-end proportions in the narrower editor column. The 3.2.1 image cap and the block heading label divide by the factor so they still land at 200×300px and 22px on screen. Front end unchanged.

## 3.2.1 — 2026-10-19

- Block editor: the `.asen-block-heading` label is 22px, and images inside the editor canvas are capped at 200px wide by 300px tall so large uploads don't blow out the layout while editing. Front end unchanged.

## 3.2.0 — 2026-10-19

- `responsive-heading` and `responsive-paragraph` step down at 1800px, 1500px, 1024px and 640px instead of two breakpoints, with multipliers tiered by the starting size so big type shrinks more than small type. Small sizes stop shrinking on narrow screens: headings of 30px and under keep their size at 640px; paragraphs of 16px and under at 1500px and 1024px, 18px and under at 640px. Mixin signatures are unchanged; everything built on them re-renders at the new sizes.

## 3.1.2 — 2026-10-15

- theme.json is the only color palette when Kadence Blocks is active. Kadence 3.8 saves a default palette, and Kadence then adds those colors plus WordPress's legacy default colors to the block editor, the theme.json palette and the ACF color picker swatches. The theme now reads Kadence's palette as empty. A child theme that wants Kadence's palette back: `add_filter( 'asen/allow_kadence_palette', '__return_true' )`.

## 3.1.1 — 2026-10-15

- Site Options color fields are back to the normal color picker (wheel and hex input), with the theme.json palette as its swatches, instead of 3.1.0's swatch-only palette. They save hex again; a color saved as a palette variable under 3.1.0 still prints.

## 3.1.0 — 2026-10-15

- Footer Options colors are palette-only swatches from theme.json and save the palette variable (`--wp--preset--color--{slug}`), so they follow palette changes. The hard-coded `#999999` / `#000000` / `#FFFFFF` defaults are gone; empty falls back to `_component-vars.scss`.
- Footer Options font sizes (footer, bottom bar, mailing-list title / subtitle, social icons) are theme.json font-size selects (title also offers the heading scale) instead of pixel inputs. Previously saved pixel values still print until the option is re-saved.
- The same for the rest of Site Options: Header, Off-Canvas (including the button repeater), Builders Only links / buttons / page banner (and the Text Properties clone behind the banner eyebrow / title / subtitle), the floating CTA and Page Options' header background are palette-only swatches; the `#000000` / `#FFFFFF` / `#999999` / `#495057` defaults are gone. Off-canvas menu font sizes are heading-scale + font-size selects; off-canvas copyright and button font sizes are font-size selects (the 40 / 30 / 18px field defaults are gone too). Heights, max width, paddings and the breakpoint stay pixel inputs. Previously saved hex and pixel values still print.

## 3.0.1 — 2026-10-14

- Logged-in toolbars render correctly again: the admin bar, plugins' admin-bar items (Yoast) and Query Monitor stay out of the `vendor` cascade layer, where the theme's element rules were beating their ID-scoped rules and pushing admin-bar links out of the bar.

## 3.0.0 — 2026-10-13

First release of v3, split from amplify-lite (which stays frozen for existing sites). Highlights:

- `theme.json` is the token source; SCSS variables alias its CSS custom properties. Cascade layers keep core and plugin CSS below the theme.
- All blocks are `block.json` with native spacing / color / alignment; structure-only SCSS; no inline styles or scripts. Overlapping and dead blocks removed; Asen - Banner replaces the page and front-page banner templates.
- Site Options are CSS variable overrides; one header and one footer layout.
- Client-safe editing: preset-only controls, inserter allowlist, locked page banner, section and button styles, page-starter patterns.
- Parent/child distribution with self-updates from GitHub releases; a child's compiled CSS rebuilds automatically when the parent's SCSS changes, one request at a time.
- Block bindings: `asen/site-option` puts Site Options contact info (phone, email, address, new Hours field) into core blocks; the Contact Page pattern uses it.
- No jQuery from the theme. Removed from amplify-lite: jquery-modal (`.modal`, `.blocker`, `rel="modal:open"`), the scroll-down CTA, the `asen-dom-loaded` / `asen-window-loaded` / `asen-time-to-relax` body classes, `data-useragent` on `<html>`, and the file-input wrapper markup (`.file-upload-wrapper`; native inputs are styled instead).
