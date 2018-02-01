## Assets
### Contains css, js, img, and fonts directories.

This directory is the equivalent of "dist" in similar applications. Important notes about some typical sub-directories:

- Icons: if we're using a service like [IcoMoon](https://icomoon.io) to generate an icon sprite, be sure to store the `selection.json` file in the directory along with the `symbol-defs.svg` file.

## Content
### The WordPress Loop uses content files on archive and singular views. 

For example, `book-archive.php` would be used on a Book post type archive, `book-singular.php` on a Book singular view. If the content is the same no matter whether you're viewing an archive or single post, you could use `book.php`.

## Functions
### Functions should contain single-purpose, site-wide, theme-oriented functions. 
Here's what we mean by those terms:

- Single-purpose: the function is focused and has one job.
- Site-wide: the function is not specific to a certain content-type. Those sort of functions belong in Layouts.
- Theme-oriented: not data-oriented, like a post type registration. That belongs in Client-Core. Theme-oriented functions are mainly concerned with creating or adjusting markup.

Some notes about specific files & functions:

#### Files

- `enqueues.php`: used to enqueue CSS or JavaScript files.
- get_content_template_array: builds an array of templates for use with locate_template() in index.php. This way, we have fallback templates if a specific content template doesn't exist.
- `theme-setup.php`: used for registering nav menus or sidebars as well as adding WordPress theme supports, like menus and post-thumbnails. **Note:** `add_image_size` calls are made in Client Core, not in the theme.
- `theme_utilities`: contains functions that build namespaced functions for use throughout site files.

## Lib
### Composer libraries

There are some functions that are included in every project through Composer. In addition to documenting them in their individual repos, it may be helpful to document how they work together here.

- php-utilities: many of the functions here are out-of-date. You'll notice that many are array-heavy, due to heavy array manipulation in Pattern Library, the precursor to Template Library. The most-used function is `get_svg_icon`, followed up by `cdn_jquery`, which is used in `/functions/enqueues.php`.
- template-library: our flagship filterable markup generation library. Please see the [Template Library](https://github.com/Clark-Nikdel-Powell/Template-Library) docs for more details.
- wp-filter-screen-reader-class: adds the Zurb Foundation `show-for-sr` class to screen reader elements.
- wp-filter-title-tag: adds the site title to the title tag. Often overwritten by SEO plugins, but hey, it's nice to have.
- wp-get-content-template-array: determines which file to use for the post **content** in `index.php`. For example, if you wanted to use a specific format for an archive of books, the file this function would look for is `ui/book/book-content-archive.php`. If you wanted to use the same content for both archive and singular views, then you could simply use `ui/book/book-content.php`. If in doubt, debug the `$templates` variable. Generic and post-type-specific filters are included to override it.
- wp-highest-ancestor: returns unified information about the highest ancestor in any given situation. It's used primarily for setting the title of a Section Header.
- wp-nav-filters: strips the LI elements out of a WordPress nav menu, giving you a "nav > a" structure. Works automatically but can be turned off by setting `suppress_filters => false` in your nav args.
- wp-queried-object-parser: this function takes the result of the WordPress function `get_queried_object` and parses it into a common result, e.g., "title" instead of "label," "name," or "post_title" for Post Type Objects, Taxonomy Term Objects, and Post Type Objects, respectively.
- wp-theme-hooks: mostly outdated, because we have additional actions in `base.php` and `index.php`. Used to build a WordPress action name.
- wp-theme-wrapper: includes the template location logic for `base.php`.
 
## UI
### Co-located code for a specific layout, partial, or organism.

- Layout: refers to what we'd typically refer to as a "view." Examples include: front page, post archive, post singular, 404, search results, taxonomy archive, etc.
- Partial: refers to a block of code that is used once per page. Examples include: header-masthead, header-section, footer, sidebar, etc.
- Organism: refers to a module that can be repeated any number of times on a page. Examples include: post list, blurb list, gallery, etc.

### Notable UI folders

- /acf-*/: refers to a layout from the [ACF Flex Layouts](https://github.com/Clark-Nikdel-Powell/ACF-Flex-Layouts) plugin.
- /header-*/: refers to a specific header. Header-masthead refers to the global header, header-section refers to an interior page header that usually includes section information.
