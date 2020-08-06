Using [Popup Maker's logging system](https://github.com/PopupMaker/Popup-Maker/wiki/Logging), you can quickly add log new messages to the debug log to be viewed within the plugin or by reviewing the log file.

## Log Messages

To log any message, use the `log` method of the logging system:
```php
PUM_Utils_Logging::instance()->log( 'Some random error message.' );
```

## Log A Message Only Once

To log any message only one time, use the `log_unique` method:
```php
PUM_Utils_Logging::instance()->log_unique( 'This error will only appear once in the logs.' );
```

## Log A Deprecation Notice

To log a deprecation notice, use the `log_deprecated_notice` method. This method takes the name of the function, the version it was deprecated, and an optional replacement.
```php
PUM_Utils_Logging::instance()->log_deprecated_notice( 'old_function', 1.5, 'recommended_replacement_function' );
```