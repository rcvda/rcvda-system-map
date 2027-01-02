# Changelog — RCVDA System Map

All notable changes to this plugin, most recent first. Format: `## YYYY-MM-DD — vX.Y.Z — description`.

Reconstructed 2026-10-31 from the repository's git history and tags. Note on early tagging: v0.6.1, v0.7.0 and v0.7.1 were never tagged (v0.7.0 was skipped), and **v0.7.3 was an erroneous duplicate tag placed on the v0.7.2 commit — it carries no separate release and is superseded by v0.7.4.**

## 2027-01-02 — v0.7.7 — Phone layout: the map gets the full width

- On phones the controls sit above the map instead of beside it, where they left only a thin strip for it. Area and search stay on show. Organisations, filters and the key open from one button.
- Details of a selected organisation open over the bottom of the map on phones.
- Tablets and computers are unchanged.

## 2026-12-27 — v0.7.6 — Dark-mode support

- The dashboard now honours the site's user-controllable dark mode, which it previously ignored (it rendered as a light panel on a dark page). All chrome colours move onto `--rsm-*` tokens with a `[data-theme="dark"]` block and a `prefers-color-scheme` fallback, matching the family convention in `_Standards_Org/DESIGN.md`; light appearance is unchanged.
- The Cytoscape canvas reads its chrome colours (node labels, parent containers, edge labels, selection ring) live from those tokens and re-applies them when the theme changes (a `prefers-color-scheme` listener plus a `data-theme` MutationObserver), so the graph flips with the page. Data colours (borough / party / node-type) are unchanged and continue to pick up their dark-mode variants.

## 2026-11-05 — v0.7.5 — Borough colours read the shared rcvda-core tokens

- The "colour by borough" mode and its legend now resolve each borough/TVCA colour from the estate CSS custom properties (`--la-*`, `--tv-navy`) emitted by `rcvda-core` (v0.93.0), falling back to the DESIGN.md hex when a token is absent (map running without rcvda-core). Values are identical; reading them live also makes borough colouring pick up the dark-mode variants. North East rust (`#B7410E`) has no core token and stays a literal.
- Header and `RCVDA_SYSTEM_MAP_VER` both bumped to 0.7.5.

## 2026-10-31 — v0.7.4 — Render GP branch sites; fix asset version drift; add this changelog

- Render the new `subtype: "branch"` nodes distinctly: a dedicated colour (`#1098ad`) and `tag` shape, a "GP branch site" legend entry, and a "Branch site" label in the detail panel. Branch sites (e.g. Manor House Surgery, Lagan Surgery) now appear under their PCN and link to their parent practice via the `branch of` edge.
- Fix asset cache-busting: `RCVDA_SYSTEM_MAP_VER` had drifted to `0.6.2` while the plugin header read `0.7.2`, so enqueued JS/CSS stopped cache-busting on release. Header and define are now both `0.7.4`.
- Add this changelog (the repository previously had none).

## 2026-09-12 — v0.7.2 — Reorganise the sidebar into Scope / Filter / Colour / Legend / Layout groups

## 2026-09-12 — v0.7.1 — Colour nodes by Tees Valley borough using the RCVDA borough colour standard (released in code, never tagged)

## 2026-09-06 — v0.6.2 — Enable Git Updater deploys for the plugin

- Also refreshed the bundled fallback data to the then-current dataset.

## 2026-09-06 — v0.6.1 — Pharmacy layer gets its own colours and legend keys; fix the asset cache-buster constant (released in code, never tagged)

## 2026-08-18 — v0.6.0 — Promote people to a first-class registry; detail panel shows mandate and appointment

## 2026-08-18 — v0.5.0 — Split the data into the rcvda/tees-valley-system-map repo; the tool consumes it live via the CDN

## 2026-08-18 — v0.4.0 — Add Westminster constituency lenses

## 2026-08-17 — v0.3.0 — Coded geography (ONS GSS) with switchable administrative and ceremonial lenses

## 2026-08-17 — v0.2.0 — Live data via jsDelivr with a bundled fallback; reusable-tool framing

## 2026-08-17 — v0.1.0 — Initial South Tees public system map and WordPress plugin
