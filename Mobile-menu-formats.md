Double-E Foundation has two options for the main menu on mobile.

### Off-Canvas

By default, the [Foundation Off-Canvas](https://foundation.zurb.com/sites/docs/off-canvas.html) menu type is enabled. If using off-canvas for the menu:
* The mobile top bar template part should be deleted and the reference to it in layout/top-bar.php removed
* The jQuery code for handling the mobile top bar (commented out by default) should be removed


### Mobile Top Bar

Alternatively, a version of the standard top bar can be used, which expands under the logo when the menu icon is tapped and shares some styling with the desktop top bar.

To switch from off-canvas to the mobile top bar:
* There's some code in header.php and footer.php required for off-canvas that should be removed
* The menu icon code needs to be swapped in header.php
* The mobile top bar template part needs to be included in layout/top-bar.php
* The jQuery code that handles the opening and closing of the mobile top bar menu is commented out by default in theme.js
* The off-canvas template part and SCSS should be removed unless you reasonably believe you're going to use it for something else later
* foundation.offCanvas.js doesn't need to be imported into theme.js, and you might also not need foundation.accordionMenu.js (depending whether or not you're using it elsewhere)