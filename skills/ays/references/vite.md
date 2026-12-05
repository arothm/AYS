# Vite

Load only when the project uses Vite (vite.config.js or vite.config.ts, or vite
in package.json). Each rule's "Why" is the reason to follow it; use it to judge
cases the rule does not spell out.

## Project setup

- `VIT-001` DO place index.html directly at the project root (<root>), treating it as source code and the root of the application module graph
  - Why: Vite starts from index.html, follows its script and style tags, and rewrites their URLs, so it has to sit at the root Vite serves.
- `VIT-002` DO use the .module.css extension (CSS Modules) when a component needs isolated styles; Vite gives each class a locally scoped, hashed name
  - Why: Hashed class names cannot collide with other components' styles, so the component's CSS affects only that component.
- `VIT-003` DON'T use %PUBLIC_URL% (a create-react-app placeholder) in Vite's index.html; reference files in public/ with root-absolute paths such as /favicon.svg, and Vite rewrites them for the configured base
  - Why: Vite leaves %PUBLIC_URL% in place (its %NAME% syntax only inserts env variables), so the link breaks.
- `VIT-004` DON'T use production builds (vite build, or build --watch) as the development loop; use Vite's dev server (npm run dev), which serves native ES modules on demand
  - Why: The dev server transforms only the files the browser requests and updates them instantly, while a full production build on each change is slow.

## Configuration and environment variables

- `VIT-005` DO remember that only variables with the VITE_ prefix (or a custom envPrefix) reach client code, and every one of them is public; keep secrets unprefixed and on the server, never set envPrefix to an empty string, and never pass server keys into the client build through define (see WEB-258)
  - Why: Vite inlines exposed variables into the JavaScript it ships, where anyone can read them; the prefix only decides what is exposed, it does not protect it.
- `VIT-006` DO wrap the vite.config.js configuration in defineConfig() to get editor auto-completion and type checking
  - Why: defineConfig adds no runtime behavior, but it types the config so mistakes show in the editor instead of at build time.
- `VIT-007` DON'T use process.env in client-side Vite code; read variables from import.meta.env
  - Why: Vite doesn't define process.env in the browser, so the code fails or reads undefined; server-side code keeps process.env (see BUN-012).

## Building and deploying

- `VIT-008` DO verify that base in vite.config.js matches the deployment path (e.g., '/repository-name/' for a GitHub Pages project site)
  - Why: Vite writes every asset URL from base, so a wrong base makes every script, style and image 404 on the deployed site.
- `VIT-009` DO run npm run build and then npm run preview (vite preview) before deploying, and check the network log for 404s and other failed requests (see WEB-005); vite preview is for local checks, not a production server
  - Why: The dev server hides build-only problems such as a wrong base or missing assets; preview serves the real build output, so they show up before users see them.
- `VIT-010` DO reference images and media with ES module imports, or with root-absolute paths to files in public/, so they still resolve after the build and under base
  - Why: Imported assets get hashed URLs Vite rewrites, and public/ files keep fixed paths; other paths break once the build moves files or the site runs under a sub-path.
- `VIT-011` DO set the VITE_ variables a production build needs in the CI or host build environment; Vite inlines them at build time, so setting them only at runtime has no effect
  - Why: A variable missing during the build becomes undefined in the shipped code, and changing it on the server later doesn't change the built files.
- `VIT-012` DO point the GitHub Actions deploy step (e.g., upload-pages-artifact) at ./dist, or at build.outDir if you changed it
  - Why: Only the build output is the site; uploading the wrong folder deploys source files or an empty page.
- `VIT-013` DON'T put server-side Node code or .env files in public/ or in the build output deployed to a static host such as GitHub Pages or Cloudflare Pages
  - Why: Static hosts only serve files, so server code never runs there, and its source and any secrets become public.
