#### Folders

1.  **Assets**: Contains css, js, img, and fonts directories.
2.  **Content**: Files that display content from the editor for various post types _(content-search, content-news, etc.)_.
3.  **Functions**: this folder should contain single-purpose theme-specific functions.
4.  **Modules**: Page components that can be used more than once per page, as well as site-wide _(slideshow, post-list, gallery, map etc.)_. Generic modules will be installed via Composer, but local modules (modules that are too specific to warrant breaking out in to their own repo) live here.
5.  **Partials**: Page components that are used only once per page _(head, header, nav-breadcrumbs, sectionheader, etc.)_.

#### Files

Pages can be assembled from a layout file or from a combination of partial, module and content files. Any WordPress layout files, like `front-page.php`, `archive-$name.php`, `single-$name.php`, etc. belong in the root directory. Styles for these layouts belong in `assets/css/pre/layouts`.
