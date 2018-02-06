We use a loosely defined vocabulary when naming the theme atoms and organisms.

## Masthead

1. masthead: the masthead header
1. row-support, row-primary: names for separate header rows.
1. nav-support, nav-primary, nav-social: nav names correspond to the row names.
1. search: the searchform.
1. logo: a custom Organism that has its own SCSS mixin as well. Typically includes parts named title, mark, link, and print.
1. navs-toggle: a toggle link that opens and closes the navs div on mobile. Check out "[Creating and using toggle links](https://github.com/Clark-Nikdel-Powell/Foundation-Theme/wiki/Creating-and-using-toggle-links-with-class_switcher.js)" for more information.
1. navs: usually contains the desktop version of nav-primary and a mobile version of nav-support.

## Footer

1. colophon: the name we use for a footer to avoid the weirdness of `<footer class="footer">`.
1. copyright-date: 
1. copyright-menu: usually the "Terms & Conditions" footer.
1. copyright: container for copyright-date and copyright-menu.

## Structural Elements

1. webpage: the first div on the page after the body.
1. webpage-row, webpage-column: in place to set up the content width and site margin. 
1. wrapper: sits between the header and the `.main` div.
1. main: container for the `.content` and `.sidebar` divs.
1. content: container for archive or singular view content.
1. sidebar: contains sidebar widgets.