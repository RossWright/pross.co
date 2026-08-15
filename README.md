# pross.co

Static website for **Pross Co**, served with GitHub Pages and the custom domain `pross.co`.

Open `index.html` in a browser to preview locally.

## Deploy (after this repo is on GitHub)

1. GitHub → the repository → **Settings** → **Pages**.
2. Source: **Deploy from a branch**.
3. Branch: **main**, folder: **/ (root)**. Save.
4. Under **Custom domain**, enter `pross.co` and save. Check **Enforce HTTPS** once the certificate is ready (can take a few minutes to an hour).

## DNS (at your domain registrar)

Same pattern as Dodalu (`dodalu.com`).

**Apex (`pross.co`)** — four A records to GitHub Pages:

| Type | Name | Value |
| --- | --- | --- |
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |

**www** — CNAME:

| Type | Name | Value |
| --- | --- | --- |
| CNAME | www | RossWright.github.io |

Wait for DNS to update, then reload GitHub’s Pages settings if the domain still shows as unconfigured.
