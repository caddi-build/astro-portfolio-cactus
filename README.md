# astro-portfolio-cactus

A Caddi starter — a portfolio + blog hybrid built on the [Astro Cactus
theme](https://github.com/chrismwilliams/astro-theme-cactus) (MIT
licensed, by Chris Williams). MDX posts, expressive-code blocks,
Pagefind search, RSS, sitemap, Satori OG images — and the Pinpoints
feedback widget pre-wired.

## Get started

This template is meant to be scaffolded by Caddi:

```bash
caddi init --template=astro-portfolio-cactus
```

That command:

- Clones this repo into a new GitHub repo on your connected org
- Creates `main`, `staging`, `dev` branches
- Wires up a Vercel project with the right env vars
- Triggers a first deploy
- Drops the Pinpoints widget on the staging URL so you can test it

## Local dev

```bash
pnpm install
pnpm dev
# → http://localhost:4321
```

## What's in the box

- **Cactus theme** — portfolio + blog + notes routes
- **MDX**, **expressive-code**, **Pagefind search**, **RSS**, **sitemap**
- **Tailwind** + custom design tokens
- **Satori-generated OG images**
- **Pinpoints widget** loaded conditionally per environment, per the
  flags in `caddi.json > pinpoints`
- **`@caddi/forms-sdk`** — `contact` form endpoint pre-registered
- **AGENTS.md** — your AI agent reads this and uses the `caddi` CLI

## Configure

| File                            | Purpose                                              |
| ------------------------------- | ---------------------------------------------------- |
| `caddi.json`                    | Workspace, env mapping, Pinpoints flags              |
| `AGENTS.md`                     | The contract your AI follows when shipping this site |
| `.env.example`                  | Document what env vars the site needs                |
| `src/site.config.ts`            | Site title, author, social links, expressive-code    |
| `src/content/`                  | Blog, notes, projects content                        |
| `src/components/BaseHead.astro` | Site-wide head, includes Pinpoints loader            |

## Credit

Theme by [Chris Williams](https://github.com/chrismwilliams) (MIT). The
original theme's LICENSE is preserved at the repo root.

## Deploy

```bash
caddi deploy                 # push current branch, deploy to its env
caddi env set KEY value      # set an env var on the active env
caddi promote staging prod   # promote a deploy through environments
caddi domains add acme.com   # attach a custom domain
```

See `caddi --help` for the full list.
