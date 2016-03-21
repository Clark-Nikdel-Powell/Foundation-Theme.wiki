### Quick-Start

1.  Copy the repo files into your theme directory.
2.  In Terminal, `cd` into the theme directory.
3.  Run `npm install`.
4.  Run `composer install`.
5.  See the Gulp section to link your gems into the project.

If you're using VVV, update the `proxy` on `line 82` in gulpfile.js to use your local development url.

This should take care of everything you need to get started.

### Settings

1.  PHP Settings are located in 'functions/setup.php'.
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

The included gulp file and package.json assumes you have the following gems installed globally.

*   gulp
*   browser-sync
*   streamqueue
*   gulp-concat
*   gulp-uglify
*   gulp-sass
*   gulp-autoprefixer

Link your globally installed gems into the theme directory as follows:

`npm link <package-name>`

or copy/paste this into the Terminal to run all of them at once:

```
npm link gulp
npm link browser-sync
npm link streamqueue
npm link gulp-concat
npm link gulp-uglify
npm link gulp-autoprefixer
npm link gulp-sass
```

#### Gulp Tasks

*   `gulp watch`: CSS and JS compilation and browser sync.
*   `gulp build-styles`: compile CSS.
*   `gulp build-scripts`: compile JS.

## Additional Notes

### Composer Libraries

Front-end PHP modules are located in 'lib/'. This includes a number of CNP-built PHP modules, which are in turn included in 'functions.php' via Composer's autoload.

Please do not modify anything in the Composer directory directly. If you need different output, open up an issue on the module's Github repo.

### Foundation

This theme is built on the [Zurb Foundation Framework](http://foundation.zurb.com/docs). Check out their docs for assistance while you're writing the front-end code for the site.