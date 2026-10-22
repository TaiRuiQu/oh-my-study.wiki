# Document preparation, page identity, and coordinate transforms

[Home](https://github.com/TaiRuiQu/oh-my-study/wiki/Home) · [Tech for nerds](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-for-nerds) · [简体中文](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Document-Pipeline-zh-CN)

![Evidence model: a normalized region on the unrotated source page links to structured question blocks, answers, grades, and nested parts.](https://raw.githubusercontent.com/wiki/TaiRuiQu/oh-my-study/images/question-evidence.png)

## Keep original evidence separate from presentation

The library asset model records MIME type, byte size, dimensions, and managed filenames. SourcePage records document membership, order, role, rotation, preview state, and optional original asset/PDF index. That distinction lets a rendered PNG serve recognition while the original PDF remains recoverable evidence.

The media processor prepares decoded images and thumbnails outside the database worker. PDFium supplies PDF rasterization. Limits are applied before/while accepting sources and derived media, so a compressed PDF cannot be assumed cheap merely because its original bytes are small.

## Stable identity survives page rearrangement

A page ID is not its current displayed number. PageIndex controls ordering; PDF page index locates the source within the original PDF. Regions refer to page IDs. Reordering changes presentation without making every question point to a different physical page.

Material and reference are explicit roles. Question/attempt image evidence must belong to material pages; answer references must use reference pages. The validator rejects cross-role regions even when their coordinates would otherwise be valid.

## One coordinate convention

Regions store normalized rectangles on the unrotated full page. Given original width W and height H:

    left = x × W
    top = y × H
    width_pixels = width × W
    height_pixels = height × H

For W=1000 and H=2000, (0.1,0.2,0.3,0.1) means (100,400,300,200). A 90-degree display rotation changes the presentation transform; it does not rewrite x/y into a different coordinate system. The image above is schematic, not a scale drawing of that rectangle.

The read_page response supplies page ID, crop, rotation, returned dimensions, and an explicit coordinate-system label. A crop helps inspect detail, but returned crop pixels must not be mistaken for full-page coordinates.

## Reading performance without changing evidence

Bounded page caching limits retained raster work. Reading services select/refresh presentation resources while cancellation/generation handling prevents stale work from replacing a newly selected document. Cache eviction affects speed and memory, not the durable original.

## Removal and failure boundaries

The UI enumerates page references through stems, image blocks, attempts, teacher marks, nested parts, and references before allowing removal. The repository also validates page updates. A page that is still evidence should not be removable just because it is not the current visible question.

If preparation fails, diagnose input format, integrity, limits, or missing native components. If the original was already preserved but a later model job fails, recover at the task stage rather than silently discarding the source.

Source: [NativeMediaProcessor.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.App/Services/NativeMediaProcessor.cs) · [LibraryAssets.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Infrastructure/Storage/LibraryAssets.cs) · [PageViewportTransform.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Documents/PageViewportTransform.cs) · [BoundedPageCache.cs](https://github.com/TaiRuiQu/oh-my-study/blob/main/src/OhMyStudy.Documents/BoundedPageCache.cs)

---

[Previous chapter](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Architecture) · [Section contents](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-for-nerds) · [Next chapter](https://github.com/TaiRuiQu/oh-my-study/wiki/Tech-Model-Loop)
