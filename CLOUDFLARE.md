# Cloudflare Pages deployment

Cloudflare Pages serves the Astro static site. [thinking.yuexiaoliang.com](https://thinking.yuexiaoliang.com)

## Build flow

```text
graph.yaml + nodes/ + conversations/
                ↓
         npm run check
                ↓
          astro build
                ↓
              dist/
     ├── index.html
     ├── thoughts/.../
     ├── conversations/.../
     ├── robots.txt
     ├── llms.txt
     ├── sitemap-*.xml
     ├── _astro/
     └── 404.html
                ↓
         Cloudflare Pages
```

## Cloudflare Pages project

Keep the static build settings in the Pages dashboard so Cloudflare passes its production build variables to Astro.

| Setting | Value |
| --- | --- |
| Pages project | `thinking-graph` |
| GitHub repository | `yuexiaoliang/thinking-graph` |
| Production branch | `main` |
| Root directory | repository root |
| Build command | `npm run build` |
| Build output directory | `dist` |
| Pages hostname | `thinking-graph.pages.dev` |

Add `thinking.yuexiaoliang.com` under the project's Custom domains. In the Alibaba Cloud DNS zone for `yuexiaoliang.com`, set `thinking` to a CNAME pointing to `thinking-graph.pages.dev`.

## Production variable

Set `SITE_URL=https://thinking.yuexiaoliang.com` in the project's production build variables. Astro uses it to generate the following metadata.

- canonical URLs;
- Open Graph page URLs;
- JSON-LD absolute URLs;
- `@astrojs/sitemap`;
- the sitemap line in `robots.txt`;
- absolute links in `llms.txt`.

Local builds can omit `SITE_URL` when a production origin is unnecessary.

## UI release checks

The responsive explorer and theme controls are client-side enhancements to the same static routes; no Worker bindings or runtime API are required. Before releasing UI changes, preview the built output at phone and desktop widths and verify filtering, graph selection, node-to-source navigation, keyboard focus, and the static node-list fallback. Query parameters restore the explorer state; canonical paths remain unchanged.

## Node version

The repository includes:

```text
.nvmrc → 22.12.0
```

## Local commands

```bash
npm install
npm run check
npm run dev
npm run build
npm run preview
```

For a manual production deployment from an authenticated Wrangler session, run the following command.

```bash
SITE_URL=https://thinking.yuexiaoliang.com npm run deploy -- --branch main
```

## Build trigger hygiene

Builds are disabled on the legacy Worker. Its last deployment is available for rollback at `thinking-graph.helpr.chat`.

`main` is the release boundary:

> **one logical change = one commit = one main ref update = one Cloudflare build**

Agent-managed multi-file changes must use the atomic Git Data flow documented in `AGENTS.md`. Never push intermediate implementation states to `main`.
