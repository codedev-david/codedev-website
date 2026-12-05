# codedev.llc

Personal profile / bio landing page for **David Engelhart** — DevOps &amp; Cloud Engineer, educator, author of *Terraform to Bicep*, and creator of [Termpolis](https://termpolis.com).

Live at **[codedev.llc](https://codedev.llc)**.

## Stack

Plain static site — hand-written HTML/CSS/JS, no build step. Same dark, glassy design
language as [termpolis.com](https://termpolis.com).

| File | Purpose |
| --- | --- |
| `index.html` | The single-page bio / resume |
| `styles.css` | Design tokens + layout |
| `script.js` | Reveal-on-scroll (progressive enhancement) |
| `logo-codedev.svg` | Brand mark / favicon |
| `assets/avatar.png` | Portrait used in the hero and social cards |
| `robots.txt`, `sitemap.xml` | SEO |

## Deploy

Pushing to `main` triggers **`.github/workflows/deploy.yml`**, which rsyncs every
tracked web file over SSH to `/var/www/codedev.llc` on the VPS (nginx behind
Cloudflare; moved off GoDaddy shared hosting 2026-12-05). The deploy key is locked
on the server (rrsync) to that one directory.

Requires three repository secrets:

- `VPS_HOST` (the VPS IP, not the Cloudflare-proxied name)
- `VPS_SSH_KEY` (private half of the rrsync-locked deploy key)
- `VPS_KNOWN_HOSTS` (pinned `ssh-keyscan` line)

You can also run it manually from the **Actions** tab (workflow_dispatch).
