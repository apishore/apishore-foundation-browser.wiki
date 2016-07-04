# Modularity
Framework consists of big number of small SCSS modules collected into one CSS.

# Responsiveness
Look and feel of UI components depends on class on body tag. Supported responsive modes are:

- .as-device-wide-desktop
- .as-device-desktop
- .as-device-tablet
- .as-device-phone - accompanied by .as-device-phone-portrait or .as-device-phone-landscape
- .as-device-phone-portrait
- .as-device-phone-landscape

# File structure
Framework layout is based on modules and top level collector. Root SCSS directory is /src/main/scss
- modules
- _init.scss
- _style.scss

# Module structure
Typical module consist of few files.

- all.scss - default style
- all-wide-desktop - desktop specific styles
- all-tablet - desktop specific styles
- all-phone - phone specific styles
- all-phone-portrait - portrait mode specific styles
- all-phone-landscape - landscape mode specific styles

# Usage
Typical usage is:

```scss
///
/// Initial import of variables and mixins
///
@import "../../../../apishore-foundation-browser/src/main/scss/init";

///
/// Override default variables to customize look and feel.
///
$as-sidebar-menu-item-hover-bgcolor: map-get($as-palette-blue-grey,600);
$as-palette-bg: $as-palette-white;
$as-palette-fg: $as-palette-black;
$as-palette-dev: $as-palette-red;
$as-palette-sidebar: $as-palette-blue-grey;
$as-palette-primary: $as-palette-blue;
$as-palette-primary-contrast: $as-palette-bg;
$as-palette-brand: $as-palette-red;
$as-palette-accent: $as-palette-blue;
$as-palette-accent-contrast: $as-palette-bg;
$as-palette-warn: $as-palette-pink;
$as-palette-warn-contrast: $as-palette-bg;
$as-palette-error: $as-palette-red;
$as-palette-error-contrast: $as-palette-bg;
$as-dialog-bg-color: map-get($as-palette-bg, darker);
$brand-bg: map-get($as-palette-primary, 500);
$as-appbar-bg-color: #fff;

///
/// Import all modules by default
///
@import "../../../../apishore-foundation-browser/src/main/scss/style";
```