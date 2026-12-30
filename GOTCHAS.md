# Gotchas

A running log of things that cost time on this project. Agents read it at
the start of every session and add to it when they hit something new (see
the Session protocol in `AGENTS.md`). Never delete an entry — update its
`Status` instead.

Lessons from earlier builds are in the skill, not here:
`.claude/skills/webflow-build/lessons/` (one file per area). Read the file
for the area you work in. Entries tagged `Scope: template-candidate` are
harvested across all client repos to improve `brandvm/wf-template`.

## Entry format

```md
### YYYY-MM-DD · Short title
- Area: designer | css | loader | release | mcp | ci | js | perf
- Scope: project | template-candidate
- Symptom: what was observed
- Cause: why it happened
- Fix: what was done, or the workaround
- Status: open | fixed <sha> | upstreamed wf-template <sha>
- Found by: claude | codex | human
```

## This project

### 2026-12-30 · The shared nav can't go on the 404 page
- Area: mcp
- Scope: template-candidate
- Symptom: inserting `G | Navigation` on the 404 page failed: "Dynamic elements are not allowed in undefined page" (BATCH_FAILED).
- Cause: Webflow doesn't allow CMS content on utility pages (404, 401), and the nav's Patient Information menu holds a CMS article card.
- Fix: the 404 page has its own header (logo + Schedule Consultation) built from the nav's classes. It isn't linked to the component, so repeat logo or button changes there. `G | Components` and `G | Footer` insert fine.
- Status: documented
- Found by: claude

### 2026-12-08 · A scrolling box without data-lenis-prevent won't take the mouse wheel
- Area: js
- Scope: template-candidate
- Symptom: The "In this Article" TOC box on treatment pages (Products template) wouldn't scroll with the wheel; the page scrolled instead. The same box on /practice-policy and posts worked.
- Cause: Lenis takes every wheel event unless an ancestor has `data-lenis-prevent`. The legal pages and the Posts template had it on `.article-sticky-block`; the Products template didn't.
- Fix: custom attribute `data-lenis-prevent` (empty value) on the Products template's `Article Sticky | Block`. Any element with its own `overflow: auto` needs it.
- Status: fixed in Webflow, published live 2026-12-08
- Found by: human

### 2026-11-23 · An MCP-built form text input is required by default
- Area: mcp
- Scope: template-candidate
- Symptom: The Contact form honeypot input, built with `data_element_builder` › FormTextInput, read back `required: true`, name "Field", id "field". Published like that, every real submission would fail validation on a field nobody can see.
- Cause: the builder's default for a new text input is required.
- Fix: right after creating an input, `set_settings` › `required` false (plus `name` and `domId`), and read the settings back before publishing.
- Status: documented
- Found by: claude

### 2026-11-23 · Staging changes don't reach the release domain
- Area: release
- Scope: template-candidate
- Symptom: The cookie banner passed every check on staging, but on a simulated live domain it stayed on screen, Accept did nothing and HubSpot tracking loaded without consent.
- Cause: with `RELEASE` set, the live domain loads the pinned jsDelivr tag (v0.1.0), which predated the consent module; staging always loads the latest GitHub Pages build. The head code (installed, unversioned) already expected the new bundle.
- Fix: cut v0.2.0 and set RELEASE to it. After any `src/` change that must ship, tag a release and bump RELEASE; test the live behaviour by routing `www.regenxhealth.com` to the staging HTML in Playwright.
- Status: fixed v0.2.0
- Found by: claude

### 2026-11-13 · Backdrop blur inside a moving carousel stutters
- Area: css
- Scope: template-candidate
- Symptom: The Home hero card carousel (CSS `loopX`, transform only) was "not smooth" on the client's phone and on desktop.
- Cause: each card had a frosted frame (`backdrop-filter: blur`) and glass pin dots (`backdrop-filter`), about 28 per copy and 3 copies on the page. A backdrop blur on a moving layer is re-rendered on the GPU every frame. Headless Chromium can't show it: its frame rate and trace looked fine. Script work was under 15ms in 3s.
- Fix: the frost is baked into the images. Each card's photo under the frame is a pre-blurred, 20%-darkened WebP (about 10 KB: blur radius 9.6% of the width, mirrored edges), and `Rx Card Frame` has no blur and no tint. Pin dots and badges inside `.loop-animate-x` get a flat tint (pins.css). A plain CSS `filter: blur` on the photo was tried first and works, but a flattened image costs nothing. Avoid `backdrop-filter` on anything that animates.
- Status: fixed 2026-11-13 (needs deploy + publish)
- Found by: human

### 2026-11-10 · Catalog category lists filter on Extra Categories, not Category
- Area: cms
- Scope: project
- Symptom: new products, published with their main Category set to ED Medications / Hair Regrowth Solutions, didn't appear in those sections of /treatments, even after a site publish.
- Cause: the /treatments section lists filter on `Extra Categories contains <category>` (plus `Article Only is off`). That's how a product shows in several sections, e.g. Finasteride (Category Testosterone) under Hair Regrowth.
- Fix: when adding a product, put its own category in Extra Categories too (and any other section it belongs to), then publish the items and the site.
- Status: fixed for the 13 products added 2026-11-10
- Found by: claude

### 2026-11-09 · Renaming a slug breaks typed links
- Area: designer
- Scope: template-candidate
- Symptom: after the product and page slug renames, 13 nav, footer and Home links 404'd.
- Cause: those links were typed URLs, not page/CMS links. For button component links the Webflow API only accepts typed URLs.
- Fix: before renaming slugs, list typed links to the old paths; set them as page links in the Designer (not via the API).
- Status: fixed for the 13 links
- Found by: claude

### 2026-11-06 · GitHub Pages deploy stalls
- Area: loader-release-ci
- Scope: template-candidate
- Symptom: a staging run sat in `deployment_queued`, was cancelled twice on GitHub's side, and the test-browser install hung 9 minutes; staging served the old bundle.
- Cause: GitHub Pages outage; staging has no release to fall back to while `RELEASE = null`.
- Fix: emergency only: in the Head code set `var STAG = "https://cdn.jsdelivr.net/gh/brandvm/regenx@<full-sha>/dist/"` (keep `loader.html` matching), then revert. Don't publish Webflow after removing old interactions until the new bundle is live. Long term: cut a release (MANUAL-TODO AC).
- Status: release v0.1.0 cut 2026-11-19; resolved once the head code with RELEASE is pasted
- Found by: claude

### 2026-11-06 · `auto: Mac` commits in history
- Area: repo
- Scope: project
- Symptom: commits named `auto: Mac <date>` that commit the whole working tree.
- Cause: an auto-sync tool on the Mac (bench sync); looked inactive on 2026-11-06.
- Fix: check `git log` for new `auto:` commits before committing; stop the tool if it's back.
- Status: watch
- Found by: claude

### 2026-11-08 · Uploaded images get no smaller variants
- Area: mcp
- Scope: template-candidate
- Symptom: "TRT Accordion 1 - 01 v2.webp" (1932×1908) has no responsive srcset, so phones load the full file; the pins photos uploaded the same way probably do too.
- Cause: assets uploaded via the API/MCP skip Webflow's responsive image generation.
- Fix: upload at display size, or re-upload in the Designer so Webflow generates variants; check srcset on staging.
- Status: open
- Found by: claude

### 2026-11-09 · Finsweet TOC highlights a link its box never scrolls to
- Area: js
- Scope: template-candidate
- Symptom: On long articles the "In this Article" box (max-height, overflow auto) stayed at the top; past the first screen of sections the highlighted link sat below the visible part of the box.
- Cause: Finsweet `fs-toc` only moves `w--current` between links; it never scrolls the box that holds them. Also: in Claude's hidden browser pane Finsweet sets no `w--current` at all (its observers pause), so test with the pane visible or toggle the class by hand.
- Fix: `toc-follow.ts` watches the TOC table for `w--current` and scrolls the nearest scrolling ancestor so that link is centred.
- Status: fixed (uncommitted, 2026-11-09)
- Found by: human

### 2026-11-09 · MCP: a checkbox can't be swapped in for a radio cleanly
- Area: mcp
- Scope: template-candidate
- Symptom: Turning the Contact "Your situation" radios into checkboxes: `data_element_builder` › FormCheckboxInput makes a whole field (wrapper, input, label "Checkbox"), and `remove_element` on that placeholder FormInlineLabel fails with OPERATION_FAILED ("internal error", also on retry). The checkbox has no Style (Default/Custom) setting either, so it publishes as a native checkbox without the `w-checkbox-input--inputType-custom` box.
- Cause: The API won't delete a form field's own label, and Checkbox Style isn't in the API (same as radios, 2026-11-06 entry).
- Fix: `move_element` the old radio's label (keeps its bold text) after the new input, `move_element` the placeholder label into the old radio wrapper, then remove that wrapper; the placeholder goes with it. Set Style → Custom by hand in the Designer on each new checkbox.
- Status: documented
- Found by: claude

### 2026-11-09 · Nav menus: two open at once; panels clipped at 992–1200px
- Area: js
- Scope: template-candidate
- Symptom: Two nav menus sometimes showed open together. Separately, between 992 and 1200px every menu panel was cut off at the nav pill.
- Cause: (1) the menus were Webflow Dropdowns with three modules (nav-switch hover via synthetic `mouseup`, dropdown-motion, nav-overlay) each watching `w--open`; nothing owned "one open", it relied on Webflow's outside-click closer, which hover and Webflow's deferred class changes could slip past. (2) `site.css` sets `.g-nav-block.is-center { overflow: scroll }` ≤1200px (so the link row can scroll when it doesn't fit), which clips the absolutely placed lists whose containing block (`.g-nav-menu`) is inside it.
- Fix: the menus are a custom element (div, DOM `button` with aria-expanded, div list) driven by one module, `nav-drop.ts`, that keeps a single `current`. At 992–1200px `.g-nav-menu` is `position: static` so the lists anchor to `.sw-g-nav`, outside the scroll box, and the row is made to fit (icons off, tighter links, smaller logo). For hover menus, prefer one controller over Webflow's Dropdown.
- Status: fixed 2026-11-09 (repo 132f154, Webflow published; checked on staging at 1440, 1024 and 390)
- Found by: claude

### 2026-11-08 · Clean Figma photo exports: overlays, opaque "alpha", overflow
- Area: designer
- Scope: template-candidate
- Symptom: Exporting photos without their text pins for the pins module: one export kept old pins, one transparent tube came out on a light-grey square, and its pins landed 33px high.
- Cause: (1) a photo layer can stack several IMAGE fills (an old screenshot over the clean photo), and stripping a cloned parent keeps sibling frames that hold image fills; (2) the PNG reported hasAlpha but every pixel was opaque; (3) the tube overflowed its frame (y −33), so the render is 438 tall, not the frame's 385.
- Fix: export the photo node itself (`download_assets`, scale 3) and look at it before use; for a cut-out, rebuild from the raw source image (rawImages) at the layer's position; measure pins from the export's own bounds. Also check staging first: the TRT stacking photo already had DOM pins (`.sd-media-pin`), so it needed nothing.
- Status: documented
- Found by: claude

### 2026-11-08 · Unpublishing a CMS item: the hook blocks it, set Draft
- Area: mcp
- Scope: project
- Symptom: `unpublish_collection_items` is refused by the local publish hook.
- Cause: the hook blocks every publish-type call (the user publishes).
- Fix: `update_collection_items` with `isDraft: true`; the item leaves the live site on the user's next publish (video testimonial "John", 2026-11-07).
- Status: documented
- Found by: claude

### 2026-11-06 · A radio built by the MCP: default style, and its name lags the group name
- Area: mcp
- Scope: template-candidate
- Symptom: The "All" radio added to the /scientific-articles filter (`data_element_builder` › FormRadioInput) published as a default (native) radio, and with `name="radio-2"` although `set_settings › groupName` read back "Category", so it wasn't in the same group as the CMS radios. A radio's `value` setting can't take a CMS binding, and a `name` attribute fails with OPERATION_FAILED.
- Cause: Radio Style (Default/Custom) isn't in the API, and the published `name` comes from the element's input name, which caught up with groupName only later.
- Fix: set Style → Custom in the Designer (MANUAL-TODO Z); after setting groupName, check `query_elements` › `input.inputName` and the published `name` before relying on it. Put the CMS value in an attribute instead (`fs-list-value` bound to Name through `set_settings` › attributes › value_binding).
- Status: documented
- Found by: claude

### 2026-11-06 · bulk_update_pages drops jsonLdSchema
- Area: mcp
- Scope: template-candidate
- Symptom: `data_pages_tool › bulk_update_pages` with `seo` and `jsonLdSchema` saved the SEO fields; the schema read back null.
- Cause: the bulk endpoint ignores `jsonLdSchema`, and its response doesn't show it.
- Fix: write schema with `bulk_update_pages_schema_markup` and read it back with `query_pages_schema_markup`.
- Status: documented
- Found by: claude

### 2026-11-06 · Page folders: slug "untitled", and bulk_update_pages ignores parentFolderId
- Area: mcp
- Scope: template-candidate
- Symptom: `designer_tool › create_page_folder` made the folder with slug `untitled`. `data_pages_tool › bulk_update_pages` with `parentFolderId` + `slug` changed the slugs but left every page in its old folder (so they briefly sat at `/design/introduction` etc.).
- Cause: create_page_folder takes only a name; the bulk endpoint drops parentFolderId.
- Fix: set the folder slug with `update_page_settings` on the folder id; move pages one at a time with `update_page_settings` parentFolderId, and read back publishedPath. Also: `create_page` duplicateOf keeps element ids but not the page head custom code (re-set it).
- Status: open
- Found by: claude

### 2026-11-06 · element_builder ignores set_text on nested TextBlocks
- Area: mcp
- Scope: template-candidate
- Symptom: Building the Home Why stat cards as one nested tree, every TextBlock child came out with Webflow's placeholder "This is some text inside of a div block."; the build reported success.
- Cause: `data_element_builder` applies `set_text` only to the top element of a tree, not to children. The created "TextBlock" reads back as a Block holding a String node, and `set_text` on that Block fails ("doesn't support text").
- Fix: after a nested build, read the tree back and `set_text` on each String node (its own id, the Block id + 1).
- Status: documented
- Found by: claude

### 2026-11-06 · Focus rings: pointer outlines removed in repo CSS (approved)
- Area: css
- Scope: project
- Symptom: The client wanted focus rings for the keyboard only; browsers show :focus-visible after a click on a text field and when a script moves focus, and Webflow's own sheet outlines some focused `.w-*` elements.
- Cause: The Designer can't express "only after keyboard input".
- Fix: `input-modality.ts` sets `html[data-input]`; `styles/focus.css` draws one #2f6fed ring for the keyboard and removes outlines otherwise (`override-webflow`, approved by the user 2026-11-06 with the colour). Text fields keep a subtle grey border via a Designer Focus state. If a Designer outline "doesn't show", this rule is why.
- Status: documented (uncommitted, MANUAL-TODO E)
- Found by: claude

### 2026-11-06 · WHTML turns an inline style into a new combo class
- Area: mcp
- Scope: template-candidate
- Symptom: importing `<div class="sg-swatch-color" style="background-color: var(--x)">` created the combo `.sg-swatch-color.inline-div-0` holding the style (that's where this site's `therapy-timeline-static-*.inline-div-N` combos came from). `set_attributes` with a `style` attribute fails with OPERATION_FAILED.
- Cause: the importer converts inline styles to classes; Webflow reserves the `style` attribute.
- Fix: never put `style=""` in WHTML. For a per-element variable value (swatches, bars), use an HTML Embed created with its `code` setting in the element builder. The test combo was removed.
- Status: open
- Found by: claude

### 2026-11-06 · WHTML class lists that aren't an existing combo chain create combos
- Area: mcp
- Scope: template-candidate
- Symptom: `<div class="body-sm u-muted-64">` would make a new `.body-sm.u-muted-64` combo when that chain doesn't exist; a lone combo name with no global (`is-mobile`, `mc-catalog`) would become a new global class.
- Cause: the importer maps a class list to a combo chain in order and creates what's missing.
- Fix: check every class list against the snapshot chains before import; nest the classes instead (`<div class="body-sm"><div class="u-muted-64">`). Count styles before and after (1250 → 1250 on the style guide build).
- Status: open
- Found by: claude

### 2026-11-06 · WHTML drops `id`s and keeps `href` as a custom attribute
- Area: mcp
- Scope: template-candidate
- Symptom: `<section id="forms">` came in without its ID; `set_dom_id` then failed with "[Conflict] … component map" for any value. An imported `<a href="#x">` stored `href` as a custom attribute that `set_attributes` can't change.
- Cause: importer behaviour (the ID `forms` probably clashes with a reserved name).
- Fix: use a different ID (`form-parts`) and re-import the section; set links with `set_link` linkType `element`, then `remove_attribute` the stale `href`.
- Status: open
- Found by: claude

### 2026-11-06 · move_element can't anchor "after" a component instance
- Area: mcp
- Scope: template-candidate
- Symptom: Moving the Lab Panel CBC accordion (a `C | Accordion` instance) to just after PSA failed: "Cannot move an element after a component instance".
- Cause: `move_element` rejects a component instance as the before/after anchor.
- Fix: anchor on the parent instead: `creation_position: "append"` (or "prepend") on the list that holds the instances. To land between two instances, move the ones after it as well.
- Status: documented
- Found by: claude

### 2026-11-06 · Tabs Fade In/Out durations aren't in the data API
- Area: mcp
- Scope: template-candidate
- Symptom: Setting the benefits Tabs' In/Out durations to 0: `get_settings` on the TabsWrapper lists only domId, visibility and attributes.
- Cause: The data API doesn't expose the Tabs element's own settings.
- Fix: `fluid-tabs.ts` sets `data-duration-in/out="0"` on the root at runtime (Webflow's tabs script reads them on each click); the Designer setting is MANUAL-TODO G. Don't add them as custom attributes: Webflow writes the same attribute names itself.
- Status: documented (MANUAL-TODO G)
- Found by: claude

### 2026-11-05 · Repo ScrollTriggers kept their boot positions; Webflow IX3 didn't
- Area: js
- Scope: template-candidate
- Symptom: Rebuilding the Media Pin interaction in code, the pins at 820px
  played ~110px earlier than on staging; at 1440 they matched.
- Cause: ScrollTrigger re-measures only on load and resize. Lazy images and
  Finsweet lists grew the page after the boot `ScrollTrigger.refresh()`,
  so every start below them was stale. Webflow's IX3 re-measures itself.
- Fix: `animation.ts` watches the body height (ResizeObserver) and calls
  `ScrollTrigger.refresh()` 200ms after it settles. Check scroll states at
  every width, not only desktop, when moving IX3 scroll interactions to code.
- Status: fixed (uncommitted, 2026-11-06)
- Found by: claude

### 2026-11-05 · IX2 and IX3 data is in the published page chunk, not the MCP
- Area: mcp
- Scope: template-candidate
- Symptom: `data_interactions_tool › list_interactions` returned the 7 IX3
  interactions only; the accordion, nav dropdown and menu animations are
  legacy IX2, and the MCP can neither list nor delete them.
- Cause: The MCP covers IX3 only.
- Fix: read both from the published `webflow.schunk.*.js` that calls
  `ix3 … register([...])` and `Webflow.require("ix2").init({...})` (eval
  the init object to list events and action lists). Remove IX2 in the
  Designer by hand. The prototype's `?ix=off` empties both calls.
- Status: documented
- Found by: claude

### 2026-11-06 · data-* hooks published before the IX are removed run twice once the repo ships
- Area: js
- Scope: template-candidate
- Symptom: Planning the switch from Webflow IX to repo modules, the hooks went into Webflow first while IX stayed on (the replacement JS wasn't deployed yet).
- Cause: Each module binds to its data-* hook. As soon as the bundle with the modules is live, any page that still has Webflow's IX for the same element animates it twice. The prototype, which runs `src/` live, had the same problem after `pnpm pull`.
- Fix: deploy the repo bundle and remove the IX in one sitting (MANUAL-TODO B, C). In the prototype, `?ix=on` strips the hooks again (`scripts/strip-ix.mjs` › `removeHooks`) so it stays staging-as-is; `?ix=off` shows the result.
- Status: open until MANUAL-TODO B and C are done
- Found by: claude

### 2026-11-05 · MCP can't link a component instance to "Current item"
- Area: mcp
- Scope: template-candidate
- Symptom: Blog cards (`C | Blog Card` Blog Link) and peptide "View
  Details" buttons (`C | Button` Button Link) inside CMS lists link to `#`.
  `set_component_instance_prop_values` rejects `link_mode:
  "collectionPage"` (only url/email/phone/popover/modal), the instance
  exposes no link binding source, and plain Link elements inside the nav's
  blog card list expose no link setting either.
- Cause: The MCP has no way to write Webflow's "Collection page → Current
  <item>" link target.
- Fix: Set it in the Designer on each instance: select it, Blog Link /
  Button Link → Collection page → Current Insight / Current Product. Static
  targets (pages, URLs, anchors) work through `set_link` and prop values.
- Status: open (MCP limit)
- Found by: claude

### 2026-11-04 · Finsweet "load all" skips a hidden list; Lenis keeps its boot height
- Area: js
- Scope: template-candidate
- Symptom: The new phone rows on /design/medication-catalog showed 6 cards
  per category (total 30, not 58), and the tabs didn't scroll past the
  first screen. The live /medical-catalog also only has the first 6 cards
  per category on phones until a list is scrolled near.
- Cause: (1) `fs-list-load="all"` only fetches a list's later pages once
  the list nears the viewport; the card lists are `display: none` on
  phones there, so they never load. (2) Lenis measured the page height at
  boot (limit 1019px) and clamps `scrollTo` to it after JS adds content.
- Fix: `mc-catalog.ts` follows each block's `.w-pagination-next` link
  itself and takes the same block (by anchor id) from each page; it calls
  `resizeSmoothScroll()` whenever rows change. Scroll to a number, not an
  element plus offset (Lenis overshot). Webflow's delegated section-link
  scroll also fired on the tabs: `stopPropagation()`.
- Status: fixed (mc-catalog-rows)
- Found by: claude

### 2026-11-04 · MCP can't style a tab link's "Current" state
- Area: mcp
- Scope: template-candidate
- Symptom: Building the TRT folder tabs, the open label had to turn white on
  the black tab. `data_style_tool > update_style` rejects `pseudo: "current"`
  (only hover/active/focus/nth-child/before/after… are accepted).
- Cause: The MCP exposes CSS pseudo-classes, not Webflow's own states
  (Current), which Webflow writes as `.w--current`.
- Fix: The colour sits in `src/styles/fluid-tabs.css` under
  `[data-fluid-tabs] .w-tab-link.w--current` (js-state; Webflow's tabs script
  toggles the class). Without the MCP, set it in the Designer's Current state.
- Status: open (MCP limit)
- Found by: claude

### 2026-11-04 · Claude's browser pane can't load `?bv-dev=1` assets
- Area: loader
- Scope: template-candidate
- Symptom: With `?bv-dev=1` on staging in the desktop app's browser pane,
  `window.BV.dev` was true but CSS/JS still came from GitHub Pages.
- Cause: The pane blocks requests from the https staging page to
  `http://localhost:3000` (local-network access), so the loader's fallback
  to staging kicks in, silently.
- Fix: Test there by injecting the built CSS and an IIFE build of the module
  (`npx esbuild src/modules/x.ts --bundle --format=iife`) with the JS tool,
  or use a normal Chrome window and allow the local-network prompt.
- Status: open (environment)
- Found by: claude

### 2026-11-04 · On-page Dev/Staging switcher is not needed
- Area: js
- Scope: template-candidate
- Symptom: The bottom-left Dev/Staging pill sat over every staging page,
  showed in client screenshots and design reviews (it overlapped content in
  mobile captures), and needed its own tests and README section.
- Cause: The pill only wraps the `?bv-dev=1` / `?bv-dev=0` URL flags that
  the loader already handles (with localStorage persistence and fallback to
  staging). Nobody used the pill instead of the flags.
- Fix: Removed `src/modules/environment-switcher.ts`, its boot call, its
  tests and README section. Dev mode is unchanged: `?bv-dev=1` / `?bv-dev=0`.
  Suggest wf-template drops the module too.
- Status: fixed (remove-env-switcher); suggested to wf-template
- Found by: human

### 2026-11-02 · Catalog cards: nested lists and late pages
- Area: js
- Scope: template-candidate
- Symptom: On the phone catalog list, counts were inflated in tests and
  only the first 20 of 61 cards got a row toggle on staging.
- Cause: (1) each product card holds its strengths as a nested Collection
  List, so `.w-dyn-items > .w-dyn-item` also matched strength rows;
  (2) with `fs-list-load="all"` Finsweet fetches the later pages after
  boot, so cards set up at init missed them.
- Fix: `catalog-list.ts` takes only items that hold a `.product-card`
  directly, and sets up cards again from a MutationObserver on each list.
  Totals count unique product links (Most Prescribed and the ED/Hair
  extra categories repeat products).
- Status: harvested into wf-template 0.15.0; fixed (catalog-mobile-list)
- Found by: claude

### 2026-10-29 · display: contents drops the box's own background
- Area: designer
- Scope: template-candidate
- Symptom: After the mobile Home hero reorder, the video lost its light
  frosted card; the user reported "the light background" was gone.
- Cause: `.home-hero-card` was set to `display: contents` so its children
  could be ordered among the hero's other pieces. A `display: contents`
  element renders no box, so its background, border, padding and radius
  disappear along with it.
- Fix: keep the card a box and give the card itself the `order` (−4), so it
  still sits in the same place in the mobile order with its children inside.
  Use `display: contents` only on wrappers that have no visible styling.
- Status: harvested into wf-template 0.9.0; fixed (Webflow, 2026-10-29)
- Found by: claude

### 2026-10-28 · Home hero classes are shared with the service heroes
- Area: designer
- Scope: project
- Symptom: After the Home hero was reordered at ≤478px, the TRT, Peptide
  and Enclomiphene heroes showed the feature list above the visual.
- Cause: those heroes reuse the `home-hero-*` classes, so the Home
  `display: contents` and `order` rules reached them too.
- Fix: `.service-hero-right` order −4 and a new `.line.is_sh-mid` order −3
  at ≤478px restore their order. Before changing a `home-hero-*` style,
  check the three service pages as well.
- Status: fixed (Webflow, 2026-10-28)
- Found by: claude

### 2026-10-28 · Switching a section's theme on one breakpoint
- Area: designer
- Scope: template-candidate
- Symptom: The Enclomiphene hero needed the light theme and Benefits the
  dark theme on mobile only; `u-th-dark` is applied as an attribute class
  on every size.
- Cause: none; this records the method that worked.
- Fix: give the section a mobile-only combo (`is_enclo-hero`) and set the
  theme collection's variable mode on it at `tiny`
  (`set_style_variable_mode`, `base` = light). The attribute class stays,
  so tablet and desktop keep their theme.
  Also set `color` on the combo to the Text Color/Dark variable at the same
  breakpoint: `u-th-dark` does that itself, a mode switch alone does not, so
  on a section without `u-th-dark` the text keeps inheriting black from the
  page (Enclomiphene Benefits rendered black on black until 2026-10-29).
- Status: harvested into wf-template 0.9.0; documented
- Found by: claude

### 2026-10-28 · Rich text child styles through the MCP
- Area: mcp
- Scope: template-candidate
- Symptom: `query_styles` for "rte" returned only `.rte`, not the
  `.rte h2` / `.rte blockquote` styles.
- Cause: nested rich-text styles are tag styles named `h2`, `blockquote`
  and so on; name search doesn't link them to their parent.
- Fix: find them by property (`query_styles` with `properties`), then
  update with `style_name: "h2", parent_style_names: ["RTE"]`; the result's
  `selector` confirms `.rte h2`.
- Status: harvested into wf-template 0.9.0; documented
- Found by: claude

### 2026-10-28 · A zero edge fade cut the timeline's end labels
- Area: css
- Scope: project
- Symptom: With one stage per view at ≤479px, the ruler's first and last
  week labels were cut in half.
- Cause: the edge fade variable also sets the ruler's gutter; setting it to
  0 for both layers left the centred end labels no room.
- Fix: only the slider's fade is 0 (no peek); the ruler keeps 1.5em. Its
  content width, and so the tick positions, don't depend on the fade.
- Status: fixed (timeline-ruler-gutter)
- Found by: claude

### 2026-10-28 · Webflow Dropdown accordions close each other page-wide
- Area: js
- Scope: template-candidate
- Symptom: "first item open in every FAQ block" could not be done: opening
  one `.acc` closed every other open accordion on the page, and a click
  anywhere or moving focus away closed it too.
- Cause: `.acc` is a Webflow Dropdown. On open, Webflow sends
  `w-close.w-dropdown` to every other dropdown, closes on `focusout`, and
  binds a document `mouseUpOutside` closer. A script on the Product
  template (probably Finsweet) also re-runs Webflow's setup after boot,
  which binds them again and resets the open panels' IX2 styles.
- Fix: `accordions.ts` keeps Webflow in charge of clicks, keys, IX2 and
  `aria-expanded`, and only unbinds those three closers for `.acc` (nav
  dropdowns untouched), and repeats that after every re-run of the dropdown
  module's `ready`. Until 2026-11-10 it also opened the first visible item
  per group; since then every accordion starts closed (user).
- Status: harvested into wf-template 0.9.0; fixed (acc-first-open)
- Found by: claude

### 2026-10-28 · A component instance can't take a mobile-only class
- Area: designer
- Scope: project
- Symptom: Home Diagnosis "View Full List of Lab Test" could not be hidden
  at ≤478px only.
- Cause: it is a `C | Button` instance; Webflow puts no classes on
  instances, and the component's Visibility prop hides it on every size.
- Fix: `C | Button` got a second variant, "Hide on mobile" (a copy of
  Base with `display: none` at ≤478px), and this instance uses it. Use the
  same variant for any other button that should be hidden on mobile only.
- Status: fixed (Webflow, 2026-10-28)
- Found by: claude

### 2026-10-28 · A grid child's per-element order beats every class order
- Area: designer
- Scope: template-candidate
- Symptom: `.sd-media` ignored any `order` set on its class at ≤478px
  when reordering the service detail blocks.
- Cause: Webflow writes a grid child's placement as an ID rule
  (`#w-node-…{order:-9999}` in the ≤991px query) once it has been moved
  in the grid; IDs beat classes.
- Fix: order the other pieces around it: heading −10001, accordion
  −10000 (or −9998 to sit after the media), CTA 0. The parents use
  `display: contents` through mobile-only combos (`is_sd`), so the
  site-wide header classes stay untouched.
- Status: harvested into wf-template 0.9.0; documented
- Found by: claude

### 2026-10-28 · A mobile-only difference in a shared component variant
- Area: designer
- Scope: template-candidate
- Symptom: three service detail accordions needed a left circle icon on
  mobile, while TRT Why keeps the right "+"; all four used the same
  `C | Accordion` "Normal" variant.
- Cause: variant styles are per variant, not per instance.
- Fix: duplicate the variant (desktop styles come along unchanged), give
  the copy its ≤478px styles, and switch only the instances that need it
  (`set_component_instance_prop_values` on the Type prop). Desktop and
  tablet stay identical.
- Status: harvested into wf-template 0.9.0; documented
- Found by: claude

### 2026-10-28 · Scroll-snap rows: a moved card and a tall card
- Area: js
- Scope: template-candidate
- Symptom: On the Home Diagnosis row the dots pointed at the wrong cards,
  and short cards had ~450px of empty panel under them.
- Cause: Webflow puts the lab panel card last with `order: 99`, so markup
  order is not screen order; and a flex row is as tall as its tallest card
  (920px), whatever card is in view.
- Fix: `snap-dots.ts` sorts cards by their on-screen position, and rows
  marked `autoHeight` take the height of the card in view (`overflow-y:
  hidden` while they do), like Swiper's autoHeight.
- Status: harvested into wf-template 0.9.0; fixed (mobile-sliders). Diagnosis and Cases sliders reverted in Webflow
  2026-10-29 (user): the rows stack again, so `snap-dots.ts` binds nothing there
  (it only binds a row that scrolls sideways). Why rows keep their dots.
- Found by: claude

### 2026-10-28 · Turn a scroll interaction off per breakpoint through the MCP
- Area: mcp
- Scope: template-candidate
- Symptom: The pinned process scroll and the About hero scroll needed to be
  off on mobile only; the plan assumed a Designer-only change.
- Cause: none; this records the method that worked.
- Fix: `data_interactions_tool › update_interaction` with
  `conditionalPlayback: [{type: "breakpoint", breakpoints: ["tiny"],
  behavior: "dont-animate"}]`. "dont-animate" leaves elements at their CSS
  state (track transform none). "skip-to-end" would have applied end values
  (the hero header at opacity 0). Then undo the pin in the styles at the
  same breakpoint (section height auto, wrapper not sticky).
- Status: harvested into wf-template 0.9.0; documented. The process scroll rule was removed again 2026-10-29
  (user): it animates on mobile as originally. `update_interaction` with
  `conditionalPlayback: null` clears it. The About hero rule is still on.
- Found by: claude

### 2026-10-28 · The Contact form's "blank" box is a live reCAPTCHA
- Area: designer
- Scope: project
- Symptom: About 130px of empty space on Contact step 2 in mobile captures.
- Cause: Webflow's reCAPTCHA v2 element (304×78 checkbox iframe, live site
  key) plus 24px pane gaps. It renders blank in headless browsers. The page
  also loads Cloudflare Turnstile.
- Fix: none. Hiding the element breaks submissions if reCAPTCHA
  validation is on in Site settings › Forms. On 2026-10-28 the user chose
  to keep reCAPTCHA, so the space stays. Don't hide it.
- Status: superseded 2026-11-19: the form posts to HubSpot (hubspot-form.ts), so the user switched reCAPTCHA off in Site settings › Forms and the element was removed; its script had loaded render-blocking on every page.
- Found by: claude

### 2026-10-28 · Component variant styles lose to the base style's breakpoints
- Area: designer
- Scope: template-candidate
- Symptom: Setting a Typography Style mode on `C | Paragraph` at ≤478px
  also changed paragraphs using the Body LG variant.
- Cause: Webflow publishes variant styles as
  `.c-paragraph:where(.w-variant-…)`, so they add no specificity. The base
  class's breakpoint rule comes later in the CSS and wins over the
  variant's desktop rule.
- Fix: when a base style gets a breakpoint override, set the same property
  on each variant that should differ at that breakpoint (here the Body LG
  variant's mode at ≤478px). The Body SM variant needed nothing.
- Status: harvested into wf-template 0.9.0; documented
- Found by: claude

### 2026-10-28 · Webflow's body size variable also means "inherit"
- Area: css
- Scope: template-candidate
- Symptom: Setting Typography Role › Size › Body to 14px (0.875rem) at
  mobile portrait shrank every heading to 14px too.
- Cause: Webflow's text components use that variable as their "1em":
  `.c-heading h2`, `.c-paragraph p` and similar are `font-size:
  var(--_typography-role---size--body)`, and the scale steps are `em`. A rem
  value pins every one of them; an em value below 1 compounds when nested.
- Fix: leave the body role at 1em. Make body copy 14px through the
  paragraph styles instead: `.c-paragraph` default (Typography Style size
  0.875em at ≤478px), plus `text-b` and similar classes. Checked with a
  preview of the 375px scale change (branch mobile-scale-375).
  Done 2026-10-28: `C | Paragraph` uses the Typography Style "Body SM" mode
  at ≤478px (same font, weight, line height and spacing as Body; size
  0.875em), and the Body LG variant is pinned to its own mode there (see the
  `:where()` entry above). `text-b` and similar are still 16px.
- Status: harvested into wf-template 0.9.0; reverted 2026-10-29 (user): with the scale back at 430, `C | Paragraph`
  uses its default Body mode again (13.95px at 375, 16px at 430), the Body LG pin
  and the Form Pane | Note 1em are removed.
- Found by: claude

### 2026-10-28 · Mobile portrait scale was set for 430px; Figma is 375px
- Area: css
- Scope: project
- Symptom: At 375px everything rendered at 87% of the Figma mobile frames
  (H2 27.9 vs 32, gutter 13.95 vs 16, button labels 10.5 vs 12).
- Cause: `--size-container-ideal: 430` in the ≤479px block of site.css.
- Fix: set to 375 (approved 2026-10-28). It needs Designer changes in the
  same release: the nav no longer fits (logo 186px; Figma 177, pill padding
  14px) and several rows wrap (see the mobile plan, §1).
  The Webflow changes were published to staging first (2026-10-28, listed
  in the mobile plan §1a), then this branch was merged.
  2026-10-29: reverted to 430 at the user's request (branch mobile-scale-430).
  The Webflow mobile styles from the plan were sized for 375, so every
  em/rem value among them now renders at 87% at 375 (e.g. paragraphs
  "Body SM" 0.875em → 12.2px, nav logo 11.0625em → 154px).
- Status: reverted (user decision 2026-10-29)
- Found by: claude

<!-- Add new entries here, newest first. -->

### 2026-10-20 · update-skills re-adds the Phosphor seeds every run
- Area: ci
- Scope: template-candidate
- Symptom: Each `pnpm update-skills` run added `src/phosphor.css`,
  `src/phosphor/` and an `@import` in `src/styles.css`, though this site
  uses Remix Icon and declined Phosphor.
- Cause: the script seeds the icon font whenever `src/phosphor.css` is
  missing; there is no way to record "not wanted".
- Fix: remove the three seeds after each run (done for 0.5.1 and 0.7.1).
  From 0.8.1, `pnpm phosphor none` instead: it leaves a comment-only
  `src/phosphor.css` (and its import), which builds to nothing, and the
  script only seeds when that file is missing.
- Status: fixed (template 0.8.1 update)
- Found by: claude

### 2026-09-30 · Public pages requested localhost
- Area: loader
- Scope: template-candidate
- Symptom: Published pages requested `http://localhost:3000/styles.css`.
- Cause: The global Embed shipped a static localhost stylesheet for Designer
  preview.
- Fix: the Embed keeps one static staging link and its script points it at
  the dev server only in Dev mode; `pnpm test` and `pnpm test:webflow`
  assert public pages never request localhost (facf925).
- Status: fixed a66d116
- Found by: claude

### 2026-09-30 · Duplicate viewport and Finsweet Attributes tags
- Area: loader
- Scope: template-candidate
- Symptom: Two viewport tags (one zoom-blocking) and page-level copies of the
  Finsweet Attributes script.
- Cause: Webflow already outputs a viewport tag; the old head added another,
  and each page pasted its own Attributes tag.
- Fix: dropped the extra viewport tag and load Attributes once from the head
  with every attribute used (a66d116); `pnpm test:webflow` fails on more
  than one of either (facf925).
- Status: fixed a66d116
- Found by: claude

### 2026-09-30 · Placeholder content is live on staging
- Area: release
- Scope: project
- Symptom: Timeline preview stages (weeks 12–18, 18–24) and Lorem Ipsum
  benefit cards with unlinked Read More buttons are on staging.
- Cause: Added to demonstrate scrolling/looping (5031afc, a2ceae0); not
  approved treatment information.
- Fix: replace or remove before the first production release (README).
- Status: timeline stages fixed (client copy in Webflow, 2026-11-09, unpublished); Lorem Ipsum benefit cards not rechecked
- Found by: human

### 2026-09-30 · A centred Swiper loop needs at least five slides
- Area: js
- Scope: project
- Symptom: Tabs with fewer than five cards cannot run the centred loop.
- Cause: Swiper's centred loop mode needs ≥5 slides.
- Fix: `benefit-slider.js` appends hidden copies of the cards and keeps one
  bullet per authored card; copies are removed on destroy.
- Status: fixed a2ceae0
- Found by: claude

### 2026-09-23 · JS-built UI shows nothing useful on the canvas
- Area: designer
- Scope: project
- Symptom: The therapy timeline ruler and sliders look broken or stacked in
  the Designer.
- Cause: Custom JavaScript never executes on the canvas.
- Fix: a static 0–12 ruler preview exists in Webflow for the Designer; the
  published runtime generates the full ruler (README).
- Status: documented (README)
- Found by: human

### 2026-09-15 · Validation must not fight Webflow's disabled submit button
- Area: js
- Scope: template-candidate
- Symptom: Contact form step navigation and required-field button states
  were wrong.
- Cause: Webflow disables Submit itself for spam protection (Turnstile) and
  pending submissions; toggling `disabled` from validation can unlock it.
- Fix: FormSteps wraps Submit in a disabled `<fieldset>` gate and validates
  required fields and `[data-step-required]` groups per pane.
- Status: fixed 016b678
- Found by: human

### 2026-09-15 · Old CodeSandbox scripts beside the loader double-bind
- Area: loader
- Scope: template-candidate
- Symptom: Duplicate listeners and animations.
- Cause: Leaving `regenx-main.js`, `regenx-wave.js` or `regenx-main.css`
  installed alongside the new loader runs the same features twice (README,
  "Install in Webflow").
- Fix: remove all three CodeSandbox references when installing the snippets;
  the bundle guards against booting twice (`__RGX_BOOTED`, `BV.loading`).
- Status: documented (README)
- Found by: human

### 2026-09-15 · Modules must wait for Webflow to wire tabs and dropdowns
- Area: js
- Scope: template-candidate
- Symptom: Risk of observers and click handlers attaching before Webflow's
  own tab and dropdown setup.
- Cause: Webflow must wire tabs/dropdowns before the bundle's observers and
  click handlers (comment in `src/index.ts`).
- Fix: `src/index.ts` boots via `Webflow.push(boot)` when available.
- Status: fixed bff85c4
- Found by: human

## Known from previous projects

Inherited from `wf-template`. Found across earlier client repos; listed so
they are not rediscovered. Status refers to the template.

### 2026-10-02 · Neutralizers in §03 override Designer styles
- Area: css
- Scope: template-candidate
- Symptom: A style changed in the Designer has no effect on the page.
- Cause: `src/styles.css` loads after `webflow.css`, so the §03 `.w-*` rules
  win same-specificity ties by source order. `.w-layout-blockcontainer
  { max-width }` silently overrode Designer container caps (threestars
  b5f122c); the `.w-dropdown-toggle` reset broke Webflow's chevron spacing
  (reformdd 8c65a5c).
- Fix: reformdd removed ten neutralizers so "Webflow's own defaults now stand
  unopposed" (c2e5f4b). Delete a neutralizer the moment it fights the
  Designer.
- Status: open
- Found by: human

### 2026-10-02 · Root font-size scale drifts from Designer tokens
- Area: css
- Scope: template-candidate
- Symptom: Designer variables named for px values ("Max Width - 1280px")
  render at different sizes; the scale is retuned again and again.
- Cause: The §01 fluid scale sets `:root` font-size, so every rem/em value
  coming out of the Designer scales with it. reformdd retuned it seven times
  (1680 → 1440 → 1680 → clamp → revert → 1920 → 1440); threestars found em
  layout tokens rendering 6.25% short.
- Fix: none general. Agree the scale with the designer before building, or
  drop it and let Webflow variables own sizing.
- Status: open
- Found by: human

### 2026-10-02 · Renaming a Webflow variable silently breaks repo CSS
- Area: css
- Scope: template-candidate
- Symptom: A container cap or token-driven value quietly stops applying.
- Cause: Container/Max Width was renamed to Section/Max Width in Webflow.
  Webflow rewrites its own references but cannot reach this bundle, so
  `var(--_layout---container--max-width, none)` fell back to `none`
  (reformdd 1ca59f6).
- Fix: avoid referencing Webflow variable names in repo CSS; if one is
  needed, log it here so renames get checked.
- Status: open
- Found by: human

### 2026-10-02 · Removing a rule locally does not remove it on the canvas
- Area: designer
- Scope: template-candidate
- Symptom: A deleted CSS rule still applies in the Designer while `pnpm dev`
  runs.
- Cause: The canvas never runs scripts, so both the staging and the
  localhost `<link>` stay live. They are additive; staging's copy of the
  rule remains.
- Fix: push and wait for staging, or temporarily comment out the `bv-css`
  link in the Embed.
- Status: documented (loader.html, AGENTS.md)
- Found by: human

### 2026-10-02 · Static localhost link is requested by public visitors
- Area: loader
- Scope: template-candidate
- Symptom: Published pages request `http://localhost:3000/styles.css`; can
  block render and trigger Chrome's local-network-access prompt.
- Cause: The canvas Embed carries a static localhost `<link>` so the
  Designer can see local CSS; the script that removes it runs after the
  browser has already started the request.
- Fix: reformd e9f81ab and regenx a66d116 removed the static link
  independently and create it from script only in dev mode. Trade-off: the
  canvas then shows staging CSS only.
- Status: open in template
- Found by: human

### 2026-10-02 · VER lives in two snippets and a placeholder 404s at launch
- Area: release
- Scope: template-candidate
- Symptom: Prod CSS and JS both 404 the moment a custom domain is attached.
- Cause: `VER = "X.Y.Z"` is never exercised on `*.webflow.io`, and a release
  must bump VER in both the Embed and the footer snippet.
- Fix: regenx keeps one `RELEASE` value in the head config (`null` until the
  first tag) that the other snippets read.
- Status: open
- Found by: human

### 2026-10-02 · The add -f dist / untrack release ritual is error-prone
- Area: release
- Scope: template-candidate
- Symptom: Empty release tags, re-cut versions, `dist/` swept into unrelated
  commits.
- Cause: `dist/` is gitignored except in release commits. terawulf re-cut
  v1.1.1 with a tree identical to v1.1.0.
- Fix: brandvm, adaria and nexplan commit `dist/` permanently and fail CI on
  `git diff --exit-code -- dist`.
- Status: fixed in this repo bbd80da (dist/ committed, CI checks it)
- Found by: human

### 2026-10-02 · One throwing module leaves the page scroll-locked
- Area: js
- Scope: template-candidate
- Symptom: Page stays locked, or later modules never initialise.
- Cause: `src/index.ts` runs modules as a chain.
- Fix: reformdd and brandvm wrap each init in `run(name, init)` with
  try/catch; the template only has `finally` around the lock release.
- Status: fixed in this repo fe89d80 (run() per boot module)
- Found by: human

### 2026-10-02 · CDN `defer` scripts cannot be ordered against the bundle
- Area: js
- Scope: template-candidate
- Symptom: Lenis, GSAP or Finsweet is undefined when a module runs.
- Cause: The footer loader appends the bundle dynamically (async), so a
  sibling `<script defer>` has no ordering promise.
- Fix: bundle libraries with `pnpm add`. Do not also load Webflow's own GSAP
  or jQuery a second time.
- Status: documented
- Found by: human

### 2026-10-02 · Webflow's anchor scroll ignores a sticky header
- Area: js
- Scope: project
- Symptom: Same-page hash links land under a sticky nav.
- Cause: Webflow's scroll module offsets only for `position: fixed` headers
  and never reads `scroll-margin-top`.
- Fix: threestars `anchor-scroll.ts` unbinds `click.wf-scroll` and measures
  `--nav-h` from the nav.
- Status: project pattern
- Found by: human

### 2026-11-09 · The element snapshot tool can't render backdrop-filter
- Area: mcp
- Scope: template-candidate
- Symptom: `element_snapshot_tool` shows glass elements (backdrop-filter blur) as a flat light film with no blur, so frosted frames and badges look broken in the snapshot even when the CSS is right (existing Why widgets render the same way).
- Cause: the snapshot renderer doesn't implement backdrop-filter.
- Fix: judge glass effects on staging (or the localhost prototype), not on element snapshots.
- Status: open
- Found by: claude

### 2026-11-19 · Image "Load: Eager" and CMS Open Graph images aren't in the data API
- Area: mcp
- Scope: template-candidate
- Symptom: Fixing a 9–10 s phone LCP (hero images published with `loading="lazy"`): `get_settings` on an Image lists only domId, assetId, altText, visibility and attributes. Binding a template's Open Graph image through `bulk_update_pages` (`imageUrl` = `{{wf …ImageRef}}`, as the Posts template reads back) fails validation: imageUrl must be an http(s) URI.
- Cause: the API exposes neither the image Load setting nor CMS bindings for Open Graph images.
- Fix: `loading="eager"` + `fetchpriority="high"` as custom attributes on the hero images (check the published HTML: Webflow may keep its own `lazy`); bind template OG images in the Designer. Static pages take `openGraph.imageAssetId`.
- Status: open (check published output after the next publish)
- Found by: claude

### 2026-11-19 · Figma text in FFF Acid Grotesk can't be edited through the MCP
- Area: mcp
- Scope: template-candidate
- Symptom: Fixing typos in Figma text layers (`use_figma` → `loadFontAsync`) failed for every node: "The font family FFF Acid Grotesk does not exist."
- Cause: the font is installed locally on the designer's machine, not in Figma's font service, so the plugin runtime can't load it, and text edits need the font loaded.
- Fix: fix the text in Figma desktop where the font is installed, or (done here) patch the exported image: cover the word with the sampled background and redraw it on a canvas with the site's own font files (size fitted to the original ink width, OCR boxes from macOS Vision), then upload and swap with `set_image_asset`. SVG exports with outlined text: regenerate the outline with opentype.js.
- Status: documented
- Found by: claude
