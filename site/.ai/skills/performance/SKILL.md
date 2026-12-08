---
name: performance
description: Use before adding images, fonts, video, scripts or anything else a page loads, when the user says the site is slow, and when reviewing pages you wrote for speed.
---

# Performance

A static site should be fast by default: the server only hands out files. What makes one slow is what the pages load.

## Images

- Pictures live under assets/images/. Stock photos come from find_stock_photo already sized for the web; never add an image file you have not been given.
- Every `<img>` has `alt`, `width` and `height` (the file's own proportions, so the page does not jump while it loads), and `loading="lazy" decoding="async"` unless it is in the first screen. The first screen's main picture loads eagerly; give it `fetchpriority="high"`.
- Size an image with classes (`w-full h-auto`, `object-cover` in a fixed box), never by stretching a small file.
- Images are cached by visitors' browsers for a year. Replacing a picture under the same file name leaves returning visitors with the old one: give the new picture a new name and change the pages that show it. The stylesheet, scripts and pages are not cached that way.
- Icons are inline SVG with `aria-hidden="true"` (or a `<title>` when the icon is the only label), not an icon font and not an image request each.

## Fonts

- At most two families, and only the weights the pages use, as woff2 files under assets/fonts/ (see the tailwind-theme skill). Each `@font-face` has `font-display: swap`.

## Scripts

- Behaviour is Alpine.js, which every page already loads with `defer`. A few lines of `x-data` do menus, tabs, accordions, sliders and filters; no library for what Alpine does.
- No script from another host unless the user names it (analytics, a booking widget), and then exactly that one, with `async` or `defer`, and say what it loads.

## Video and maps

- A video is never a background file of many megabytes. Embed the hosted video the user names; the same for a map. Either loads only when the visitor asks for it: a placeholder with a button, as in the animations skill ("Maps and videos load when asked for").
