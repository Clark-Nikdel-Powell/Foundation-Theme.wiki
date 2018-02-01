### Quick-Start

1.  Copy the repo files into your theme directory.
2.  In Terminal, `cd` into the theme directory.
3.  Run `npm install`.
4.  Run `composer install`.
5.  Update the `proxy` on `line 82` in gulpfile.js to use your local development URL.

This should take care of everything you need to get started.

### Settings

1.  PHP Settings are located in 'functions/theme-setup.php'.
2.  CSS Settings are located in 'assets/css/pre/_site-settings.scss'.
3.  CSS Imports are handled in 'assets/css/pre/styles.scss'.

## What's Included

### NPM (package.json)

*   Foundation v6
*   Slick Carousel

### Composer (composer.json)

*   Module-WP-ACF-Flex-Content-Modules
*   Module-WP-Print-on-Present
*   Module-WP-Highest-Ancestor
*   Module-WP-Subnav
*   Module-WP-Nav-Filters

### Gulp (gulpfile.js)

*   `gulp watch`: CSS and JS compilation plus BrowserSync.
*   `gulp build-styles`: compile CSS. Uses gulp-sass for the initial compilation, then runs PostCSS on the output.
*   `gulp build-scripts`: compile JS. Manually include any libraries from `node_modules`.

## Additional Notes

### Composer Libraries

Front-end PHP modules are located in 'lib/'. This includes a number of CNP-built PHP modules, which are in turn included in 'functions.php' via Composer's autoload.

Please do not modify anything in the Composer directory directly. If you need different output, open up an issue on the module's Github repo.

### Foundation

This theme is built on the [Zurb Foundation Framework](http://foundation.zurb.com/docs). Check out their docs for assistance while you're writing the front-end code for the site.