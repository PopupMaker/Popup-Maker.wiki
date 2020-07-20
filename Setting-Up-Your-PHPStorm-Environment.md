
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