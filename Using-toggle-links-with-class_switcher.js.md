This theme includes a standardized jQuery function called `toggle_link` that allows us to set up CSS class toggle links through data attributes rather than custom JavaScript.

**Note:** for the record, Foundation has a [JavaScript utility called toggler](https://foundation.zurb.com/sites/docs/toggler.html) that does more or less the same thing as this function, but it didn't exist at the time of writing. If possible, prefer to use the Foundation function over this one, so that we can eventually deprecate it.

Use these attributes on a link or button to create a toggle link:

`<a href="#" data-toggle-class="menu-open" data-toggle-target="body">Menu</a>`

Clicking this link will toggle the class "menu-open" on the `body` element. To set this same link up with toggler, you would write:

`<body id="Body" data-toggler=".menu-open">` and `<a href="#" data-toggle="Body">Menu</a>`. Note that Foundation relies on the ID attribute to link the two items together.

The downside of Foundation's approach is that it appears that an element can only accept one toggled class at a time. So if, for instance, you need to toggle more than one class onto the `body` element, our function has superior flexibility.

Full settings include:

1. `data-toggle-class` (required): a class to add to a target element.
1. `data-toggle-attribute` (optional): toggle a specific attribute instead of a CSS class. You still have to pass `data-toggle-class` in order to specify which value to use. `data-toggle-attribute` specifies which attribute to modify.
1. `data-toggle-target` (optional): the element on which to toggle a class or attribute. If not set, the class is toggled on the element itself.
1. `data-toggle-close-target` (optional): close other items that would interfere with toggling this item on. I'll provide an example below.
1. `data-scope` (optional): if set, the target is set to a parent element that also matches the `data-toggle-target`.
1. `data-toggle-exclusive` (optional): if set, any other elements with the `data-toggle-class` value set would be removed before the class is toggled.

Perhaps the most complex example I've encountered for using this was the City of Winter Haven mobile header, which had 3 toggle-able menus: the departments nav, the searchform, and the primary nav. Whenever one menu opened, we needed to close the others. The way this worked on was as follows:

```
<a data-toggle-class="nav-departments-open" data-toggle-target="body" data-toggle-close-target=".masthead__search-toggle, .masthead__nav-primary-toggle" class="masthead__nav-departments-toggle" href="#">...</a>

<a data-toggle-class="search-open" data-toggle-target="body" data-toggle-close-target=".masthead__nav-departments-toggle, .masthead__nav-primary-toggle" class="masthead__search-toggle" href="#">...</a>

<a data-toggle-class="menu-open" data-toggle-target="body" data-toggle-close-target=".masthead__nav-departments-toggle, .masthead__search-toggle" class="masthead__nav-primary-toggle" href="#">...</a>
```

So when the first link (nav-departments-toggle) is clicked, first, the body element gets the class "nav-departments-open." Then, the function looks through the DOM for "masthead__search-toggle" and "masthead__nav-primary-toggle." Upon finding those elements, it reads the `data-toggle-class` attribute (search-open and menu-open) and checks the body element. If either of those classes are found on the body element, then the classes are removed.