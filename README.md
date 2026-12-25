# Site.pro Website Builder for MyBill

Sell the Site.pro drag-and-drop website builder with AI site generation. Clients open the builder in one click from the client area, and sites publish to their own hosting account over FTP or SSH. Works as a standalone product or as an add-on to hosting.

This is the official Site.pro Website Builder server module for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- Site.pro Website Builder website: https://site.pro
- Site.pro Website Builder API documentation: https://site.pro/API-documentation/create-session-sso/

## What it does

- Create accounts
- Suspend accounts
- Unsuspend accounts
- Terminate accounts
- Change packages
- Single sign-on into the control panel
- One-click builder login for clients and staff
- Publishes to the client's cPanel, DirectAdmin or other hosting over FTP or SSH
- Builder plan per product, re-applied on upgrades
- Suspend and unsuspend published websites
- Offer as a hosting add-on

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Site.pro Website Builder** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Site.pro Website Builder credentials below.

### Per-product settings

| Setting | Type | Required |
| --- | --- | --- |
| Site.pro builder plan | text | Yes |
| Publishing | select | No |
| Publish over | select | No |
| Website folder | text | No |
| FTP or SSH port | number | No |
| Builder language | text | No |
| On termination | select | No |

- **Site.pro builder plan** — The plan name exactly as in Site.pro, My Licenses, Edit Plans (for example Premium).
- **Publishing** — With hosting, the builder publishes to the client's active hosting service that has the same domain.
- **Website folder** — FTP: path from the FTP root, default /public_html. SSH: full path, default /home/{username}/public_html. {username} and {domain} are filled in.
- **FTP or SSH port** — Blank uses the default port.
- **Builder language** — Two-letter code. Blank uses the client's language.

## Requirements

- MyBill 1.0.61 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-sitepro/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
