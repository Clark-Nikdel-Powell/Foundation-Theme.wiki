This theme's flexibility comes from its Actions. There are **generic** actions and **specific** actions.

- **Generic** actions are global, site-wide actions. Hook in to these and you're hooked in for about every page on the site.
- **Specific** actions are namespaced by the content type and view type. So if you're looking at an Archive of Books, you'd expect the namespaced before_index action to be called "before_index-book-archive." More on that later. 

The site actions are cataloged by file:

#### Base.php

- cnp_after_header (*generic*) / after_header (*specific*): occurs right after the get_header() call.
- cnp_after_content_div (*generic*) / after_content_div (*specific*): occurs right after the content div.
- cnp_before_footer (*generic*) / before_footer (*specific*): occurs right before the get_footer() call.

#### Index.php

- cnp_before_index (*generic*) / before_index (*specific*): right before the have_posts check.
- cnp_before_loop (*generic*) / before_loop (*specific*): right before The Loop.
- cnp_before_content (*generic*) / before_content (*specific*): before the content file is loaded.
- cnp_after_content (*generic*) / after_content (*specific*): after the content file is loaded.
- cnp_after_loop (*generic*) / after_loop (*specific*): right after The Loop.
- cnp_after_index (*generic*) / after_index (*specific*): right after the have_posts check.


#### Special Cases

**404** and **Search Results** pages are views without a content type, so the actions are returned without them. The slug for a 404 page is "404" and the slug for a Search Results page is "search," e.g. "after_index-404" or "before_content-search."