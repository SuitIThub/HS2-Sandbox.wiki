# Pose Browser — grid & selection

![Pose grid with thumbnails, favorites, and selection checkboxes](images/pose-browser/pb-07-grid-selection.png)

> **Screenshot** (`pb-07-grid-selection.png`): Grid with several pose cards — mix of thumbnails, ★ favorites, tag lines, and 2–3 cards with checkboxes selected. Show pagination controls if Options use items per page > 0.

![Applying a pose by clicking a thumbnail](images/pose-browser/pb-08-apply-pose.gif)

> **GIF** (`pb-08-apply-pose.gif`, ~4 s, loop): One character selected in Studio workspace. Left-click a pose thumbnail; character updates to that pose. Optionally show right-click apply without changing selection in a second loop or caption.

## Card layout

Each card shows:

- Thumbnail (or placeholder)
- Name (+ **★** if favorited)
- Tag line when tags exist

**Options → Card width** sets minimum width; grid adds columns or stretches cards to fill the row.

## Pagination

If **max items per page** > 0: **◀ / ▶** and `Page x/y · n poses`. **0** = all items in one scroll view.

## Mouse & selection

| Input | Effect |
|-------|--------|
| **Checkbox** | Toggle selection without applying |
| **Left-click thumbnail** | Select one, **apply pose** to selected Studio characters |
| **Ctrl+click** | Toggle in selection |
| **Shift+click** | Range select in filtered list |
| **Right-click thumbnail** | Apply only; selection unchanged |

Apply uses Studio characters only (props/accessories ignored).

## Single-pose apply

Independent of **Chars** priority lists — applies same pose to **all** selected characters.

## Selection bar (bottom)

When library poses selected (not import preview):

| Control | Purpose |
|---------|---------|
| **Items** | One pose — open Items pane |
| **Update Pose** | Overwrite file from scene |
| **Rename…** | Display/file name |
| **Group… / Ungroup** | Pose groups |
| **Tag Selected / Fav Selected** | Bulk tag/favorite |
| **Thumbnails…** | Capture overlay |
| **Export…** | v5 ZIP |
| **Move… / Copy…** | Pick destination in tree |
| **Delete…** | Backup to `!_AutoBackup` then delete |
| **Deselect** | Clear selection |

---

**Navigation:** [← Search, filters & sort](pose-browser/Search-Filters-and-Sort) · [Pose Browser](pose-browser/Home) · [Next: Pose groups →](pose-browser/Groups)
