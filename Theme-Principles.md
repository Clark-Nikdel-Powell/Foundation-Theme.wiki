## Don't call files from other files. Use layout files to build a full view.

In the past, we put checks for is_front_page() in header.php and footer.php to load page partials like header-home.php, header-int.php, footer-int.php, sidebar.php, etc. We're moving away from this practice so that we can have a more comprehensive idea for how a view is compiled from the corresponding `/layouts` file.

**Gotcha to watch for**: `/ui/interior.php` is used for **any interior page**. This usually includes actions to output a section-header, breadcrumbs, or a sidebar. If you want to change the output of an interior page for a specific layout, you may need to remove a default interior page action.

**The goal:** understanding how a page is put together is standardized, and therefore easier to understand.

## Keep Code Grouped by Content-Type. 

This is an underlying principle of the whole theme. Instead of creating a file called "queries.php" that contains `pre_get_posts` logic for multiple content types, create a file in `/ui` for each content type, and repeat code as necessary.

## Put WordPress Template Files in the root.

Things like header.php, footer.php, etc. still belong in the root of the theme. A lot of 3rd-party plugins are built around detecting these partials, so it's best to have them present.

## Code for Generic Situations.

This is just a starter theme: it's *meant* to be modified for a specific client. In developing it, we're trying to make sure that we get most of the things that we normally overlook out of the way: things like solid logic for section header, blog archive markup, 404 page markup, and so on. If you see an opportunity to nail something that we normally leave till the last minute, add it to the starter theme.