# Pose Browser — folders & library

![Pose Browser folder tree and browse modes](images/pose-browser/pb-04-folder-tree.png)

> **Screenshot** (`pb-04-folder-tree.png`): Left folder panel showing **All poses**, **★ Favorites**, **Root only**, and an expanded folder with subfolders. Include the ↻ refresh control and folder footer (New folder / export actions if in Full layout).

## Paths

| Path | Role |
|------|------|
| `UserData/studio/pose` | Pose library root (game UserData) |
| `BepInEx/config/com.hs2.sandbox/` | Tags, groups, options, history, stash |

## Tree modes

| Mode | Behavior |
|------|----------|
| **All poses** | Recursive — every pose in subfolders (subject to filters) |
| **★ Favorites** | Virtual view of all favorited poses library-wide |
| **Root only** | Files directly in pose root only |
| **Folder node** | Click folder **name** for non-recursive view of that folder |

**Save Pose** while **★ Favorites** or **All poses** is active targets the **pose root**.

## Refresh & expansion

- **↻** — rescan filesystem (after external folder changes)
- **► / ▼** — expand/collapse folders (cosmetic; does not change grid until you click a folder mode)

## Footer actions (under tree)

| Scope | Actions |
|-------|---------|
| **Library root** | **New folder…**; **Export library tree…** (Full layout only) |
| **Selected folder** | **Rename…**, **New folder…**, **Delete folder…** (empty only); **Export branch…** (Full) |

Delete folder only works when **empty**. Errors show in red in the footer.

## Move / copy destination mode

After **Move…** or **Copy…**:

1. Footer shows **Apply** / **Cancel** at top
2. Click **📁 Root only** or a **folder name** as destination
3. Highlighted row = destination (grid does not reload during pick)
4. **All poses** is grayed until Apply/Cancel
5. **Import** uses the same footer flow

![Move or copy destination picker in folder footer](images/pose-browser/pb-05-move-copy-footer.png)

> **Screenshot** (`pb-05-move-copy-footer.png`): After starting **Move…** or **Copy…**, show footer with **Apply** / **Cancel** at top, a highlighted destination folder (or Root only), and the grid still showing the selected pose cards (destination-pick mode).

---

**Navigation:** [← Pose Browser](Pose-Browser) · [Pose Browser](Pose-Browser) · [Next: Search, filters & sort →](Pose-Browser-Search-Filters-and-Sort)
