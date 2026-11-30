# Roadmap

[Back to Adventure](ReadMe.md)

An honest list of what is done, what is rough and what is next, reviewed against the original vision.

## Built
* Adventures, people, documents and categories; templates; series and editions
* Locations, travel, stays, activities, graph and plan check with tasks and deadlines
* Budget lines, expenses and comparison
* Packing with templates and quantities
* Flight search brief
* Itinerary, journal, gallery and photo import
* Plan and Live dashboards on a shared tile framework
* Outlook calendar and Strava import
* Themes, Mica and Acrylic backgrounds

## Needs finishing
* **Re-live** is only a gallery. It needs its own dashboard (highlights, stats, map and journal).
* **Day-centric Live view** - today's plan, distance, weather, journal and expenses on one screen.
* **Day strips** - photo thumbnails under each day in Itinerary and Journal.
* **Booking tracker** - deadlines for travel legs, and committed versus paid in the budget.
* **Outlook re-sync** - detect events that changed or were deleted.
* **Strava** - store the athlete ID and encrypt tokens (they are currently plain JSON).
* **Tests** for the Live providers, dashboard page filtering and packing merges.
* **Sync and backup** - data is local only.

## Candidate next features
1. **Photo map** and **best-of curation** - geotagged photos on the day map and starred favourites for banners.
2. **Cross-adventure stats** - countries, days away, busiest day and a lifetime view.
3. **Journal extras** - weather and distance context, search and export.
4. **Wishlist** - ideas that become adventures.
5. **Option comparison** for flights and hotels.
6. **Expense export** with receipts for work trips.
7. **Weather and daylight** per day.
8. **Planned versus actual** routes, elevation profiles and GPX or FIT files.

## Experimental features
The shell can hide any screen behind an experimental flag. A menu item is marked `isExperimental: true` when it is registered and appears only when the shell setting `IncludeExperimentalFeatures` is on. The setting exists but is not yet persisted or exposed in Settings, so it is always off. Wiring that up is small, and it would be a good home for Wishlist, Lifetime view and similar ideas while they settle.
