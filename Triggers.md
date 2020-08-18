Popup Maker uses the trigger system to determine what should cause a popup to open. The core parts of this system are:

1. [/classes/Triggers.php](https://github.com/PopupMaker/Popup-Maker/blob/master/classes/Triggers.php) - Used to initialize and set up triggers
2. [/assets/js/src/admin/popup-editor/plugins/triggers.js](https://github.com/PopupMaker/Popup-Maker/blob/master/assets/js/src/admin/popup-editor/plugins/triggers.js) - Used to handle adding triggers to a popup in the popup editor
3. [/assets/js/src/site/plugins/pum-triggers.js](https://github.com/PopupMaker/Popup-Maker/blob/master/assets/js/src/site/plugins/pum-triggers.js) - Handles the actual triggering of a popup based on which triggers are used on the popup.

## Initialization and saving of triggers
The `PUM_Triggers` class handles registering, preparing, and retrieving the triggers. All active triggers are stored within the `$triggers` property of the class: https://github.com/PopupMaker/Popup-Maker/blob/master/classes/Triggers.php#L29

The `add_trigger` method takes a trigger array, prepares it, and adds it to the `$triggers` property: https://github.com/PopupMaker/Popup-Maker/blob/master/classes/Triggers.php#L66

All triggers can include settings which can be added to any of the trigger setting tabs registered in `get_tabs`: https://github.com/PopupMaker/Popup-Maker/blob/master/classes/Triggers.php#L325

The `add_triggers` method can take an array of trigger arrays and pass it to the `add_trigger` method individually: https://github.com/PopupMaker/Popup-Maker/blob/master/classes/Triggers.php#L53

The `register_triggers` method handles the default built-in triggers by preparing the trigger arrays and passing them to `add_triggers`: https://github.com/PopupMaker/Popup-Maker/blob/master/classes/Triggers.php#L147

Once registered, the triggers are retrieved using `get_triggers` or `get_trigger`.

### The trigger array
All trigger arrays will have the following keys:
* `id` - The unique identifier of the trigger. When passed through `add_triggers`, the key for each trigger array within the triggers array becomes the id if no id is included.
* `name` - The label for the trigger which will appear in several places including when adding a trigger in the popup editor.
* `modal_title` - The heading to appear on the settings modal when adding or editing this trigger in the popup editor.
* `settings_column` - Handles what is shown in the popup editor on the "Triggers" tab. Should be an Underscores template with {{}} to display values. 
* `priority` - The importance of the trigger. Used to order a list of triggers. Lower is more important.
* `tabs` - The tabs used for the trigger settings. Pass PUM_Triggers->get_tabs() for defaults.
* `fields` - An array of settings of the trigger. Each key should match one of the settings tabs (such as `general`). Within each key should be array of PUM_Fields arrays.

## Triggers in the popup editor
When the popup editor is loaded, the `PUM_Admin_Popups::render_settings_meta_box` method is called: https://github.com/PopupMaker/Popup-Maker/blob/cf71d1c064c1fa6c37ce527150639fdc406b0051/classes/Admin/Popups.php#L157

This sets up the JS object which includes triggers: `window.pum_popup_settings_editor.triggers`. https://github.com/PopupMaker/Popup-Maker/blob/cf71d1c064c1fa6c37ce527150639fdc406b0051/classes/Admin/Popups.php#L178

Then, triggers.js sets up the Trigger table: https://github.com/PopupMaker/Popup-Maker/blob/master/assets/js/src/admin/popup-editor/plugins/triggers.js#L306 and sets up the click event handlers for creating, editing, and removing triggers: https://github.com/PopupMaker/Popup-Maker/blob/master/assets/js/src/admin/popup-editor/plugins/triggers.js#L359

When the button to add a new trigger is clicked, trigger.js uses Popup Maker's template system (docs coming soon) to add the form to Popup Maker's modal system (docs coming soon). The template for the adding trigger modal is defined in `PUM_Admin_Templates` here: https://github.com/PopupMaker/Popup-Maker/blob/master/classes/Admin/Templates.php#L482

Once the initial modal form is submitted, trigger.js adds a cookie, if selected: https://github.com/PopupMaker/Popup-Maker/blob/master/assets/js/src/admin/popup-editor/plugins/triggers.js#L431

Then, calls `triggers.template.form` which will show the selected trigger's settings: https://github.com/PopupMaker/Popup-Maker/blob/master/assets/js/src/admin/popup-editor/plugins/triggers.js#L105

Once that trigger's settings form is submitted, trigger.js will add the new trigger in the triggers table where the data is attached to hidden inputs for saving:https://github.com/PopupMaker/Popup-Maker/blob/master/assets/js/src/admin/popup-editor/plugins/triggers.js#L67 which uses the template system with the individual row being defined here: https://github.com/PopupMaker/Popup-Maker/blob/master/classes/Admin/Templates.php#L442

The triggers are updated during the normal post save which Popup Maker hooks into with the `PUM_Admin_Popups::save` method to save the settings including triggers: https://github.com/PopupMaker/Popup-Maker/blob/master/classes/Admin/Popups.php#L272

## Triggering a popup
All of the default triggers are defined within 