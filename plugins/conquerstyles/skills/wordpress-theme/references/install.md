# Install steps (WordPress)

Block theme zip:
1. WordPress admin, Appearance, Themes, Add New, Upload Theme.
2. Choose the zip, Install Now, then Activate.
3. Appearance, Editor to edit templates, parts and patterns. Style variations are under Editor, Styles.

Pattern plugin zip:
1. Plugins, Add New, Upload Plugin, choose the zip, Install Now, Activate.
2. In the Site Editor or a page, open the block inserter, Patterns tab, and pick the new patterns. Their files load only on pages that use them.

Command line, if WP-CLI is available:
- `wp theme install <zip> --activate`
- `wp plugin install <zip> --activate`

WooCommerce: install and activate it first if the theme has shop pages.
