# weekend-dashboard-data

Family-friendly weekend event data for the Weekend Dashboard app, maintained by snowlabo.

- `events.json` — event list (JSON array). Each event has a stable `id`; user memos and favorites are stored on-device in the app and are never included here.
- Areas: Fukuoka, Kitakyushu, Chikuho, Kurume. Audience: preschool and elementary school children.

## Updating

Replace `events.json` with the next period's data, keeping `id` values stable for events that continue. Validate that the JSON parses and ids are unique before publishing.
