# Architecture Decision Record

This document contains the key architectural decisions made during the development of the project.

The goal is to capture **what** was decided and **why**, without introducing unnecessary process or documentation overhead.

## 20-07-2026

### AppLayout decomposition

Split the monolithic `AppLayout.vue` into per-region components. `AppLayout` now
holds only the grid container and the region tags.

- Shell regions live in `components/layout/`: `AppSidebar`, `AppHeader`,
  `AppContent`, plus `ContentCarousel` (the horizontal scroller) nested in `AppContent`.
- **Placement lives on the parent; children own only their appearance.** Grid/scroll
  classes (`order-*`, `row-span`, `sticky`, …) are set on the tags in `AppLayout` and
  reach each child via Vue's `class` fallthrough.

**Decision** — one responsive `AppSidebar` handles both mobile bottom-nav and desktop
sidebar, rather than the earlier split into `AppSidebar` + `BottomNavigation` + `NavItem`.

**Reason** — all navigation markup and responsive rules stay in one place; fewer files
to keep in sync while the shell is still simple. Revisit if nav logic grows.

> Note: this supersedes the folder tree sketched on 19-07 (sidebar under `navigation/`,
> scroller as `HorizontalScroller`). Standing conventions now live in `CLAUDE.md`.

## 19-07-2026

### Application Layout

- Use CSS Grid for the application layout.
- Sidebar on `md` and above.
- Fixed Bottom Navigation on mobile.
- Only the content area scrolls.
- Use `min-h-dvh` instead of `100vh`.
- Horizontal sections scroll independently.
- Treat horizontal scrollers as reusable components.

#### Notes

- Ignore colors and styling for now.
- Focus only on layout behavior.

decided to start the project as PWA

**Reason**

The application should feel like a native mobile app from the beginning.

```text
src/
│
├── layouts/
│   └── AppLayout.vue
│
├── components/
│   ├── navigation/
│   │   ├── AppSidebar.vue
│   │   ├── BottomNavigation.vue
│   │   └── NavItem.vue
│   │
│   ├── layout/
│   │   ├── HorizontalScroller.vue
│   │   ├── PageContainer.vue
│   │   └── SafeArea.vue
│   │
│   └── ui/
│
├── pages/
│
├── router/
│
└── pwa/
    ├── manifest.ts
    └── icons/
```

**Decision**
- min-h-dvh is usually preferred over min-h-screen (100vh) in modern Tailwind layouts because dvh handles mobile browser viewport changes better.

**Reason**

vh = 1% of the viewport height
dvh = 1% of the dynamic viewport height (the currently visible viewport)

## 18-07-2026

### Project Vision

Started a new project: **Chaos Control**

A humorous planner built with:
- Vue 3
- Vite
- TypeScript
- Pinia

Core features:
- To-do list
- Mood tracker
- Calendar
- Google Authentication (planned)
- Animated animal companion that reacts to user actions with funny comments

---

### Initial Architecture

Application consists of three main views:

- Home
- Calendar
- Settings

Navigation:
- Bottom Navigation on mobile
- Sidebar on tablet and desktop

---

### Component Strategy

Build the UI from reusable components.

Initial core components:

- TheAnimalVoice
- TodoItem
- MoodSelector
- BaseButton
- BaseCard

---

### State Management

Use Pinia with three stores:

- appStore
- plannerStore
- userStore

Separate application settings, planner data and user progress.

---

### Data Modeling

Define all shared TypeScript types before implementation.

Core models:

- AppState
- Todo
- Mood
- MoodRecord
- UserState

---

### Project Setup

Project created with:

```bash
npm create vite@latest chaos-control -- --template vue-ts
```

Environment:

- Node.js v24.18.0

---

### Styling

Selected Tailwind CSS v4.

Reasons:

- Simpler setup than v3
- No `tailwind.config.js`
- No `postcss.config`
- Better Vite integration
- Configuration stays minimal

### Open Questions

- Google Auth implementation
- Premium architecture
- Data persistence
- Cloud synchronization
