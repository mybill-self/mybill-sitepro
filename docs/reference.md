# Site.pro Website Builder integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: server module
- Slug: `sitepro`
- Class: `Modules\Servers\Sitepro\SiteproModule`
- Installed path: `modules/servers/sitepro/SiteproModule.php`

## Capabilities reported to MyBill

- `create` — create accounts
- `suspend` — suspend accounts
- `unsuspend` — unsuspend accounts
- `terminate` — terminate accounts
- `change_package` — change packages
- `sso` — single sign-on into the control panel

## Features

- `One-click builder login for clients and staff` — One-click builder login for clients and staff
- `Publishes to the client's cPanel, DirectAdmin or other hosting over FTP or SSH` — Publishes to the client's cPanel, DirectAdmin or other hosting over FTP or SSH
- `Builder plan per product, re-applied on upgrades` — Builder plan per product, re-applied on upgrades
- `Suspend and unsuspend published websites` — Suspend and unsuspend published websites
- `Offer as a hosting add-on` — Offer as a hosting add-on

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
