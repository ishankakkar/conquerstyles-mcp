---
name: wordpress-theme
description: Use when the user wants their saved style as a WordPress block theme, wants a catalogue piece, hero or kit added to a WordPress site as block patterns, or wants a WordPress site to match everything else the AI made. Uses export_style and get with the wordpress format.
---

# WordPress theme

Two real paths exist. Choose by what the user has.

- A whole site look: a block theme zip.
- One section: block patterns added to the site's own theme as a plugin.

## Steps
1. Pick the style: `list_styles` (or the user's client name). If none exists, use the style-from-site-or-file skill first.
2. Whole theme from a style: the wordpress export needs a plan. Use `export_style` with `plan` (or `plan_id`) and `kind` wordpress. With no plan, use step 3.
3. From the catalogue: `find` with `query`, `kind` (kit for a whole site; piece, signature or composition for a section) and `style_id`. Then `get` with `id`, `kind`, `format` wordpress and `wp_package` theme (default for a kit) or plugin (default for a piece, hero or composition). Code comes with a paid plan: if `get` asks for credits, tell the user the cost and send `confirm` true only if they agree.
4. A large result comes as a manifest: fetch each file with `file`, or send `manifest_only` false. Save the zip for the user.
5. Give the user the zip. Adding it to their site is their step, in their WordPress dashboard; switching the site to it is their decision.
6. Contact form: create the endpoint with `forms` and paste it into the form's data-endpoint (see the forms-analytics-abtests skill).

## Self-check loop
1. Open the site at phone and desktop width.
2. Run `check_page` with the rendered HTML (and `css`), plus `facts` if copy was given.
3. Fix each failure in the theme files or the Site Editor, reload, run `check_page` again.
4. Then run the launch-check skill before going live.

## Tell the user
- Which zip (theme or plugin) was made and what it contains.
- Copy lives in patterns and the Site Editor, so they can edit words there.
- Anything not done (no plan, credits not confirmed).
- Every section stays in one consistent style; do not mix in unrelated looks.
