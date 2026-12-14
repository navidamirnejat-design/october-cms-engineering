# October CMS Engineering

October CMS sites, plugins, Tailor blueprints, and backend controllers on Laravel + Twig.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Format](https://img.shields.io/badge/format-SKILL.md-blue)
![Language](https://img.shields.io/badge/language-English%20%2F%20فارسی-blue)
![Updated](https://img.shields.io/badge/updated-December%202026-purple)
![Pack](https://img.shields.io/badge/pack-product--cms--skills-orange)

> **در یک نگاه:** اکتبر CMS: قالب، پلاگین، Tailor، کنترلر بک‌اند، مولتی‌سایت و امنیت.

## Why this exists

October CMS is a Laravel-based CMS with a Twig theme layer, a plugin marketplace, Tailor blueprints for content types, and a backend UI built from list/form controllers. It is the best fit for a PHP/Laravel team that wants a conventional CMS without WordPress, and for client projects where shared/VPS PHP hosting is the norm.

## When to use it

- Building a site, theme, or plugin on October CMS.
- Modeling content with Tailor instead of a custom plugin.
- Adding a backend module: list, form, relation, widget, settings page, permission.
- Multisite, localization, or Persian/RTL setup.
- Auditing an October install for security, performance, or license risk.
- Packaging an October plugin/theme for the Marketplace or a client handoff.
- Choosing between October, Winter CMS, Statamic, and Craft.

## What it covers

- Non-negotiables
- Core concepts
- Build workflow
- Backend UI
- Security
- Performance
- Multisite, localization, RTL
- Deployment and operations
- Marketplace and productization
- Common pitfalls

## How an agent uses it

This is an operating procedure, not a checklist dump. Given a real project, the agent will:

1. Ask the intake questions it cannot infer from the repository.
2. Propose architecture and a file tree before writing files.
3. Build in slices, with lint and tests after each slice.
4. Finish against the definition of done below and report what is still open.

## Definition of done

- [ ] Content model documented; Tailor vs plugin decision recorded.
- [ ] Permissions/roles mapped; every backend controller has `$requiredPermissions`.
- [ ] 2FA or SSO/VPN in front of `/backend`; super users reviewed.
- [ ] `APP_ENV=production`, `APP_DEBUG=false`, `APP_KEY` backed up, HTTPS enforced.
- [ ] Uploads validated, non-executable, backed up.
- [ ] Redis cache/session/queue; queue worker and scheduler supervised.
- [ ] `october:mirror` + `october:optimize` in deploy; OPcache enabled.
- [ ] Persian/RTL verified with real content; dates/numbers correct.
- [ ] Staging + rollback tested; DB/files backup restore tested.
- [ ] License renewal date and patch owner recorded.
- [ ] Handoff docs: roles, publish flow, updates, backups, emergency contacts.

## Install

```bash
# Shared agent skills directory
git clone https://github.com/navidamirnejat-design/october-cms-engineering.git ~/.agents/skills/october-cms-engineering

# Claude Code
git clone https://github.com/navidamirnejat-design/october-cms-engineering.git ~/.claude/skills/october-cms-engineering
```

Start a new session so the skill is discovered. To update later:

```bash
git -C ~/.agents/skills/october-cms-engineering pull
```

## Use it

Ask naturally — the skill description contains Persian and English triggers:

- یک سایت اکتبر با Tailor و پلاگین سفارشی بساز
- این قالب October را برای راست‌چین و سئو آماده کن
- پلاگین اکتبر را برای ژاکت بسته‌بندی کن

Or name it explicitly: *"Use the `october-cms-engineering` skill on this project."*

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | The skill itself — this is what the agent loads |
| `CHANGELOG.md` | Version history and behavior changes |
| `LICENSE` | MIT |

## Related skills

- [`winter-cms-engineering`](https://github.com/navidamirnejat-design/winter-cms-engineering) — Winter CMS Engineering
- [`statamic-engineering`](https://github.com/navidamirnejat-design/statamic-engineering) — Statamic Engineering
- [`custom-cms-php-laravel`](https://github.com/navidamirnejat-design/custom-cms-php-laravel) — Custom CMS — PHP / Laravel

Part of the [`product-cms-skills`](https://github.com/navidamirnejat-design/product-cms-skills) pack.

## License

MIT © 2026 [Navid Amirnejat](https://github.com/navidamirnejat-design)
