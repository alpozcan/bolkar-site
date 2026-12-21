# AGENTS.md: bolkar-site

This public repo serves Bolkar's landing and privacy pages through GitHub Pages (`https://alpozcan.github.io/bolkar-site/`). **Everything committed here is public.**

## Source of truth
The pages are written and reviewed in the app repo, under `bolkar-ios/site/` (privacy, terms and support in EN, TR and NL). Its `site/README.md` lists the owner placeholders, the deploy steps and the Cloudflare Pages project `bolkar-site`.

Treat this repo as a published copy:
- change the text in `bolkar-ios/site/` first;
- then copy the finished pages here, unchanged.

Never edit legal text only here.

## Rules
- **Nothing that tracks visitors:** no JavaScript, no cookies, no analytics, no web fonts, no third-party requests. The pages must keep working under a CSP that forbids scripts.
- **Placeholders:** keep every `[OWNER …]` placeholder until the owner fills it in. Never invent a domain, address, email, date, retention period or governing law.
- **Owner and lawyer only:** privacy and terms changes are the owner's decision and need a lawyer's read. Agents may fix typos, links and markup, but must not change meaning.
- **Translations:** TR and NL pages keep the HTML comment `machine-assisted, needs native and legal read` until a native speaker and a lawyer have read them.
- **No personal data:** no names, personal email addresses or other personal details anywhere in the repo.
- **Publishing:** a push to `main` publishes the site, through GitHub's own Pages build. Agents push to a branch and leave publishing to the owner.
