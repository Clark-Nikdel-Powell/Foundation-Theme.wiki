**TL:DR;** If your page has only one WordPress Loop, use /content/{$content_type}-archive.php, /content/{$content_type}-singular.php and /layouts/{$content_type}.php. If you need multiple Loops, create a file like archive-{$content_type} in the root of the site, and extend index.php for the main Loop.

(Side note: we should at least document *how* a content type's front-end is set up, and maybe come up with a term to describe the different options.)

This theme's index.php file could just as easily be called "loop.php." Its purpose is to house the main WordPress Loop for the site and nothing else.

In the past, the go-to move was to use conditionals *inside* of index.php for different views. Problem #1 we encountered with that is that you can end up with code for multiple views inside the same file. 

For instance, if I'm working on a Recipes custom post type, I wouldn't put the ingredients meta right alongside the blog post type's header meta inside index.php. It makes the Recipes code harder to find by dumping it in a vague file like index.php. And it makes it harder to maintain by putting it alongside code for another post type.

The goal is to **avoid code pollution**. 

On the flip side though, you wouldn't necessarily want to create a new "archive-recipe.php" file just to repeat a lot of what was index.php already. We used to do that as well, but the problem there is that we had the same code in more than one place. 

The irony of this is that the lessons we've learned so far are: 1) don't put your code all in one place. and 2) don't put your code in too many places.

The problem we faced in Problem #2 dealt with *supporting* code, not *content* code. Content code is anything to do with a specific post. Supporting code, on the other hand, is something like what classes to put on the content div, where to put pagination, needing an extra div before the loop, or a special title.

The way we're solving the issue of supporting code is through Actions. Here's how you build an archive and singular view for a custom post type named Recipe:

1. Create files named `content/recipe-singular.php`, `content/recipe-archive.php` and `layouts/recipe.php`.
1. The post content will be contained in the /content files. 
1. The /layout file is where you can add actions to adjust different parts of the index.php output.

### Index.php Actions

There are three pairs of actions in index.php:

1. cnp_before_index/cnp_after_index: executes before/after the have_posts() check
1. cnp_before_loop/cnp_after_loop: executes inside of the have_posts() check. It's a good place for adding pagination, for example.
1. cnp_before_content/cnp_after_content: executes just before/after locate_template() is called.

In addition to these generic actions, there are also post-type or object-type specific actions. 

