# marquee-content

A Web Component for decorative text tickers, logo strips, and continuous image rows.

[![npm](https://img.shields.io/npm/v/marquee-content.svg?colorB=brightgreen)](https://www.npmjs.com/package/marquee-content)
[![NPM Downloads](https://img.shields.io/npm/dm/marquee-content.svg?style=flat)](https://www.npmjs.com/package/marquee-content)

[Demo](https://codepen.io/nilmuse/pen/dygzqYm)

## Installation

```bash
npm install marquee-content
```

## Quick start

Import the package in your browser entry point to register the default tag and install its Shadow DOM styles:

```ts
import 'marquee-content';
```

```html
<marquee-content speed="120" direction="rtl">
  <span>News</span>
  <span>Promotions</span>
  <span>24/7 Delivery</span>
</marquee-content>
```

```css
marquee-content {
  --marquee-content-gap: 2rem;
  color: #151515;
  font: 600 2rem / 1.2 system-ui, sans-serif;
}
```

In the default `auto` mode, the row moves continuously using CSS animation. Layout updates automatically when source content, images, fonts, or sizes change.

## API

- `MarqueeContent` is the custom element class. Importing the main package automatically registers `<marquee-content>` in a browser.
- `defineMarqueeContent(tagName?, options?)` registers a tag if it is not already registered. The default name is `'marquee-content'`.
- `initMarqueeContents(options?)` accepts `tagName` and global style options and passes them to `defineMarqueeContent()`.
- `MarqueeContent.configureStyles(options)`, `setStylesheet(value)`, and `setStyleOverrides(value)` configure shared component styles. See Styling for the available options.
- `MARQUEE_CONTENT_TAG` is an exported constant containing the default tag name.

```ts
import { defineMarqueeContent, initMarqueeContents } from 'marquee-content';

// Register an additional custom tag. The default tag remains registered.
defineMarqueeContent('brand-ticker');

// Equivalent registration helper, with global style configuration:
initMarqueeContents({
  tagName: 'brand-ticker',
  styleOverrides: ':host { --marquee-content-gap: 2.5rem; }',
});
```

You only need a registration helper for an additional tag or global style setup.

### Options

The table lists the JavaScript input types in `MarqueeContentOptions`, whose fields are all optional. HTML attributes take string values.

| Option (HTML / JavaScript) | Type | Default | Description |
| --- | --- | --- | --- |
| `speed` | `number \| string \| null` | `90` | Base speed in px/s, clamped to `10`–`500`. Independent of container width. |
| `mode` | `'auto' \| 'scroll' \| null` | `'auto'` | `'auto'` for constant movement; `'scroll'` follows page scrolling, at constant speed on devices matching `(hover: none) and (pointer: coarse)` and with a speed boost on other devices. |
| `direction` | `'rtl' \| 'ltr' \| null` | `'rtl'` | Base direction: right to left or left to right. |
| `pause-on-hover` / `pauseOnHover` | `boolean \| string \| null` | `false` | Pauses movement while the pointer is over the host. Items remain decorative and inert. |

Boolean attributes and string values accept `true`, `1`, `yes`, or `on` for true, and `false`, `0`, `no`, or `off` for false (case-insensitive, ignoring surrounding whitespace). An empty value enables the option. Removing an attribute restores its default.

Pass `null` for an option in `update()` or assign `null` or `undefined` to a property to remove the corresponding attribute. Omitting an option from `update()` leaves it unchanged.

### Methods

```ts
import 'marquee-content';

const marquee = document.querySelector('marquee-content');

marquee?.update({
  mode: 'scroll',
  direction: 'ltr',
  speed: 120,
  pauseOnHover: true,
});

marquee?.refresh();
```

- `update(options)` applies options as attributes and updates the animation settings.
- `refresh()` schedules a new layout measurement. Use it when your application makes changes that require an explicit refresh.

## Scroll response

To make the marquee respond to page scrolling:

```html
<marquee-content speed="120" mode="scroll" direction="ltr">
  <span>New collection</span>
  <span>Made to move</span>
</marquee-content>
```

On devices that do not match `(hover: none) and (pointer: coarse)`, `scroll` tracks the window's vertical scroll position. The marquee follows the scroll direction, and its speed boost decays after scrolling stops. A custom scroll container is not currently configurable.

On touch devices matching `(hover: none) and (pointer: coarse)`, `scroll` follows the scroll direction at the configured constant speed, without acceleration or decay. The marquee keeps moving in the last direction after scrolling stops. The `direction` option determines the base direction, as on other devices. Direction changes preserve the current position and use a native CSS animation without a JavaScript frame loop. The component adjusts if the device's input capabilities change.

On devices matching the touch media query, the marquee does not reverse when the page bounces back after scrolling past an edge. A deliberate reverse gesture can change direction during rebound. Moving a finger or scrolling a nested container without moving the page does not change the marquee's direction.

While speed is changing on devices that do not match the touch media query, `scroll` updates the track's transform on animation frames. Once speed settles, it returns to the Web Animations API and stops the JavaScript frame loop.

## Vue 3 with Vite

Tell Vue's compiler to treat the tag as a custom element:

```ts
import { defineConfig } from 'vite';
import vue from '@vitejs/plugin-vue';

export default defineConfig({
  plugins: [
    vue({
      template: {
        compilerOptions: {
          isCustomElement: (tag) => tag === 'marquee-content',
        },
      },
    }),
  ],
});
```

Then render it in a component:

```vue
<script setup lang="ts">
import 'marquee-content';
</script>

<template>
  <marquee-content speed="120">
    <span>New collection</span>
    <span>Made to move</span>
  </marquee-content>
</template>
```

## Styling

The JavaScript bundle includes the base styles, which each component adopts into its Shadow DOM. No separate CSS import is required. For tools that need a separate stylesheet, the package also exports `marquee-content/marquee-content.css`.

### Inherited text styles and spacing

Set inherited properties such as `font` and `color` on the host. Use the CSS variable to set the gap between items:

```css
.announcements {
  --marquee-content-gap: 1.5rem;
  color: #4a245f;
  font: 700 1.75rem / 1.2 system-ui, sans-serif;
}
```

| CSS variable | Purpose |
| --- | --- |
| `--marquee-content-gap` | Spacing between items, including the loop boundary. Default: `2rem`. |
| `--marquee-content-distance` | Measured loop distance, written by the component at runtime. |
| `--marquee-content-duration` | Calculated loop duration, written by the component at runtime. |

Use `speed` to control movement. The distance and duration variables report calculated values; they are not configuration options.

### CSS parts and custom item tokens

Rendered items live in Shadow DOM. Use the exposed parts to style them:

| Part | Target |
| --- | --- |
| `item` | Every copied top-level source element. |
| `group` | Each repeated group of content. |
| `viewport` | The container that clips the moving row. |
| `track` | The animated container for the groups. |

The default stylesheet uses `will-change: transform` on repeated groups as a [Safari loop-flicker workaround](https://bugs.webkit.org/show_bug.cgi?id=269284); reduced motion clears this hint. Each group therefore creates a stacking context and a containing block for positioned descendants. Individual items do not receive this hint.

The component preserves source elements' existing `part` tokens alongside `item`, so you can style individual items:

```html
<marquee-content class="brands" aria-label="Featured brands">
  <img src="/logos/presto.svg" part="presto" alt="Presto" width="140" height="48">
  <img src="/logos/acme.svg" part="acme" alt="Acme" width="120" height="48">
</marquee-content>
```

```css
.brands {
  --marquee-content-gap: 3rem;
}

.brands::part(item) {
  width: auto;
  height: 3rem;
  object-fit: contain;
}

.brands::part(presto) {
  height: 2.5rem;
}
```

Provide image dimensions to reserve space while images load. For purely decorative images, use `alt=""`.

### Global runtime styles

Use `MarqueeContent.configureStyles()` to change styles for all existing and future instances:

```ts
import { MarqueeContent } from 'marquee-content';

MarqueeContent.configureStyles({
  styleOverrides: `
    :host { --marquee-content-gap: 1.25rem; }
    [part~="item"] { opacity: 0.85; }
  `,
});
```

| Style option | Type | Behavior |
| --- | --- | --- |
| `stylesheet` | `string \| CSSStyleSheet \| null` | Replaces the base stylesheet. `null` restores the bundled base stylesheet. |
| `styleOverrides` | `string \| CSSStyleSheet \| null` | Adds styles after the base stylesheet. `null` removes the overrides. |

Use host styles and `::part()` for individual instances. The runtime configuration applies globally.

## Supported content

Use the component for decorative text and images. The rendered row contains copies of the supplied content. These copies are hidden from assistive technology and inert. Keep links, buttons, forms, and other interactive controls outside the moving row.

Apply text styles to the host and item styles through the exposed CSS parts. The component copies markup, including custom `part` tokens. Do not rely on event listeners, application state, or document-level class selectors to style or interact with the rendered copies.

## Accessibility and motion

- Only the source content is available to assistive technology; repeated visual copies are `aria-hidden` and inert.
- Use meaningful image `alt` text for informative logos and an empty `alt` for decorative images.
- With `prefers-reduced-motion: reduce`, the component displays a single static set of items that wraps so all items are visible without animation. CSS parts continue to apply.
- Movement pauses outside the viewport, on focus within the component, and on hover when `pause-on-hover` is enabled.

## Server-rendered applications

You can import the module even when browser globals are unavailable. Custom element registration and construction require a browser. Render the declarative tag in server-generated HTML and make sure the package also runs in your browser entry point, where it builds the animated Shadow DOM track.

## Browser support

The component uses Custom Elements, Shadow DOM, constructable/adopted stylesheets, ResizeObserver, IntersectionObserver, and `inert`. The `scroll` mode also uses the Web Animations API. Use a browser that supports these APIs. The package does not include fallbacks for older browsers.

Safari can [throttle animation-frame callbacks in cross-origin iframes until user interaction](https://bugs.webkit.org/show_bug.cgi?id=213344); a swipe may not release the limit. [CodePen Full Page uses an iframe](https://blog.codepen.io/documentation/full-page-view/), so compare `scroll` performance in Debug View or a standalone page with `<meta name="viewport" content="width=device-width, initial-scale=1">`.

## License

[MIT](./LICENSE)
