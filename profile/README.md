<div align="center">

# Xanix

**A server-agnostic, adapter-driven full-stack TypeScript framework built for developer freedom.**

Bring **any UI adapter** (React, Preact, Solid, MDX, Vue, Svelte, HTML, EJS, Pug, Handlebars) and mount your app on **any server or runtime** (Express, Hono, Fastify, Node `http`, Bun, Deno, Cloudflare Workers) — with file-based routing, SSR + SPA hydration, universal `server()` / `cache()` / `session()` primitives, per-route PostCSS, and Rolldown bundling.

[Website & Docs](https://xanix.devnax.com) · [API Reference](https://xanix.devnax.com/docs/api-reference/) · [npm](https://www.npmjs.com/package/xanix) · [Examples & Guides](https://github.com/devnax/xanix) · [AI Skill (`SKILL.md`)](https://xanix.devnax.com/SKILL.md)

</div>

---

## Quick Start

```bash
npx xanix create
```

Or scaffold non-interactively with your preferred adapter, server, and runtime:

```bash
npx xanix create my-app --adapter react --server express --runtime node
```

## Why Xanix?

- **10 Built-in UI & Template Adapters** — Use `xanix/react`, `xanix/preact`, `xanix/solid`, `xanix/mdx`, `xanix/vue`, `xanix/svelte`, `xanix/html`, `xanix/ejs`, `xanix/pug`, or `xanix/handlebars` — or mix multiple adapters in one project.
- **Own Your Server (`xanix/server`)** — Mount `serve()` directly into **Express**, **Hono**, **Fastify**, **Node `http`**, **Bun.serve**, **Deno**, or **Cloudflare Workers** alongside your existing APIs and WebSockets.
- **No Compiler Directives** — Explicit, predictable boundaries via `props.ts`, `route.ts`, `middleware.ts`, `server()`, `cache()`, `session()`, and compile-time `IS_SSR`.
- **Multi-App & Multi-Tenant Routing** — Group multiple `apps[]` roots with `name`, `basePath`, `skipDir`, and runtime `resolveApp(ctx)` in a single build.
- **Batteries-Included Primitives** — Built-in AES-GCM-256 encrypted `session()`, pluggable `cache()` (`memory`, `filesystem`, `redis`, or custom store), `context()`, `cookies()`, `pathname()`, `searchParams()`, and client SPA `navigate()`.

## Resources

- **Public Docs & Runnable Examples**: [github.com/devnax/xanix](https://github.com/devnax/xanix)
- **Documentation Portal**: [xanix.devnax.com](https://xanix.devnax.com)
- **npm Package**: [`xanix`](https://www.npmjs.com/package/xanix)
