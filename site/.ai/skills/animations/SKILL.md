---
name: animations
description: Use before adding or changing any motion -- hover effects, sections that appear as the page scrolls, numbers that count up, a moving row of logos, transitions between pages, menus and panels that slide or fade -- and when the user asks for a livelier or more animated site.
---

# Animations

Motion should make a page feel finished, never slower. Every animation here runs in the browser's compositor or in CSS the browser schedules itself, respects visitors who ask for less motion, and leaves the page whole when it does not run.

## The rules every animation follows

- **Animate only `transform` and `opacity`.** They are drawn without laying the page out again. Never animate `width`, `height`, `top`, `left`, `margin`, `padding` or `font-size`, nor `box-shadow` or `filter` on anything large. See "Smooth in every browser" for what makes even `transform` expensive.
- **Behind `motion-safe:`** -- every animation and transition class (`motion-safe:transition-transform`, `motion-safe:animate-marquee`), and every CSS animation inside `@media (prefers-reduced-motion: no-preference)`. A visitor who turned motion off sees the page at rest. Colour changes on hover may stay without it.
- **Visible without it.** The resting state is the finished page: nothing starts at `opacity-0` waiting for a script or a scroll. A browser that cannot run the animation, a search engine and a visitor with scripts off all see every word.
- **The first screen does not animate in.** The opening headline and picture are what the visitor waits for and what the page's speed is measured by; fading them in makes the site measurably slower. Animate what comes after them.
- **Short.** Hover and press: 150-200 ms (`duration-150`, `duration-200`). Opening a menu or panel: 200-300 ms. Nothing that blocks reading lasts longer.
- **Name what moves:** `transition-transform`, `transition-opacity`, `transition-colors`, never `transition-all`, which also animates every layout property that changes.
- **CSS first, Motion only for what CSS cannot do.** CSS and the Alpine.js the pages already load do everything under Recipes. The site also carries Motion (assets/motion.min.js, 27 KB), for the few effects in "Complex animations" below -- never for a hover, a reveal, a marquee or a page transition. No other library: no GSAP, AOS, Animate.css, Lottie, anime.js or a scroll library. No `scroll` event listeners and no `will-change` -- the browser promotes what it animates.
- **At most one thing moving on its own** per page -- a marquee, or a few lines travelling across a hero -- counting every loop: a drifting background, a pulse and a travelling line are three. A marquee stops on hover.

## The stylesheet part

Scroll reveals and page transitions need a few lines in src/app.css. Add them once, after the theme (after the pattern library's theme and any `@theme` of your own), and only when the site does not have them yet:

```css
/* Motion: see the animations skill. */
@keyframes reveal {
    from {
        opacity: 0;
        transform: translateY(1.5rem);
    }
}

@utility reveal {
    @media (prefers-reduced-motion: no-preference) {
        @supports (animation-timeline: view()) {
            animation: reveal linear both;
            animation-timeline: view();
            animation-range: entry 0% cover 30%;
        }
    }
}

@media (prefers-reduced-motion: no-preference) {
    @view-transition {
        navigation: auto;
    }
}
```

## Smooth in every browser

Measured in December 2026 in Chrome 158, Firefox 161 and Safari 26: Safari kept every effect below smooth, Chrome paid for some, and Firefox paid for the most and the most heavily. Build for Firefox: a page that is smooth there is smooth everywhere.

Every browser can move a finished picture of an element -- its `transform` and `opacity` -- without drawing it again. What lags is anything that makes the browser draw again on every frame: a keyframe that changes another property, an effect laid over or under the moving part, or a moving part so large it is not kept as one picture. Each costs a millisecond or two a frame, so it hides on a fast laptop and shows on a high-resolution screen or a cheaper machine.

### Move elements, not paint

- **A keyframe changes only `transform` and `opacity`.** Anything else is painted again on every frame in Chrome and Firefox alike. The two that look harmless and are not:
  - A shimmer across a headline (`background-position` moving behind `bg-clip-text`) repainted the text every frame: 35 times the work in Firefox and nearly 5 times in Chrome of an element that moves. A gradient headline stays still.
  - A border that turns, made by animating a registered `@property` angle inside a `conic-gradient`, is the costliest of all: Firefox drew a hundredth of the frames. Turn an element instead: the gradient is a square behind the card that rotates, and the card covers all but a hairline of it:

    ```html
    <div class="relative overflow-hidden rounded-xl p-px">
        <div class="absolute top-1/2 left-1/2 aspect-square w-[150%] -translate-x-1/2 -translate-y-1/2" aria-hidden="true">
            <div class="size-full bg-conic/srgb from-primary via-transparent via-30% to-primary motion-safe:animate-[spin_4s_linear_infinite]"></div>
        </div>
        <div class="relative rounded-xl bg-surface p-10">…</div>
    </div>
    ```

  Colours, `filter`, `box-shadow`, `clip-path` and sizes are painted again the same way.
- **What turns is small.** Never rotate a large box to carry something round, such as a ring with a planet on it. Firefox draws a large rotating element again on every frame: a hero with six rotating orbit rings ran at 2 fps there while Chrome was smooth. Draw the ring still, and rotate a zero-size arm at its centre that holds the moving dot out at the radius:

  ```html
  <div class="absolute top-1/2 left-1/2 size-96 -translate-x-1/2 -translate-y-1/2 rounded-full border border-border"></div>
  <div class="absolute top-1/2 left-1/2 size-0 -rotate-60 animate-orbit [--orbit-duration:38s]">
      <span class="absolute -top-48 left-0 size-3 -translate-x-1/2 -translate-y-1/2 rounded-full bg-warning"></span>
  </div>
  ```

  The arm's `-top-*` is half the ring's `size-*`, and a `rotate-*` on the arm sets where the dot starts. A small thing turning on its own centre (a spinner, the square above) is fine.
- **Animate HTML elements, not shapes inside an SVG.** The browser cannot hand the animation of a `circle` or `path` to the graphics card, so the whole picture is drawn again every frame. Animate the `svg` element itself, or lay the moving part over it as an HTML element. A line that draws itself once (Motion, below) is fine; one that loops is not.
- **Never move or scale anything blurred.** A `blur-*` element that animates is blurred again every frame; a large one (a glow behind the page) costs more than the rest of the page together. A still blurred glow is fine. For a glow that moves, or a glow on a page that already has motion, draw it as a gradient instead: it looks the same and costs nothing.

  ```html
  <div class="absolute -top-40 -left-32 size-160 rounded-full bg-radial/srgb from-primary from-15% to-transparent to-70% opacity-40" aria-hidden="true"></div>
  ```

- **Gradients that move are blended in sRGB.** Tailwind blends gradients in `oklab` by default, and Firefox redraws an `oklab` gradient on every frame when it moves or sits in a rotated or animated container: a hero with five such lines ran at 2 fps in Firefox and 50 with `/srgb`, while Chrome was smooth either way. On anything that animates, and on everything inside a rotated or animated container, write the interpolation: `bg-linear-to-r/srgb`, `bg-radial/srgb`, `bg-conic/srgb`. Between a colour and transparent the two look the same.

### Nothing over or under a moving part that has to be drawn again

- **No CSS mask over moving things.** `mask-*` on an element whose children animate is applied again on every frame: a marquee under `mask-x-from-85%` drew a twenty-eighth of the frames in Firefox. Fade the ends of a moving row with two still strips in the section's background colour laid over them, and fade a still picture with a mask inside its SVG (a `<mask>` with a `radialGradient`, drawn once):

  ```html
  <div class="relative overflow-hidden">
      …the moving row…
      <div class="pointer-events-none absolute inset-y-0 left-0 w-1/6 bg-linear-to-r/srgb from-background to-transparent" aria-hidden="true"></div>
      <div class="pointer-events-none absolute inset-y-0 right-0 w-1/6 bg-linear-to-l/srgb from-background to-transparent" aria-hidden="true"></div>
  </div>
  ```

  Use the colour the row sits on: `from-surface-muted` in a `bg-surface-muted` section.
- **Patterns under motion are images.** A starfield, dot grid or texture drawn with many small CSS gradients is drawn again in Firefox on every frame something moves over it. Under anything that moves, draw each repeated dot as a small SVG tile instead (a data URI with the same size, position and fade). It looks the same and is drawn once. `will-change` on the pattern does not help.

  ```css
  @utility stars {
      background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='240' height='260'%3E%3CradialGradient id='s'%3E%3Cstop offset='0' stop-color='%23fff'/%3E%3Cstop offset='1' stop-color='%23fff' stop-opacity='0'/%3E%3C/radialGradient%3E%3Cellipse cx='20' cy='30' rx='1.5' ry='1.5' fill='url(%23s)'/%3E%3C/svg%3E");
      background-size: 240px 260px;
  }
  ```

- **Nothing moves behind glass.** An element that sits over a moving effect gets an opaque surface instead of glass. Under the glass preset `bg-surface` and `bg-background` are themselves see-through, so use `bg-heading-foreground/80` there.

### Scrolling

- **Glass only where detail passes behind it.** A panel with `backdrop-blur-*` blurs what is behind it again on every frame that changes, and scrolling changes it on every frame: a blurred sticky header alone halved what Chrome could draw while scrolling, and a page of frosted cards over a fixed background lags. Over the soft colour fields of the glass preset the blur shows nothing (a blurred smooth gradient is the same gradient), so cards there get the see-through surface without `backdrop-blur`. Keep the blur for a few small things over real detail, such as a header over text and pictures.
- **Decoration scrolls with the page.** No `fixed` full-screen layer of glows or patterns, and no `bg-fixed`: the browser composites a fixed layer the size of the screen again on every scroll frame. Put the decoration `absolute inset-0 -z-10` in the page's outer `relative` wrapper and spread it down the page (a glow at the top, one a third down, one two thirds down, one at the bottom).
- **A few reveals per page.** Each `reveal` is worked out again on every scroll frame, in all three browsers now: eighteen cost Chrome two fifths of its scroll headroom. Put it on a section's heading, a row of cards or a picture, not on every paragraph. A scene tied to the scroll costs the same with CSS `animation-timeline: view()` as with Motion's `scroll()`.
- **Maps and videos load when asked for.** An embedded map or video runs its own scripts and animations as the visitor scrolls past, `loading="lazy"` or not. Show a placeholder with a button that loads it, and keep a plain link to the map or video beside it for visitors without scripts:

  ```html
  <div class="relative aspect-4/3 overflow-hidden rounded-lg border border-border bg-surface" x-data="{ shown: false }">
      <template x-if="shown">
          <iframe class="absolute inset-0 size-full" src="https://www.openstreetmap.org/export/embed.html?…" title="Map: Budapest Congress Center"></iframe>
      </template>
      <div x-show="! shown" class="absolute inset-0 grid place-items-center p-6 text-center">
          <div>
              <p class="font-heading text-lg font-bold text-heading">Budapest Congress Center</p>
              <p class="mt-1 text-sm text-muted">Jagelló út 1–3, 1123 Budapest</p>
              <button type="button" @click="shown = true" class="mt-6 rounded-md border border-border px-4 py-2 text-sm font-semibold text-heading hover:bg-surface-muted focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-primary-strong">Show the map</button>
              <p class="mt-3 text-xs text-muted">The map is loaded from OpenStreetMap.</p>
          </div>
      </div>
  </div>
  ```

### Loops

- **A loop stops when it is off screen.** Wrap a looping effect so it pauses while its section is out of view:

  ```html
  <div aria-hidden="true" x-data="{ shown: true }" x-init="new IntersectionObserver(([entry]) => shown = entry.isIntersecting).observe($el)" :class="{ 'animations-paused': ! shown }">…</div>
  ```

  ```css
  /* More specific than the animate-* utilities, whose animation shorthand resets the play state. */
  @utility animations-paused {
      & [class*="animate-"] {
          animation-play-state: paused;
      }
  }
  ```

- **Infinite loops are for one effect**, see the rule above. Fold a second idea into the still design (a static ring instead of a pulse, a glow instead of a drift).
- **No canvas for a few moving shapes.** CSS `transform` and `opacity` animations run on the graphics card; a canvas is redrawn by script on the main thread every frame, and it is no cheaper under a mask or glass. Canvas pays only for hundreds of moving things, which a site does not need.

### What each browser can do

| | Chrome | Safari | Firefox |
| --- | --- | --- | --- |
| Scroll reveals (`animation-timeline: view()`) | yes | yes | yes |
| Transitions between pages (`@view-transition`) | yes | yes | no: the next page simply loads |
| Entry animations (`@starting-style`, `transition-behavior: allow-discrete`) | yes | yes | yes |
| Animating to `height: auto` (`interpolate-size`) | yes | no | no |

Everything here is written so that a browser without the feature shows the finished page. Do not rely on `interpolate-size`: open and close with `x-collapse` instead.

## Recipes

**Hover and press** -- on cards, buttons and links that lead somewhere:

```html
<a href="services.html" class="group block rounded-lg bg-surface p-6 shadow-sm motion-safe:transition-transform motion-safe:duration-200 motion-safe:hover:-translate-y-1">
    <h3 class="text-heading">Repairs</h3>
    <svg class="size-5 motion-safe:transition-transform motion-safe:group-hover:translate-x-1" aria-hidden="true">…</svg>
</a>
```

A button may press in with `motion-safe:active:scale-95`. Keep the shadow as it is rather than animating it.

**Sections that appear as the page scrolls** -- put `reveal` on the section's heading, a card or a picture below the first screen:

```html
<div class="grid gap-6 sm:grid-cols-3">
    <article class="reveal …">…</article>
    <article class="reveal …">…</article>
    <article class="reveal …">…</article>
</div>
```

It is tied to the scroll position by the browser, so it costs no script and never runs late. Browsers without scroll-driven animations show the content at rest, which is the finished page. Do not add delays to stagger items: items further down the page already appear later. Use it on a few things per page, not on every paragraph.

**Numbers that count up** -- for a few figures in a stats section, only below the first screen. The real number is in the page, so it is what search engines and visitors without scripts see; the counting runs once, when the number comes into view, and not at all for a visitor who asked for less motion:

```html
<p class="text-4xl font-bold text-heading">
    <span class="sr-only">1,200</span>
    <span aria-hidden="true" class="inline-block min-w-[5ch] tabular-nums"
        x-data="{ target: 1200, shown: 1200 }"
        x-init="if (matchMedia('(prefers-reduced-motion: reduce)').matches) return;
            new IntersectionObserver(([entry], observer) => {
                if (! entry.isIntersecting) return;
                observer.disconnect();
                const start = performance.now();
                const step = (now) => {
                    const progress = Math.min((now - start) / 1200, 1);
                    shown = Math.round(target * (1 - (1 - progress) ** 3));
                    if (progress < 1) requestAnimationFrame(step);
                };
                shown = 0;
                requestAnimationFrame(step);
            }).observe($el)"
        x-text="shown.toLocaleString('en')">1,200</span>
</p>
```

`min-w-[…ch]` with `tabular-nums` keeps the line from jumping as the digits change: give it as many `ch` as the final number has characters. Use the page's language for `toLocaleString`.

**A moving row of logos or words** -- use the pattern library's marquee item, which runs on `motion-safe:animate-marquee`. Keep its pause on hover and its two copies; do not build another.

**Menus, dropdowns, panels** -- Alpine's `x-transition` animates opacity and scale, which is fine; keep the library item's own transition. `x-collapse` animates height, so use it only for small things such as an accordion answer.

**Between pages** -- the `@view-transition` rule above makes the browser cross-fade from one page of the site to the next, with no script, in Chrome and Safari; Firefox simply loads the next page. To let one element glide between two pages (the logo, a product picture on its list and its own page), give it the same `[view-transition-name:product-3]` on both pages; each name is used once per page.

## Complex animations with Motion

Only when the user asks for something the recipes above cannot do: a sequence where several elements enter one after another as one choreographed piece, a scene that moves with the scroll position, a line or shape that draws itself, a spring that settles. Motion runs its animations through the browser's own animation engine, so `transform` and `opacity` stay off the main thread like CSS.

Load it only on the pages that use it, after Alpine in that page's `<head>`, and write the page's own code at the end of its `<body>`:

```html
<script src="assets/motion.min.js" defer></script>
```

```html
<script>
    document.addEventListener('DOMContentLoaded', () => {
        if (matchMedia('(prefers-reduced-motion: reduce)').matches) {
            return;
        }

        const { animate, animateSequence, stagger, inView, scroll } = Motion;

        // A sequence that plays once as the section comes into view. Its
        // elements are hidden by this same script, and only while they are
        // still below the screen: without the script they simply show.
        const process = document.querySelector('#process');
        const steps = process.querySelectorAll('[data-step]');

        if (process.getBoundingClientRect().top > innerHeight) {
            animate(steps, { opacity: 0, transform: 'translateY(1rem)' }, { duration: 0 });

            inView(process, () => {
                animateSequence([
                    [steps, { opacity: 1, transform: 'none' }, { duration: 0.4, delay: stagger(0.08) }],
                    [process.querySelector('[data-line]'), { transform: ['scaleX(0)', 'scaleX(1)'] }, { duration: 0.6, at: '-0.2' }],
                ]);
            }, { amount: 0.3 });
        }

        // A picture that drifts a little as its section scrolls past.
        const showcase = document.querySelector('#showcase');

        scroll(animate(showcase.querySelector('img'), { transform: ['translateY(2rem)', 'translateY(-2rem)'] }), { target: showcase });
    });
</script>
```

- Motion exposes `animate`, `animateSequence`, `stagger`, `inView`, `scroll` and `spring` on `window.Motion`; nothing else of Motion is bundled.
- The same rules hold: `transform` and `opacity` only, nothing on the first screen, the page whole when the script does not run, and nothing at all for reduced motion.
- `inView` and `scroll` replace scroll listeners: never measure the page on scroll yourself.
- Pick elements with `data-*` attributes or ids you add for it, not with the page's utility classes, which change when the design does.
- One choreographed piece per page is plenty.

## Never

- No animation on the first screen's headline, lead or main picture.
- No content hidden until a script or a scroll shows it.
- No background video, animated GIF or autoplaying slider for decoration.
- No animated blurred glow, nothing moving behind a `backdrop-blur` panel, no `backdrop-blur` on every card, no CSS mask over moving parts, no looping animation on shapes inside an SVG, no fixed full-screen decoration, no `oklab` gradient on anything that moves, no keyframes on `background-position` or a gradient's `@property`, no large box rotated to carry something round, no CSS gradient pattern under moving things, and no map or video that loads before it is asked for.
- No parallax, scroll-jacking or smooth-scroll script. `scroll-smooth` on `<html>` (behind `motion-safe:`) is the most a site needs.
- Nothing that flashes more than three times a second.
