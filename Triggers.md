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
TODO

## Triggering a popup
TODO