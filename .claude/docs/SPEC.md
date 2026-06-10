# Specification (SPEC)

> Feature requirements and acceptance criteria (user-visible behavior).
> Implementation structure: `.claude/docs/ARCHITECTURE.md` | Design rationale: `.claude/docs/DECISIONS.md`

## Product Vision

Organize and restore browser tabs via persistent, cloud-synced groups.

## Entry Points

| Trigger | Behavior |
|---|---|
| Extension icon click | Archive current tabs + open dashboard (default action) |
| `⌥S` / `Alt+S` | Same as icon click: archive + open dashboard (global) |
| `⌥⇧S` / `Alt+Shift+S` | Open dashboard without archiving (global) |
| Right-click extension icon → "Open Collections" | Open dashboard without archiving |

## Tab Management

| Feature | Requirement |
|---|---|
| Save tabs | Archive all open tabs (excluding extension pages) into a new group |
| Group restore | "Restore" button opens all tabs of a group in a new window |
| Individual restore | External link icon opens a single tab in the active window |
| Original tabs | Close original tabs after archiving |
| Remove tabs | Delete individual tabs from a group |

## Group Management

| Feature | Requirement |
|---|---|
| Grouping | Organize tabs into named collections |
| Renaming | Edit titles: auto-focus on creation, Enter to confirm, Esc to cancel |
| Reordering | Drag and drop groups to change their order |
| Sorting | New groups are added to the top |
| Collapsing | Collapse/expand groups to save space |
| Pinning | Pin important groups to a separate "Pinned" section at top; pinned items stay in the collection when restored |
| Merging | Shift+Drag a group onto another to merge; duplicates detected by URL and auto-removed |
| Search | Filter groups and tabs by title or URL |
| Delete group | Remove a group, with confirmation dialog |

## Data Management

| Feature | Requirement |
|---|---|
| Export | Export all groups to a JSON file |
| Import | Import groups from a JSON file (merges with existing data) |
| Authentication | Sign in with Google to enable cloud sync |
| Sync | Sync groups across devices via cloud backup (requires authentication) |
| Offline mode | Full functionality without authentication (local storage only) |

## UI/UX

- Dark mode: default dark theme
- Drag and drop: intuitive reordering for tabs and groups
- Empty state: visual guidance and keyboard shortcuts when no groups exist
- Confirmation: dialogs for destructive actions (delete group, etc.)
- Feedback: toast notifications for operations and errors (storage quota, sync errors)
- Sync indicator: visual feedback for sync status (syncing / success / error)

## Keyboard Shortcuts

| Shortcut (Mac) | Shortcut (Win/Linux) | Action                    |
|----------------|----------------------|---------------------------|
| `⌥S`           | `Alt+S`              | Archive all tabs (global) |
| `⌥⇧S`          | `Alt+Shift+S`        | Open collection (global)  |
| `⌘F`           | `Ctrl+F`             | Focus search              |
| `↵`            | `Enter`              | Rename selected group     |
| `⌘↵`           | `Ctrl+Enter`         | Restore selected item     |
| `⌫`            | `Delete`             | Delete selected item      |
| `P`            | `P`                  | Pin/Unpin group           |
| `Esc`          | `Esc`                | Cancel editing            |
| `↑` `↓`        | `↑` `↓`              | Navigate items            |
| `←` `→`        | `←` `→`              | Collapse/Expand group     |

## Non-Functional Requirements

| Area | Requirement |
|---|---|
| Privacy | All data stored locally or in the user's Firebase project (no third-party tracking) |
| Storage | Handle `chrome.storage.local` quota limits gracefully (show warnings, prevent data loss) |
| Performance | UI remains responsive with 100+ groups |
