# Build tools and modules

Load when setting up or changing a JavaScript build: entry points, module
systems, bundlers, transpilers or minifiers. For new web apps the default is
Vite (see `vite.md` and RCT-005); use the bundler framework below to choose a
bundler directly. Each rule's "Why" is the reason to follow it; use it to judge
cases the rule does not spell out.

## Modules and entry points

- `BLD-001` DO give each application bundle (or each page of a multi-page app) one explicit entry file, configured in the bundler, so the module graph and output are predictable
  - Why: With one known entry per bundle, the bundler builds the same graph every time and it is clear which code ships in which bundle.
- `BLD-002` DON'T load third-party packages from raw, unbundled <script> links (e.g., CDN tags) in production applications built with a bundler; install them as dependencies and import them, avoiding global name collisions and request waterfalls (see PKG-009, WEB-175)
  - Why: Script-tag libraries share the global scope and load one after another, while imported dependencies are version-pinned in the lockfile, tree-shaken and split by the bundler.
- `BLD-003` DON'T mix module systems (e.g., require() inside an ES module) unless the build is configured for it; in ES modules, use import, which can also load CommonJS packages
  - Why: require() is not defined in ES modules, so mixed code fails at runtime or bundles unpredictably depending on the tool.

## Choosing a bundler

- `BLD-004` DO choose Webpack for large, complex enterprise applications that need non-JS asset transformation pipelines, legacy polyfills, and custom plugin control
  - Why: Webpack's loader and plugin system handles almost any asset and legacy requirement; it is slower and needs more configuration, which pays off only at that scale (webpack 5 is the current major version).
- `BLD-005` DO choose Rollup for authoring reusable open-source JavaScript/TypeScript libraries that need modular output formats (esm, cjs, umd) and tree-shaking of dead code
  - Why: Rollup produces clean, flat output in several formats from one source, which is what library consumers need; Vite 8's bundler, Rolldown, keeps Rollup's plugin API.
- `BLD-006` DO choose esbuild when build performance is critical during local development, or as an internal transpilation engine integrated within higher-level build tools
  - Why: esbuild is very fast but deliberately minimal, so it fits where speed matters more than plugins or legacy output (see BLD-010).
- `BLD-007` DO choose Parcel for fast, zero-configuration prototyping of medium-sized applications that contain mixed asset types (HTML, CSS, JS, images)
  - Why: Parcel works from an HTML entry with no configuration, which saves setup time on a prototype.
- `BLD-008` DO run Terser minification downstream when the absolute minimum production JS payload size matters more than raw build speed; it needs the terser package installed (and build.minify: 'terser' in Vite), and the default minifier is faster but produces slightly larger output
  - Why: Terser squeezes out the last bytes at the cost of much slower builds, so use it only where payload size is the priority.
- `BLD-009` DON'T rely on Browserify for modern application development unless maintaining legacy Node.js browser polyfill pipelines
  - Why: Browserify predates ES modules and modern tree-shaking, so new projects get larger bundles and fewer tools from it.
- `BLD-010` DON'T use esbuild when you need ES5 output or are bundling code that isn't valid modern JavaScript; esbuild can't lower ES6+ syntax to ES5, so use a transpiler such as SWC or Babel for that
  - Why: esbuild reports an error on syntax it can't transform for the target instead of producing working legacy output.
