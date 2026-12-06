---
name: tailwind-theme
description: Use before changing the site's colours, fonts, spacing or shared styles (buttons, form fields, long text), adding a style that several elements share, or styling something new with Tailwind CSS.
---

# Tailwind CSS v4 and the theme

The site uses Tailwind CSS v4, configured in CSS. There is no tailwind.config.js and none may be added. src/app.css is the whole configuration; it is compiled to assets/app.css on the server when a change is applied. Never write assets/app.css: it is overwritten on every change.

## What src/app.css holds

- `@import "tailwindcss" source("../");` -- leave it first. Classes are read from every file of the site.
- `@source not` lines for what is not markup: assets/ (the built stylesheet itself) and .ai/. Keep them.
- `@theme { … }` -- the design tokens. Every `--color-primary` becomes `bg-primary`, `text-primary`, `border-primary` and the rest; `--font-sans` sets the body font; `--font-display: …` would give `font-display`.
- `@layer components { … }`, once the site needs one -- the few shared classes (`.btn`, `.prose-content`), written with `@apply`.
- `[x-cloak]` -- hides Alpine's elements until Alpine starts. Keep it.

## Changing the look

- A new colour or font is a token in `@theme`, used through its utility. Never scatter raw values (`text-[#4f46e5]`, `style="color: …"`) through the pages.
- A site built from the pattern library uses its tokens (`bg-surface`, `text-heading`, `bg-primary`, `text-primary-strong`…). Re-colour it by changing those token values in `@theme`, never by replacing the classes in every page, and keep every token the pages use.
- Fonts are files of the site, under assets/fonts/, declared with `@font-face` in src/app.css (`font-display: swap`, woff2) and named in `--font-sans` or a new `--font-*` token. Do not link a font from another host unless the user asks for it, and then say which service it loads from.
- A style several elements share becomes a class under `@layer components` with `@apply`. One-off styling stays as utilities in the page.
- A variant of a component is a second class next to it (`.btn-outline`), not a copy of `.btn` with one change.

## v4 names to use

- Gradients: `bg-linear-to-b from-… to-…` (the v3 `bg-gradient-to-b` still works; write the new name in new markup).
- Shadows and corners went one step down from v3: `shadow-xs` is v3's `shadow-sm`, `shadow-sm` is v3's `shadow`; `rounded-xs` and `rounded-sm` likewise.
- `outline-hidden` hides an outline (`outline-none` now sets `outline-style: none`). `ring` is 1px wide (it was 3px); write `ring-3` for the old look.
- Opacity is a slash: `bg-black/50`, `text-primary/80`. `bg-opacity-*` and `text-opacity-*` no longer exist.
- `dark:` follows the visitor's system setting. Add dark styles only when the user asks for a dark mode, and then to the whole page, not one section.

## Never

- No `@plugin`, `@config`, or `@import` of anything but tailwindcss: the build has no packages, and the panel's design preview cannot load them.
- No second stylesheet, no `<style>` blocks in pages, no inline `style=""` for what a utility does.
- A class built from pieces in a script (`'bg-' + colour`) is never compiled: write every class out in full somewhere in the files.
