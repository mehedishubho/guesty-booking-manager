# Changelog

All notable changes to Guesty Booking Manager are documented here.

## 0.0.9 — Property source labels and mapping guidance

- Added a separate inventory for Guesty listings retrieved from the selected API.
- Added explicit source labels to distinguish Guesty-cached listings from existing WP Rentals website properties.
- Added per-property classifications for Guesty-managed (exclusive), Owner-managed (non-exclusive), and Unassigned.
- Added manual Guesty listing mapping with duplicate-assignment validation.
- Added a pending-mapping workflow for an exclusive property whose Guesty listing is not yet returned by the API.
- Added read-only, paginated listing synchronization for Booking Engine API and Open API.
- Preserved the existing WP Rentals booking flow; visitor booking and payment workflows are not part of this release.

## Earlier development

Earlier 0.0.x builds introduced the administration dashboard, API provider selection, credential storage, OAuth connection testing, read-only listing retrieval, and property synchronization foundations.
