# Pose Browser

Browse, tag, favorite, save, apply, and manage poses from **`UserData/studio/pose`**. Available for **HS2**, **KKS**, and **KK**.

| Game | DLL |
|------|-----|
| HS2 | `HS2Sandbox.PoseBrowser.dll` |
| KKS | `KKSSandbox.PoseBrowser.dll` |
| KK | `KKSandbox.PoseBrowser.dll` |

Open from the **pose icon** on the Studio left toolbar.

> Screenshot/GIF assets: [`images/SCREENSHOTS.md`](images/SCREENSHOTS.md) — placeholders below mark missing files until uploaded to the wiki repo.

![Pose Browser icon on the Studio left toolbar](images/pose-browser/pb-01-toolbar-icon.png)

> **Screenshot** (`pb-01-toolbar-icon.png`): Studio left sidebar with the **pose icon** visible among other module icons. Crop tight on the toolbar; highlight the pose icon if annotating.

## Table of contents

Read this guide in order, or jump to a topic:

1. [Overview](#what-it-does) (this page)
2. [Folders & library](pose-browser/Folders-and-Library)
3. [Search, filters & sort](pose-browser/Search-Filters-and-Sort)
4. [Grid & selection](pose-browser/Grid-and-Selection)
5. [Pose groups](pose-browser/Groups)
6. [Multi-character apply](pose-browser/Multi-Character-Apply)
7. [Pose stash](pose-browser/Stash)
8. [Pose items](pose-browser/Items)
9. [Import/export ZIP](pose-browser/Import-Export-ZIP)
10. [Thumbnails](pose-browser/Thumbnails)
11. [Options & data](pose-browser/Options-and-Data)

## What it does

- Folder tree + thumbnail grid (**Full / List / Mini** layouts)
- Search, tag filters (include/exclude), favorites, sort (including **Last used**)
- Save, update, rename, move, copy, delete poses (with backup)
- **Pose groups** with relative layout and body heights
- **Pose items** — workspace props linked to poses
- **Pose stash** — temporary FK/IK clipboard
- **History** — per-character undo/redo
- **Multi-character apply** via priority lists
- ZIP import/export (v2–v7 metadata)
- In-game update check via `versions.json`
- Optional **HS2Wiki** help pages (F3)

## Layout overview

| Area | Role |
|------|------|
| **Top bar** | Search, tags, sort, Save Pose, Import, Undo/Redo/History, Stash |
| **Character row** | Studio selection; **Chars**; **Apply to characters…** |
| **Folders (left)** | Tree, All poses / ★ Favorites / Root only |
| **Grid** | Thumbnails, selection, pagination |
| **Bottom bar** | Pose actions, Items, Grouping, group entity bar |
| **Side panes** | Help, Options, Tag filter, Chars, Sort, History, Stash, Items |

Window is resizable (bottom-right grip). **Full** layout docks side panels to the right; **List/Mini** are compact modes.

![Pose Browser Full layout with labeled regions](images/pose-browser/pb-02-full-layout.png)

> **Screenshot** (`pb-02-full-layout.png`): **Full** layout at default or 100% UI scale. Show top bar, folder tree, thumbnail grid (several cards), bottom selection bar, and at least one docked side pane (e.g. Tag filter or Options). Annotate or caption the main regions from the table above.

![Pose Browser List layout](images/pose-browser/pb-03-list.png)

> **Screenshot** (`pb-03-list.png`): **List** mode — folder tree plus text list of poses (no thumbnails).

![Pose Browser Mini layout](images/pose-browser/pb-03-mini.png)

> **Screenshot** (`pb-03-mini.png`): **Mini** mode — compact strip with Folder/Pose navigation and **Reapply**.

## HS2-only extras

- **HS2Heelz** tag rules and Heelz Control window — [Plugin compatibility](reference/Plugin-Compatibility)
- **PE compat** — embed breast/butt Advanced Mode in pose files

## Keyboard shortcuts

Assign in Configuration Manager → **Pose Browser · Keyboard shortcuts**. See [Keyboard shortcuts](reference/Keyboard-Shortcuts).

## Quick start

1. Select character(s) in Studio workspace
2. Open Pose Browser from sidebar
3. Pick a folder or **All poses**
4. Click a thumbnail to **apply** the pose
5. Use **Save Pose** to capture current scene pose

---

**Navigation:** [← Notebook](hs2/Notebook) · **Pose Browser** · [Next: Folders & library →](pose-browser/Folders-and-Library)
