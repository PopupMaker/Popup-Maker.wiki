# Popup Maker WordPress Hooks

This document lists all available WordPress hooks (actions and filters) in the Popup Maker plugin as of 19 March 2025.

## Actions

| Hook Name | Description |
|-----------|-------------|
| `pum_initialize` | Fires when Popup Maker initializes |
| `popmake_initialize` | Legacy initialization hook |
| `pum_popup_before_title` | Fires before the popup title |
| `pum_popup_before_content` | Fires before the popup content |
| `pum_popup_after_content` | Fires after the popup content |
| `pum_analytics_open` | Fires when a popup is opened |
| `pum_analytics_conversion` | Fires when a popup conversion occurs |
| `pum_analytics_event` | Fires for any analytics event |
| `pum_theme_passive_migration` | Fires during theme migration |
| `pum_popup_passive_migration` | Fires during popup migration |
| `pum_newsletter_init` | Fires when newsletter functionality initializes |
| `pum_sub_form_ajax_override` | Fires before form AJAX processing |
| `pum_sub_form_submission` | Fires during form submission |
| `pum_sub_form_errors` | Fires when form errors occur |
| `pum_sub_form_success` | Fires on successful form submission |
| `pum_batch_process_init` | Fires when batch processing initializes |
| `pum_before_template_part` | Fires before loading a template part |
| `pum_after_template_part` | Fires after loading a template part |
| `pum_before_template` | Fires before loading a template |
| `pum_after_template` | Fires after loading a template |
| `pum_registered_cached_scripts` | Fires after scripts are registered |
| `pum_save_popup` | Fires when a popup is saved, passing the post ID and post object as parameters |
| `wp_ajax_pum_save_enabled_state` | AJAX action hook that handles saving a popup's enabled/disabled state |
| `pum_generate_popup_js` | Fires when generating popup JavaScript |
| `pum_generate_popup_css` | Fires when generating popup CSS |
| `pum_styles` | Fires when registering styles |
| `pum_after_install` | Fires after plugin installation |
| `pum_popup_analytics_metabox_before` | Fires before popup analytics metabox |
| `pum_popup_analytics_metabox_after` | Fires after popup analytics metabox |
| `pum_tools_page_tab_*` | Fires for each tools page tab |
| `pum_tools_betas_before` | Fires before beta tools section |
| `pum_tools_betas_after` | Fires after beta tools section |
| `pum_save_theme` | Fires when a theme is saved |
| `pum_preload_popup` | Fires before preloading a popup |
| `pum_alert_dismissed` | Fires when an alert is dismissed |
| `pum_sub_form_before` | Fires before subscription form |
| `pum_sub_form_fields` | Fires for subscription form fields |
| `pum_newsletter_fields` | Fires for newsletter fields |
| `pum_sub_form_after` | Fires after subscription form |
| `pum_uninstall` | Fires during plugin uninstallation |
| `pum_upgrade_process_init` | Fires when upgrade process initializes |
| `pum_register_upgrades` | Fires when registering upgrades |
| `pum_integrated_form_submission` | Fires when an integrated form is submitted |
| `pum_pre_insert_*` | Fires before database insert |
| `pum_post_insert_*` | Fires after database insert |
| `wp_ajax_pum_analytics` | AJAX action for analytics requests (logged-in users) |
| `wp_ajax_nopriv_pum_analytics` | AJAX action for analytics requests (non-logged-in users) |
| `wp_ajax_pum_trigger_upgrades` | AJAX action for triggering upgrades |
| `wp_ajax_pum_sub_form` | AJAX action for form submissions (logged-in users) |
| `wp_ajax_nopriv_pum_sub_form` | AJAX action for form submissions (non-logged-in users) |
| `wp_ajax_pum_process_upgrade_request` | AJAX action for processing upgrade requests |
| `wp_ajax_pum_alerts_action` | AJAX action for handling alerts |
| `wp_ajax_pum_do_shortcode` | AJAX action for processing shortcodes |
| `wp_ajax_pum_object_search` | AJAX action for object search |
| `wp_ajax_pum_process_batch_request` | AJAX action for processing batch requests |
| `wp_ajax_pum_review_action` | AJAX action for handling review actions |
| `template_redirect` | Fires for preview functionality |
| `rest_api_init` | Fires for REST API initialization |
| `plugins_loaded` | Fires for plugin initialization |

## Filters

| Hook Name | Description |
|-----------|-------------|
| `popmake_size_unit_options` | Filters available size unit options |
| `popmake_font_style_options` | Filters available font style options |
| `popmake_text_align_options` | Filters available text alignment options |
| `popmake_popup_display_size_options` | Filters popup display size options |
| `popmake_popup_display_animation_type_options` | Filters animation type options |
| `popmake_popup_display_animation_origin_options` | Filters animation origin options |
| `popmake_popup_display_location_options` | Filters popup display location options |
| `popmake_theme_close_location_options` | Filters theme close button location options |
| `popmake_cookie_trigger_options` | Filters cookie trigger options |
| `pum_popup_content` | Filters popup content before display |
| `pum_popup_classes` | Filters popup CSS classes |
| `pum_popup_data_attr` | Filters popup data attributes |
| `pum_popup_close_text` | Filters popup close button text |
| `pum_popup_show_close_button` | Filters whether to show close button |
| `pum_popup_is_loadable` | Filters whether a popup should be loaded |
| `pum_popup_mobile_disabled` | Filters whether popup is disabled on mobile |
| `pum_popup_tablet_disabled` | Filters whether popup is disabled on tablet |
| `pum_get_cookies` | Filters registered cookies |
| `pum_get_trigger_labels` | Filters trigger labels |
| `pum_analytics_enabled` | Filters whether analytics are enabled |
| `pum_analytics_event_keys` | Filters analytics event keys |
| `pum_analytics_valid_events` | Filters valid analytics events |
| `pum_template_path` | Filters template directory path |
| `pum_locate_template` | Filters located template file |
| `pum_get_template` | Filters template content |
| `pum_privacy_get_all_cookies` | Filters all privacy-related cookies |
| `pum_enabled_extensions` | Filters list of enabled extensions |
| `pum_get_theme_id` | Filters theme ID |
| `pum_reviews_triggers` | Filters review triggers |
| `pum_theme_css_selector` | Filters theme CSS selector |
| `pum_theme_settings` | Filters theme settings |
| `pum_generated_js` | Filters generated JavaScript |
| `pum_generated_css` | Filters generated CSS |
| `pum_generate_font_imports` | Filters font imports |
| `pum_theme_styles` | Filters theme styles |
| `pum_popup_get_title` | Filters popup title |
| `pum_popup_settings` | Filters popup settings |
| `pum_popup_get_public_settings` | Filters public popup settings |
| `pum_popup_get_triggers` | Filters popup triggers |
| `pum_add_default_click_trigger` | Filters whether to add default click trigger |
| `pum_popup_get_conditions` | Filters popup conditions |
| `pum_condition_sort_order` | Filters condition sort order |
| `pum_registered_conditions` | Filters registered conditions |
| `pum_user_roles` | Filters available user roles |
| `pum_cookie_domain` | Filters cookie domain |
| `pum_site_cached_scripts_dependencies` | Filters cached script dependencies |
| `pum_site_cached_styles_dependencies` | Filters cached style dependencies |
| `pum_sub_form_sanitization` | Filters form submission sanitization |
| `pum_sub_form_validation` | Filters form validation |
| `pum_add_ons_tabs` | Filters add-ons tabs |
| `pum_privacy_subscriber_value_label` | Filters privacy subscriber value label |
| `pum_privacy_eraser_subscriber_was_unsubscribed` | Filters subscriber unsubscription status |
| `pum_popup_setting_pre_save` | Filters popup settings before save |
| `pum_beta_enabled_extensions` | Filters beta enabled extensions |
| `pum_human_time_diff` | Filters human-readable time difference |
| `pum_vars` | Filters popup variables |
| `pum_settings_fields` | Filters settings fields |
| `pum_popup_post_type_args` | Filters popup post type arguments |
| `post_updated_messages` | Filters post update messages |
| `wpseo_accessible_post_types` | Filters Yoast SEO accessible post types |
| `user_has_cap` | Filters user capabilities |
| `plugin_action_links` | Filters plugin action links |
| `manage_nav-menus_columns` | Filters nav menu columns |
| `wp_setup_nav_menu_item` | Filters nav menu item setup |
| `wp_edit_nav_menu_walker` | Filters nav menu walker |
| `pum_alert_list` | Filters alert list |

## Usage Examples

### Adding an Action Hook

```php
add_action('pum_popup_before_content', 'my_custom_function');

function my_custom_function() {
    // Your custom code here
    echo '<div class="custom-content">Hello World!</div>';
}
```

### Adding a Filter Hook

```php
add_filter('pum_popup_content', 'my_content_filter');

function my_content_filter($content) {
    // Modify the content
    $content = '<div class="wrapper">' . $content . '</div>';
    return $content;
}
```

## Notes

- All hooks begin with either `pum_` (Popup Maker) or `popmake_` (legacy)
- Action hooks let you _inject_ code at specific points in the plugin's _runtime_
- Filter hooks let you change data (e.g., add, update, or delete) before it's used or displayed
- Some hooks might have more parameters (a.k.a. arguments) that aren't in this doc
- Always check the plugin's source code for the most up-to-date hook information 