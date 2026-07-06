# Eden Blog

An [Astro](https://astro.build) site.

## Project Structure

```text
/
├── public/
├── src/
│   └── pages/
└── astro.config.mjs
```

Astro looks for `.astro` or `.md` files in `src/pages/`. Each file is exposed as a route based on its file name. Static assets (images, fonts, etc.) go in `public/`.

## Getting Started

Requires Node.js `>=22.12.0`.

```sh
npm install
npm run dev
```

The dev server starts at `localhost:4321`.

## Commands

| Command           | Action                                           |
| :----------------- | :----------------------------------------------- |
| `npm install`       | Installs dependencies                            |
| `npm run dev`       | Starts local dev server at `localhost:4321`      |
| `npm run build`     | Builds the production site to `./dist/`          |
| `npm run preview`   | Previews the build locally, before deploying     |
| `npm run astro ...` | Runs CLI commands like `astro add`, `astro check` |

This project currently builds to static output (no SSR adapter configured), so `npm run build` produces plain HTML/CSS/JS in `dist/` that can be served by any static file host.

## Self-Hosting on Coolify

Coolify has two similarly-named options — pick the right one:

- **"Static" build pack**: only serves already-built files with nginx. It never runs `npm install`/`npm run build`, so it won't work here.
- **Nixpacks build pack + "Is it a static site?" toggle**: Nixpacks detects `package.json`, runs the install/build steps itself, then serves the output with nginx. This is the one to use.

Steps:

1. In Coolify, click **+ New Resource → Application**.
2. Choose your Git source (public or private repo) and select the `main` branch.
3. For **Build Pack**, choose **Nixpacks**.
4. Enable **"Is it a static site?"** — this reveals a **Publish Directory** field and sets the port to `80` automatically.
5. Confirm/set:
   | Setting | Value |
   | :-- | :-- |
   | Base Directory | `/` |
   | Publish Directory | `dist` |

   Nixpacks auto-detects the Install (`npm install`) and Build (`npm run build`) commands from `package.json` — those fields come pre-filled; you only need to touch them if you want to override the defaults.
6. Under the app's **Environment Variables**, add any `.env` values the site needs at build time (none required by default).
7. Set your domain under **Domains** and enable **Force HTTPS**.
8. Click **Deploy**.

Coolify rebuilds automatically on every push to `main` if you enable the webhook/auto-deploy option on the resource.

> If you later add server-side rendering (e.g. via `@astrojs/node`), switch the Coolify build pack to **Nixpacks** or a **Dockerfile**, set the start command to `node ./dist/server/entry.mjs`, and expose the port Astro listens on (set `HOST=0.0.0.0` and `PORT` as needed).

## Learn More

- [Astro Documentation](https://docs.astro.build)
- [Coolify Documentation](https://coolify.io/docs)
