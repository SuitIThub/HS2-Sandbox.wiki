# Wiki screenshot & GIF assets

Place image files in this folder (synced to the GitHub Wiki repo with `scripts/sync-github-wiki.ps1`).

## Naming

| Prefix | Module |
|--------|--------|
| `pb-` | Pose Browser |
| `ab-` | Anim Browser |

Use lowercase, hyphens, and a short topic slug: `pb-03-tag-filter.png`, `ab-07-group-selected.gif`.

## Formats

| Type | Format | Notes |
|------|--------|-------|
| Static UI | **PNG** | Crop to the relevant window/panel; 1200–1600 px wide is enough |
| Workflow / motion | **GIF** | 3–8 s, 10–15 fps, loop; keep file size under ~5 MB if possible |

## Capture tips

- Use a clean Studio scene (one or two characters, neutral background).
- Hide unrelated mod windows where possible.
- **Full layout** shots: Pose Browser / Anim Browser at a readable UI scale (100–125%).
- Redact or blur personal paths in file dialogs if visible.
- HS2-only features (hover preview, Heelz) should be labeled in the filename or captured on HS2.

## Placeholder convention in wiki pages

Each placeholder uses:

```markdown
![Alt text](images/pose-browser/pb-XX-slug.png)

> **Screenshot** (`pb-XX-slug.png`): What to show…
```

Until the file exists, GitHub Wiki shows a broken image icon — replace by uploading/committing the file to the wiki repo under `images/…`.

## Checklist (Pose Browser)

| File | Page |
|------|------|
| `pb-01-toolbar-icon.png` | Overview |
| `pb-02-full-layout.png` | Overview |
| `pb-03-list-mini.png` | Overview |
| `pb-04-folder-tree.png` | Folders |
| `pb-05-move-copy-footer.png` | Folders |
| `pb-06-tag-filter.png` | Search & filters |
| `pb-07-grid-selection.png` | Grid |
| `pb-08-apply-pose.gif` | Grid |
| `pb-09-pose-group.png` | Groups |
| `pb-10-chars-pane.png` | Multi-character |
| `pb-11-multi-apply.gif` | Multi-character |
| `pb-12-stash-float.png` | Stash |
| `pb-13-items-pane.png` | Items |
| `pb-14-import-preview.png` | Import ZIP |
| `pb-15-thumbnail-overlay.png` | Thumbnails |
| `pb-16-group-thumbnails.gif` | Thumbnails |
| `pb-17-options-pane.png` | Options |

## Checklist (Anim Browser)

| File | Page |
|------|------|
| `ab-01-toolbar-icon.png` | Overview |
| `ab-02-full-layout.png` | Overview |
| `ab-03-hover-preview.gif` | Overview (HS2) |
| `ab-04-first-apply.gif` | Getting started |
| `ab-05-grid-vs-list.png` | Browsing |
| `ab-06-search-highlight.png` | Browsing |
| `ab-07-grouped-card.png` | Applying |
| `ab-08-apply-animation.gif` | Applying |
| `ab-09-controls-docked.png` | Playback |
| `ab-10-controls-float.gif` | Playback |
| `ab-11-group-selected.gif` | Grouping |
| `ab-12-tree-merge.png` | Merging |
| `ab-13-review-panel.png` | Review |
| `ab-14-characters-pane.png` | Characters & options |
