# SCSS Styling Patterns Guide

## Overview

This project uses **SCSS (Sass)** for styling with a modular architecture. Styles are organized into global SCSS files and component-scoped stylesheets. The project does **not** use Tailwind CSS.

---

## SCSS File Organization

### Global Styles Structure

```
src/
├── styles.scss                    # Main entry point
└── scss/
    ├── _variables.scss           # Forwards variables
    ├── _mixin.scss               # Mixins
    ├── _common.scss              # Common/base styles
    ├── _typography.scss          # Typography styles
    ├── _material.scss            # Angular Material overrides
    ├── _button.scss              # Button styles
    ├── _component.scss           # Component utilities
    ├── _form.scss                # Form styles
    ├── _table.scss               # Table styles
    ├── _modal.scss               # Modal styles
    ├── _toastr.scss              # Toastr styles
    ├── _map.scss                 # Map styles
    ├── _rotate.scss              # Rotation utilities
    ├── _datetimepicker.scss      # Date picker styles
    └── variables/
        ├── _colors.scss          # Color variables
        └── _constants.scss       # Constants
```

### Component Styles

```
src/app/<feature>/
└── components/
    └── <component-name>/
        └── <component-name>.component.scss
```

---

## SCSS Import Strategy

### Main Entry Point (`styles.scss`)

```scss
/* You can add global styles to this file, and also import other style files */
@use 'scss/bootstrap';
@use 'scss/variables';
@use 'scss/mixin';
@use 'scss/material';
@use 'scss/typography';
@use 'scss/common';
@use 'scss/button';
@use 'scss/component';
@use 'scss/table';
@use 'scss/form';
@use 'scss/rotate';
@use '@danielmoncada/angular-datetime-picker/assets/style/picker.min.css';
@use 'scss/datetimepicker';
@use 'scss/toastr';
@use 'scss/modal';
@use 'scss/map';
```

### Key Points

- ✅ Use `@use` instead of `@import` (modern SCSS)
- ✅ Import order matters (variables before mixins, mixins before styles)
- ✅ Use `@forward` in `_variables.scss` to export variables

---

## Variables Patterns

### Color Variables

**Location**: `src/scss/variables/_colors.scss`

```scss
// Color naming convention: $<color-group>-<specific-name>

// Blue group
$blue-azure-radiance: #007bff;
$blue-eastern: #17a2b8;
$blue-lynch: #73879c;
$blue-oxford: #30384f;

// Grey group
$grey-shark: #212529;
$grey-shuttle: #656c7b;
$grey-chalice: #aeaeae;
$grey-ghost: #ced4da;

// Green group
$green-eucalyptus: #28a745;
$green-mountain-meadow: #1abb9c;

// Red group
$red-cinnabar: #e74c3c;
$red-persimmon: #fe6557;

// White group
$white: #fff;
$white-ghost: #dacece;
$white-alabaster: #fafafa;

$black: #000;
```

### Using Color Variables

```scss
@use 'variables/colors' as *;

.my-component {
  color: $blue-lynch;
  background-color: $white;
  border-color: $grey-ghost;
}
```

### Constants

**Location**: `src/scss/variables/_constants.scss`

```scss
// Define constants for spacing, sizes, etc.
```

### Forwarding Variables

**Location**: `src/scss/_variables.scss`

```scss
@forward 'variables/colors';
@forward 'variables/constants';
```

---

## Mixins Patterns

### Location: `src/scss/_mixin.scss`

### Available Mixins

#### 1. Flex Mixin

```scss
@mixin flex($align, $justify) {
  align-items: $align;
  display: flex;
  justify-content: $justify;
}
```

**Usage**:
```scss
.container {
  @include flex(center, space-between);
}
```

#### 2. Border Mixin

```scss
@mixin border($direction, $width, $style, $color) {
  @if $width != null {
    @if $direction != null {
      border-#{$direction}-width: $width;
    } @else {
      border-width: $width;
    }
  }

  @if $style != null {
    @if $direction != null {
      border-#{$direction}-style: $style;
    } @else {
      border-style: $style;
    }
  }

  @if $color != null {
    @if $direction != null {
      border-#{$direction}-color: $color;
    } @else {
      border-color: $color;
    }
  }
}
```

**Usage**:
```scss
.element {
  @include border(null, 0.1rem, solid, $grey-ghost);
}

.element-top {
  @include border(top, 0.1rem, solid, $blue-eastern);
}
```

#### 3. Vertical Center Mixin

```scss
@mixin vertical-center {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
}
```

#### 4. Center Mixin

```scss
@mixin center {
  left: 50%;
  position: absolute;
  top: 50%;
  transform: translate(-50%, -50%);
}
```

#### 5. Scrollbar Setup Mixin

```scss
@mixin scrollbar-setup($scrollbar-thumb-color: null) {
  overflow: auto;
  scrollbar-width: thin; // For Firefox

  &::-webkit-scrollbar {
    background-color: transparent;
    height: 1.2rem;
    width: 1.2rem;
  }

  &::-webkit-scrollbar-track,
  &::-webkit-scrollbar-thumb {
    background-clip: padding-box;
    border-color: transparent;
    border-radius: 0.8rem;
    border-style: solid;
    border-width: 0.4rem;
  }

  &::-webkit-scrollbar-track {
    background-color: transparent;
  }

  &::-webkit-scrollbar-thumb {
    background-color: $grey-chalice;

    @if ($scrollbar-thumb-color) {
      &:hover {
        background-color: $scrollbar-thumb-color;
      }
    }
  }
}
```

**Usage**:
```scss
.scrollable-panel {
  @include scrollbar-setup(rgba($white-alto, 0.8));
}
```

#### 6. Firefox Only Mixin

```scss
@mixin firefox-only {
  @at-root {
    @-moz-document url-prefix() {
      & {
        @content;
      }
    }
  }
}
```

**Usage**:
```scss
.element {
  border-width: 0.1rem;

  @include firefox-only {
    border-width: 0.2rem;
  }
}
```

#### 7. Button State Mixin

```scss
@mixin btn-state($btn-state) {
  &:not(:disabled):not(.disabled):#{$btn-state} {
    @content;

    * {
      @content;
    }
  }
}
```

**Usage**:
```scss
.btn-primary {
  @include btn-state(hover) {
    background: color.adjust($blue-azure-radiance, $lightness: -10%);
  }
}
```

---

## Component SCSS Patterns

### Component-Scoped Styles

**Location**: `src/app/<feature>/components/<component>/<component>.component.scss`

```scss
// Component styles are automatically scoped by Angular
// No need for :host selector unless targeting host element

.my-component {
  padding: 1rem;
  background-color: $white;

  .header {
    font-size: 1.6rem;
    font-weight: bold;
  }

  .content {
    margin-top: 1rem;
  }
}
```

### Using Variables and Mixins

```scss
@use 'variables/colors' as *;
@use 'mixin' as *;

.my-component {
  @include flex(center, space-between);
  color: $blue-lynch;
  background-color: $white;
  
  @include border(null, 0.1rem, solid, $grey-ghost);
}
```

### Host Element Styling

```scss
:host {
  display: block;
  width: 100%;
}

:host(.active) {
  background-color: $blue-eastern;
}
```

### Deep Selectors (Avoid When Possible)

```scss
// ⚠️ Avoid ::ng-deep - use component inputs/properties instead
:host ::ng-deep .mat-form-field {
  // Only use when absolutely necessary
}
```

---

## Global Style Patterns

### Common Styles (`_common.scss`)

```scss
@use 'variables/colors' as *;
@use 'variables/constants' as *;

* {
  box-sizing: border-box;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: antialiased;
}

body {
  background-color: $body-bg-color;
  margin: 0;
}

ul, li {
  list-style: none;
  margin: 0;
  padding: 0;
}

a {
  text-decoration: none;
}

a, button {
  cursor: pointer;
}
```

### Typography (`_typography.scss`)

```scss
@use 'variables/colors' as *;

* {
  font-family: 'Open Sans', sans-serif;
  line-height: 1;
}

html {
  font-size: 62.5%; // 1rem = 10px
}

body {
  color: $grey-shark;
  font-size: 1.4rem;
}

h1 {
  color: $white-catskill;
  font-size: 3rem;
  font-weight: bold;
  text-transform: uppercase;
}

h2 {
  color: $white-alabaster;
  font-size: 2.4rem;
  font-weight: normal;
}

h3 {
  color: $blue-lynch;
  font-size: 1.6rem;
  font-weight: normal;
  line-height: 2.4rem;
  margin: 0;
}
```

### Button Styles (`_button.scss`)

```scss
@use 'mixin' as *;
@use 'variables/colors' as *;
@use 'sass:color';

.btn {
  align-items: center;
  border: 0;
  border-radius: 0.4rem;
  color: $white;
  display: inline-flex;
  font-size: 1.2rem;
  justify-content: center;
  padding: 0.5rem 2.4rem;
  white-space: nowrap;

  &:disabled {
    cursor: default;
    opacity: 0.5;
  }
}

.btn-primary {
  @include border(null, 0.1rem, solid, $blue-azure-radiance);
  background: $blue-azure-radiance;

  @include btn-state(hover) {
    background: color.adjust($blue-azure-radiance, $lightness: -10%);
  }
}

.btn-outline {
  @include border(null, 0.1rem, solid, $white-ghost);
  background: transparent;
  color: $grey-shark;

  @include btn-state(hover) {
    color: $blue-azure-radiance;
  }
}
```

### Form Styles (`_form.scss`)

```scss
@use 'variables/colors' as *;
@use 'sass:color';

.mat-mdc-form-field input:focus,
input:focus,
textarea:focus {
  outline: none;

  &:not(.disabled),
  &:not(:disabled) {
    border-color: $blue-eastern !important;
  }
}

.form-header {
  align-items: center;
  background: $blue-pickled-wood;
  display: flex;
  height: 4.3rem;
  justify-content: space-between;
  padding: 0 2rem;
}

.form-array {
  display: flex;
  flex-wrap: wrap;
  gap: 0 0.8rem;
}
```

### Table Styles (`_table.scss`)

```scss
@use 'variables/colors' as *;
@use 'mixin' as *;

$bg-header: $blue-bismark;
$hover-row: $green-mystic;
$bg-row-odd: $white-concrete;
$table-border: $white-ghost;

.table-wrapper {
  border: solid 1px transparent;

  &.invalid {
    border: solid 1px $red-cinnabar;
  }
}

.table {
  td {
    border-bottom: 0.1rem solid $table-border;
    border-top: 0.1rem solid $table-border;

    @include firefox-only {
      border-bottom-width: 0.2rem;
    }
  }

  th {
    background-color: $bg-header;
    color: $white;
  }

  tr:hover {
    background-color: $hover-row;
  }
}
```

### Component Utilities (`_component.scss`)

```scss
@use 'variables/colors' as *;
@use 'mixin' as *;

.panel {
  background-color: $white;
  border: solid 1px $white-ghost;
  border-radius: 3px;
  margin-bottom: 2rem;
  padding: 1rem;

  &.panel-shadow {
    border: 0;
    box-shadow: 0 2px 10px -4px rgba($blue-oxford, 0.5);
  }
}

.half-cols {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;

  > * {
    flex: 1 0;
  }
}

.header {
  align-items: flex-end;
  display: flex;
  justify-content: space-between;
}

.action-bar {
  align-items: center;
  display: flex;
  justify-content: flex-end;
  margin-left: auto;
}
```

---

## SCSS Best Practices

### ✅ DO

1. **Use `@use` instead of `@import`** - Modern SCSS syntax
2. **Use variables for colors** - Centralized color management
3. **Use mixins for reusable patterns** - DRY principle
4. **Use `@forward` for variable exports** - Clean exports
5. **Use `as *` for namespaced imports** - Access variables directly
6. **Use rem units** - Relative sizing (1rem = 10px base)
7. **Use color functions** - `color.adjust()`, `rgba()`, etc.
8. **Organize by feature** - Component styles in component files
9. **Use BEM-inspired naming** - Descriptive class names
10. **Use component-scoped styles** - Angular ViewEncapsulation

### ✖ AVOID

1. **Don't use `@import`** - Use `@use` instead
2. **Don't use `::ng-deep`** - Prefer component inputs/properties
3. **Don't use `!important`** - Only when absolutely necessary
4. **Don't hardcode colors** - Use variables
5. **Don't duplicate styles** - Use mixins/utilities
6. **Don't use px units** - Use rem for scalability
7. **Don't create global styles in components** - Use global SCSS files
8. **Don't nest too deeply** - Max 3-4 levels
9. **Don't use inline styles** - Use SCSS classes
10. **Don't mix units** - Be consistent (rem for spacing, etc.)

---

## Responsive Design Patterns

### Mobile-First Approach

```scss
// Base styles (mobile)
.container {
  padding: 1rem;
  font-size: 1.4rem;
}

// Tablet and up
@media (min-width: 768px) {
  .container {
    padding: 2rem;
    font-size: 1.6rem;
  }
}

// Desktop and up
@media (min-width: 1024px) {
  .container {
    padding: 3rem;
    font-size: 1.8rem;
  }
}
```

### Breakpoints (Define in `_constants.scss`)

```scss
$breakpoint-mobile: 768px;
$breakpoint-tablet: 1024px;
$breakpoint-desktop: 1440px;
```

### Using Breakpoints

```scss
@use 'variables/constants' as *;

.container {
  padding: 1rem;

  @media (min-width: $breakpoint-tablet) {
    padding: 2rem;
  }
}
```

---

## Angular Material Overrides

### Location: `src/scss/_material.scss`

```scss
@use '@angular/material' as mat;
@use 'variables/colors' as *;
@use 'variables/constants';
@use 'mixin' as *;

// Custom typography
$custom-typography: mat.m2-define-typography-config(
  $font-family: 'Open Sans, sans-serif',
);
@include mat.all-component-typographies($custom-typography);

// Custom theme
$m-primary: mat.m2-define-palette(mat.$m2-blue-grey-palette);
$m-accent: mat.m2-define-palette(mat.$m2-amber-palette, A200, A100, A400);
$m-warn: mat.m2-define-palette(mat.$m2-deep-orange-palette);
$m-theme: mat.m2-define-light-theme(
  (
    color: (
      primary: $m-primary,
      accent: $m-accent,
      warn: $m-warn,
    ),
    typography: mat.m2-define-typography-config(),
    density: 0,
  )
);

@include mat.all-component-themes($m-theme);

// Form field overrides
.mat-mdc-form-field {
  display: inline-block !important;
  width: 18.6rem;

  &.mat-focused {
    .mat-mdc-form-field-text-prefix mat-icon,
    .mat-mdc-form-field-text-suffix mat-icon {
      color: $blue-eastern !important;
    }
  }
}
```

---

## Common Patterns

### Pattern 1: Panel Component

```scss
.panel {
  background-color: $white;
  border: solid 1px $white-ghost;
  border-radius: 3px;
  margin-bottom: 2rem;
  padding: 1rem;

  h3 {
    font-size: 1.2rem;
    font-weight: bold;
    line-height: unset;
  }

  &.panel-shadow {
    border: 0;
    box-shadow: 0 2px 10px -4px rgba($blue-oxford, 0.5);
  }
}
```

### Pattern 2: Flex Layouts

```scss
.half-cols {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;

  > * {
    flex: 1 0;
  }
}

.one-third-cols {
  @extend .half-cols;
}
```

### Pattern 3: Action Bar

```scss
.action-bar {
  align-items: center;
  display: flex;
  justify-content: flex-end;
  margin-left: auto;

  mat-icon {
    color: $blue-lynch;
    height: 2.5rem;
    width: 2.5rem;
  }

  .active {
    mat-icon {
      color: $green-mountain-meadow;
    }
  }
}
```

### Pattern 4: Table Styles

```scss
.table-wrapper {
  border: solid 1px transparent;

  &.invalid {
    border: solid 1px $red-cinnabar;
  }
}

.table {
  .inactive td {
    background-color: #F2F4F7;

    & a {
      color: #6B7280;
    }
  }
}
```

### Pattern 5: Form Layout

```scss
.form-header {
  align-items: center;
  background: $blue-pickled-wood;
  display: flex;
  height: 4.3rem;
  justify-content: space-between;
  padding: 0 2rem;
}

.form-array {
  display: flex;
  flex-wrap: wrap;
  gap: 0 0.8rem;
}
```

---

## Unit System

### Rem-Based Sizing

**Base**: `html { font-size: 62.5%; }` (1rem = 10px)

```scss
// Spacing
padding: 1rem;      // 10px
margin: 2rem;       // 20px
gap: 0.8rem;        // 8px

// Font sizes
font-size: 1.4rem;  // 14px
font-size: 1.6rem;  // 16px
font-size: 2.4rem;  // 24px

// Borders
border-width: 0.1rem;  // 1px
border-radius: 0.4rem; // 4px
```

### When to Use Different Units

- **rem**: Spacing, font sizes, border widths, border radius
- **px**: Very small values (1px borders), fixed dimensions
- **%**: Widths, heights relative to parent
- **vh/vw**: Viewport-relative dimensions (rare)

---

## Color System

### Color Naming Convention

**Format**: `$<color-group>-<specific-name>`

**Examples**:
- `$blue-azure-radiance`
- `$grey-shark`
- `$green-eucalyptus`
- `$red-cinnabar`
- `$white-ghost`

### Color Usage

```scss
@use 'variables/colors' as *;

// Primary colors
color: $blue-azure-radiance;
background-color: $white;

// Semantic colors
border-color: $grey-ghost;
hover-color: $green-mountain-meadow;
error-color: $red-cinnabar;
```

### Color Functions

```scss
@use 'sass:color';

// Adjust lightness
background: color.adjust($blue-azure-radiance, $lightness: -10%);

// Adjust opacity
background: rgba($blue-eastern, 0.1);

// Mix colors
background: color.mix($blue-eastern, $white, 50%);
```

---

## Component Style Patterns

### Pattern 1: Basic Component

```scss
@use 'variables/colors' as *;
@use 'mixin' as *;

.my-component {
  padding: 1rem;
  background-color: $white;

  .header {
    font-size: 1.6rem;
    font-weight: bold;
    margin-bottom: 1rem;
  }

  .content {
    @include flex(center, space-between);
  }
}
```

### Pattern 2: Component with Host Styles

```scss
:host {
  display: block;
  width: 100%;
}

:host(.active) {
  background-color: $blue-eastern;
}

.my-component {
  // Component styles
}
```

### Pattern 3: Component with States

```scss
.my-component {
  padding: 1rem;
  background-color: $white;

  &.loading {
    opacity: 0.5;
    pointer-events: none;
  }

  &.error {
    border-color: $red-cinnabar;
  }

  &.success {
    border-color: $green-eucalyptus;
  }
}
```

---

## Utility Classes

### Common Utilities

```scss
// Flex utilities
.flex {
  display: flex;
}

.flex-center {
  @include flex(center, center);
}

.flex-between {
  @include flex(center, space-between);
}

// Spacing utilities
.mt-1 { margin-top: 1rem; }
.mt-2 { margin-top: 2rem; }
.mb-1 { margin-bottom: 1rem; }
.mb-2 { margin-bottom: 2rem; }

// Text utilities
.text-center { text-align: center; }
.text-right { text-align: right; }
.text-truncate {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

// Cursor utilities
.clickable {
  cursor: pointer;
}
```

---

## Testing SCSS

### Component Style Testing

```typescript
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { MyComponent } from './my.component';

describe('MyComponent Styles', () => {
  let fixture: ComponentFixture<MyComponent>;
  let element: HTMLElement;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [MyComponent],
    });

    fixture = TestBed.createComponent(MyComponent);
    element = fixture.nativeElement;
    fixture.detectChanges();
  });

  it('should have correct background color', () => {
    const computedStyle = window.getComputedStyle(element.querySelector('.my-class')!);
    expect(computedStyle.backgroundColor).toBe('rgb(255, 255, 255)');
  });
});
```

---

## Troubleshooting

### Issue: Styles not applying

**Solution**: Check import order, ensure variables/mixins are imported before use.

### Issue: Variable not found

**Solution**: Ensure using `@use 'variables/colors' as *;` and variable is exported.

### Issue: Mixin not found

**Solution**: Ensure `@use 'mixin' as *;` is imported before mixin usage.

### Issue: Styles bleeding to other components

**Solution**: Check ViewEncapsulation, avoid global selectors in component styles.

### Issue: Material styles not overriding

**Solution**: Ensure Material overrides are in `_material.scss`, use `!important` sparingly.

---

## Migration from Tailwind (If Needed)

**Note**: This project does **not** use Tailwind CSS. If migrating to Tailwind in the future:

1. **Keep SCSS for**:
   - Complex component styles
   - Material theme customization
   - Global styles

2. **Use Tailwind for**:
   - Utility classes
   - Responsive design
   - Spacing/sizing utilities

3. **Hybrid approach**:
   - Tailwind utilities in templates
   - SCSS for component-specific styles

---

**End of SCSS Styling Patterns Guide**

