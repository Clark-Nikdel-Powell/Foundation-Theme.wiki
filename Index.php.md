**TL:DR;** Use `/ui/{$content_type}/{$content_type}-content-archive.php`, `/ui/{$content_type}/{$content_type}-content-singular.php` and `/ui/{$content_type}/class-{$content_type}-layout.php` to create content views for your site.

- `{$content_type}-content-archive.php` contains the Archive Loop markup.
- `{$content_type}-content-singular.php` contains the Singular Loop markup.
- `class-{$content_type}-layout.php` contains content-type specific actions and filters and **must be included** in functions.php in order to work. If the archive and singular views differ from each other to a significant amount, you could split this into two files, `class-{$content_type}-archive-layout.php` and `class-{$content_type}-singular-layout.php`

This theme's index.php file could just as easily be called "loop.php." Its purpose is to house the main WordPress Loop for the site and nothing else.

## How we came to this method.

### First Problem: conditionals inside index.php
In the past, the go-to move was to use conditionals *inside* of index.php for different views. Problem #1 we encountered with that is that you can end up with code for multiple views inside the same file. 

For instance, if I'm working on a Recipes custom post type, I wouldn't put the ingredients meta right alongside the blog post type's header meta inside index.php. It makes the Recipes code harder to find by dumping it in a vague file like index.php. And it makes it harder to maintain by putting it alongside code for another post type.

The goal is to **avoid code pollution**: don't put code for two different views in the same file. 

### Second Problem: "supporting code" was too spread-out.
On the flip side though, you wouldn't necessarily want to create a new "archive-recipe.php" file just to repeat a lot of what was index.php already. We used to do that as well, but the problem there is that we had the same code in more than one place. 

The irony of this is that the lessons we've learned so far are: 1) don't put your code all in one place. and 2) don't put your code in too many places.

The problem we faced in Problem #2 dealt with *supporting* code, not *content* code. Content code is anything to do with a specific content type. **Supporting code**, on the other hand, is something like what classes to put on the content div, where to put pagination, needing an extra div before the loop, or a special title.

The way we're solving the issue of supporting code is through Actions. Here's how you build an archive and singular view for a custom post type named Recipe:

1. Create files named `ui/recipe/recipe-content-singular.php`, `ui/recipe/recipe-content-archive.php` and `ui/recipe/class-recipe-layout.php`.
1. The post content will be contained in the "-content" files. 
1. The "-layout" file is where you can add actions to adjust different parts of the index.php output. The "/layout" **must be included** in functions.php in order for the actions to work.

## One Loop to Rule them All

Since we've stripped the `index.php` down to the bare essentials, you can use it for all the Loops on the site. It is completely view agnostic. So rather than creating an `archive-recipe.php` file in the theme root (which would override index.php), I recommend creating a layout class to inject view-specific markup into the `index.php` file. Otherwise, you will need to redefine the `index.php` Actions in `archive-recipe.php`, which puts us right back into the duplicate code problem.

