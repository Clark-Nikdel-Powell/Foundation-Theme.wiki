This theme's flexibility comes from its Actions. The site actions are cataloged by file:

## Base.php

- cnp_before_webpage_div: occurs right before the `.webpage` div.
- cnp_before_wrapper_div: occurs right before the `.wrapper` div (right after get_header()).
- cnp_before_main_div: occurs right after the content div.
- cnp_before_content_div: occurs right before the content div.
- cnp_after_content_div: occurs right after the content div.
- cnp_after_main_div: occurs right after the main div.
- cnp_after_wrapper_div: occurs right after the `.wrapper` div.
- cnp_after_webpage_div: occurs right after the `.webpage` div (which is also right before wp_footer()).

## Index.php

- cnp_before_index: right before the have_posts check.
- cnp_before_loop: right before The Loop.
- cnp_before_content: before the content file is loaded.
- cnp_after_content: after the content file is loaded.
- cnp_after_loop: right after The Loop.
- cnp_after_index: right after the have_posts check.

## Sidebar.php

- cnp_sidebar_widgets: inside the sidebar markup. Used for dynamically adding widgets for specific views.

## Custom Actions
Devs are encouraged to add additional actions or filters throughout the theme where necessary. For example, we often need to override a section header title with specific text. Rather than handling the logic for that in the `header-section.php` file, add a filter and adjust it using a Layout Class.