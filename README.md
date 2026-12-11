# Guesty Booking Manager

**Connect Guesty with properties managed by the WP Rentals WordPress theme.**

| Project detail | Value |
|---|---|
| Plugin | Guesty Booking Manager |
| Version | 0.0.9 |
| Author | [wpmhs.com](https://wpmhs.com/) |
| Plugin website | Coming soon |
| Text domain | `guesty-booking-manager` |
| Requires WordPress | 6.5+ |
| Requires PHP | 8.1+ |
| Tested environment | WordPress 7.1.5, PHP 8.3.37, WP Rentals Child Theme 3.19.1 |

## Overview

Guesty Booking Manager is an integration foundation for WordPress websites using the WP Rentals theme. It connects a selected Guesty API application to existing WP Rentals properties, synchronizes the listings assigned to that application, and provides an administration workflow for classifying and manually mapping website properties.

It is designed for agencies managing a mixed portfolio:

- **Guesty-managed (exclusive) properties:** properties managed by the agency and represented by listings in its Guesty account.
- **Owner-managed (non-exclusive) properties:** properties that remain on the website but are managed by their owners through their own distribution channels.

Guesty listings and WP Rentals properties are displayed as separate inventories. Matching is explicit and manual; the plugin does not assume that similar property names identify the same villa.

> [!IMPORTANT]
> Version 0.0.9 is an administration, API connection, read-only listing synchronization, and property-mapping release. It does **not** yet provide a live visitor booking, reservation, checkout, payment, or owner inquiry workflow. Keep the master **Enable Guesty booking integration** setting disabled and leave the existing WP Rentals booking flow unchanged until those workflows are implemented and tested.

## Features

- WordPress admin dashboard for Guesty integration setup.
- Select one active API provider: Guesty Booking Engine API or Guesty Open API.
- Store credentials separately for each API provider.
- Encrypt Client Secrets before saving them to WordPress options.
- Test OAuth authentication and read-only listing access.
- Cache access tokens separately for the two API providers.
- Synchronize the listings assigned to the selected Guesty API application.
- Support Booking Engine API cursor pagination and Open API `limit` / `skip` pagination.
- Discover published WP Rentals properties through the `estate_property` post type.
- Display Guesty-cached listings separately from existing WP Rentals properties.
- Classify website properties as Unassigned, Guesty-managed (exclusive), or Owner-managed (non-exclusive).
- Manually map each Guesty-managed property to the exact matching cached Guesty listing.
- Prevent one Guesty listing from being assigned to multiple WP Rentals properties.
- Preserve the last successful listing cache if a refresh fails.
- Retain compatibility with legacy mapping settings from earlier plugin builds.

## Installation

1. Back up the WordPress database and files.
2. Test installation and upgrades on a staging site first.
3. In WordPress, open **Plugins → Add New Plugin → Upload Plugin**.
4. Upload the plugin ZIP and confirm the upgrade if prompted.
5. Activate **Guesty Booking Manager**.
6. Open **Guesty Booking** in the WordPress admin menu.

The WP Rentals theme/core functionality must register the `estate_property` post type for website properties to appear in the mapping interface.

## Initial setup

1. Open **Guesty Booking → API Configuration**.
2. Select the provider that matches the source of your credentials. Booking Engine API and Open API credentials are different and cannot be interchanged.
3. Enter the matching Client ID and Client Secret, then save the settings.
4. Click **Test selected API connection**. A successful test confirms OAuth authentication and a read-only listing request.
5. Open **Guesty Booking → Property Mapping**.
6. Click **Sync Guesty listings** and review the Guesty inventory separately from the WP Rentals inventory.
7. Classify each published WP Rentals property and manually map only confirmed Guesty matches.
8. Click **Save property classifications**.

See [docs/USER-GUIDE.md](docs/USER-GUIDE.md) for the full administrator guide and troubleshooting instructions.

## API providers

Only one API provider is active for connection testing and listing synchronization at a time. Credentials are stored separately for each provider.

| Provider | Credential location | OAuth scope |
|---|---|---|
| Guesty Booking Engine API | Guesty → Marketing & Sales (or Growth) → Distribution → Booking Engine API | `booking_engine:api` |
| Guesty Open API | Guesty → Integrations → Developer Tools → OAuth Applications | `open-api` |

Use only the credentials generated for the selected provider. Do not use Open API credentials with the Booking Engine API or vice versa.

## Property classification

| Booking management type | Intended use | Guesty mapping |
|---|---|---|
| Unassigned | Management arrangement not yet confirmed | Not required |
| Guesty-managed (exclusive) | Agency manages the property in Guesty | Select the exact matching cached listing |
| Owner-managed (non-exclusive) | Owner manages bookings through their own channels; agency handles enquiries separately | Not required |

For a portfolio with 18 website properties and nine exclusive Guesty-managed properties, the expected configuration is nine Guesty-managed and nine owner-managed properties. These figures are project-specific business requirements, not hard-coded plugin limits.

If Guesty returns only eight listings when nine are expected, map only the eight positively identified listings. Classify the remaining exclusive property as Guesty-managed but leave its mapping blank until its correct listing is available. Never use an unrelated listing as a substitute.

## Data handling and security

- Listing synchronization is read-only. The plugin does not create, edit, unlist, or delete Guesty listings.
- Guesty listing details are stored in a local plugin cache for the admin mapping interface; they do not overwrite WP Rentals property content.
- The plugin does not modify WP Rentals posts, descriptions, images, booking records, user accounts, theme files, or templates.
- A failed listing refresh preserves the last successful cache.
- API requests are performed server-side over HTTPS with certificate verification enabled.
- Client Secrets and access tokens are encrypted before storage. Encryption depends on WordPress authentication salts; if those salts are rotated, re-enter the API credentials.
- Admin actions require appropriate WordPress capabilities and nonce validation.
- Secrets and bearer tokens must not be committed to source control or shared in screenshots.

## Current limitations

Version 0.0.9 does not yet:

- Check live availability for visitor-selected dates.
- Generate live Guesty pricing quotes.
- Create instant reservations or booking inquiries.
- Process or verify payments.
- Render public booking or owner inquiry forms.
- Replace the native WP Rentals booking, login, or registration flow.
- Manage reservation updates, cancellations, or guest notifications.
- Synchronize reservation changes between WordPress and Guesty.

Booking Settings, Payment Configuration, and Widget Design are configuration foundations only in this release. They do not activate visitor-facing booking behavior. Keep the master booking integration disabled.

## Documentation

- [Administrator User Guide](docs/USER-GUIDE.md)
- [Changelog](CHANGELOG.md)

## Support

For project information, visit [wpmhs.com](https://wpmhs.com/). The plugin website is coming soon.
