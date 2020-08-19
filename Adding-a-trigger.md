Using Popup Maker's [trigger system](https://github.com/PopupMaker/Popup-Maker/wiki/Triggers), you can add new ways for popups to opened.

### Registering the trigger
To add a new trigger, we need to utilize the `pum_registered_triggers` filter to merge in our trigger array.

```php
/**
* Adds our trigger to the registered triggers
*
* @param array $triggers The existing registered triggers.
* @return array The updated triggers array
*/
function pum_example_new_trigger( $triggers = array() ) {

    return array_merge( $triggers, array(
        
    ));
}

add_filter( 'pum_registered_triggers', 'pum_example_new_trigger' );
```

### Triggering the popup
