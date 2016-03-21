This theme uses a file called `base.php` that serves as a wrapper for all theme layout files: e.g., `index.php`, `front-page.php`, `archive-$post_type.php`, etc. This means you'll never need to call `get_header()` or `get_footer()`, and that div elements that normally open and close in the header and footer files are safely contained inside base.php.

If you need to add a secondary header or footer, use `get_template_part()`, or else WordPress will throw a PHP warning.

Any WordPress layout files, like front-page.php, archive-$name.php, single-$name.php, etc. still belong in the root directory.

There's a way to create a new base.php for super-different files, but I don't remember what it is right now. I'll come back and document this soon.