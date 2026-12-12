# Administrator User Guide

This guide explains how to install, configure, connect, synchronize, and map properties with Guesty Booking Manager.

> **Release status — 0.0.9:** This release provides the WordPress administration interface, API connection testing, read-only listing synchronization, and manual property mapping. It does not yet create visitor reservations, process payments, publish a booking widget, or replace the WP Rentals booking form. Keep the master booking integration disabled.

## 1. Before you begin

Confirm that:

- WordPress is running with the WP Rentals theme and its core functionality.
- WP Rentals registers the `estate_property` post type.
- You have administrator access to WordPress.
- You have credentials for either Guesty Booking Engine API or Guesty Open API.
- Your server can make outbound HTTPS requests to the selected Guesty API.
- A current database and file backup exists.

Use a staging website for initial setup and upgrades.

The plugin supports one active API provider at a time. It stores the two providers' credentials separately, but connection tests and listing synchronization use the currently selected provider.

## 2. Install or update the plugin

1. Download the plugin ZIP supplied for the release.
2. In WordPress, open **Plugins → Add New Plugin → Upload Plugin**.
3. Select the ZIP and install it.
4. If upgrading, confirm replacement of the existing version when prompted.
5. Activate Guesty Booking Manager if it is not already active.
6. Open **Guesty Booking** in the WordPress admin menu.

Do not delete the plugin's existing settings or uninstall the previous version during an update. Back up first and verify that the upgrade preserves settings.

## 3. Choose the Guesty API provider

Open **Guesty Booking → API Configuration**.

Choose the provider that matches where the credentials were generated:

| Provider | Guesty credential location |
|---|---|
| Booking Engine API | Marketing & Sales (or Growth) → Distribution → Booking Engine API |
| Open API | Integrations → Developer Tools → OAuth Applications |

The credentials are not interchangeable. Select Booking Engine API when using credentials from the Booking Engine API dashboard. Select Open API when using credentials from an OAuth Application.

Enter the Client ID and Client Secret in the selected provider's panel, then save.

### Credential handling

- Copy the Client ID and Client Secret from the same Guesty API instance or OAuth application.
- Paste the actual values, not the masked characters shown in Guesty.
- Do not include quotation marks or extra whitespace.
- Never send credentials, access tokens, or screenshots with visible secrets through email, chat, or issue trackers.
- Do not commit credentials to Git.
- If the Client Secret field indicates that a secret is already saved, leave it blank to retain the saved value unless you are deliberately rotating it.

## 4. Test the API connection

After saving credentials, click **Test selected API connection**.

A successful test confirms two stages:

1. Guesty OAuth authentication returns an access token.
2. WordPress makes a read-only request to retrieve listings available to the selected API application.

A successful connection test does not create a reservation, change a Guesty listing, or process a payment.

If authentication fails, verify the provider selection and ensure the Client ID and Client Secret are a matching pair from the same API application. If OAuth succeeds but the listing request fails, inspect the sanitized API or transport diagnostic. Do not rotate credentials when the diagnostic points to a network, DNS, TLS, or endpoint problem.

## 5. Synchronize Guesty listings

Open **Guesty Booking → Property Mapping** and find the **Guesty listing synchronization** panel.

1. Click **Sync Guesty listings** or **Refresh Guesty listings**.
2. Review the sync result and timestamp.
3. Note how many Guesty listings were returned.
4. Review the separate **Guesty listings cached from API** inventory.

The synchronization is read-only. It stores listing identifiers and basic listing information in the plugin's local cache for the mapping interface. It does not import Guesty descriptions, photos, or other content into WP Rentals.

The plugin supports pagination for the selected provider. A failed refresh should leave the last successful cache available rather than replacing it with an empty result.

## 6. Understand the two property inventories

The mapping page displays two different sources. They are not duplicates.

### Guesty listings cached from API

These records were returned by the selected Guesty API application. The source label identifies them as Guesty data. Use this inventory to identify the listing that belongs to each exclusive villa.

### WP Rentals website properties

These are existing published properties on the WordPress website, normally stored as the WP Rentals `estate_property` post type. The source label identifies them as WP Rentals data. The plugin does not create or replace these posts during synchronization.

Use the WordPress property title and post ID to identify the website row, then select the matching Guesty listing only after confirming that it is the same villa.

## 7. Classify and map each website property

For every published WP Rentals property, select a value in **Booking Management**.

| Classification | Use when | Guesty listing mapping |
|---|---|---|
| Unassigned | The property's management arrangement has not been confirmed | Leave blank |
| Guesty-managed (exclusive) | The agency manages the villa in Guesty | Select the exact matching cached Guesty listing |
| Owner-managed (non-exclusive) | The owner manages bookings through their own channels and the agency handles enquiries separately | Not required |

### Guesty-managed (exclusive)

1. Select **Guesty-managed (exclusive)**.
2. Open the Guesty listing mapping selector.
3. Choose the exact matching listing from the cached Guesty inventory.
4. Verify the name, location, and identifier before saving.

Each Guesty listing should map to no more than one WP Rentals property. Do not select a listing based only on a similar name.

### Owner-managed (non-exclusive)

1. Select **Owner-managed (non-exclusive)**.
2. Leave the Guesty mapping empty.
3. Save the classification.

Owner-managed properties do not require a Guesty listing ID.

### Unassigned or pending mapping

Leave a property Unassigned while its management type is unknown.

If a property is confirmed as Guesty-managed but its corresponding listing is not yet returned by the API, classify it as Guesty-managed and leave the mapping blank temporarily. Do not assign an unrelated listing as a placeholder. Refresh the Guesty inventory after the listing becomes available, then complete the mapping.

### Example: mixed 18-property portfolio

For a portfolio with 18 website properties—nine exclusive and nine non-exclusive—the expected classification is:

- Nine Guesty-managed (exclusive) properties.
- Nine Owner-managed (non-exclusive) properties.
- One exact Guesty mapping for each exclusive property.

These are the client's portfolio requirements for that site, not a hard-coded plugin limit.

If the API returns only eight listings while nine are expected, map only the eight positively identified listings. Leave the ninth exclusive property's Guesty mapping blank until the correct listing is available. Check the Guesty API instance's assigned properties and the listing's availability/status in Guesty.

## 8. Save and verify classifications

After reviewing all rows, click **Save property classifications**.

Review the summary counters:

- **Guesty listings cached** — number of listings in the last successful sync.
- **Published WP Rentals properties** — number of published website properties discovered.
- **Classified Guesty-managed** — number of website properties set to Guesty-managed.
- **Classified owner-managed** — number of website properties set to Owner-managed.
- **Guesty mappings needed** — number of Guesty-managed properties without a valid mapping.

A property may be classified as Guesty-managed while its mapping remains pending. This is useful when the business classification is known but Guesty has not yet returned the relevant listing.

## 9. Switching API providers

If you change the active provider:

1. Select the provider that matches the credentials you intend to use.
2. Save the settings.
3. Test that provider's connection.
4. Synchronize listings again.
5. Review the new provider's Guesty inventory before using its mapping selectors.

Booking Engine API and Open API may return different listing identifiers or fields. Re-check mappings against the inventory returned by the currently selected provider.

## 10. Troubleshooting

| Symptom | Checks |
|---|---|
| HTTP 401 / `invalid_client` | Confirm provider selection. Copy both credentials from the same Guesty API instance/application. Replace both values together if needed. |
| OAuth succeeds, listing request returns 401 or 403 | Check that the selected API application has the required access and that the correct provider is active. |
| cURL error 6 | DNS could not resolve the hostname shown in the diagnostic. Check the hostname and server DNS. |
| cURL error 7 | The server could not establish the outbound connection. Check hosting firewall and outbound access. |
| cURL error 28 | The request timed out. Check network, proxy, firewall, and upstream availability. |
| cURL error 35 or 60 | Check TLS/OpenSSL and CA certificate configuration on the server. |
| Guesty returns fewer listings than expected | Verify the API application's assigned properties and the listing's availability/status in Guesty. Refresh after correcting the Guesty configuration. |
| Mapping selector is empty | Confirm a successful sync has completed for the currently selected provider. |
| A mapping is rejected | Confirm the Guesty listing is present in the current cache and is not already assigned to another WP Rentals property. |

When asking Guesty or the hosting provider for help, share the sanitized error message and Guesty request ID, if provided. Never share the Client Secret or access token.

## 11. Current release boundaries

Version 0.0.9 is an administration and property-mapping release. It does not yet:

- Check real-time availability for visitor-selected dates.
- Generate Guesty pricing quotes.
- Create instant reservations or booking inquiries.
- Process or verify payments.
- Render public booking or owner inquiry forms.
- Replace or disable the native WP Rentals booking, login, or registration flow.
- Send reservation notifications or manage cancellations.
- Synchronize reservation changes between WordPress and Guesty.

Booking Settings, Payment Configuration, and Widget Design are configuration foundations only in this release. Keep the master **Enable Guesty booking integration** switch disabled until the visitor-facing workflows have been implemented and tested.

## 12. Security and maintenance

- Restrict plugin administration to trusted WordPress administrators.
- Keep WordPress, PHP, WP Rentals, and plugins updated.
- Back up the database and files before upgrades.
- Use staging to test plugin releases and API configuration changes.
- Do not expose API credentials in screenshots, source code, logs, or Git commits.
- If WordPress authentication salts are rotated, re-enter API credentials if the plugin can no longer decrypt saved secrets.
- Keep the existing WP Rentals booking flow unchanged until a future release explicitly supports and has tested its replacement.
