# Decisions Log

> Design decisions and their rationale (newest first).
> Implementation structure: `.claude/docs/ARCHITECTURE.md` | Feature requirements: `.claude/docs/SPEC.md`

## Index

| Date | Decision | Why |
|---|---|---|
| 2026-01-05 | [LWW for conflicts](#2026-01-05-last-write-wins-lww-for-conflicts) | Remote-only resolution lost local edits |
| 2026-01-05 | [Fire-and-forget Firebase sync](#2026-01-05-fire-and-forget-firebase-sync) | Awaiting Firebase made local saves fail offline |
| 2026-01-05 | [Hash-based change detection](#2026-01-05-hash-based-change-detection-for-polling) | Polling triggered merge/save even when remote was unchanged |
| 2026-01-05 | [Background script build config](#2026-01-05-background-script-build-configuration) | Share storage code in Service Worker without Firebase auth |
| 2026-01-02 | [Firebase REST API for sync](#2026-01-02-firebase-rest-api-for-sync) | RTDB SDK conflicts with Manifest V3 CSP |
| 2026-01-02 | [3-way merge for sync](#2026-01-02-3-way-merge-for-sync) | Naive sync resurrected remotely deleted groups |
| 2024-12-26 | [Tailwind CSS v3](#2024-12-26-tailwind-version) | v4 breaks PostCSS/shadcn themes |
| 2024-12-26 | [`sonner` for toasts](#2024-12-26-toast-notifications) | Lightweight, shadcn/ui friendly |
| 2024-12-26 | [Remove tooltips](#2024-12-26-simplification) | Keep UI clean |
| 2024-12-25 | [shadcn/ui + Tailwind + Radix UI](#2024-12-25-ui-library-choice) | Accessible components, full styling control |
| 2024-12-25 | [`@dnd-kit` for drag and drop](#2024-12-25-drag-and-drop-library) | Modern, lightweight, accessible |

## 2026-01-05: Last Write Wins (LWW) for Conflicts

- Context: Remote-only resolution lost local edits.
- Decision: Add `updatedAt` to `Group` and apply LWW in the 3-way merge.
- Logic:
  - Compare `updatedAt` (fallback `createdAt`).
  - Newer version overwrites older.
- Consequences: Preserves offline edits when newer.

## 2026-01-05: Fire-and-Forget Firebase Sync

- Context: Awaiting Firebase made local saves fail offline.
- Decision: Sync in background (non-blocking).
- Logic:
  - Save to `chrome.storage.local`.
  - Update Base (`saveLastSynced`).
  - Background Firebase sync; log errors, retry on next poll.
- Consequences: Local saves always succeed; eventual consistency.

## 2026-01-05: Hash-Based Change Detection for Polling

- Context: Polling triggered merge/save even when remote was unchanged.
- Decision: Track a hash of last remote data; skip if unchanged.
- Logic:
  - Hash remote groups each poll.
  - Skip merge/save/callback on same hash.
  - Reset hash on auth change or sync failure.
- Consequences: Fewer writes and re-renders.

## 2026-01-05: Background Script Build Configuration

- Context: Background script imports `src/lib/storage.ts`, which imports Firebase with `import.meta.env.VITE_*`.
- Decision: Define `import.meta.env` as `{DEV:false}` in esbuild, making all `VITE_*` return `undefined`.
- Logic:
  - esbuild replaces `import.meta.env` with `{DEV:false}`.
  - `VITE_*` properties are `undefined`, fall back to `''` via `|| ''`.
  - Firebase initializes with empty config but `getCurrentUser()` returns `null`.
  - `syncToFirebase()` exits early when user is `null`.
- Consequences:
  - Background script can share storage code without Firebase auth.
  - Any new `import.meta.env.*` usage in background code will be `undefined`.
  - If Firebase features are needed in background, env vars must be explicitly defined.

## 2026-01-02: Firebase REST API for Sync

- Context: Firebase Realtime Database SDK conflicts with Manifest V3 CSP.
- Decision: Use the Realtime Database REST API for data sync and keep Firebase Auth SDK for login.
- Consequences:
  - Polling instead of real-time listeners (`setTimeout`).
  - Manual token handling (`chrome.identity`).
  - MV3-compliant.

## 2026-01-02: 3-Way Merge for Sync

- Context: Naive sync resurrected remotely deleted groups.
- Decision: Store last synced state (Base) and do a 3-way merge (Local / Remote / Base). Implementation: `src/lib/sync-utils.ts`.
- Logic:
  - `Local` present, `Remote` missing:
    - `Base` present → deleted remotely → delete locally.
    - `Base` missing → new local → keep + push remote.
- Consequences: Correct deletions without tombstones.

## 2024-12-26: Tailwind Version

- Decision: Stick with Tailwind CSS v3.
- Rationale: v4 breaks PostCSS/shadcn themes; v3 is stable.

## 2024-12-26: Toast Notifications

- Decision: Use `sonner`.
- Rationale: Lightweight, customizable, and shadcn/ui friendly.

## 2024-12-26: Simplification

- Decision: Remove tooltips.
- Rationale: Keep UI clean; shortcuts documented elsewhere.

## 2024-12-25: UI Library Choice

- Decision: Use shadcn/ui patterns with Tailwind CSS and Radix UI.
- Rationale: Accessible components with full styling control; faster UI build.

## 2024-12-25: Drag and Drop Library

- Decision: Use `@dnd-kit`.
- Rationale: Modern, lightweight, accessible; better React compatibility.
