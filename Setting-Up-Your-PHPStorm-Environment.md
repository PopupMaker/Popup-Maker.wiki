## Editor Config
Popup Maker uses [an editorconfig file](https://editorconfig.org) to help maintain consistent coding styles across developers. PHP Storm comes with the EditorConfig plugin bundled but you may need to ensure that it is enabled.

## JS Linting
Popup Maker uses ESLint to lint all of our JS. To integrate our linting with PHPStorm, go to `File -> Settings` or push `CTRL + ALT + S`.

Inside the settings, go to `Languages & Frameworks -> JavaScript -> Code Quality Tools -> ESlint` as shown in this image:

![Settings screen for Eslint in PHPStorm](https://user-images.githubusercontent.com/9730040/84405553-49ef6c00-abd6-11ea-8261-881a7c2553fb.png)

Once on that screen, click the "Automatic ESLint Configuration" option. Click "Apply" and then "OK" to close the settings.

Now, PHPStorm will show red lines under any area that ESLint says is incorrect.

## SCSS/CSS Linting
Popup Maker uses StyleLint to lint all of our SCSS and CSS. To integrate our linting with PHPStorm, go to `File -> Settings` or push `CTRL + ALT + S`.

Inside the settings, go to `Languages & Frameworks -> Style Sheets-> Stylelint` as shown in this image:

![Settings screen for Stylelint in PHPStorm](https://user-images.githubusercontent.com/9730040/87831778-6bd1b380-c852-11ea-9f27-cb3fa5405cbd.png)

Once on that screen, click the "Enable" option. If empty, add in path to the styelint in your node modules to the "Stylelint package" option. Click "Apply" and then "OK" to close the settings.

Now, PHPStorm will show red lines under any area that Stylelint says is incorrect.

## PHP Linting
Popup Maker uses PHPCS to lint PHP to match best practices and WordPress Coding Standards. To integrate linting in PHP Storm, go to `File -> Settings` or push `CTRL + ALT + S`.

Inside the settings, go to `Languages & Frameworks -> PHP -> Quality Tools` as shown in this image:

![Settings screen for PHP Quality Tools](https://user-images.githubusercontent.com/9730040/88102247-39cf9280-cb6d-11ea-972f-e63dde9e0d28.png)

Once on that screen, enable PHPCS. If empty, point the path to the PHPCS bin folder in the vendor folder. Click "Apply".

From there, if you never had PHPCS enabled in PHP Storm before, you will want to go to `Editor -> Inspections -> PHP -> Quality Tools` to set the Coding Standard to "WordPress". While there, be sure to set the "Check files with extensions:" option to only "php" or it will also show PHP linting within your JS files which conflict with the warnings from ESLint.

![Editor Quality Tools Settings](https://user-images.githubusercontent.com/9730040/88203650-26c5cc80-cc18-11ea-8222-349b693567a8.png)