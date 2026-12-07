# static-simply

The starter a static site built with AI on upsimply begins from: one HTML page,
Tailwind CSS and Alpine.js.

- `site/` is the site. It is copied into the site's document root as the first
  commit of the site's own version history, and the AI builder edits it from
  there. Nothing outside `site/` reaches a site.
- `site/src/app.css` is the Tailwind entry point. The server compiles it to
  `site/assets/app.css` with the Tailwind CLI after every change, so that file
  is never committed or edited by hand.
- `site/.ai/skills/` are the AI builder's skills for a static site: one
  directory each with a `SKILL.md` (front matter `name` and `description`,
  then the instructions). The builder loads one when a task needs it and
  cannot change them; the server never serves a dotfile, and `src/app.css`
  keeps them out of the stylesheet's sources.
- `site/assets/alpine.min.js` is Alpine.js 3.17.5, vendored so the site loads
  no script from another host.
- `site/assets/motion.min.js` is Motion 15.0.1, trimmed to what the animations skill uses
  (see Rebuilding Motion). Pages load it only where they need it.
- `VERSION` is the release's version.

## Working on it locally

```sh
npx @tailwindcss/cli@4.3.5 -i site/src/app.css -o site/assets/app.css --watch
```

## Rebuilding Motion

`site/assets/motion.min.js` is not Motion's own `dist/motion.js` (200 KB, 70 KB gzipped) but a
bundle of only what the animations skill uses: `animate` and
`animateSequence` from `motion/mini`, which run on the browser's Web
Animations engine, plus `stagger`, `inView`, `scroll` and `spring`, as one
minified script that sets `window.Motion` (27 KB, 11 KB gzipped). The skill
names exactly these functions: when the bundle changes, change the skill with
it, here and in the other starter, which carries the same file.

To upgrade, in an empty directory:

```sh
npm init -y && npm install motion@<version> esbuild
cat > entry.js <<'JS'
export { animate, animateSequence } from "motion/mini";
export { stagger, inView, scroll, spring } from "motion";
JS
npx esbuild entry.js --bundle --minify --format=iife --global-name=Motion --target=es2020 \
  --banner:js="/*! Motion <version> (animate, animateSequence, stagger, inView, scroll, spring) | https://motion.dev | Copyright (c) 2024 Motion B.V. | MIT License */" \
  --outfile=motion.min.js
```

Keep the banner: Motion is MIT licensed, and the notice has to travel with the
file. Check that `Motion.animate` still creates native animations
(`document.getAnimations()`) before releasing.

## Releasing

1. Bump `VERSION` and commit.
2. `git tag v1.2.3 && git push origin v1.2.3`

The Release workflow builds the stylesheet once as a check, packages the
repository as `static-simply-v1.2.3.tar.gz` with its SHA-256 and a build
provenance attestation, and publishes the release. The panel gives new sites
the newest release as soon as it is published.
