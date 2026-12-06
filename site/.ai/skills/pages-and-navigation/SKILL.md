---
name: pages-and-navigation
description: Use before adding, renaming, moving or removing a page, adding a 404 page, linking between pages, or changing the navigation, header or footer.
---

# Pages and navigation

## Where a page lives

- A page is one HTML file, and its path is its address: index.html is /, about.html is /about.html. File names are lowercase and hyphenated.
- Keep pages beside index.html, not in folders: every page loads `assets/app.css` and `assets/alpine.min.js` by a relative path, and a page in a folder would need `../` in front of each one.
- Every page is a whole document. Copy the `<head>` of index.html (charset, viewport, the stylesheet, Alpine with `defer`) and change its `<title>` ("About · Business name") and its `<meta name="description">`, the search-result snippet; write both for every page. Keep `<html lang>` the page's language.
- 404.html, when the site has one, is what the server shows for an address that does not exist. It is a whole page like the others, with the header and footer and a link home.

## There are no includes

The header, the navigation and the footer are written out in every page; nothing on the server puts them together. So:

- A change to the header, the navigation or the footer is made in every page, in the same proposal. Call list_files, read each page, and give each one the same edit.
- A new page starts as a copy of an existing page's header and footer, exactly as they are now, with only its `<main>` new.
- The navigation is written twice in the header: once for wide screens and once in the mobile menu. A page added to or removed from it changes both lists, in the same order, on every page.

## Links

- Between pages, link by relative path: `href="about.html"`, and `href="./"` for the home page. Never the full https:// address: the panel's preview keeps the user inside the proposal only for links to the site itself, and a site that moves to its own domain keeps working.
- A section on the same page is `href="#services"`; the same section from another page is `href="./#services"`. Ids are unique on a page.
- Mark the current page in the navigation with `aria-current="page"` and the style the other links use for it.

## Removing or renaming a page

Delete or rename its file, take its links out of the navigation and out of every page that links to it (read them all), and tell the user that the old address now answers 404 -- worth knowing if it was shared or is in search results.
