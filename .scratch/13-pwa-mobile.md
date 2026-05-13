## Parent

#5 (Drag & drop within/between columns + keyboard nav)

## What to build

The app is installable as a PWA with full mobile support. On mobile, the UI adapts to a single-column layout with bottom navigation and bottom sheet modals.

## Acceptance criteria

- [ ] Service worker: caches static assets (app shell, CSS, JS)
- [ ] Web app manifest: name, icons, theme color, start URL
- [ ] Install prompt: browser shows "Add to Home Screen"
- [ ] Splash screen: configured via manifest
- [ ] Mobile layout (320px+): columns stack vertically, horizontal scroll between boards
- [ ] Bottom navigation: Boards | Search | Profile
- [ ] Bottom sheet: task detail slides up from bottom on mobile, swipe down to close
- [ ] Floating action button (+): quick task creation
- [ ] Touch DnD polish: haptic feedback, larger drag handle, visual drop zones
- [ ] Virtual keyboard handling: inputs don't get covered by on-screen keyboard
- [ ] E2E test (mobile viewport): open board → create task via FAB → open task in bottom sheet → drag task with touch

## Blocked by

- #5
