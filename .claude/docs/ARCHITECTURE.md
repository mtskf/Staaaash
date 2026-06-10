# Architecture

> Implementation structure, data flow, and invariants.
> Feature requirements: `.claude/docs/SPEC.md` | Design rationale: `.claude/docs/DECISIONS.md`

Staaaash is a Chrome Extension dashboard for saving, organizing, and restoring tab groups.

## Module Map

| Module | Path | Responsibility |
|---|---|---|
| Storage orchestration | `src/lib/storage.ts` | Chrome storage operations + Firebase sync orchestration |
| Firebase sync | `src/lib/sync.ts` | Firebase synchronization: retry logic, exponential backoff, stale result detection |
| Merge logic | `src/lib/sync-utils.ts` | 3-way merge logic (pure functions) |
| Group/tab logic | `src/lib/logic.ts` | Group/tab operations (pure functions) |
| Firebase client | `src/lib/firebase.ts` | Firebase auth/REST client |
| State hook | `src/hooks/useGroups.ts` | React state management hook |
| Service worker | `src/background/index.ts` | Archiving, keyboard shortcuts |

## Directory Structure

| Path | Contents |
|---|---|
| `src/features/dashboard/` | UI components & business logic |
| `src/lib/` | Core utilities (storage, sync, Firebase, migrations) |
| `src/background/` | Extension service worker |
| `src/hooks/` | React state management & custom hooks |
| `src/components/ui/` | Generic UI components (shadcn/ui, sonner) |
| `src/types/` | TypeScript type definitions |
| `src/test/` | Test setup & utilities |

## UI Layer (`src/features/dashboard/`)

- Framework: React + Vite
- Styling: Tailwind CSS + shadcn/ui (Radix UI)
- State management: React local state (`useState` / `useEffect`)
- Drag & drop: `@dnd-kit` for group/tab reordering

## Data Model (`src/types/index.ts`)

| Type | Fields |
|---|---|
| Schema root | `groups: Group[]` |
| `Group` | `id`, `title`, `items: TabItem[]`, `pinned`, `collapsed`, `order`, `color?`, `createdAt`, `updatedAt` |
| `TabItem` | `id`, `url`, `title`, `favIconUrl?` |

## Storage & Sync (`src/lib/storage.ts`, `src/lib/sync.ts`, `src/lib/sync-utils.ts`, `src/lib/firebase.ts`)

### Storage Architecture

- Offline-first: `chrome.storage.local` is the source of truth for the UI
- Cloud sync: Firebase Realtime Database via REST API
- Conflict resolution: 3-way merge (Local / Remote / Base) with LWW for per-group conflicts

### Authentication Flow

1. `chrome.identity.launchWebAuthFlow` obtains a Google OAuth access token
2. Access token → Firebase Auth via `signInWithCredential()`
3. REST API calls authenticate with `user.getIdToken()`

### Sync Strategy

| Aspect | Mechanism |
|---|---|
| 3-way merge | Compares Local, Remote, and Base (last synced state, stored in `staaaash_last_synced`) |
| Stale protection | Detects rolled-back local data by comparing overlapping group timestamps with Base |
| Triggers | UI initialization (`initFirebaseSync`) + 5-second polling (`subscribeToGroups`) |
| Fire-and-forget | Firebase sync runs in background; local saves never block UI |
| Change detection | Hash remote data to skip no-op syncs |
| Write lock | `localWriteInProgress` flag prevents the Firebase callback from overwriting local changes |
| Pending queue | Remote updates arriving during a local write are queued in `pendingRemoteData` |
| Error handling | Local operations always succeed; Firebase failures don't block user actions |

## Background Service Worker (`src/background/index.ts`)

- Archiving: extension icon click or `⌥S` saves current window tabs
- Open dashboard: `⌥⇧S` opens the collection dashboard
- Context menu: "Open Collections" menu item
- Keyboard shortcuts: global shortcuts via `chrome.commands`
- Bundling: `esbuild` for Service Worker module handling

## Invariants

Do not violate these when modifying code. Rationale: `.claude/docs/DECISIONS.md`.

1. Groups are sorted pinned-first (`pinned: true` first), then by `order` ascending.
2. `updatedAt` is updated on ANY content change (including `order`, `pinned`, `collapsed`).
3. `updatedAt` comparison uses deep equality (excludes only `updatedAt` itself).
4. Background scripts have environment variables injected at build time via esbuild.
5. Firebase auth is intentionally disabled in background scripts (architectural decision — background doesn't perform sync operations; see DECISIONS.md "Background Script Build Configuration").
6. `syncToFirebase()` exits early when `user` is `null` (no auth flow in background context).

## Build System

| Tool | Role |
|---|---|
| Vite | HMR during development, optimized bundling for production |
| esbuild | Service Worker bundling (background scripts) |
| TypeScript | Strict type checking |
| Manifest V3 | Chrome Extension standards compliance |
