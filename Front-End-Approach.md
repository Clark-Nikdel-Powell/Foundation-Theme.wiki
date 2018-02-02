The `_site-settings.scss` file is the end-all be-all file for SCSS configuration. It contains both Foundation variables and custom CNP variables. 

## Foundation Variables

Any variable from the Foundation framework should be set here. We load in the default settings first from the npm package, and then overwrite any variables we need to before using them for compilation. Some typical Foundation settings include:

1. `$base-font-family` & `$body-font-family` (font stack): set both to avoid missing one.
1. `$body-font-color` (color): default font color.
1. `$breakpoints` (map): set the individual breakpoints as separate variables for easy reuse where necessary.
1. `$breakpoint-classes` (map): the breakpoints for which we generate column classes. If I had a way to turn off all column classes, I would, it adds a lot to the file size.
1. `$grid-row-width` (pixel value): corresponds to the max-width that Foundation uses for a row. 
1. `$grid-column-gutter` (map): change the padding between columns over specific breakpoints.
1. `$header-styles` (map): originally intended for setting header font-sizes across breakpoints in a single map. We've hijacked it to use it for the ubiquitous mixin `typographic_item()` so that it's used for **any** singular typographic element (not just headers) and **any** CSS value that **changes** over breakpoints. A typical modern use case, therefore, looks like this:

```scss
$header-styles: (
	small: (
		'h1': (
			'font-size': scut-em(25),
			'line-height': scut-em(24, 25),
		),
		'h2': (
			'font-size': scut-em(21),
			'line-height': .9,
			'letter-spacing': scut-em(.8, 21),
		),
		'h3': (
			'font-size': scut-em(17),
			'line-height': scut-em(16, 17),
		),
		'intro': (
			'font-size': scut-em(14),
			'letter-spacing': scut-em(.53, 14),
			'line-height': scut-em(23, 14),
		),
		'tagline': (
			'font-size': scut-em(10),
			'letter-spacing': scut-em(.38, 10),
		),
		'btn': (
			'font-size': scut-rem(12),
			'height': scut-em(40, 12),
			'letter-spacing': scut-em(.49, 12),
			'padding-left': scut-em(30, 12),
			'padding-right': scut-em(30, 12),
		),
		'p': (
			'font-size': scut-em(13),
			'line-height': scut-em(22, 13),
			'letter-spacing': scut-em(.53, 13),
		),
	),
	medium: (
		'h1': ('font-size': scut-em(37)),
		'h2': ('font-size': scut-em(31)),
		'h3': ('font-size': scut-em(21)),
		'intro': ('font-size': scut-em(16)),
		'tagline': ('font-size': scut-em(11)),
		'btn': ('font-size': scut-em(13)),
		'p': (
			'font-size': scut-em(14),
			'line-height': scut-em(26, 14),
			'letter-spacing': scut-em(.6, 14),
		),
	),
	large: (
		'h1': (
			'font-size': scut-em(50),
			'line-height': scut-em(45, 50),
		),
		'h2': (
			'font-size': scut-em(42),
			'line-height': scut-em(43, 42),
			'letter-spacing': scut-em(1.6, 42),
		),
		'h3': ('font-size': scut-em(25)),
		'intro': (
			'font-size': scut-em(18),
			'letter-spacing': scut-em(.69, 18),
			'line-height': scut-em(26, 18),
		),
		'tagline': (
			'font-size': scut-em(13),
			'letter-spacing': scut-em(.5, 13),
		),
		'btn': (
			'font-size': scut-rem(14),
			'height': scut-em(49, 14),
			'letter-spacing': scut-em(.57, 12),
			'padding-left': scut-em(40, 14),
			'padding-right': scut-em(40, 14),
		),
		'p': (
			'font-size': scut-em(16),
			'line-height': scut-em(30, 16),
			'letter-spacing': scut-em(.65, 16),
		),
	),
);
```

## Prefer SCUT over other mixins 

Note the use of the `scut-em` mixin. We use the SCUT (SASS-CSS Utilities) mixin library throughout the theme for calculations (scut-em, scut-rem), shorthand (scut-absolute) and simple visual features (scut-triangle, scut-ratio-box). 

If you need a mixin, check SCUT first. If SCUT doesn't have it, make a custom one and add it to the [CNP SCSS Snippets](https://github.com/Clark-Nikdel-Powell/SCSS-Snippets) repo.

## The Grid-Unit Function and how to handle responsive values

The function `g()` returns a scut-rem calculation of a specific multiple of the grid unit variable (default: 8px). 
The `vertical_rhythm` mixin uses `g()` for its calculations.

While we're on the topic, here are the ways that I normally make a determination about which unit to use:

1. em: using a straight em value means that I don't care about the amount, I'm just approximating. It *does* mean that I want it to have the ability to be responsive, since I'm not using an absolute value.
2. `scut-em( $pixel_value )`: is what I use when I want a responsive em value, but I've measured a specific pixel value, so I use `scut-em` for the conversion. I probably use `scut-em` the most.
3. rem: I very rarely use straight rem values.
4. `scut-rem( $pixel_value )`: I prefer `scut-rem` to straight rem values, because it's easier to tell what the output will be.
5. px: I prefer to stay away from pixels unless absolutely necessary.
6. `g( $grid_unit_multiplier )`: this returns a more-or-less absolute value, so it's not very responsive; when coupled with other mixins, however, it can change an amount over specific breakpoints. 
7. `between_with_media_queries( $properties_map, $from_pixel_value, $to_pixel_value, $from_width_in_pixels, $to_width_in_pixels, $continue: true)`: this is the counterpoint to `vertical_rhythm`. While `vertical_rhythm` only sets a value at a specific breakpoint, `between_width_media_queries` scales from one value to another over a breakpoint range. This is especially useful for scaling up logos and other elements on the large phone / small tablet breakpoints.

## Colors

We used to name colors like we were building a damn Crayola box. Azure, Lizard, Yellowbrick Road, etc. That's difficult to remember which color is which when you have many variations. The naming scheme I prefer is `$basecolor-first_two_hex_values`. There may be some variation when the base is green or blue: for those, I prefer to set the middle two hex values and last two hex values, respectively.

For example, I'd name the following blues like this:

```
$blue-6c: #153f6c;
$blue-dd: #00acdd;
$blue-df: #04aedf;
$blue-c4: #0099c4;
```

## Z-Index

We use the `$z-layers` variable to centralize z-index values. Don't set z-index values in individual files. Add a reference to this variable and use the `z()` mixin instead.

## Site-width, Content-width, and site-margin-map and associated mixins

The structure of `base.php` goes like this:

```html
<body>
  <div class="webpage"><!-- max-width: $site-width -->
    <div class="webpage-row"><!-- max-width: $content-width / $grid-row-width -->
      <div class="webpage-column"><!-- padding-left / padding-right: $site-margin-map -->
        <div class="wrapper">
          [..__..]
        </div>
      </div>
    </div>
  </div>
</body>
```

As I've illustrated with the comments, we've got a nested max-width situation; when given a design, I usually set the `$site-width` to the overall width of the design, and `$content-width` to the width of the content.

For example, on a recent site we had max `$site-width` of 1440px, and a max `$content-width` of 1240px. All items start off by matching the `$content-width`, but can be pulled out to the `$site-width` with the `match_site_width()` mixin, which sets negative horizontal margins equivalent to match the `$site-width`.

> **Note:** if you're building a site that does not use a "boxed" layout, take the `max-width: $site-width` value off of `.webpage`, found in `ui/default/_default.scss`.

The tricky part comes at breakpoints below the `$content-width` value; in our example, anything breakpoint below 1240px will have no horizontal padding. That's where `$site-margin-map` comes in. 

### Site Margin Map

The `$site-margin-map` variable is how we centralize the horizontal padding site-wide for breakpoints below the `$content-width` threshold. It keeps a consistent gutter for all elements, making most adjustments for horizontal padding on small breakpoints unnecessary. We use the `site_margin( indent_or_outdent )` mixin on the `.webpage-column` in order to add that padding only for small breakpoints. Once we pass the breakpoint that is equal to the `$content-width + ($last-site-margin-value * 2)`, the site margin is removed. Note: this is what we use as a basis for either the `$large-breakpoint` or `$xlarge-breakpoint`.

