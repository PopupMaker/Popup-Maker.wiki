
## JS Linting
Popup Maker uses ESLint to lint all of our JS. To integrate our linting with PHPStorm, go to `File -> Settings` or push `CTRL + ALT + S`.

Inside the settings, go to `Languages & Frameworks -> JavaScript -> Code Quality Tools -> ESlint` as shown in this image:

![Settings screen for Eslint in PHPStorm](https://user-images.githubusercontent.com/9730040/84405553-49ef6c00-abd6-11ea-8261-881a7c2553fb.png)

Once on that screen, click the "Automatic ESLint Configuration" option. Click "Apply" and then "OK" to close the settings.

Now, PHPStorm will show red lines under any area that ESLint says is incorrect.