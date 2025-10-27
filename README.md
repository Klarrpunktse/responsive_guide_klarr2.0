# Responsive Design - Strategy Guide

This document provides guidelines for responsive design in the project and ensures consistent use of flexible units, breakpoints, and high-resolution displays.

## Flexible Components

* Strive to create reusable components with responsive unit measurements in `rem`.
* When needed, `clamp()` can be used for additional flexibility between minimum and maximum sizes.
* **Flexbox**: For standard components and simpler layouts.
* **Grid**: Only for more complex layouts where flexbox is insufficient.

## Breakpoints

* The base design size is **1440×900 px**. This is a **desktop-first approach** - base size styles should be created according to the layout design before adding media queries for other screen sizes.
* Breakpoints are defined **visually**, where the design breaks naturally, not predetermined.
* **Principles**:
  1. **Always create 1-DPI queries before higher DPI queries** - Write all your breakpoints for normal screens FIRST, then add retina display adjustments AFTER (**this is usually a separate issue**).
  2. **Reuse existing breakpoints whenever possible** - Use the breakpoints defined in the mixins <-- **CHECK THE FILE FIRST!**. Only create new breakpoints if absolutely necessary.
  3. **If no existing breakpoint fits, create a new one and update this guide** - Add the new breakpoint to the `$breakpoints` map and document it here.
 
## The min-width vs max-width IMPORTANT!!!!
To clarify the usage of **min-width vs max-width**:

### When screen is BIGGER than:
```scss
@mixin mixinQuery($key) {
$size: map-get($breakpoints, $key);
  @media (min-width: $size) {  // <-- This says "when screen is BIGGER than..."
    @content;
  }
}
```

### When screen is SMALLER than:
```scss
@mixin mixinQuery($key) {
  $size: map-get($breakpoints, $key);
  @media (max-width: $size) {  // <-- This says "when screen is SMALLER than..."
    @content;
  }
}
```
Since we use desktop-first approach we need to **ALWAYS** use `(max-width: $size) {  // <-- This says "when screen is SMALLER than..."` when design får smaller size than 1440px x 900px.

### What are Mixins?

**Mixins** are reusable code blocks in SCSS that help you write cleaner, more maintainable styles. Instead of writing the same media query syntax repeatedly, 
you define it once in a mixin and reuse it throughout your code. This ensures consistency and makes updates easier. if you need to change a breakpoint, you only update it in one place.

**EXAMPLE - SAMPLE BREAKPOINT STRUCTURE** (NOTE: these values are examples only!):

```scss
// Breakpoint variables created as needed
$breakpoints: (
  xxs: 320px,
  xs: 480px,
  sm: 768px,
  md: 1024px,
  lg: 1280px,
  xl: 1920px
);

// Mixin that defines how breakpoints are created
// This mixin lets you write responsive styles without repeating media query syntax
// It looks up the breakpoint size from the map above and applies your styles at that screen size
// DESKTOP-FIRST: Uses max-width to style screens SMALLER than the breakpoint
@mixin mixinQuery($key) {
  $size: map-get($breakpoints, $key);

  @media (max-width: $size) {
    @content;
  }
}

// Example component using the mixin
.container {
  // Your base styling (1440×900 design)
  padding: 2rem;
  max-width: 1440px;

  // When screen is 1024px or SMALLER, apply these styles
  @include mixinQuery(md) {
    padding: 1.5rem;
  }
  
  // When screen is 768px or SMALLER, apply these styles
  @include mixinQuery(sm) {
    padding: 1rem;
  }
}
```

## High DPI (Retina Displays)
High DPI displays (like Mac Retina screens or high-end Windows laptops) render at 2x or 3x the pixel density of standard screens. This means the entire layout can look different - spacing, borders, and overall rendering may not match the design. It's important to test on actual high-DPI hardware and adjust styles as needed.
Queries for 2-DPI and 3-DPI are created after the standard (1-DPI) has been established, as follows:

### 2-DPI (Retina):
css@media (-webkit-min-device-pixel-ratio: 2), (min-resolution: 2dppx)

### 3-DPI (Super Retina):
css@media (-webkit-min-device-pixel-ratio: 3), (min-resolution: 3dppx)
**NOTE: High DPI displays (like Mac Retina or high-end Windows laptops) show different rendering.** 
Test on actual high-DPI hardware when possible. The tools listed below can simulate but aren't always 100% accurate.

**How to identify issues:** Visually inspect the design on a high-DPI screen and compare it to the original design. Look for inconsistencies in spacing, borders, shadows, or overall layout that don't match the intended design.

**Example usage:**
```scss
// Mixin for retina displays
@mixin retina($dppx: 2) {
  @media (-webkit-min-device-pixel-ratio: $dppx), (min-resolution: #{$dppx}dppx) {
    @content;
  }
}
```

## Image Handling

* Always use **Next.js Image component** (`next/image`) for images.
* Leverage built-in optimization, responsive loading, and automatic `srcset` generation.
* Ensure images remain pixel-sharp even on high-DPI displays.

### Example Next.js Image Usage:

```jsx
import Image from 'next/image';

// Basic usage
<Image 
  src="/path/to/image.jpg"
  alt="Descriptive alt text"
  width={800}
  height={600}
  quality={90}
 style={{ objectFit: "cover" }} // Ensures scaling
/>

// With priority loading (for above-the-fold images)
<Image 
  src="/hero-image.jpg"
  alt="Hero image"
  width={1440}
  height={600}
  priority
  quality={90}
 style={{ objectFit: "cover" }} // Ensures scaling
/>
```

## Testing Tools

* **Chrome DevTools** - For inspecting elements and comparing pixel sizes. (Primary development browser)
* **MultiGlancer** - Simple and convenient overview of different resolutions. (Recommended for most cases)
* **Responsively** - More features but slightly more complex and requires download.
* **Polypane** - Best and most reliable option with limited licenses (ask Helena about access).

### Testing Process

Test across different screen sizes using the tools above to ensure layouts work at all resolutions. Pay special attention to:
- How the layout appears at each breakpoint
- Transitions between breakpoints
- High-DPI display rendering (test on actual hardware when possible)

## Browser Support

**Primary Development**: Chrome

**Required Support**: Chrome, Firefox, Safari, and Edge (latest versions)

Test in all browsers before deployment to ensure consistent behavior across platforms.

## User Accessibility Settings (Prefers Queries)

These CSS media queries respect user preferences set in their operating system, improving accessibility for users with different needs.

### prefers-reduced-motion

Some users experience motion sickness or discomfort from animations and transitions. They can enable "Reduce Motion" in their OS settings. This query detects that preference:

```css
@media (prefers-reduced-motion: reduce) {
  /* Disable or significantly reduce animations */
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

### prefers-contrast

Some users need higher contrast to see content clearly. They can request increased contrast in their OS accessibility settings:

```css
@media (prefers-contrast: more) {
  /* Increase contrast for better visibility */
  .text {
    color: #000;
    background: #fff;
    border-color: #000;
  }
}
```

### prefers-color-scheme (Dark Mode)

Users can set their system to dark mode. This query detects and applies appropriate styling:

```css
@media (prefers-color-scheme: dark) {
  /* Dark mode styles */
  body {
    background: #1a1a1a;
    color: #ffffff;
  }
}
```

**Implementation**: All prefers queries should be implemented to respect user settings and improve accessibility.

## Additional Notes

* Mobile device designs are not yet available in Figma—this will be handled later.
* Keep styles reusable and consistent through mixins and variables.
* Always test your responsive implementations across multiple screen sizes and browsers.
