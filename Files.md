#### Assets
##### Contains css, js, img, and fonts directories.

#### Content
##### The WordPress Loop uses content files on archive and singular views. 

For example, `book-archive.php` would be used on a Book post type archive, `book-singular.php` on a Book singular view. If the content is the same no matter whether you're viewing an archive or single post, you could use `book.php`.

#### Functions
##### Functions should contain single-purpose, site-wide, theme-oriented functions. 
Here's what we mean by those terms:

- Single-purpose: the function is focused and has one job.
- Site-wide: the function is not specific to a certain content-type. Those sort of functions belong in Layouts.
- Theme-oriented: not data-oriented, like a post type registration. That belongs in Client-Core. Theme-oriented functions are mainly concerned with creating or adjusting markup.

Some notes about specific functions:

- content_class: like body_class, but for the content div. Useful for changing the content classes based on the view.
- enqueues: used to enqueue CSS or JavaScript files.
- filters: intended for site-wide filters.
- get_content_template_array: builds an array of templates for use with locate_template() in index.php. This way, we have fallback templates if a specific content template doesn't exist.
- setup: add WordPress theme supports here.
- theme_hooks: contains functions that build namespaced actions for use throughout site files.
- wrapper: includes the template location logic for `base.php`.

#### Layouts
##### Layout files contain actions, filters and functions for a specific view. 

Generally, the files are named after content types (like the name of a post type), but that isn't always the case. For example, the defaults are `front-page.php` and `interior.php`; "interior" is not a specific content type, but it *is* a type of view, and will be well-understood by developers. 
 
#### Partials
##### Page components that are used only **once** per page.

