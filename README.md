# Trinity Event Manager

**Complete event management for WordPress** — events, venues, hall floor plans, registrations, and optional premium modules for payments, passes, galleries, and more.

[![License: GPL v2+](https://img.shields.io/badge/License-GPL%20v2%2B-blue.svg)](https://www.gnu.org/licenses/gpl-2.0.html)
[![WordPress](https://img.shields.io/badge/WordPress-6.0%2B-blue.svg)](https://wordpress.org/)
[![PHP](https://img.shields.io/badge/PHP-7.4%2B-777BB4.svg)](https://www.php.net/)

[Website](https://trinity-gk.io/) · [Report an issue](https://github.com/trinity-gk/trinity-event-manager/issues)

---

## Overview

Trinity Event Manager (TEM) is a freemium WordPress plugin for organizers who need more than a simple events calendar: table layouts, solo and group registrations, per-event custom fields, multi-language content, and public discovery tools.

Data is stored in **custom database tables** (not WordPress post types), with a compatibility layer so existing hooks and helpers keep working. The admin is branded **TEM Events** and includes a setup wizard, in-plugin guide, and module toggles so you can enable only what you need.

---

## Features

### Core (free)

| Area | Capabilities |
|------|----------------|
| **Events** | Create and publish events with schedules, capacity limits, custom form fields, rules, and translated content |
| **Venues & halls** | Physical locations, halls/zones, drag-and-drop table blueprints |
| **Registrations** | Solo and group sign-ups, status workflow, table assignment, audit log |
| **Discovery** | Event list shortcode/block, calendar views, categories, tags, external website link |
| **Admin** | Quick Create wizard, custom admin screens, registration lists, bulk tools |
| **Developer** | REST API, WP-CLI commands, extensible hooks and filters |

### Pro

| Module | Description |
|--------|-------------|
| Payments & fees | Registration fees, coupons, payment tracking |
| Interactive floor plan | Public map at `/event/{slug}/map/` |
| Gallery | Showcase past builds and exhibits |
| Sponsors | Sponsor listings with tier and URL |

### Business

Everything in **Pro**, plus:

| Module | Description |
|--------|-------------|
| Access pass designer | Printable badges and access cards per event |
| Recurring events | Repeat schedules for regular meetups and markets |
| Community organizers | Let trusted users create and manage their own events |

Upgrade and licensing are handled via [Freemius](https://freemius.com/). See [Pricing](https://trinity-gk.io/) on our website.

---

## Requirements

- **WordPress** 6.0 or later  
- **PHP** 7.4 or later  
- Permalinks enabled (recommended: Post name) for pretty event URLs  

Multisite is supported. Network-level licensing and guide screens are included for super admins.

---

## Installation

### From GitHub (development)

1. Clone or download this repository into `wp-content/plugins/trinity-event-manager/`.
2. Activate **Trinity Event Manager** in **Plugins**.
3. On first activation, complete the **Setup** wizard (**TEM Events → Setup** or the redirect after activate).
4. Visit **Settings → Trinity Events** to toggle optional modules.

### From WordPress.org (when published)

Search for **Trinity Event Manager** in **Plugins → Add New**, install, and activate.

### Premium build

Customers who purchase **Pro** or **Business** receive a premium zip with additional modules under `includes/premium/`. Install it like any other plugin; Freemius handles license activation and updates.

---

## Quick start

1. **TEM Events → Quick Create** — stepped wizard for a new event (basics, schedule, venue, capacity, review).
2. **TEM Events → Venues** — add a venue, then create halls and draw table layouts.
3. **TEM Events → Registrations** — review and manage sign-ups.
4. **Settings → Trinity Events** — turn modules on or off (list block, calendar, payments, etc.).
5. **TEM Events → Guide** — shortcodes, blocks, public URLs, and admin reference.

Starter profiles in the setup wizard:

- **Basic event site** — listings and calendar  
- **Ticketed events & floor plans** — adds payments and public map  
- **Full platform** — all optional modules (requires matching license)

---

## Public URLs

With permalinks enabled, typical front-end routes are:

| URL | Purpose |
|-----|---------|
| `/event/{slug}/` | Event single page |
| `/event/{slug}/register/` | Registration form |
| `/event/{slug}/map/` | Interactive floor plan (Pro) |
| `/gallery/` | Gallery archive (Pro) |
| `/gallery/{slug}/` | Single gallery item |
| `/sponsor/{slug}/` | Single sponsor |

Use shortcodes or blocks on pages when you need embedded layouts instead of dedicated URLs.

---

## Shortcodes & blocks

### Discovery

| Shortcode / block | Description |
|-------------------|-------------|
| `[tem_events]` / block `tem/events` | Filterable event list |
| `[tem_event]` | Single event layout (card, list, compact) |
| block `tem/event` | Pick one event in the block editor |
| `[tem_calendar]` | Calendar (day, week, month, year) |

### Event page building blocks

`[tem_event_hero]`, `[tem_event_title]`, `[tem_event_banner]`, `[tem_event_meta]`, `[tem_event_when]`, `[tem_event_where]`, `[tem_event_content]`, `[tem_event_register]`, `[tem_event_map]`, `[tem_event_ticket_card]`, and more.

### Registration & accounts

`[ker_register_form]`, `[ker_login]`, `[ker_signup]`, `[ker_builder_dashboard]`, `[ker_event_picker]` — plus legacy `jbf_*` aliases for backward compatibility.

### Organizer tools

`[tem_quick_create_event]`, `[tem_manage_hall]` — front-end flows when enabled in settings.

A full catalog with examples lives in the in-plugin **Guide** and under **Settings → Trinity Events → Shortcodes**.

---

## Internationalization

Shipped translations (`.l10n.php`):

- English (default)
- German (`de_DE`)
- French (`fr_FR`)
- Spanish (`es_ES`)
- Japanese (`ja`)
- Korean (`ko_KR`)
- Chinese Simplified (`zh_CN`)

Event content can store per-language fields. Frontend chrome can follow `?lang=` query parameters.

---

## Development

### Repository layout

```
trinity-event-manager/
├── trinity-event-manager.php   # Bootstrap
├── includes/
│   ├── admin/                  # TEM Events menus & custom screens
│   ├── db/                     # Custom tables, routes, REST
│   ├── licensing/              # Freemius bootstrap & plan gates
│   ├── premium/                # Pro/Business modules (__premium_only)
│   ├── registration/           # Events, forms, shortcodes, settings
│   └── venue/                  # Venues, halls, floor plans, AJAX
├── blocks/                     # Gutenberg block sources
├── assets/                     # CSS & JS
└── languages/                  # Translations
```

### Local setup with Freemius (optional)

For license and checkout testing, add to `wp-config.php` on a **local/staging** site only:

```php
define( 'WP_FS__DEV_MODE', true );
define( 'WP_FS__SKIP_EMAIL_ACTIVATION', true );
define( 'WP_FS__trinity-event-manager_SECRET_KEY', 'sk_…' );
```

Never commit secret keys. Product credentials belong in `includes/licensing/freemius-config.php` (public key and product ID only). See `FREEMIUS.md` for maintainer notes.

### Useful helpers

| Function | Purpose |
|----------|---------|
| `tem_feature_enabled( $slug )` | Settings toggle **and** license check |
| `tem_license_can( $slug )` | Whether the current plan allows a premium feature |
| `tem_fs()` | Freemius SDK instance |
| `tem_repo( $entity )` | Custom-table repository (`event`, `venue`, `hall`, …) |

### Hooks

The plugin preserves legacy prefixes (`kvl_*`, `ker_*`) on many hooks and functions for backward compatibility with older integrations.

---

## Contributing

Contributions are welcome. Please open an issue before large changes so we can align on scope.

1. Fork the repository  
2. Create a feature branch (`git checkout -b feature/my-change`)  
3. Commit with clear messages  
4. Open a pull request  

Bug reports should include WordPress version, PHP version, active theme, and steps to reproduce.

---

## License

Trinity Event Manager is licensed under the [GNU General Public License v2.0 or later](https://www.gnu.org/licenses/gpl-2.0.html).

Premium module code in `includes/premium/` is distributed under the same license to licensed customers. The free build distributed via WordPress.org omits premium files per Freemius deployment rules.

---

## Credits

Built by [Trinity](https://trinity-gk.io/).

Licensing and payments powered by [Freemius](https://freemius.com/help/documentation/wordpress-sdk/software-licensing/).
