# Material palettes code module

This core module defines set of SCSS variables designed to handle material palettes.

https://material.google.com/style/color.html

# Palettes

- $as-palette-red
- $as-palette-pink
- $as-palette-purple
- $as-palette-deep-purple
- $as-palette-indigo
- $as-palette-blue
- $as-palette-light-blue
- $as-palette-cyan
- $as-palette-teal
- $as-palette-green
- $as-palette-light-green
- $as-palette-lime
- $as-palette-yellow
- $as-palette-amber
- $as-palette-orange
- $as-palette-deep-orange
- $as-palette-brown
- $as-palette-grey
- $as-palette-blue-grey
- $as-palette-white
- $as-palette-black

# Named palettes
Most of framework classes do not use palettes directly. Instead of that use configurable aliases.

* Background and foreground
 * $as-palette-bg: $as-palette-white;
 * $as-palette-fg: $as-palette-black;
* Primary ui color
 * $as-palette-primary: $as-palette-red;
 * $as-palette-primary-contrast: $as-palette-bg;
* Accent ui color
 * $as-palette-accent: $as-palette-blue;
 * $as-palette-accent-contrast: $as-palette-bg;
* Messasing
 * $as-palette-success: $as-palette-green;
 * $as-palette-success-contrast: $as-palette-bg;
 * $as-palette-warn: $as-palette-pink;
 * $as-palette-warn-contrast: $as-palette-bg;
 * $as-palette-error: $as-palette-red;
 * $as-palette-error-contrast: $as-palette-bg;
* Branding
 * $as-palette-brand: $as-palette-blue;
 * $as-palette-brand-contrast: $as-palette-fg;
 * $as-palette-sidebar: $as-palette-blue-grey;
 * $as-palette-sidebar-contrast: $as-palette-fg;

# Usage
```scss
color: map-get($as-palette-grey, 500);
```

# Path
core-modules/material-palette
