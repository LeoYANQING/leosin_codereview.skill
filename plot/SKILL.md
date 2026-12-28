---
name: plot
description: "Use to create, restyle, assemble, or export scientific plots and multi-panel figures from data or plotting code, including single-cell and spatial omics visualizations. 适用于科研绘图、配色调整、多面板拼图和论文图表导出。"
---

# Scientific plotting

English · [简体中文](SKILL.zh-CN.md)

Work in the user's plotting environment and follow their figure specifications. This skill works independently. For a palette, design suggestion, or code-only request, return just that deliverable.

## Manuscript figure defaults

Apply these defaults at the **final publication size**. Follow explicit user or venue specifications when they differ. Check the target journal's guide for its minimum font size.

- **Type.** Default to **Arial, 6.8 pt** throughout, including tick labels, legends, and short annotations. Use **7 pt** for axis titles and **8 pt bold, upright lowercase** letters for panel labels (a, b, c). If Arial is unavailable or lacks a glyph, use a compatible sans-serif font for the affected text and disclose the substitution.
- **Keep text sparse.** Omit in-figure titles, subtitles, explanatory paragraphs, and footnotes by default. Put explanations and statistical details in the accompanying caption. Keep essential labels, units, scale bars, and only the keys or annotations needed to interpret the marks. Share a legend when mappings match. If space is tight, simplify labels or rearrange panels before shrinking type.
- **Line work.** Start with **0.6 pt** strokes. Omit background grids, shadows, and decorative elements unless they serve a specific reading task.

## Decide what the figure should show

- Identify the comparison, observation unit, groups, measurement units, and intended output size. Inspect existing plotting code and the relevant input columns. Keep established category names, order, and color assignments unless asked to change them.
- For a restyle, preserve values, filtering, aggregation, normalization, and statistical results. If a requested annotation lacks evidence, leave it out and identify what is missing. Use clearly labeled synthetic values only for an explicit mock-up or example.
- Choose the view by the question. Show individual observations for small samples, connect true pairs by ID, and identify what an interval represents. For dense data, consider transparency, binning, or a raster layer. Disclose sampling and fix its seed when used.

## Map data to marks

- **Categories.** When no palette is specified, consider the [optional soft palette](references/palette.md). Map category names to colors once and reuse that mapping across subsets, panels, and legends. The two shades of each hue work as a main fill and a related lighter layer. Use only as many pairs as needed.
- **Quantities.** Use an ordered scale for magnitude and a diverging scale for signed values with a meaningful midpoint. Distinguish missing data from zero. Show colorbar units, transformations, and clipping. Use common limits for direct comparisons or label differences clearly.
- **Legibility.** Check text contrast on the actual background at final size. Add outlines, marker shapes, line styles, or direct labels when colors are difficult to distinguish. Adjust or replace the palette for contrast, grayscale, color vision differences, or additional groups. Avoid cycling identical colors for distinct groups.
- **Embeddings and spatial maps.** Reuse supplied coordinates for a restyle. Keep equal axis scaling for geometric comparisons. Verify orientation, image registration, and physical calibration before adding a scale bar. Preserve group colors even if a panel lacks some groups.

## Assemble and verify

1. Align panels and labels at the intended width. For Nature Methods, allow up to 180 mm for a full-width figure. Make log scales and truncated ranges clear.
2. Prefer PDF or SVG with editable text and vector lines. Embed fonts where supported. For raster exports or rasterized layers such as dense points, default to **600 dpi** at final size. Preserve original inputs and avoid overwriting unrelated files.
3. When rendering is available, run the requested plot and reopen the export. Check the actual font and effective point sizes after scaling, glyphs, clipping, and readability. Verify representative values, group counts, legend assignments, and aspect ratio.
4. Return the requested files and, when relevant, the plotting source or rerun command. Note consequential choices and any checks you could not perform. Keep private identifiers, paths, and raw data out of public examples and export metadata.
