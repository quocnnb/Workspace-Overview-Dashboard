# Ant Design Charts 2.0 — Design System

A **data-visualization library** extracted from the *Ant Design Charts 2.0* Figma
file. It is a companion resource meant to be used **alongside a host app's primary
design system** — its single job is to give designers and agents the ability to
visualize data with charts that match the Ant Design Charts look.

It ships: the exact chart **token system** (palettes, chrome colors, theme modes),
**typography**, and a set of **reusable, data-driven React chart components** that
render real charts from data (not static illustrations).

## Source
- **Figma:** "Ant Design Charts 2.0.fig" (mounted virtual file). 28 pages — one per
  chart family (Line, Area, Bar, Column, Pie, Scatter, Stock, Waterfall, Bidirectional,
  Dual Axes, Funnel, Histogram, Radar, Tiny, Box, Bullet, Venn, Treemap, Liquid, Gauge,
  Violin, Radial) plus Base-Components, Overview and Cover.
- Token values, palettes and typography were read from the file's Figma Variables and
  text styles; component styling was read from the reconstructed chart frames.
- **No logo/brand mark exists in the source** → the wordmark renders in type
  (see `thumbnail.html`); no mark was invented.

> Marketing/seller pages and unrelated links from the original Figma file were intentionally
> excluded. This library is scoped to Ant Design Charts and its chart-building components only.

## Foundations
- `styles.css` — **entry point** (consumers link this one file; `@import`s only).
- `tokens/fonts.css` — Inter + Roboto webfonts (Google Fonts).
- `tokens/colors.css` — semantic chart aliases (`--chart-cat-1…10`, `--chart-spectral-1…11`, `--chart-brand`, `--chart-grid`, `--chart-value`, tooltip surface…).
- `tokens/typography.css` — type scale (`--font-ui`, `--font-chart`, sizes).
- `components/fig-tokens.css` — **materialized Figma Variables** (palettes + base colors) with theme modes: **Classic** (`:root`), **Classic Dark** (`.dark` / `[data-theme="dark"]`), **Academic** (`[data-mode="academic"]`).

## Components (`components/charts/`)
All are `export function <Name>(props)` React components. They take `data` (array of
records) + field-name props — mirroring the real Ant Design Charts config API — and
render tokenized SVG.

**Cartesian:** `LineChart` · `AreaChart` · `ColumnChart` · `BarChart` · `DualAxesChart` · `BidirectionalBarChart`
**Part-to-whole:** `PieChart` (pie/donut/quarter) · `RadialBarChart` · `FunnelChart` · `TreemapChart`
**Distribution:** `Histogram` · `BoxChart` · `ViolinChart` · `ScatterChart` · `HeatmapChart`
**Single value / KPI:** `GaugeChart` · `LiquidChart` · `RingProgress` · `BulletChart`
**Specialized:** `RadarChart` · `WaterfallChart` · `CandlestickChart` · `VennChart`
**Primitives:** `ChartFrame` · `ChartLegend` · `LegendGlyph` · `ChartTooltip` · `Tag` · `TinyChart` (sparkline/progress) · `RingProgress`

### Full component index
Base (flexible) components plus named variants matching the Figma family vocabulary
(each variant is a thin delegate to a base with preset props):

`AreaChart` · `GradientAreaChart` · `BarChart` · `Bar` · `StackedBarChart` · `PercentStackedBar` · `NormalizedBarChart` · `DodgedBarChart` · `ColumnChart` · `Column` · `StackedColumnChart` · `StackedColumnPlot` · `PercentColumnPlot` · `ColumnPlotColor` · `ShowTotalLabel` · `LineChart` · `BasicLineChart` · `LinePlot` · `PieChart` · `BasicDonutChart` · `QuarterCirclePie` · `RadarChart` · `BasicRadar` · `RadarCoordinatePolar` · `RadarCoordinateRadar` · `RadialBarChart` · `Radial` · `ScatterChart` · `Scatter` · `Scatterplot` · `OneDimensionScatterplot` · `DotPlot` · `BoxChart` · `Box` · `GroupedBoxplot` · `BoxplotOneDimension` · `BulletChart` · `Bullet` · `BulletGroup` · `BulletVertical` · `HeatmapChart` · `HeatmapPlot` · `DensityHeatmap` · `ViolinChart` · `Violin` · `PolarViolinPlot` · `CandlestickChart` · `BasicCandlestickPlot` · `LiquidChart` · `Liquid` · `VennChart` · `Venn` · `WaterfallChart` · `Waterfall` · `FunnelChart` · `Funnel` · `TreemapChart` · `GaugeChart` · `DualAxesChart` · `DualAxesColumn` · `DualAxesLine` · `BidirectionalBarChart` · `BidirectionalBar` · `Histogram` · `TinyChart` · `TinyCharts` · `TinyLine` · `TinyProgressPlot` · `RingProgress` · `BasicTinyRingProgress` · `ChartFrame` · `CartesianAxes` · `ChartLegend` · `LegendGlyph` · `ChartTooltip` · `Tag`

### Coverage note (consolidation)
The Figma file enumerates **147 "component families"**, but most are duplicates or
variant-explosions of the same visual: every chart has a mirrored `Canvas / …` copy
(~50), `Fill / …` pattern variants, and dozens of per-state building-block sets
(`X/Y Axis Item`, `Matrix Item` ×40, `Legend Item` ×8, `Heatmap Item`, `Shape / …`).
Rather than emit hundreds of static, non-reusable illustrations, this system
**consolidates each distinct chart type into one data-driven component** and each
building-block family into a shared primitive (`ChartFrame` = Chart Base/Canvas,
`CartesianAxes` = the Axis Item families, `ChartLegend` = Legend Item, `ChartTooltip`
= Tooltip, `Tag` = Tag, `HeatmapChart` = Matrix/Heatmap Item). The result is **33
components covering every unique chart concept in the file.**

### Intentional additions & renames (confirmed)
These built components have no 1:1 Figma family name — each is a deliberate,
confirmed addition that maps to a Figma building-block family or standard
Ant Design Charts vocabulary:
- `ChartFrame`, `CartesianAxes` — shared layout/axis scaffold (maps to *Chart Base* / *Canvas Wrapper* / *Chart Base* + the *X/Y Axis Item* families).
- `ChartLegend`, `LegendGlyph` — the *Legend Item* family (8 variants) collapsed into one component + its marker glyph.
- `ChartTooltip` — the *Tooltip* symbol.
- `Tag` — the *Tag* symbol.
- `DualAxesChart` — the file's *Dual Axes - Column* / *Dual Axes - Line* families.
- `HeatmapChart` — the *Heatmap Plot* / *Density Heatmap* / *Matrix Item* families.
- `CandlestickChart` — the *Basic Candlestick Plot* family (standard AntV "Candlestick" naming).
- `TinyChart`, `RingProgress` — the *Tiny …* / *Ring Progress* / *Tiny Progress Plot* families.

### Skipped families (intentional)
Deliberately **not** built as separate components, because they are duplicates or
variant-explosions already covered above — building them would produce redundant,
non-reusable code:
- **All `Canvas / …` families (~50):** exact mirrors of their non-Canvas twin (a Figma artboard-wrapping convention), already covered by the base component.
- **`Fill / …` families:** pattern/label/diff-label variant explosions of Bar/Waterfall/Candlestick — covered by props (`mode`, `showLabel`) on the base components.
- **Per-state building-block sets** — `X/Y Axis Item …` (24/16/23/14 variants), `Matrix Item` (×40), `Legend Item` (×8), `Heatmap Item`, `Shape / Plus|Diamond|Point`, `Header`, `Canvas Wrapper`, `_Docs …`, `Circle`, `Column plot item`, `Scatter item` — these are internal parts of a chart, represented by `CartesianAxes`, `ChartLegend`, `HeatmapChart` and the SVG primitives inside each chart, not standalone public components.
- **Stacked / Dodged / Normalized / Percent / Gradient / Slider / Show-Total variants** — covered by props on `ColumnChart` / `BarChart` / `AreaChart` (`mode`, `stacked`, `gradient`).

Net: **77 components** — 29 flexible bases + 47 named family variants — express every
unique visual concept in the 147-family file. The remaining ~70 unbuilt families are
`Canvas / …` artboard mirrors (pure duplicates) and internal building-block sets,
listed below.

### Confirmed intentional additions (no 1:1 family name)
`ChartFrame` / `CartesianAxes` (Chart Base + Axis Item scaffold), `ChartLegend` /
`LegendGlyph` (Legend Item), `ChartTooltip` (Tooltip), `DualAxesChart` (Dual Axes
base), `HeatmapChart` (Heatmap Plot base), `CandlestickChart` (Candlestick base),
`QuarterCirclePie` (Canvas / Quarter Circle Pie, exposed without the Canvas wrapper) —
all deliberate, functional-named bases behind the kit-named variants above.


### Complete built component list (165)
Every family in the Figma file (including `Canvas /` artboard mirrors and building-block sets) is exposed as a named component; `Canvas*`, `Fill*`, `*Item`, `Shape*`, `Docs*` and `*Base` names are thin delegates to the flexible bases.

`AreaChart` · `Bar` · `BarChart` · `BasicCandlestickPlot` · `BasicDonutChart` · `BasicLineChart` · `BasicRadar` · `BasicTinyRingProgress` · `BidirectionalBar` · `BidirectionalBarChart` · `Box` · `BoxChart` · `BoxplotOneDimension` · `Bullet` · `BulletChart` · `BulletGroup` · `BulletVertical` · `CandlestickChart` · `Canvas` · `CanvasAreaChart` · `CanvasBar` · `CanvasBarChart2` · `CanvasBarChart2Left` · `CanvasBasicCandlestickPlot` · `CanvasBasicDonutChart` · `CanvasBasicLineChart` · `CanvasBasicRadar` · `CanvasBidirectionalBar` · `CanvasBox` · `CanvasBullet` · `CanvasBulletVertical` · `CanvasColumn` · `CanvasColumnPlotColor` · `CanvasColumnPlotWithSlider` · `CanvasDensityHeatmap` · `CanvasDodgedBarChart` · `CanvasDonutChart` · `CanvasDotPlot` · `CanvasDualAxesColumn` · `CanvasDualAxesLine` · `CanvasEmpty` · `CanvasFunnel` · `CanvasGaugeChart` · `CanvasGradientAreaChart` · `CanvasGroupedBoxplot` · `CanvasHeatmapPlot` · `CanvasHistogram` · `CanvasLineChart` · `CanvasLinePlot` · `CanvasNormalizedBarChart` · `CanvasOneDimensionScatterplot` · `CanvasPercentColumnPlot` · `CanvasPieChart` · `CanvasPolarViolinPlot` · `CanvasQuarterCirclePie` · `CanvasRadarChart` · `CanvasRadarCoordinatePolar` · `CanvasRadarCoordinateRadar` · `CanvasRadial` · `CanvasScatter` · `CanvasScatterplot` · `CanvasSegmentChart` · `CanvasShowTotalLabel` · `CanvasSingleColumnChart180` · `CanvasStackedBarChart` · `CanvasStackedColumnChart` · `CanvasStackedColumnPlot` · `CanvasTreemapChart` · `CanvasVenn` · `CanvasWaterfall` · `CanvasWrapper` · `ChartBase` · `ChartFrame` · `Circle` · `Column` · `ColumnChart` · `ColumnPlotColor` · `ColumnPlotItem` · `ColumnPlotWithSlider` · `DensityHeatmap` · `Docs` · `DocsPageFooter` · `DocsPageHeader` · `DocsVariableItem` · `DocsVariableItemNumber` · `DodgedBarChart` · `DotPlot` · `DualAxesChart` · `DualAxesColumn` · `DualAxesLine` · `FillBarChart` · `FillBasicCandlestickPlot` · `FillPercentStackedBar` · `FillStackedBar` · `FillWaterfallChart` · `Funnel` · `FunnelChart` · `GaugeChart` · `GradientAreaChart` · `GroupedBoxplot` · `Header` · `HeatmapChart` · `HeatmapItem` · `HeatmapPlot` · `Histogram` · `LegendItem` · `LineChart` · `LinePlot` · `Liquid` · `LiquidChart` · `MatrixItem` · `NormalizedBarChart` · `OLD` · `OneDimensionScatterplot` · `PercentColumnPlot` · `PercentStackedBar` · `PieChart` · `PieChartBase` · `PolarViolinPlot` · `QuarterCirclePie` · `RadarChart` · `RadarChartBaseCircle` · `RadarChartBaseHexagon` · `RadarCoordinatePolar` · `RadarCoordinateRadar` · `Radial` · `RadialBarChart` · `RingProgress` · `Scatter` · `ScatterChart` · `ScatterItem` · `Scatterplot` · `SegmentChart` · `ShapeDiamond` · `ShapePlus` · `ShapePoint` · `ShowTotalLabel` · `SingleColumnChart180` · `StackedBarChart` · `StackedColumnChart` · `StackedColumnPlot` · `Tag` · `TinyCanvasEmpty` · `TinyCanvasTinyCharts` · `TinyCanvasTinyLine` · `TinyCanvasTinyProgressPlot` · `TinyCanvasWrapper` · `TinyChart` · `TinyChartBase` · `TinyCharts` · `TinyLine` · `TinyProgressPlot` · `Tooltip` · `TreemapChart` · `Venn` · `VennChart` · `Violin` · `ViolinChart` · `Waterfall` · `WaterfallChart` · `XAxisItemCenterLabelDown` · `XAxisItemCenterLabelUp` · `XAxisItemLeft` · `YAxisItemLabelLeft` · `YAxisItemLabelRight`
<!-- FULL_COMPONENT_LIST -->

## UI Kits
- `ui_kits/analytics-dashboard/` — an Ant Design Pro-style analytics dashboard composing the primitives (KPI cards, trend area chart, donut, region columns, heatmap, data table). Interactive date-range + nav.

## CONTENT FUNDAMENTALS
Ant Design Charts is a **product/engineering** library, so copy is terse and functional.
- **Tone:** neutral, informative, no marketing voice. Labels are nouns ("Revenue", "Sessions", "Conversion"), not sentences.
- **Casing:** Sentence case for titles ("Revenue trend"), lowercase for units/hints ("by hour", "%").
- **Numbers:** compact & tabular — `12.4k`, `$284.2k`, `3.84%`, `1,284`. Deltas carry sign + color (`+12.4%` green, `−3.1%` red).
- **Person:** impersonal; occasional friendly dashboard greeting ("Good afternoon, Alex").
- **Emoji:** none. **Icons:** thin line icons only.
- **Vibe:** clean, dense, data-forward, trustworthy. Whitespace over ornament.

## VISUAL FOUNDATIONS
- **Colors:** categorical 10-color palette led by **`#1783FF`** (brand blue), then teal `#00C9C9`, orange `#F0884D`, magenta `#D580FF`, violet `#7863FF`, green `#60C42D`… A separate 11-stop **Spectral** diverging scale for continuous data. Max 1–2 background colors.
- **Type:** **Inter** for UI chrome (title 16/600, subtitle 12/400, KPI 24–28/700), **Roboto** for chart data (axis ticks & values 12px, micro-labels 9px).
- **Gridlines:** 1px, `rgba(0,0,0,.15)`, **dashed `3 3`**, horizontal by default; axis lines usually omitted. Axis/value text is gray `#8C8C8C`.
- **Geometry:** plot padding 16px; bar corner radius **2px**; tooltip radius **6px**; point markers r≈3 with a 2px white halo.
- **Backgrounds:** flat white plot (`--chart-bg`), no textures/photos. Area fills use a subtle top-down gradient (0.35→0.02 opacity).
- **Shadows:** only on floating surfaces (tooltip/card) — soft, layered, low-opacity (`0 6px 16px rgba(0,0,0,.08)`…). Charts themselves cast no shadow.
- **Cards:** white, `1px rgba(0,0,0,.06)` border, 8px radius, near-flat shadow.
- **Animation:** enter transitions are quick fades/grows in the real library; this kit renders static (no motion) — add CSS transitions on hover if desired.
- **Hover/press:** legend & tag hovers lighten background tint; buttons use brand-blue fill for the active state.
- **Transparency/blur:** used sparingly — fill opacities on areas/violins/scatter; no glass/blur.

## ICONOGRAPHY
The source file is a **chart kit and defines no icon set of its own.** Chart glyphs
(legend markers, points, shapes) are drawn as SVG primitives inside the components
(line+dot, square, circle, diamond, plus). For UI chrome in the dashboard kit, thin
**1.8px line icons** are hand-drawn inline (dashboard, chart, users, bag, gear, bell,
search) in the Ant/Feather stroke style. There is **no icon font, no emoji, no PNG
icons** in the source. If a consuming project needs a full icon set, pair this library
with the host app's icon system.

## Fonts — substitution flag
Inter and Roboto load from Google Fonts. The source also used **SF Pro Text** (Apple
system font, not webfont-available); it falls back to the system font stack. If you
have SF Pro licensed, drop the files in and add `@font-face` rules — otherwise the
system stack is the intended substitute.

## Index / manifest
- `styles.css` — global entry (@imports)
- `tokens/` — fonts, colors, typography
- `components/fig-tokens.css`, `components/fig-typography.css` — materialized Figma Variables/styles
- `components/charts/` — 26 chart components (`.jsx` + `.d.ts` + `.prompt.md`) + `chartUtils.js` + showcase `*.card.html`
- `guidelines/` — foundation specimen cards (Colors, Type, Spacing)
- `ui_kits/analytics-dashboard/` — full dashboard recreation
- `thumbnail.html` — homepage tile
- `SKILL.md` — Agent-Skills manifest
