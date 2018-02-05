On a typical site, we use a service like IcoMoon to generate an SVG sprite, which is in turn output on the page via a PHP include. This was originally done for browser support for IE 9, 10 and 11 (which still don't support SVGs with external "use" references). SVG manipulation with CSS is also much easier when the icons are loaded directly onto the page. You can output any SVG from the sprite onto the page using the PHP utility `get_svg_icon`:

```php
CNP\Utility::get_svg_icon( 'icon-ion-android-arrow-forward' );
```

The single argument corresponds to the exact icon name as defined in `symbol-defs.svg`.

Best practice is to include the `symbol-defs.svg` file and all of the icons in the "SVG" folder in the repo. The reason for this is because we used the [PostCSS Inline SVG plugin](https://github.com/TrySound/postcss-inline-svg) to inline individual SVGs into the CSS when we can't get the SVG tag into the HTML, like on forms. With the inline SVG plugin, we can still use the SVG from our sprite as a background image. Here's an example from a recent site:

```scss
&:before {
    background-image: unquote("svg-load('../assets/img/SVG-icons/circle.svg', fill: #ffffff)");
    background-position: top center;
    background-repeat: no-repeat;
    background-size: 100%;
}
```

#### Reference
- [May 23, 2014: SVG `use` with External Source](https://css-tricks.com/svg-use-external-source/)
- [September 23, 2015: SVG `use` with External Reference, Take 2](https://css-tricks.com/svg-use-with-external-reference-take-2/)