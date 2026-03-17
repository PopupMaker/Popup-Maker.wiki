# Popup Maker WordPress Hooks

This document lists all available WordPress hooks (actions and filters) in the Popup Maker plugin as of March 2026, extracted directly from the plugin source code.

The plugin uses three hook naming conventions:
- **`popup_maker/`** — Modern namespaced hooks (new architecture, block editor era)
- **`pum_`** — Current standard hooks for most functionality
- **`popmake_`** — Legacy deprecated hooks (kept for backward compatibility)

---

## Actions

### Initialization & Lifecycle

| Hook | Parameters | Description |
|------|-----------|-------------|
| `popup_maker/init` | — | Fires when the plugin finishes initializing. Main init point for third-party extensions. NEW |
| `pum_initialize` | — | Legacy init hook; fires after `popup_maker/init`. Deprecated. |
| `popmake_initialize` | — | Oldest legacy init hook. Deprecated. |
| `popup_maker/register_services` | `$this` | Fires so extensions can register services with the plugin core. NEW |
| `popup_maker/register_post_types` | — | Fires after post types are registered so extensions can add their own. NEW |
| `pum_after_install` | — | Fires after the plugin is freshly installed (first activation). |
| `pum_uninstall` | — | Fires during plugin uninstallation. |
| `pum_newsletter_init` | — | Fires when newsletter/subscriber system is initialized. |

### Version & Upgrade

| Hook | Parameters | Description |
|------|-----------|-------------|
| `popup_maker/update_version` | `$old_version, $new_version` | Fires when the stored version is updated. NEW |
| `pum_update_core_version` | `$old_version` | Legacy version of `popup_maker/update_version`. Deprecated. |
| `popup_maker/upgrade_complete` | `$upgrade` | Fires after any upgrade routine completes. NEW |
| `popup_maker/upgrade_complete/{upgrade_name}` | `$upgrade` | Fires after a specific named upgrade routine completes. NEW |
| `pum_upgrade_process_init` | `$this` | Fires when the upgrade process registry is initialized. |
| `pum_register_upgrades` | `$this` | Fires so extensions can register their upgrade routines. |
| `pum_set_upgrade_complete` | `$upgrade_id` | Fires when an upgrade routine is marked complete. |
| `pum_batch_process_init` | `$this` | Fires when the batch process registry initializes. |

### Scripts, Styles & Asset Cache

| Hook | Parameters | Description |
|------|-----------|-------------|
| `pum_register_scripts` | — | Fires so extensions can register their scripts with the asset cache. |
| `pum_enqueue_scripts` | — | Fires so extensions can enqueue front-end scripts. |
| `pum_admin_register_scripts` | — | Fires so extensions can register admin scripts with the asset cache. |
| `pum_admin_enqueue_scripts` | — | Fires so extensions can enqueue admin scripts. |
| `pum_generate_popup_js` | `$popup_id` | Fires while generating cached JS for a specific popup. |
| `pum_generate_popup_css` | `$popup_id` | Fires while generating cached CSS for a specific popup. |
| `pum_styles` | — | Fires when global custom styles are output. |
| `pum_registered_cached_scripts` | — | Fires after scripts are registered with the asset cache. |
| `pum_registered_scripts` | — | Fires after all front-end scripts are registered. |
| `pum_registered_cached_styles` | — | Fires after styles are registered with the asset cache. |
| `pum_registered_styles` | — | Fires after all front-end styles are registered. |

### Popup Rendering

| Hook | Parameters | Description |
|------|-----------|-------------|
| `pum_popup_before_title` | — | Fires inside popup container before the title renders. |
| `pum_popup_before_content` | — | Fires just before popup content renders. |
| `pum_popup_after_content` | — | Fires just after popup content renders. |
| `pum_preload_popup` | `$popup_id` | Fires when a popup is being preloaded (asset loading/setup). |
| `popmake_popup_before_inner` | — | Legacy compat: fires before popup inner content. Deprecated. |
| `popmake_popup_after_inner` | — | Legacy compat: fires after popup inner content. Deprecated. |
| `popmake_preload_popup` | `$popup_id` | Legacy compat for `pum_preload_popup`. Deprecated. |

### Popup Save (Admin)

| Hook | Parameters | Description |
|------|-----------|-------------|
| `pum_save_popup` | `$post_id, $post` | Fires when a popup post is saved. Use to save custom popup meta. |
| `pum_save_theme` | `$post_id, $post` | Fires when a popup theme post is saved. Use to save custom theme meta. |
| `pum_save_settings` | `$settings` | Fires when global plugin settings are saved. |

### Database

| Hook | Parameters | Description |
|------|-----------|-------------|
| `pum_pre_insert_{table_name}` | `$data` | Fires before a record is inserted into a plugin custom table. |
| `pum_post_insert_{table_name}` | `$insert_id, $data` | Fires after a record is inserted into a plugin custom table. |

### Subscription Form

| Hook | Parameters | Description |
|------|-----------|-------------|
| `pum_sub_form_before` | `$atts` | Fires before the subscription form renders. |
| `pum_sub_form_fields` | `$atts` | Fires to render provider-specific form fields inside the form. |
| `pum_newsletter_fields` | `$atts` | Fires for legacy newsletter field rendering inside the form. |
| `pum_sub_form_after` | `$atts` | Fires after the subscription form renders. |
| `pum_sub_form_ajax_override` | `$values` | Fires before validation; allows completely overriding form submission. |
| `pum_sub_form_errors` | `$values, $errors` | Fires when form submission has validation errors. |
| `pum_sub_form_success` | `$values` | Fires when a subscription form submission is successful. |
| `pum_integrated_form_submission` | `$args` | Public API: fires when any integrated form (CF7, GF, etc.) is submitted inside a popup. |

### Analytics

| Hook | Parameters | Description |
|------|-----------|-------------|
| `pum_analytics_{event}` | `$popup_id, $args` | Fires for a specific analytics event type (e.g., `pum_analytics_open`). |
| `pum_analytics_event` | `$args` | Fires for every analytics event, regardless of type. |

### Call to Actions (CTAs) NEW

| Hook | Parameters | Description |
|------|-----------|-------------|
| `popup_maker/register_call_to_actions` | `$this` | Fires so extensions can register custom CTA types. |
| `popup_maker/cta_conversion` | `$cta, $extra_args` | Fires when a CTA conversion is recorded. |
| `popup_maker/cta_conversion_notrack` | `$cta, $extra_args` | Fires for a conversion that is intentionally not tracked. |
| `popup_maker/cta_{type}_action` | `$cta, $extra_args` | Fires for a specific CTA type action (e.g., `popup_maker/cta_link_action`). |

### License NEW

| Hook | Parameters | Description |
|------|-----------|-------------|
| `popup_maker_license_key_changed` | `$new_key, $old_key` | Fires when the license key is changed. |
| `popup_maker_license_status_updated` | `$new_status, $old_status` | Fires when the license status changes. |
| `popup_maker_license_activated` | `$license_status` | Fires after a license is successfully activated. |
| `popup_maker_license_deactivated` | `$license_status, $succeeded` | Fires after a license deactivation attempt. |
| `popup_maker_license_removed` | — | Fires when a license key is fully removed/cleared. |

### Admin UI

| Hook | Parameters | Description |
|------|-----------|-------------|
| `pum_popup_analytics_metabox_before` | `$post_id` | Fires before the analytics metabox content. |
| `pum_popup_analytics_metabox_after` | `$post_id` | Fires after the analytics metabox content. |
| `pum_tools_page_tab_{tab}` | — | Fires to render a specific Tools page tab (e.g., `pum_tools_page_tab_betas`). |
| `pum_tools_betas_before` | — | Fires before the beta versions list on the Tools page. |
| `pum_tools_betas_after` | — | Fires after the beta versions list on the Tools page. |
| `pum_alert_dismissed` | `$code, $action` | Fires when an admin alert/notice is dismissed. |
| `popmake_tools_page_tab_{tab}` | — | Legacy compat for tools page tabs. Deprecated. |

### Template System

| Hook | Parameters | Description |
|------|-----------|-------------|
| `pum_before_template_part` | `$template, $slug, $name, $args` | Fires before a template part is loaded. |
| `pum_after_template_part` | `$template, $slug, $name, $args` | Fires after a template part is loaded. |
| `pum_before_template` | `$template_name, $template, $args` | Fires before a template file is included. |
| `pum_after_template` | `$template_name, $template, $args` | Fires after a template file is included. |

### AJAX Actions

| Hook | Description |
|------|-------------|
| `wp_ajax_pum_analytics` | Analytics request (logged-in users) |
| `wp_ajax_nopriv_pum_analytics` | Analytics request (non-logged-in users) |
| `wp_ajax_pum_sub_form` | Subscription form submission (logged-in users) |
| `wp_ajax_nopriv_pum_sub_form` | Subscription form submission (non-logged-in users) |
| `wp_ajax_pum_object_search` | Admin object search (popup/theme selector) |
| `wp_ajax_pum_process_batch_request` | Batch process handler |
| `wp_ajax_pum_save_enabled_state` | Toggle popup enabled/disabled state |
| `wp_ajax_pum_review_action` | Handle review prompt action |
| `wp_ajax_pum_alerts_action` | Handle alert dismiss/action |
| `wp_ajax_pum_do_shortcode` | Render shortcode preview |
| `wp_ajax_pum_trigger_upgrades` | Manually trigger upgrade routines |
| `wp_ajax_pum_process_upgrade_request` | Process a single upgrade request |
| `wp_ajax_pum_check_license_status` | Check license status via AJAX |

---

## Filters

### Popup Model

| Filter | Parameters | Description |
|--------|-----------|-------------|
| `pum_popup_get_title` | `$title, $popup_id` | Filter the popup title. |
| `pum_popup_content` | `$content, $popup_id` | Filter the popup post content before output. |
| `pum_popup_settings` | `$settings, $popup_id` | Filter all popup settings after retrieval. |
| `pum_popup_get_public_settings` | `$settings, $popup` | Filter settings exposed publicly (sent to front-end JS). |
| `pum_popup_get_cookies` | `$cookies, $popup_id` | Filter the cookies array for a specific popup. |
| `pum_add_default_click_trigger` | `$bool, $popup_id` | Whether to auto-add a click trigger when none is set. |
| `pum_popup_get_triggers` | `$triggers, $popup_id` | Filter the triggers array for a popup. |
| `pum_popup_get_theme_id` | `$theme_id, $popup_id` | Filter the theme ID assigned to a popup. |
| `pum_popup_classes` | `$classes, $popup_id` | Filter the CSS class list on the popup container element. |
| `pum_popup_{$element}_classes` | `$classes, $popup_id` | Filter the CSS classes for a specific popup element. `$element` is a dynamic value such as `container`, `title`, or `content`. Runs after `pum_popup_classes`. |
| `pum_popup_data_attr` | `$data_attr, $popup_id` | Filter the `data-*` attributes on the popup container element. |
| `pum_popup_close_text` | `$text, $popup_id` | Filter the close button text. |
| `pum_popup_show_close_button` | `$bool, $popup_id` | Whether to show the close button on the popup. |
| `pum_popup_get_conditions` | `$conditions, $popup_id, $filters` | Filter the targeting conditions for a popup. |
| `pum_popup_is_loadable` | `$loadable, $popup_id` | Whether a popup should be loaded on the current page. |
| `pum_popup_mobile_disabled` | `$disabled, $popup_id` | Whether the popup is disabled on mobile devices. |
| `pum_popup_tablet_disabled` | `$disabled, $popup_id` | Whether the popup is disabled on tablet devices. |
| `pum_get_popup_id` | `$popup_id` | Filter the resolved popup ID. |

### Popup Admin

| Filter | Parameters | Description |
|--------|-----------|-------------|
| `pum_popup_setting_pre_save` | `$settings, $post_id` | Filter popup settings before saving to post meta. |
| `pum_popup_columns` | `$columns` | Filter the columns shown in the Popups list table. |
| `pum_popup_settings_editor_var` | `$editor_var` | Filter the full JS configuration object passed to the popup settings editor. Use to add custom data alongside tabs, sections, fields, conditions, triggers, and cookies. |
| `pum_popup_settings_tabs` | `$tabs` | Filter the tabs shown in the popup settings editor. Use to add or rename tabs. |
| `pum_popup_settings_sections` | `$sections` | Filter the sections within each popup settings tab. Use to add or rename sections inside a tab. |
| `pum_popup_settings_fields` | `$fields` | Filter the full popup settings fields array (all tabs). |
| `pum_popup_general_settings_fields` | `$fields` | Filter the General tab fields in popup settings. |
| `pum_popup_triggers_settings_fields` | `$fields` | Filter the Triggers tab fields in popup settings. |
| `pum_popup_targeting_settings_fields` | `$fields` | Filter the Targeting/Conditions tab fields in popup settings. |
| `pum_popup_display_settings_fields` | `$fields` | Filter the Display tab fields in popup settings. |
| `pum_popup_close_settings_fields` | `$fields` | Filter the Close tab fields in popup settings. |
| `pum_popup_advanced_settings_fields` | `$fields` | Filter the Advanced tab fields in popup settings. |

### Popup Theme Model

| Filter | Parameters | Description |
|--------|-----------|-------------|
| `pum_theme_settings` | `$settings, $theme_id` | Filter all settings for a popup theme. |
| `pum_theme_get_generated_styles` | `$styles, $theme_id, $theme` | Filter the generated CSS styles array for a theme. Previously called `pum_theme_styles`. |
| `pum_get_theme_id` | `$theme_id` | Filter the resolved theme ID. |
| `pum_theme_css_selector` | `$css_selector, $theme_id, $element, $slug` | Filter the CSS selector used for theme element styling. |

### Popup Theme Admin

| Filter | Parameters | Description |
|--------|-----------|-------------|
| `pum_theme_setting_pre_save` | `$settings, $post_id` | Filter theme settings before saving to post meta. |
| `pum_theme_font_family_options` | `$fonts` | Filter the list of available font families in the theme editor. |
| `pum_theme_settings_fields` | `$fields` | Filter the full theme settings fields array. |
| `pum_theme_general_settings_fields` | `$fields` | Filter the General tab fields in theme settings. |
| `pum_theme_overlay_settings_fields` | `$fields` | Filter the Overlay tab fields in theme settings. |

### Global Settings

| Filter | Parameters | Description |
|--------|-----------|-------------|
| `pum_settings_fields` | `$fields` | Filter the full global settings fields array. |
| `pum_sanitize_settings` | `$settings` | Filter settings before saving (sanitization pass). |
| `pum_settings_sanitize` | `$value, $args` | Filter the sanitized value for a single settings field. |
| `pum_tools_tabs` | `$tabs` | Filter the tabs shown on the Tools admin page. |

### Scripts & Frontend Vars

| Filter | Parameters | Description |
|--------|-----------|-------------|
| `pum_vars` | `$vars` | Filter the `pum_vars` JS object localized to `popup-maker-site`. |
| `pum_debug_vars` | `$vars` | Filter the `pum_debug_vars` JS object (debug mode only). |
| `pum_cookie_domain` | `$domain` | Filter the cookie domain used by front-end JS. |
| `pum_site_cached_scripts_dependencies` | `$deps` | Filter dependencies for the cached/bundled script. |
| `pum_site_cached_styles_dependencies` | `$deps` | Filter dependencies for the cached/bundled stylesheet. |
| `popup_maker/global_vars` | `$vars` | Filter the global JS vars object for the block-editor JS bundle. |
| `popup_maker/admin_global_vars` | `$vars` | Filter admin-only vars merged into the global JS vars. |
| `popup_maker/frontend_global_vars` | `$vars` | Filter frontend-only vars merged into the global JS vars. |

### Asset Cache

| Filter | Parameters | Description |
|--------|-----------|-------------|
| `pum_generated_js` | `$js` | Filter the complete generated/bundled JavaScript array. |
| `pum_generated_css` | `$css` | Filter the complete generated/bundled CSS array. |
| `pum_generate_font_imports` | `$imports` | Filter the list of font `@import` rules for generated CSS. |
| `pum_generate_popup_theme_styles` | `$styles` | Filter the generated style rules for popup themes. |

### Triggers & Cookies

| Filter | Parameters | Description |
|--------|-----------|-------------|
| `pum_trigger` | `$trigger` | Filter a single trigger definition when registered. |
| `pum_get_triggers` | `$triggers` | Filter the full list of registered triggers. |
| `pum_get_trigger_labels` | `$labels` | Filter the display labels for all registered triggers. |
| `pum_get_trigger_tabs` | `$tabs` | Filter the tabs shown in the trigger settings UI. Default tabs are General and Advanced. |
| `pum_registered_cookies` | `$cookies` | Filter the full list of registered cookie type definitions. Use to add a custom cookie type with its own name and fields. |
| `pum_get_cookies` | `$cookies` | Filter the full list of registered cookie types. |
| `pum_get_cookie_labels` | `$labels` | Filter the display labels for all registered cookie types. |
| `pum_get_cookie_fields` | `$fields` | Filter the fields shown in the cookie configuration UI. Use to add custom fields to the cookie settings panel. |

### Conditions

| Filter | Parameters | Description |
|--------|-----------|-------------|
| `pum_registered_conditions` | `$conditions` | Filter the full set of registered targeting conditions. |
| `pum_condition_sort_order` | `$order` | Filter the sort order of condition groups in the UI. |
| `pum_user_roles` | `$roles` | Filter the list of user roles available in user role conditions. |

### Analytics

| Filter | Parameters | Description |
|--------|-----------|-------------|
| `pum_analytics_enabled` | `$enabled` | Whether analytics tracking is enabled globally. |
| `pum_analytics_event_keys` | `$keys, $event` | Filter the data keys recorded for an analytics event. |
| `pum_analytics_valid_events` | `$events` | Filter the list of valid analytics event types. |

### Template System

| Filter | Parameters | Description |
|--------|-----------|-------------|
| `pum_template_path` | `$path` | Filter the template directory name inside the theme. |
| `pum_locate_template` | `$located, $template_name` | Filter the located template file path. |
| `pum_locate_template_part` | `$templates, $slug, $name` | Filter the list of template files to search when locating a template part. |
| `pum_get_template` | `$template, $template_name, $args` | Filter the final resolved template file path before inclusion. |

### Shortcodes

| Filter | Parameters | Description |
|--------|-----------|-------------|
| `pum_shortcode_tabs` | `$tabs, $tag` | Filter the tabs shown in the shortcode editor UI. |
| `pum_shortcode_subtabs` | `$subtabs, $tag` | Filter the subtabs in the shortcode editor UI. |
| `pum_shortcode_defaults` | `$defaults, $this` | Filter the default attribute values for a shortcode. |
| `pum_shortcode_post_types` | `$types, $this` | Filter which post types the shortcode editor UI appears on. |
| `pum_shortcode_fields` | `$fields, $this` | Filter the fields shown in the shortcode editor. |
| `pum_disable_shortcode_ui` | `$bool` | Whether to disable the shortcode editor UI entirely. |
| `pum_sub_form_shortcode_sections` | `$tabs` | Filter the sections in the subscribe form shortcode editor. |
| `pum_sub_form_shortcode_tabs` | `$tabs` | Filter the tabs in the subscribe form shortcode editor. |

### Subscription Form

| Filter | Parameters | Description |
|--------|-----------|-------------|
| `pum_sub_form_sanitization` | `$values` | Filter/sanitize submitted form values before validation. |
| `pum_sub_form_validation` | `$errors, $values` | Filter/add validation errors for a form submission. |
| `pum_integrated_form_submission_args` | `$args` | Filter the args passed to `pum_integrated_form_submission`. |

### Privacy

| Filter | Parameters | Description |
|--------|-----------|-------------|
| `pum_get_default_privacy_policy_content` | `$content` | Filter the default privacy policy content the plugin suggests. |
| `pum_privacy_subscriber_value_label` | `$label, $key, $value` | Filter the label used for a subscriber data value in privacy exports. |
| `pum_privacy_eraser_subscriber_was_unsubscribed` | `$bool, $email, $subscriber` | Whether a subscriber was successfully removed during erasure. |
| `pum_privacy_get_all_cookies` | `$cookies` | Filter the complete list of cookies for privacy policy documentation. |

### Post Types

| Filter | Parameters | Description |
|--------|-----------|-------------|
| `popup_maker/popup_post_type_args` | `$args` | Filter `register_post_type` arguments for the `popup` post type. |
| `popup_maker/popup_theme_post_type_args` | `$args` | Filter `register_post_type` arguments for the `popup_theme` post type. |
| `popup_maker/cta_post_type_args` | `$args` | Filter `register_post_type` arguments for the `pum_cta` post type. |
| `popup_maker/popup_category_tax_args` | `$args` | Filter `register_taxonomy` arguments for popup categories. |
| `popup_maker/popup_tag_tax_args` | `$args` | Filter `register_taxonomy` arguments for popup tags. |
| `popup_maker/post_type_labels` | `$labels, $singular, $plural, $post_type` | Filter the labels array for any plugin-registered post type. |

### REST API & Object Search

| Filter | Parameters | Description |
|--------|-----------|-------------|
| `popup_maker/pre_object_search` | `$result, $object_type, $params` | Short-circuit the object search; return results early to override. |
| `popup_maker/object_search` | `$results, $object_type, $params` | Filter object search results. |
| `popup_maker/sanitize_popup_settings` | `$settings, $id, $request` | Sanitize popup settings submitted via REST API. |
| `popup_maker/validate_popup_settings` | `$settings, $id, $request` | Validate popup settings submitted via REST API. |
| `popup_maker/sanitize_call_to_action_settings` | `$settings, $id, $request` | Sanitize CTA settings submitted via REST API. |
| `popup_maker/validate_call_to_action_settings` | `$settings, $id, $request` | Validate CTA settings submitted via REST API. |

### Call to Actions (CTAs) NEW

| Filter | Parameters | Description |
|--------|-----------|-------------|
| `popup_maker/registered_call_to_actions` | `$ctas` | Filter the full list of registered CTA type definitions. |
| `popup_maker/cta_types_as_array` | `$ctas` | Filter CTA types formatted as a simple array. |
| `popup_maker/cta_types_select_list` | `$ctas` | Filter CTA types formatted as a select list. |
| `popup_maker/get_call_to_action_uuid` | `$uuid, $cta_id` | Filter the UUID assigned to a CTA. |
| `popup_maker/get_call_to_action_setting` | `$value, $key, $default, $cta_id` | Filter a single CTA setting value. |
| `popup_maker/cta_valid_url_args` | `$args` | Filter the URL query args considered valid for CTA tracking. |
| `popup_maker/cta_identifier` | `$uuid` | Filter the CTA identifier/UUID read from the request. |
| `popup_maker/cta_event_args` | `$args` | Filter the args recorded for a CTA event. |
| `popup_maker/url_tracking_event_args` | `$args` | Filter the args recorded for a URL-tracked CTA event. |
| `popup_maker/generate_cta_uuid` | `$uuid, $cta_id` | Override/generate a CTA UUID. |
| `popup_maker/allow_external_redirect` | `$bool, $url` | Whether to allow external URL redirects for CTAs. |

### Extensions & Licensing

| Filter | Parameters | Description |
|--------|-----------|-------------|
| `pum_enabled_extensions` | `$extensions` | Filter the list of enabled extensions. |
| `pum_beta_enabled_extensions` | `$extensions` | Filter extensions that have beta versions available. |
| `pum_disable_install_themes` | `$bool` | Whether to skip installing default themes on activation. |
| `pum_disable_install_examples` | `$bool` | Whether to skip installing example popups on activation. |
| `pum_add_ons_tabs` | `$tabs` | Filter the tabs shown on the Add-ons admin page. |

### Alerts & Admin Notices

| Filter | Parameters | Description |
|--------|-----------|-------------|
| `pum_alert_list` | `$alerts` | Filter the full list of admin alert/notice definitions. |
| `pum_admin_pointers-{screen_id}` | `$pointers` | Filter the list of admin pointer tooltips for a given screen. |

### Filesystem & Upload Paths NEW

| Filter | Parameters | Description |
|--------|-----------|-------------|
| `popup_maker/get_upload_dir_url` | `$url` | Filter the upload directory URL used by the plugin. |
| `popup_maker/get_upload_dir_path` | `$dir` | Filter the upload directory path used by the plugin. |

### Utilities & Core

| Filter | Parameters | Description |
|--------|-----------|-------------|
| `popup_maker/permissions` | `$permissions` | Filter the plugin's capability/permission map. NEW |
| `popup_maker/current_data_versions` | `$versions` | Filter the current data version numbers for upgrade tracking. NEW |
| `popup_maker/block_editor/load_block_library` | `$bool` | Whether to load the plugin's Gutenberg block library. NEW |
| `pum_cache_timeout` | `$timeout, $key, $group` | Filter the cache timeout for a specific cache entry. |
| `pum_cache_timeouts` | `$timeouts` | Filter the full list of cache group timeouts. |
| `pum_telemetry_data` | `$data` | Filter the telemetry data sent to Popup Maker servers. |
| `pum_human_time_diff` | `$since, $diff, $time, $current` | Filter the human-readable time difference string. |
| `pum_admin_url` | `$url, $type, $query_args` | Filter admin page URLs generated by the plugin. |
| `pum_reviews_triggers` | `$triggers` | Filter the events that trigger the plugin review request prompt. |
| `pum_upgrade_required_cap` | `$cap` | The capability required to run manual upgrades. |

### Legacy / Deprecated Filters

| Filter | Description |
|--------|-------------|
| `popmake_size_unit_options` | Filters available size unit options. Deprecated. |
| `popmake_font_style_options` | Filters available font style options. Deprecated. |
| `popmake_text_align_options` | Filters available text alignment options. Deprecated. |
| `popmake_popup_display_size_options` | Filters popup display size options. Deprecated. |
| `popmake_popup_display_animation_type_options` | Filters animation type options. Deprecated. |
| `popmake_popup_display_animation_origin_options` | Filters animation origin options. Deprecated. |
| `popmake_popup_display_location_options` | Filters popup display location options. Deprecated. |
| `popmake_theme_close_location_options` | Filters theme close button location options. Deprecated. |
| `popmake_cookie_trigger_options` | Filters cookie trigger options. Deprecated. |
| `popmake_registered_settings` | Full settings array. Deprecated. |
| `popmake_settings_general` | Legacy settings group. Deprecated. |
| `popmake_settings_assets` | Legacy settings group. Deprecated. |
| `popmake_settings_extensions` | Legacy settings group. Deprecated. |
| `popmake_settings_licenses` | Legacy settings group. Deprecated. |
| `popmake_settings_misc` | Legacy settings group. Deprecated. |
| `popmake_enqueue_scripts` | Legacy scripts needed for a popup. Deprecated. |
| `popmake_enqueue_styles` | Legacy styles needed for a popup. Deprecated. |
| `the_popup_content` | Legacy content filter. Deprecated. |
| `pum_popup_get_data_attr` | Legacy data attributes filter. Deprecated. |
| `pum_popup_get_classes` | Legacy classes filter. Deprecated. |
| `popmake_get_the_popup_data_attr` | Oldest legacy data attr filter. Deprecated. |
| `popmake_popup_{group}_defaults` | Legacy popup setting group defaults. Deprecated. |
| `popmake_get_popup_{group}_{key}` | Legacy single popup setting getter. Deprecated. |
| `popmake_popup_theme_{group}_defaults` | Legacy theme setting group defaults. Deprecated. |
| `popmake_get_popup_theme_{group}_{key}` | Legacy single theme setting getter. Deprecated. |
| `popmake_tools_tabs` | Legacy tools page tabs filter. Deprecated. |

---

## Usage Examples

All examples below can go in your child theme's `functions.php` file or via a code snippets plugin (preferred). Paste the code, save the file, and it works right away — no extra setup needed.

### Adding an Action Hook

Action hooks let you run your own code at a specific moment. You don't return anything — you just do something (output HTML, log data, send an email, etc.).

`add_action()` takes two arguments: the hook name and the name of the function you want to run.

```php
add_action( 'pum_popup_before_content', 'my_custom_function' );

function my_custom_function() {
    echo '<h2 class="custom-content" style="margin: 5% 0;">Yo! Hello World!</h2>';
}
```

In this example, "Yo! Hello World!" shows above every popup's main content. Open any popup and you'll see it before whatever text or images you added in the popup editor.

<img width="489" height="319" alt="pm-before-content-hook" src="https://github.com/user-attachments/assets/2900546e-bb5e-4a7d-bd11-3320fe1b67b7" />

### Adding a Filter Hook

Filter hooks let you change a value before Popup Maker uses it. You always get the current value as a parameter and must return the (possibly changed) value at the end.

`add_filter()` works like `add_action()` — hook name first, then your function name.

```php
add_filter( 'pum_popup_content', 'my_content_filter' );

function my_content_filter( $content ) {
    return '<div class="wrapper">' . $content . '<h3>Wow! So cool!</h3></div>';
}
```

In this example, every popup's content gets wrapped in an extra `<div class="wrapper">` tag with a h3 at bottom of every popup. 

<img width="452" height="236" alt="pm-popup-content-hook" src="https://github.com/user-attachments/assets/c5990ac6-8f54-4bc4-b40a-f8aca275d1e0" />

Open your browser's developer tools and inspect the popup's HTML — you'll see that `<div>` around the content you wrote in the editor. You can target it with CSS to add a border, background color, padding, or any other styling. If you forget the `return` statement, the popup will show blank — filters must always return a value.

### Saving Custom Data When a Popup is Saved

The `10, 2` at the end of `add_action()` tells WordPress the priority (10 is the default) and how many parameters to pass to your function. `pum_save_popup` passes two — `$post_id` and `$post` — so you need `2` here.

```php
add_action( 'pum_save_popup', 'my_save_popup_meta', 10, 2 );

function my_save_popup_meta( $post_id, $post ) {
	update_post_meta( $post_id, 'last_saved', sanitize_text_field( current_time( 'mysql' ) ) );
}
```

In this example, every time you click "Update" or "Publish" on a popup, the current date and time gets written to a custom field called `last_saved` on that popup. 

<img width="816" height="465" alt="acf-custom-fields" src="https://github.com/user-attachments/assets/1e3f4105-07b1-4537-8149-951179c612cd" />

To check it worked, go to the popup's edit screen and open the Custom Fields panel. You'll see `last_saved` with a value like `2026-03-17 14:32:00`. 

<img width="551" height="376" alt="pm-custom-fields-save-popup-hook" src="https://github.com/user-attachments/assets/928803d0-2bb3-4bfa-9dd0-4d625539ae37" />

You can use any field name you like in place of `last_saved`. To pull the value anywhere on your site, use `get_post_meta( $popup_id, 'last_saved', true )`.

### Registering a Custom Targeting Condition

Targeting conditions control when a popup shows. For example, "only show on the homepage" or "only show to logged-in visitors." This filter lets you add your own condition to the list Popup Maker checks.

```php
add_filter( 'pum_registered_conditions', 'my_custom_condition' );

function my_custom_condition( $conditions ) {
    $conditions['my_condition'] = [
        'group'    => 'My Plugin',
        'name'     => 'My Custom Condition',
        'callback' => 'my_condition_callback',
    ];
    return $conditions;
}
```

After adding this code, open any popup's settings and go to the Targeting tab. You'll see a new group called "My Plugin" in the condition dropdown, with an option labeled "My Custom Condition." 

<img width="421" height="257" alt="pm-registered-conditions-hook" src="https://github.com/user-attachments/assets/bfdffd88-5ae3-4dc6-835e-e64b99203b5a" />

When a visitor loads a page, Popup Maker calls `my_condition_callback` to decide whether to show the popup. That function (which you write separately) should return `true` to show the popup or `false` to hide it. For example, you could check whether the visitor is in a certain country, has a specific cookie set, or meets any other custom criteria.

### Hooking into the Popup Maker Subscription Form Submission

This action fires whenever you successfully submit a Popup Maker Subscription Form inside a popup. It's the best way to react to the form submissions without changing each form.

```php
add_action( 'pum_sub_form_success', 'my_form_handler' );

function my_form_handler( $args ) {
	// Bail early if the logging function isn't available yet.
    if ( ! function_exists( 'PopupMaker\logging' ) ) {
        return;
    }
    $logging = \PopupMaker\logging();
	
    // $args contains form_id, popup_id, and form-specific data
    $logging->info( 'PM sub form submitted. Popup ID: ' . $args['popup_id'] );
}
```

In this example, every time a visitor submits a built-in Popup Maker form inside a popup, the hook writes a line to the **Popup Maker** > **Tools** > **Error Log**. something like `Form submitted inside popup: 42`, where `42` is the ID of the popup.

<img width="634" height="341" alt="pm-tools-error-log" src="https://github.com/user-attachments/assets/4e9e9f07-9eb2-482e-8ec9-842ef87413c2" />

---

## Notes

- All hooks begin with `popup_maker/` (modern), `pum_` (current), or `popmake_` (legacy/deprecated)
- Action hooks let you inject code at specific points in the plugin's runtime
- Filter hooks let you modify data before it's used or displayed
- Most hooks pass additional parameters beyond what's listed here — always check the source for the full signature
- Deprecated `popmake_` hooks are kept for backward compatibility but may be removed in a future major version
