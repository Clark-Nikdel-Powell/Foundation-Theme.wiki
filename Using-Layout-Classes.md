We use layout classes in order to add all of the view-specific markup in one file, rather than splitting it across  separate template files. 

A sample layout class is in `/ui/default/default-layout.php`. 

Each layout class has these features in common: 

1. The `init` method is where we make the layout check to determine whether or not to fire the layout's actions. If it evaluates true, we can proceed to `hook_wordpress`. **Note**: the action for the init check will always be "wp" unless we need to use "pre_get_posts." If that's the case, make another action inside of `init` for `pre_get_posts` and run your conditional checks there.
1. `hook_wordpress` is used for registering all the layout-specific hooks to fire.
1. All of the methods inside a layout class must be static, so that they can be removed by other classes if necessary. For example:

```php
/* The namespace, class, method name AND priority must ALL match in order for this to work. */
remove_action( 'cnp_before_main_div', [ 'CNP\Default_Layout', 'add_acf_layouts' ], 20 );
```

#### Reference
- [March 10, 2017 - Centralizing WordPress Code with a Theme Wrapper, Custom Actions and Layout Classes](https://pagely.com/blog/centralizing-wordpress-code-with-a-theme-wrapper-custom-actions-and-layout-classes/)