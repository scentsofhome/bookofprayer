# Prayer Rule — Final Polished PWA

A premium Orthodox prayer rule Progressive Web App with an app-style interface, offline support, guided page-by-page prayer, Spotlight search, favorites, personal intercessions, season mode, and liquid-glass controls.

## Final polish

- Removed visible completion/status language and habit-tracking UI.
- Home now has only two states:
  - **Ready for prayer** → `Pray`
  - **Resume where you left off** → `Resume Prayer`
- The resume card appears only after meaningful progress has been made inside the rule.
- Completing a rule clears saved progress and returns the Home screen to the normal `Pray` state.
- Kept the native-app-style v13/v14/v15 interface: bottom dock, centered Spotlight, prayer rope, guided reader, shelves, quick prayers, personal names, and liquid-glass sliders.
- Offline cache updated to `v16-final`.

## Deploy

Upload the contents of this folder to the root of your GitHub Pages repository, replacing the previous version. If iOS keeps an old copy, refresh twice in Safari or remove and re-add the Home Screen app.
