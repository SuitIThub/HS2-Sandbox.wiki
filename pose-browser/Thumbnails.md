# Pose Browser — thumbnails

![Thumbnail capture overlay with green frame](images/pose-browser/pb-15-thumbnail-overlay.png)

> **Screenshot** (`pb-15-thumbnail-overlay.png`): **Thumbnails…** or single-pose capture — overlay with draggable/resizable **green frame** over the Studio viewport, Capture / Skip / Auto-capture / Cancel buttons visible.

![Group thumbnail capture with monocolor characters](images/pose-browser/pb-16-group-thumbnails.gif)

> **GIF** (`pb-16-group-thumbnails.gif`, ~8 s): **Group thumbnails…** run — scene with multiple posed characters; capture overlay cycles or shows one member highlighted while others in Studio **simple color** (monocolor). Show one successful capture advancing to the next pose if possible.

## Single-pose — **Thumbnails…**

Select one or more poses (checkboxes) → **Thumbnails…** in bottom bar.

For each pose in queue:

1. Pose applied to Studio-selected character(s)
2. **Overlay** — drag/resize green frame
3. **Capture** — write PNG, advance
4. **Skip** — advance without save
5. **Auto-capture** — chain rest (delay: Options / BepInEx)
6. **Cancel** — exit; already captured files kept

## Group — **Group thumbnails…**

With **group entity** selected (header):

1. All group poses applied once (multi-character + layout toggles)
2. Overlay frames whole scene
3. Each member captured in order; other characters in **simple color**

Requirements: same as [Pose groups](pose-browser/Groups) multi-apply (character count, gender pairing). Not during import preview.

## Auto-capture delay

Configure in **Options** or BepInEx → Pose Browser → **Auto capture delay**.

## Update Pose

**Update Pose** (single selection) can optionally regenerate thumbnail when overwriting file from scene.

---

**Navigation:** [← Import/export ZIP](pose-browser/Import-Export-ZIP) · [Pose Browser](pose-browser/Home) · [Next: Options & data →](pose-browser/Options-and-Data)
