# Grid system

Our grid system is based on flexbox. It is not well suited for manual coding, but made in respect of code generation.

Grid system supports any count of columns between 2 and 16. If you project require more or less count of possible grid systems, modify $as-grid-max-cols variable.

#Basic usage
Basic mode allows to mix rows with different count of grid columns.
```html
<div class="as-grid-container">
  <div class="as-grid-row">
    <div class="as-grid-cell asa-1-of-12">1/12</div>
    <div class="as-grid-cell asa-11-of-12">11/12</div>
  </div>
  <div class="as-grid-row">
    <div class="as-grid-cell asa-3-of-7">3/7</div>
    <div class="as-grid-cell asa-4-of-7">4/7</div>
  </div>
</div>
```

# Gutter mode
If you need a gutter between cells use .asa-gutter modifier.

```html
<div class="as-grid-container>
  <div class="as-grid-row asa-gutter">
    <div class="as-grid-cell asa-1-of-12">1/12</div>
    <div class="as-grid-cell asa-11-of-12">11/12</div>
  </div>
  <div class="as-grid-row asa-gutter">
    <div class="as-grid-cell asa-3-of-7">3/7</div>
    <div class="as-grid-cell asa-4-of-7">4/7</div>
  </div>
</div>
```

# Grid break
Responsive design dictate that layout must change to respect device capabilities. Other grid systems allows to define cell width in depends on device mode. However, most of real life cases use it to break row with big number of elements into sub-rows.

```html
<div class="as-grid-container>
  <div class="as-grid-row asa-gutter asa-grid-break-on-tablet">
    <div class="as-grid-cell asa-1-of-12">1/12</div>
    <div class="as-grid-cell asa-11-of-12">11/12</div>
  </div>
  <div class="as-grid-row asa-gutter asa-grid-break-on-phone">
    <div class="as-grid-cell asa-3-of-7">3/7</div>
    <div class="as-grid-cell asa-4-of-7">4/7</div>
  </div>
</div>
```

#Path

modules/grid-system
