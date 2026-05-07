# PDS Product Viewer — Design and Requirements Document

> **Version:** 1.0-DRAFT  
> **Date:** 2026-04-30  
> **Author:** NASA PDS Engineering Node  
> **Status:** Initial Draft — for community review

---

## Table of Contents

- [1. Executive Summary](#1-executive-summary)
- [2. Requirements Traceability Matrix](#2-requirements-traceability-matrix)
- [3. Reverse Engineering Analysis](#3-reverse-engineering-analysis)
  - [3.1 Summary / Navigation View](#31-summary--navigation-view)
  - [3.2 Label View](#32-label-view)
  - [3.3 Table View](#33-table-view)
  - [3.4 Image View](#34-image-view)
  - [3.5 Plot View](#35-plot-view)
  - [3.6 Histogram View](#36-histogram-view)
  - [3.7 Header View](#37-header-view)
  - [3.8 Theming / Styling](#38-theming--styling)
  - [3.9 PDS3 Support](#39-pds3-support)
- [4. Functional Requirements (New Tool)](#4-functional-requirements-new-tool)
  - [4.1 v1 Requirements](#41-v1-requirements)
  - [4.2 v1.x Requirements](#42-v1x-requirements)
  - [4.3 Phase 2+ Requirements](#43-phase-2-requirements)
- [5. Non-Functional Requirements](#5-non-functional-requirements)
- [6. Architecture Design](#6-architecture-design)
  - [6.1 High-Level Architecture Diagram](#61-high-level-architecture-diagram)
  - [6.2 Reader Interface Contract](#62-reader-interface-contract)
  - [6.3 Backend API Design](#63-backend-api-design)
  - [6.4 Frontend Component Architecture](#64-frontend-component-architecture)
  - [6.5 State Management](#65-state-management)
- [7. Tech Stack Trade Study](#7-tech-stack-trade-study)
- [8. Client-Side vs. Server-Side Reader Trade Study](#8-client-side-vs-server-side-reader-trade-study)
- [9. PDS Ecosystem Integration Diagram](#9-pds-ecosystem-integration-diagram)
- [10. UI/UX Design Principles](#10-uiux-design-principles)
- [11. Migration Path](#11-migration-path)
- [12. Risks and Mitigations](#12-risks-and-mitigations)
- [13. Glossary](#13-glossary)

---

## 1. Executive Summary

### Purpose

The **PDS Product Viewer** is the next-generation canonical tool for opening, inspecting, and visualizing NASA Planetary Data System (PDS) archival data products. It replaces three existing viewers:

| Legacy Tool | Stack | Limitation |
|---|---|---|
| **pds-view-legacy** (PDSView) | Python 2.7 / PyQt4 / matplotlib | End-of-life runtime, desktop-only |
| **pds4_tools viewer** | Python 2.7–3.6+ / Tkinter / matplotlib | Desktop-only, no cloud deployment |
| **ds-view** (Java) | Java / Swing | Deprecated, difficult to maintain |

The new PDS Product Viewer unifies and exceeds the combined capabilities of all three tools while being deployable as **both** a local desktop application (browser-based with a local backend) and a cloud-hosted web service.

### Requirements Traceability

This tool addresses the following NASA PDS high-level requirements:

- **3.3.2** — Capability for opening and inspecting the contents of PDS archival products
- **3.3.5** — Tools for visualizing selected archival products
- **L4.PRP.5** — Label content as text, data as text/binary, data as image form

### Phased Delivery Approach

| Phase | Scope | Timeline Target |
|---|---|---|
| **v1** (Tier 2) | Feature parity with pds-view-legacy + pds4_tools viewer for PDS4 products; hybrid web/local architecture | Baseline delivery |
| **v1.x** (Tier 3) | Light analysis features: statistics, plotting from tables, side-by-side comparison, session persistence | Incremental releases |
| **Phase 2+** | PDS3 support, spectra, S3/cloud-native storage, Registry API integration, band math, coordinate overlays, annotation tools | Follow-on development |

---

## 2. Requirements Traceability Matrix

| PDS Req | Description | Viewer Feature Categories | Requirement IDs |
|---|---|---|---|
| **3.3.2** | Open and inspect contents of PDS archival products | Summary/Navigation, Label View, Table View, Header View, File Open (local + URL) | FR-NAV-*, FR-LBL-*, FR-TBL-*, FR-HDR-* |
| **3.3.5** | Visualize selected archival products | Image View, Plot View, Histogram View, Colormap, Normalization, Zoom/Pan | FR-IMG-*, FR-PLT-*, FR-HST-* |
| **L4.PRP.5** | Label as text, data as text/binary, data as image | Label XML/Tree View, Table raw/formatted toggle, Image rendering | FR-LBL-001, FR-TBL-003, FR-IMG-001 |

### Detailed Traceability

| Req ID | Feature | PDS Req | Source Tool(s) | Phase |
|---|---|---|---|---|
| FR-NAV-001 | Structure list with index, name, type, dimensions | 3.3.2 | Both | v1 |
| FR-NAV-002 | Per-structure action buttons (Label, Table, Plot, Image, Text) | 3.3.2 | pds4_tools | v1 |
| FR-NAV-003 | Lazy loading support | 3.3.2 | pds4_tools | v1 |
| FR-NAV-004 | Open from URL (HTTP/HTTPS) | 3.3.2 | pds4_tools | v1 |
| FR-NAV-005 | Recently opened files | 3.3.2 | Both | v1 |
| FR-NAV-006 | Drag-and-drop file opening | 3.3.2 | pds-view-legacy | v1 |
| FR-LBL-001 | Tree view with collapsible elements | L4.PRP.5 | pds4_tools | v1 |
| FR-LBL-002 | XML raw view with pretty-print toggle | L4.PRP.5 | pds4_tools | v1 |
| FR-LBL-003 | 15+ label section filters | 3.3.2 | pds-view-legacy | v1 |
| FR-LBL-004 | Search with case-sensitive option | 3.3.2 | pds-view-legacy | v1 |
| FR-LBL-005 | Search with auto-expand to matching element | 3.3.2 | pds4_tools | v1 |
| FR-TBL-001 | Virtual scrolling / windowed rendering | L4.PRP.5 | Both | v1 |
| FR-TBL-002 | Field definition tooltips on column headers | 3.3.2 | pds4_tools | v1 |
| FR-TBL-003 | Field format toggle (formatted vs raw) | L4.PRP.5 | pds4_tools | v1 |
| FR-TBL-004 | Group detection and color-coded column backgrounds | 3.3.2 | pds-view-legacy | v1 |
| FR-TBL-005 | Sub-table drill-down for multi-dimensional fields | 3.3.2 | pds4_tools | v1 |
| FR-TBL-006 | Search: single value, range, type-aware | 3.3.2 | pds-view-legacy | v1 |
| FR-TBL-007 | CSV export | 3.3.2 | Both | v1 |
| FR-TBL-008 | Multiple export formats (fixed-width, CSV, tab, custom delimiter) | 3.3.2 | pds4_tools | v1 |
| FR-IMG-001 | 2D image display with colormap support | 3.3.5 | Both | v1 |
| FR-IMG-002 | Full matplotlib colormap library + invert | 3.3.5 | pds-view-legacy | v1 |
| FR-IMG-003 | Normalization/scaling (Linear, Log, Squared, Square Root) | 3.3.5 | Both | v1 |
| FR-IMG-004 | Z-scale auto-scaling | 3.3.5 | pds4_tools | v1 |
| FR-IMG-005 | Scale limits: min/max, zscale, manual | 3.3.5 | pds4_tools | v1 |
| FR-IMG-006 | 17 interpolation modes | 3.3.5 | pds-view-legacy | v1 |
| FR-IMG-007 | Colorbar: horizontal, vertical, hide | 3.3.5 | Both | v1 |
| FR-IMG-008 | Axis ticks: show/hide/x-only/y-only | 3.3.5 | Both | v1 |
| FR-IMG-009 | Zoom with aspect ratio modes (image, array, manual) | 3.3.5 | pds4_tools | v1 |
| FR-IMG-010 | Zoom to fit | 3.3.5 | pds4_tools | v1 |
| FR-IMG-011 | Pan support | 3.3.5 | pds4_tools | v1 |
| FR-IMG-012 | Rotation in 90° increments | 3.3.5 | pds4_tools | v1 |
| FR-IMG-013 | Axis inversion | 3.3.5 | pds4_tools | v1 |
| FR-IMG-014 | Display Dictionary orientation support | 3.3.5 | pds4_tools | v1 |
| FR-IMG-015 | Special_Constants masking | 3.3.5 | pds4_tools | v1 |
| FR-IMG-016 | RGB image support with channel selection | 3.3.5 | pds-view-legacy | v1 |
| FR-IMG-017 | RGB band configuration from Color_Display_Settings | 3.3.5 | pds4_tools | v1 |
| FR-IMG-018 | 3D cube band navigation (next/previous/direct) | 3.3.5 | Both | v1 |
| FR-IMG-019 | Hold slider position across band changes | 3.3.5 | pds-view-legacy | v1 |
| FR-IMG-020 | Image-to-table spatial sync (RectangleSelector) | 3.3.5 | pds-view-legacy | v1 |
| FR-IMG-021 | Table-to-image bounding box | 3.3.5 | pds-view-legacy | v1 |
| FR-IMG-022 | DPI control | 3.3.5 | pds-view-legacy | v1 |
| FR-IMG-023 | Image save to file | 3.3.5 | Both | v1 |
| FR-IMG-024 | Freeze/thaw display for batch updates | 3.3.5 | pds4_tools | v1 |
| FR-IMG-025 | Mouse pixel value display | 3.3.5 | pds4_tools | v1 |
| FR-IMG-026 | Matplotlib navigation toolbar | 3.3.5 | Both | v1 |
| FR-PLT-001 | Multi-series line/scatter plots from table fields | 3.3.5 | pds4_tools | v1 |
| FR-PLT-002 | Axis selection dialog (x, y, x_err, y_err, row number) | 3.3.5 | pds4_tools | v1 |
| FR-PLT-003 | Line options (style, width, color, visibility) | 3.3.5 | pds4_tools | v1 |
| FR-PLT-004 | Point/marker options (style, size, color, frequency, visibility) | 3.3.5 | pds4_tools | v1 |
| FR-PLT-005 | Error bars (vertical, horizontal, style/width/color) | 3.3.5 | pds4_tools | v1 |
| FR-PLT-006 | Axis scaling (linear, log, symlog per axis) | 3.3.5 | pds4_tools | v1 |
| FR-PLT-007 | Axis limits (intelligent, auto, tight, manual) | 3.3.5 | pds4_tools | v1 |
| FR-PLT-008 | Grid (major/minor, line style, color) | 3.3.5 | pds4_tools | v1 |
| FR-PLT-009 | Ticks (direction, major/minor visibility, tick labels) | 3.3.5 | pds4_tools | v1 |
| FR-PLT-010 | Title and axis labels with font/color customization | 3.3.5 | pds4_tools | v1 |
| FR-PLT-011 | Color inversion (invert all plot colors) | 3.3.5 | pds4_tools | v1 |
| FR-PLT-012 | Plot enlarge/shrink | 3.3.5 | pds4_tools | v1 |
| FR-PLT-013 | Pan and rectangle zoom | 3.3.5 | pds4_tools | v1 |
| FR-HST-001 | Standard histogram of table/image data | 3.3.5 | pds-view-legacy | v1 |
| FR-HST-002 | KDE histogram | 3.3.5 | pds-view-legacy | v1 |
| FR-HDR-001 | Searchable text display for parsable headers | 3.3.2 | pds4_tools | v1 |

---

## 3. Reverse Engineering Analysis

This section catalogs every user-facing feature found in both existing tools, based on detailed source code analysis of:

- **pds-view-legacy** — `pds_view/View.py` (3,072 lines), `Model.py` (711 lines), `Delegate.py`, `searchLabelDialog.py`, `searchTableDialog.py`, `Translate.py`, `styleSheets/`
- **pds4_tools_prototype** — `pds4_tools/viewer/` package: `core.py` (1,186 lines), `image_view.py` (3,042 lines), `table_view.py` (886 lines), `label_view.py` (291 lines), `plot_view.py` (3,129 lines), `summary_view.py` (1,231 lines), `header_view.py` (62 lines)

### 3.1 Summary / Navigation View

| Feature | pds-view-legacy | pds4_tools | Implementation Notes |
|---|:---:|:---:|---|
| Structure list with Index, Name, Type, Dimensions | ✓ | ✓ | Both use `pds4_read()` with `lazy_load=True` to read structure metadata. pds-view-legacy uses `SummaryTable(QTableWidget)` in `View.py:2685`; pds4_tools uses `StructureListWindow` in `summary_view.py:40`. |
| Per-structure action buttons (Label, Table, Plot, Image, Text) | — | ✓ | pds4_tools creates individual buttons per structure: Label, Table, Plot, Image, Text (for headers). See `summary_view.py:313–335`. |
| Summary tab with "View" button per structure | ✓ | — | pds-view-legacy uses a single "View" `QPushButton` per row in `SummaryTable.set_summary_data()` at `View.py:2714`. Emits `SummaryTableTriggered` signal to `handle_view_clicked`. |
| Lazy loading support | — | ✓ | pds4_tools: `StructureListWindow.__init__()` accepts `lazy_load` parameter; `reify_structures()` reads data on demand with size warnings for large tables. pds-view-legacy always calls `pds4_read(lazy_load=True)` in `Model.py:64` but does not expose lazy/eager toggle. |
| Open from URL (HTTP/HTTPS) | — | ✓ | pds4_tools supports URL input via its reader layer (`data_access.py` handles URL download). pds-view-legacy is limited to local filesystem. |
| Recently opened files | ✓ | ✓ | pds-view-legacy uses `QSettings` to persist recent files list (`View.py:140, 1043–1073`). pds4_tools uses `cache.py` module (`write_recently_opened`, `get_recently_opened`). |
| Drag-and-drop file opening | ✓ | — | pds-view-legacy: `self.setAcceptDrops(True)` in `View.py:169`. Mac drag-to-app support is commented out in pds4_tools `core.py:73–82` (PyInstaller limitation). |
| Multiple file open | ✓ | ✓ | pds-view-legacy uses `QFileDialog.getOpenFileNames()` for multi-select. pds4_tools opens one label per summary window but supports multiple windows simultaneously. |

### 3.2 Label View

| Feature | pds-view-legacy | pds4_tools | Implementation Notes |
|---|:---:|:---:|---|
| Tree view with collapsible elements | — | ✓ | `LabelTreeViewWindow` in `label_view.py:145` uses `TreeView` widget from `widgets/tree.py`. Elements are expandable/collapsible. Label dict is converted from XML via `label.to_dict()`. |
| XML raw view with pretty-print toggle | — | ✓ | `LabelXMLWindow` in `label_view.py:235`. Has `pretty_print` `BooleanVar` menu option. Accessible via "Show XML Label" command in tree view. |
| Label section filters | ✓ (15+) | ✓ (10) | **pds-view-legacy** (`View.py:296–301`): Object Label, Full Label, Identification Area, Observation Area, Discipline Area, Mission Area, File Info, File Area Observational, Statistics, Reference List, Display Settings, Spectral Characteristics. **pds4_tools** (`label_view.py:33–36`): full label, object label, identification area, observation area, discipline area, mission area, file area, display settings, spectral characteristics. |
| Search with case-sensitive option | ✓ | — | `searchLabelDialog.py:45`: `SearchLabelDialog` with `case_sensitive_check_box`. Searches all label key-value pairs and displays colored results with match counts. |
| Search with auto-expand to matching element | — | ✓ | `LabelTreeViewWindow._do_search()` at `label_view.py:209–232`. On finding a match, calls `parent.maximize()` on all ancestor elements to reveal the match, then `self._text_pad.see(matching_result[1])`. |
| Searchable text (Find/Find Next) | — | ✓ | Base class `SearchableTextWindowMixIn` in `core.py` provides generic search with highlight and Find Next across label and header views. |

### 3.3 Table View

| Feature | pds-view-legacy | pds4_tools | Implementation Notes |
|---|:---:|:---:|---|
| Virtual scrolling / windowed rendering | ✓ | ✓ | **pds-view-legacy**: Uses `QAbstractTableModel` subclasses (`TwoDImageModel`, `TableModel` in `Model.py`). Qt handles virtualization natively via model/view. **pds4_tools**: `TabularViewWindow` in `table_view.py` manually draws only visible rows/columns using `_draw_data` / `_erase_data` with physical row/column tracking, scrollbar-driven updates, and deferred widget destruction (lines 151–263). |
| Field format toggle (formatted vs raw) | — | ✓ | `table_view.py:58`: `display_data_as_formatted` `BooleanVar`. Menu option "Use field format" / "Ignore field format" at line 132–136. |
| Field definition tooltips on column headers | — | ✓ | `FieldDefinitionToolTip` class instantiated at `table_view.py:176` for each column header entry widget. Shows full field metadata on hover. |
| Group detection and color-coded column backgrounds | ✓ | — | `TableModel.findGroups()` at `Model.py:543` traverses table fields to detect PDS4 group fields (nested arrays). `GroupDelegate` in `Delegate.py:41` paints group columns with alternating background colors from `group_bg_dict_default` (4 shades of gray) or theme-specific palettes. |
| Sub-table drill-down for multi-dimensional array fields | — | ✓ | `table_view.py:279–292`: When a data point is array-like with length > 1, a "Table" button replaces the cell value. Clicking it opens a new `TabularViewWindow` via `array_like_to_table()` with the sub-array data. |
| Search: single value, range, type-aware (int/float/string) | ✓ | — | `searchTableDialog.py:48`: `SearchTableDialog` with combo box for data type selection (`integer`, `float`, `string`), single value search, range search (start/end), "Locations" button to highlight matches in table, and "Distribution" button for histogram of results. |
| CSV export | ✓ | ✓ | **pds-view-legacy**: `TwoDImageModel.write_table_to_csv()` at `Model.py:355`. **pds4_tools**: CSV is one of the `DataExportWindow` format options. |
| Multiple export formats (fixed-width, CSV, tab, custom delimiter) | — | ✓ | `DataExportWindow` in `summary_view.py:764`. Radiobutton selection: Fixed Width, Comma-Separated, Tab-Separated, User-Defined Separator with custom delimiter entry field. Export via `_export_data()` at line 970. |

### 3.4 Image View

| Feature | pds-view-legacy | pds4_tools | Implementation Notes |
|---|:---:|:---:|---|
| 2D image display with colormap support | ✓ | ✓ | Both use matplotlib's `imshow()`. pds-view-legacy embeds via `FigureCanvasQTAgg` (`View.py:54`); pds4_tools via custom `FigureCanvas` TK widget (`image_view.py:61`). |
| Full matplotlib colormap library + invert | ✓ | ✓ | **pds-view-legacy** (`View.py:475`): 13 quick-access colormaps (gray, Reds, Greens, Blues, hot, afmhot, gist_heat, cool, coolwarm, jet, rainbow, hsv, Paired) plus "All" submenu from `plt.cm.datad`. Invert via `_r` suffix at `View.py:903`. **pds4_tools** (`image_view.py:825`): 12 quick-access colormaps plus All Colors submenu and Invert Colormap checkbox. |
| Normalization/scaling | ✓ | ✓ | **pds-view-legacy** (`View.py:437–452`): Linear (`mpl.colors.Normalize`), Logarithmic (`mpl.colors.LogNorm`), Squared (`PowerNorm(gamma=2.0)`), Square Root (`PowerNorm(gamma=0.5)`). **pds4_tools** (`image_view.py:787`): linear, log, squared, square root with `PowerNorm` compatibility check. |
| Z-scale auto-scaling | — | ✓ | `image_view.py:802`: Scale limits include 'zscale' option using `extern/zscale.py` (IRAF-style z-scale algorithm). |
| Scale limits: min/max, zscale, manual | — | ✓ | `image_view.py:98`: `scale_limits` StringVar with 'min max' default. Scale Parameters dialog (`ScaleParametersWindow`) for manual min/max entry at line 819. |
| 17 interpolation modes | ✓ | — | `View.py:389–391`: none, nearest, bilinear, bicubic, spline16, spline36, hanning, hamming, hermite, kaiser, quadric, catrom, gaussian, bessel, mitchell, sinc, lanczos. |
| Colorbar: horizontal, vertical, hide | ✓ | ✓ | **pds-view-legacy** (`View.py:404–414`): Three exclusive radio actions. Toggle via toolbar button at `View.py:746`. **pds4_tools** (`image_view.py:858–872`): `show_colorbar` BooleanVar + `colorbar_orient` StringVar. |
| Axis ticks: show/hide/x-only/y-only | ✓ | ✓ | **pds-view-legacy** (`View.py:418–432`): Show, Hide, Show X-Tick, Show Y-Tick. **pds4_tools** (`image_view.py:882–888`): Show X, Show Y, Show XY ticks plus Show Image Border option. |
| Zoom with aspect ratio modes (image, array, manual) | — | ✓ | `image_view.py:100–101`: `zoom_level` and `mode` menu options. Image mode preserves aspect ratio, array mode ignores it, manual allows free scaling. Zoom levels from 1/32 to 32 (line 923). |
| Zoom to fit | — | ✓ | `image_view.py:906`: "Zoom to Fit" command calls `zoom_to_fit()` method (line 393+). |
| Pan support | — | ✓ | `image_view.py:105, 910`: `pan` BooleanVar. When enabled, mouse drag pans the image. |
| Rotation in 90° increments | — | ✓ | `image_view.py:103`: `rotation_angle` DoubleVar, traces `_update_rotation` callback. |
| Axis inversion | — | ✓ | `image_view.py:102`: `invert_axis` StringVar with 'none' default. Supports x, y, or both axis inversion. |
| Display Dictionary orientation support | — | ✓ | `image_view.py:104, 424–492`: `orientation` StringVar ('display' or 'storage'). Reads `Display_Direction` from PDS4 Display Dictionary for `horizontal_display_axis` and `vertical_display_axis`. Falls back to storage order with warning if Display Settings are invalid. |
| Special_Constants masking | — | ✓ | `image_view.py:99, 127–141`: `mask_special` BooleanVar. When enabled, calls `structure.as_masked().data` to apply numpy masked array using PDS4 Special_Constants metadata. |
| RGB image support with channel selection | ✓ | ✓ | **pds-view-legacy** (`View.py:825–848`): 7 RGB options — RGB, R, G, B, RG, RB, GB — via `rgb_options()` constructing uint8 arrays from channels. **pds4_tools** (`image_view.py:183–195`): RGB mode from `Color_Display_Settings` with `set_rgb_bands()` and RGB colormap option. |
| RGB band configuration from Color_Display_Settings | — | ✓ | `image_view.py:465–478`: Reads `color_display_axis` from `Color_Display_Settings` in PDS4 Display Dictionary. Sets `color_axis` for correct RGB band ordering. |
| 3D cube band navigation (next/previous/direct entry) | ✓ | ✓ | **pds-view-legacy** (`View.py:336–341`): "Select next band" / "Select previous band" actions. Band number display with direct entry in toolbar. **pds4_tools** (`image_view.py:773–779`): Frame menu with "Data Cube", "Next Frame", "Previous Frame" commands. `DataCubeWindow` for direct slice selection. |
| Hold slider position for zoom/pan persistence across band changes | ✓ | — | `View.py:89, 1417, 1928`: `hold_position_checked` class variable with checkbox in toolbar. When checked, scroll/zoom position is maintained when advancing bands. |
| Image-to-table spatial sync (RectangleSelector) | ✓ | — | `View.py:52, 1336–1351`: Uses matplotlib `RectangleSelector` widget. Callback `line_select_callback` draws a bounding box on the image and calls `make_selection(x1, y1, x2, y2)` to select corresponding cells in the table widget. |
| Table-to-image bounding box | ✓ | — | `View.py:328–334`: "Show rectangular table selection on image" action. Reads selected table cells and draws a `plt.Rectangle` patch on the image axes. |
| DPI control | ✓ | — | `View.py:231, 1843–1846`: DPI label and text input in toolbar. Default 72.0 dpi. Used for both rendering and image save (`figure.savefig(dpi=self._settings['dpi'])`). |
| Image save to file | ✓ | ✓ | **pds-view-legacy** (`View.py:1036–1041`): `figure.savefig()` as PNG. **pds4_tools** (`image_view.py:767`): "Save Image" in File menu via `_save_file_box()`. |
| Freeze/thaw display for batch updates | — | ✓ | `image_view.py:56–58, 737–760`: `_freeze_display_counter` tracks nested freeze/thaw calls. `freeze_display()` prevents canvas redraws; `thaw_display()` resumes rendering. Used to avoid flicker during multi-step operations (e.g., `reset_view()`). |
| Mouse pixel value display | — | ✓ | `image_view.py:80, 214–217`: Header widgets for x, y, value. `_update_mouse_pixel_value` bound to `motion_notify_event` on MPL canvas. Shows coordinates and pixel value under cursor. |
| Matplotlib navigation toolbar | ✓ | ✓ | Both embed MPL's built-in navigation toolbar (zoom rectangle, pan, home, save). pds-view-legacy: `NavigationToolbar2QT` at `View.py:55`. pds4_tools: via `FigureCanvas` and MPL TK backend. |

### 3.5 Plot View

*Source: pds4_tools only — `plot_view.py` (3,129 lines)*

| Feature | Implementation Notes |
|---|---|
| Multi-series line/scatter plots from table fields | `PlotViewWindow.load_table()` accepts `table_structure` and `axis_selections` (field indices for x, y, x_err, y_err or 'row' for row number). Multiple series can be added to the same plot via repeated `load_table()` calls. |
| Axis selection dialog | `_Series` class stores axis selections. Dialog allows choosing x, y fields from table columns plus optional x_err and y_err fields. |
| Line options: style, width, color, visibility | `get_line_options()` at `plot_view.py:262–273`: Returns line style (from `get_mpl_linestyles()`), width, color (hex), and visibility for each series. |
| Point/marker options: style, size, color, frequency, visibility | `get_point_options()` at `plot_view.py:276–288`: Marker style (from `get_mpl_markerstyles()`), size, face color, `markevery` frequency, visibility. |
| Error bars: vertical and horizontal, style/width/color customization | `get_error_bar_options()` at `plot_view.py:291–328`: Each series stores `error_lines` and `error_caps` for both vertical and horizontal error bars. Style, width, color are configurable. |
| Axis scaling: linear, log, symlog per axis independently | `plot_view.py:77`: `axis_scaling` StringVar with default 'linear-linear'. Supports independent scaling per axis. |
| Axis limits: intelligent, auto, tight, manual | `plot_view.py:76`: `axis_limits` StringVar with default 'intelligent'. |
| Grid: major/minor, line style, color | `plot_view.py:85–87`: `show_major_grid`, `show_minor_grid` BooleanVars. `grid_linestyle` StringVar (default 'dotted'). |
| Ticks: direction, major/minor visibility, tick labels | `plot_view.py:81–84`: `tick_direction` (in/out), `show_major_ticks`, `show_minor_ticks`, `show_tick_labels` (both/x/y/none). |
| Title and axis labels with font/color customization | `plot_view.py:78–79`: `show_title`, `show_labels` BooleanVars. Settings dict stores label names. `get_title()`, `get_axis_label()`, `get_tick_labels()` methods provide MPL text objects for customization. |
| Color inversion (invert all plot colors) | `get_colors()` at `plot_view.py:333+`: Retrieves plot_background, axes_background, border, ticks, title/label colors. Inversion swaps all RGB values via `mpl_color_to_inverted_rgb()`. |
| Plot enlarge/shrink | `plot_view.py:89`: `enlarge_level` DoubleVar (default 1). E.g., value of 2 doubles plot dimensions. |
| Pan and rectangle zoom | `plot_view.py:90–91`: `pan` BooleanVar and `axis_limits_to_rectangle` BooleanVar for rectangle zoom. |

### 3.6 Histogram View

*Source: pds-view-legacy only*

| Feature | Implementation Notes |
|---|---|
| Standard histogram of table/image data | `View.py:343–344`: `histogramAction` triggers `render_histogram()`. Available for homogeneous numeric data types (images and numeric tables). |
| KDE (Kernel Density Estimation) histogram via seaborn | `View.py:347–349`: `kdeHistogramAction` triggers `render_kde_histogram()`. Uses `seaborn` library (`import seaborn as sns` at `View.py:65`) for kernel density estimation overlay. |
| Distribution from search results | `searchTableDialog.py:87`: "Distribution" button in search dialog plots histogram of matched values. |

### 3.7 Header View

*Source: pds4_tools only — `header_view.py` (62 lines)*

| Feature | Implementation Notes |
|---|---|
| Searchable text display for parsable headers | `HeaderViewWindow` extends both `SearchableTextWindowMixIn` and `DataViewWindow`. Calls `header_structure.parser().to_string()` to render header content (e.g., FITS headers) as searchable text. Search is inherited from the `SearchableTextWindowMixIn` base class. |

### 3.8 Theming / Styling

*Source: pds-view-legacy only*

| Feature | Implementation Notes |
|---|---|
| 4 application themes | `View.py:527`: Default, Dark Orange, Dark Blue, Neon Lights. Each loads a corresponding `.stylesheet` file from `styleSheets/` directory and sets group colors accordingly. |
| Group color dictionaries per theme | `View.py:127–136`: Four group background dictionaries — `group_bg_dict_default` (4 gray shades: 229/202/215/189), `group_bg_dict_dark` (150/175/162/187 grays), plus theme-specific text colors for Dark Orange `(53,47,43)`, Dark Blue `(33,37,53)`, Neon Lights `(0,0,0)`. |
| OS-native layout styles | `View.py:545`: Layout sub-menu with options: Macintosh, Windows, Plastique, CDE, Cleanlooks, Motif, sgi. Only OS-available styles are enabled (checked via `QStyleFactory.keys()`). |
| Default theme detection by OS | `View.py:174–181`: Mac defaults to "Macintosh", Windows to "Windows", Linux to "Plastique". |

### 3.9 PDS3 Support

*Source: pds-view-legacy only — `Translate.py` (228 lines), `pds/core/` package*

| Feature | Implementation Notes |
|---|---|
| PDS3 label parser | `pds/core/parser.py` and `pds/core/parser_jh.py` (for labels with duplicate IDs). Uses `pds.core.common.open_pds()` to read PDS3 label files. `ParseDuplicateIds` in `pds/core/parse_duplicate_ids.py` handles edge cases. |
| PDS3-to-PDS4 XML translation | `Translate.py:47`: `Translate` class converts PDS3 labels to PDS4 XML using Apache Velocity templates (via `airspeed.CachingFileLoader`). Templates are in `pds_view/templates/`. |
| Supported PDS3 extensions | `View.py:1122`: `LBL`, `IMG`, `TAB`, `DAT`, `CSV`. Extension check in `pds_file_check()` routes `.xml` files directly and PDS3 extensions through `Translate`. |
| Pointer resolution | `Translate.py:49`: Supported data pointers: `^IMAGE`, `^TABLE`, `^SERIES`, `^SPREADSHEET`. Converts PDS3 `^` pointer syntax to PDS4 `PTR_` convention. |
| RECORD_BYTES-based offset calculation | `Translate.py:84–87, 169–182`: Reads `RECORD_BYTES` from PDS3 label. Calculates byte offsets for pointers (e.g., `^IMAGE = 12` becomes `RECORD_BYTES * (12-1)` bytes). Handles various PDS3 pointer formats: direct byte offset (`<BYTES>`), record number, filename + record, and filename + byte offset. |

---

## 4. Functional Requirements (New Tool)

### 4.1 v1 Requirements

**Tier 2 — pds-view-legacy + pds4_tools feature parity for PDS4 products, plus web/cloud architecture.**

#### Architecture

| Req ID | Requirement | Priority |
|---|---|---|
| FR-ARCH-001 | Hybrid architecture: lightweight backend API + rich web frontend | Must |
| FR-ARCH-002 | Local mode: backend on localhost, frontend served in default browser | Must |
| FR-ARCH-003 | Cloud mode: backend as hosted service, same frontend served via HTTPS | Must |
| FR-ARCH-004 | Shareable URLs with encoded view state (product, structure, view settings) | Must |
| FR-ARCH-005 | Stateless API where possible; session state managed server-side with TTL for cloud mode | Must |

#### Supported Data Types

| Req ID | Requirement |
|---|---|
| FR-DATA-001 | Array_2D_Image |
| FR-DATA-002 | Array_3D_Spectrum |
| FR-DATA-003 | Array_3D_Image (RGB) |
| FR-DATA-004 | Array_2D_Map |
| FR-DATA-005 | Table_Character |
| FR-DATA-006 | Table_Binary |
| FR-DATA-007 | Table_Delimited |
| FR-DATA-008 | Header (parsable, e.g., FITS) |

#### File Input

| Req ID | Requirement |
|---|---|
| FR-INPUT-001 | Open from local filesystem (via file picker and drag-and-drop) |
| FR-INPUT-002 | Open from HTTP/HTTPS URL |
| FR-INPUT-003 | Recently opened files list (persisted per-user) |

#### Summary / Navigation

| Req ID | Requirement |
|---|---|
| FR-NAV-001 | Structure list with index, name, type, dimensions |
| FR-NAV-002 | Per-structure action buttons: Label, Table, Plot, Image, Text |
| FR-NAV-003 | Lazy loading support with progress indicators |
| FR-NAV-006 | Drag-and-drop file opening |

#### Label View

| Req ID | Requirement |
|---|---|
| FR-LBL-001 | Tree view with collapsible elements |
| FR-LBL-002 | XML raw view with pretty-print toggle |
| FR-LBL-003 | Label section filters: Full Label, Object Label, Identification Area, Observation Area, Discipline Area, Mission Area, File Info, File Area, Statistics, Reference List, Display Settings, Spectral Characteristics |
| FR-LBL-004 | Search with case-sensitive option |
| FR-LBL-005 | Search with auto-expand/scroll to matching element |

#### Table View

| Req ID | Requirement |
|---|---|
| FR-TBL-001 | Virtual scrolling / windowed rendering for tables with 1M+ rows |
| FR-TBL-002 | Field definition tooltips on column headers |
| FR-TBL-003 | Field format toggle (formatted vs raw) |
| FR-TBL-004 | Group detection and color-coded column backgrounds |
| FR-TBL-005 | Sub-table drill-down for multi-dimensional array fields |
| FR-TBL-006 | Search: single value, range, type-aware (int/float/string) |
| FR-TBL-007 | CSV export |
| FR-TBL-008 | Multiple export formats: fixed-width, CSV, tab, custom delimiter |

#### Image View

| Req ID | Requirement |
|---|---|
| FR-IMG-001 | 2D image display with full colormap library + invert |
| FR-IMG-002 | Normalization/scaling: Linear, Log, Squared, Square Root |
| FR-IMG-003 | Z-scale auto-scaling and manual min/max scale limits |
| FR-IMG-004 | Interpolation modes (at minimum: none, nearest, bilinear, bicubic) |
| FR-IMG-005 | Colorbar with orientation control (horizontal, vertical, hide) |
| FR-IMG-006 | Axis ticks: show/hide/x-only/y-only |
| FR-IMG-007 | Zoom with aspect ratio modes (image, array, manual), zoom to fit |
| FR-IMG-008 | Pan support |
| FR-IMG-009 | Rotation in 90° increments |
| FR-IMG-010 | Axis inversion |
| FR-IMG-011 | Display Dictionary orientation support |
| FR-IMG-012 | Special_Constants masking |
| FR-IMG-013 | RGB image support with channel selection and Color_Display_Settings |
| FR-IMG-014 | 3D cube band navigation (next/previous/direct entry) |
| FR-IMG-015 | Image-to-table and table-to-image spatial sync |
| FR-IMG-016 | Mouse pixel value display (x, y, value under cursor) |
| FR-IMG-017 | Image save to file (PNG) |

#### Plot View

| Req ID | Requirement |
|---|---|
| FR-PLT-001 | Multi-series line/scatter plots from table fields |
| FR-PLT-002 | Axis selection (x, y, x_err, y_err fields or row number) |
| FR-PLT-003 | Line options: style, width, color, visibility |
| FR-PLT-004 | Point/marker options: style, size, color, frequency, visibility |
| FR-PLT-005 | Error bars: vertical and horizontal, style/width/color |
| FR-PLT-006 | Axis scaling: linear, log, symlog per axis |
| FR-PLT-007 | Axis limits: intelligent, auto, tight, manual |
| FR-PLT-008 | Grid: major/minor, line style, color |
| FR-PLT-009 | Ticks: direction, major/minor visibility, tick labels |
| FR-PLT-010 | Title and axis labels with font/color customization |
| FR-PLT-011 | Pan and rectangle zoom |

#### Histogram View

| Req ID | Requirement |
|---|---|
| FR-HST-001 | Standard histogram of image/table data |
| FR-HST-002 | KDE histogram overlay |

#### Header View

| Req ID | Requirement |
|---|---|
| FR-HDR-001 | Searchable text display for parsable headers (e.g., FITS) |

#### Export

| Req ID | Requirement |
|---|---|
| FR-EXP-001 | CSV export for tables |
| FR-EXP-002 | PNG export for images |
| FR-EXP-003 | Multiple table export formats (fixed-width, CSV, tab, custom delimiter) |

#### UI

| Req ID | Requirement |
|---|---|
| FR-UI-001 | Progressive disclosure UI for all audience levels |
| FR-UI-002 | Light and dark theme support |
| FR-UI-003 | Responsive design for different screen sizes |

### 4.2 v1.x Requirements

**Tier 3 — Light analysis features.**

| Req ID | Requirement | Description |
|---|---|---|
| FR-ANL-001 | User-defined min/max image scaling | Manual percentile stretch controls |
| FR-ANL-002 | Table data plotting | Scatter, line, histogram of selected columns from table view |
| FR-ANL-003 | Basic statistics on selected regions | Mean, median, std, min, max for selected image regions or table columns |
| FR-ANL-004 | Side-by-side product comparison | Open two products and view them synchronized |
| FR-ANL-005 | JSON and FITS export | Additional export formats |
| FR-ANL-006 | Session persistence | Save/restore viewing sessions (product, view state, layout) |
| FR-ANL-007 | Bookmarks and annotations | User annotations on viewed data |

### 4.3 Phase 2+ Requirements

| Req ID | Requirement | Description |
|---|---|---|
| FR-PDS3-001 | PDS3 product support | Via extensible reader interface; on-the-fly PDS3-to-PDS4 label translation |
| FR-SPEC-001 | Spectra support | Array_1D_Spectrum, Array_2D_Spectrum, spectral profile extraction |
| FR-CLOUD-001 | Native S3/cloud storage access | Partial reads for large files; signed URL support |
| FR-REG-001 | Light PDS Registry API integration | Search dialog to find and open products from PDS Registry |
| FR-BAND-001 | Band math on spectral cubes | Arithmetic expressions on cube bands (e.g., band ratios) |
| FR-COORD-001 | Coordinate system overlays | Lat/lon grids, projection overlays |
| FR-MEAS-001 | Measurement tools | Distance, area, angle measurements on images |
| FR-XPORT-001 | GeoTIFF, VOTable, PDF/SVG export | Additional export formats for interoperability |
| FR-ANNOT-001 | Annotations | Drawing, text, and marker annotations on images |
| FR-COFMT-001 | Cloud-optimized format support | COG (Cloud Optimized GeoTIFF), Zarr, kerchunk |

---

## 5. Non-Functional Requirements

| Req ID | Category | Requirement |
|---|---|---|
| NFR-INST-001 | Installation | Local installation must require no more than a single command (e.g., `pip install pds-viewer`, `docker run`, or single binary download) |
| NFR-INST-002 | Installation | No external GUI framework dependencies for end users (browser-based; no Qt/Tk/Java) |
| NFR-PERF-001 | Performance | Must handle files up to 2 GB without crashing |
| NFR-PERF-002 | Performance | Table virtual scrolling must render smoothly for tables with 1M+ rows |
| NFR-PERF-003 | Performance | Image rendering must be interactive (< 500 ms response) for images up to 4096 × 4096 |
| NFR-PERF-004 | Performance | Initial product open time < 3 seconds for files under 100 MB (metadata only, lazy-load data) |
| NFR-PLAT-001 | Platform | Must run on Windows 10+, macOS 12+, and Linux (Ubuntu 20.04+) |
| NFR-PLAT-002 | Platform | Must support modern browsers: Chrome 90+, Firefox 90+, Safari 15+, Edge 90+ |
| NFR-SEC-001 | Security | No arbitrary code execution from product files; input validation on all parsed data |
| NFR-SEC-002 | Security | Cloud mode must support HTTPS with configurable authentication |
| NFR-ACC-001 | Accessibility | WCAG 2.1 AA compliance for web interface |
| NFR-ACC-002 | Accessibility | Keyboard navigation for all major features |
| NFR-MAINT-001 | Maintainability | Automated test suite with > 80% code coverage |
| NFR-MAINT-002 | Maintainability | CI/CD pipeline for automated builds, tests, and deployments |
| NFR-MAINT-003 | Maintainability | Comprehensive API documentation (OpenAPI/Swagger for backend) |
| NFR-DEPLOY-001 | Deployment | Docker container support for cloud deployment |
| NFR-DEPLOY-002 | Deployment | Desktop-web feature parity (same features in both local and cloud modes) |
| NFR-DEPLOY-003 | Deployment | Configuration via environment variables and/or config file |
| NFR-LICENSE-001 | Licensing | Apache 2.0 or equivalent NASA-compatible open source license |

---

## 6. Architecture Design

### 6.1 High-Level Architecture Diagram

```mermaid
graph TB
    subgraph "Client (Browser)"
        FE[Frontend SPA<br/>React/TypeScript]
        VIZ[Visualization Libraries<br/>Plotly.js / Canvas API / OpenSeadragon]
        SM[State Manager<br/>Zustand/Redux]
        URL[URL State Encoder<br/>Shareable Links]
    end

    subgraph "Backend (Python)"
        API[REST API<br/>FastAPI + WebSocket]
        CACHE[Session Cache<br/>Product Sessions with TTL]
        RI[Reader Interface<br/>Abstract Layer]
    end

    subgraph "Reader Implementations"
        PDS4R[pds4_tools Adapter<br/>Primary Reader]
        PDS3R[PDS3 Reader<br/>Phase 2+]
        WASMR[WASM Reader<br/>Future / Client-side]
    end

    subgraph "Data Sources"
        FS[Local Filesystem]
        HTTP[HTTP/HTTPS URLs]
        S3[S3 / Cloud Storage<br/>Phase 2+]
    end

    FE <--> |REST + WebSocket| API
    FE --> VIZ
    FE --> SM
    SM --> URL

    API --> CACHE
    API --> RI

    RI --> PDS4R
    RI --> PDS3R
    RI --> WASMR

    PDS4R --> FS
    PDS4R --> HTTP
    PDS3R --> FS
    WASMR --> HTTP
    PDS4R --> S3

    style FE fill:#4A90D9,color:#fff
    style API fill:#2ECC71,color:#fff
    style RI fill:#F39C12,color:#fff
    style PDS4R fill:#E74C3C,color:#fff
    style PDS3R fill:#E74C3C,color:#fff
    style WASMR fill:#E74C3C,color:#fff
```

### 6.2 Reader Interface Contract

The Reader Interface defines an abstract contract that any data reader must implement. This enables pluggable readers for different PDS standards and future formats.

```python
from abc import ABC, abstractmethod
from dataclasses import dataclass
from typing import List, Optional, Dict, Any
import numpy as np


@dataclass
class StructureInfo:
    """Metadata for a single data structure within a product."""
    index: int
    local_identifier: str
    type: str  # e.g., "Array_2D_Image", "Table_Character", "Header"
    dimensions: tuple
    description: Optional[str] = None


@dataclass
class ProductSummary:
    """Summary of an opened product."""
    product_id: str
    filename: str
    structures: List[StructureInfo]
    label_xml: str  # Full label as XML string


@dataclass
class LabelTree:
    """Hierarchical label representation."""
    xml: str  # Raw XML
    tree: Dict[str, Any]  # Nested dict for tree view
    sections: Dict[str, Optional[str]]  # Named sections (identification_area, etc.)


@dataclass
class StructureMetadata:
    """Detailed metadata for a structure."""
    fields: Optional[List[Dict[str, Any]]]  # For tables: field names, types, formats
    axis_arrays: Optional[List[Dict[str, Any]]]  # For arrays: axis definitions
    display_settings: Optional[Dict[str, Any]]  # Display Dictionary settings
    spectral_characteristics: Optional[Dict[str, Any]]
    special_constants: Optional[Dict[str, Any]]
    groups: Optional[List[Dict[str, Any]]]  # For tables: group field info


@dataclass
class ArraySlice:
    """A slice of array data."""
    data: np.ndarray
    masked_data: Optional[np.ma.MaskedArray]
    shape: tuple
    dtype: str


class ReaderInterface(ABC):
    """Abstract interface for PDS product readers."""

    @abstractmethod
    def open_product(self, source: str) -> ProductSummary:
        """Open a product from a file path or URL.

        Parameters
        ----------
        source : str
            File path or URL to the product label.

        Returns
        -------
        ProductSummary
            Summary of the product including structure list.
        """
        ...

    @abstractmethod
    def read_structure(self, product_id: str, index: int) -> np.ndarray:
        """Read the full data for a structure.

        Parameters
        ----------
        product_id : str
            Product identifier from open_product().
        index : int
            Structure index.

        Returns
        -------
        np.ndarray
            The structure data.
        """
        ...

    @abstractmethod
    def read_label(self, product_id: str) -> LabelTree:
        """Read and parse the product label.

        Parameters
        ----------
        product_id : str
            Product identifier.

        Returns
        -------
        LabelTree
            Parsed label with XML, tree dict, and named sections.
        """
        ...

    @abstractmethod
    def read_slice(self, product_id: str, index: int,
                   slice_spec: Dict[str, Any]) -> ArraySlice:
        """Read a slice of array data.

        Parameters
        ----------
        product_id : str
            Product identifier.
        index : int
            Structure index.
        slice_spec : dict
            Slice specification, e.g.:
            {"band": 42}  for 3D cube band
            {"rows": (0, 1000), "cols": (0, 500)}  for table pagination

        Returns
        -------
        ArraySlice
            The requested data slice.
        """
        ...

    @abstractmethod
    def get_metadata(self, product_id: str, index: int) -> StructureMetadata:
        """Get detailed metadata for a structure.

        Parameters
        ----------
        product_id : str
            Product identifier.
        index : int
            Structure index.

        Returns
        -------
        StructureMetadata
            Field definitions, axis arrays, display settings, etc.
        """
        ...
```

### 6.3 Backend API Design

RESTful API with WebSocket support for real-time interactions.

#### REST Endpoints

| Method | Endpoint | Description | Query Parameters |
|---|---|---|---|
| `POST` | `/api/products/open` | Open a product from file path or URL | Body: `{"source": "path_or_url"}` |
| `GET` | `/api/products/{id}/summary` | Get structure summary | — |
| `GET` | `/api/products/{id}/label` | Get full label | `?format=xml\|tree\|json`, `?section=full\|object\|identification_area\|...` |
| `GET` | `/api/products/{id}/structures/{idx}/label` | Get structure-specific label | `?section=object\|display_settings\|spectral_characteristics` |
| `GET` | `/api/products/{id}/structures/{idx}/data` | Get table/array data | `?rows_start=0&rows_end=100&cols_start=0&cols_end=50&format=formatted\|raw` |
| `GET` | `/api/products/{id}/structures/{idx}/image` | Get rendered image tile/slice | `?band=0&colormap=gray&scale=linear&limits=minmax&width=800&height=600` |
| `GET` | `/api/products/{id}/structures/{idx}/metadata` | Get structure metadata | — |
| `POST` | `/api/products/{id}/structures/{idx}/search` | Search table/label data | Body: `{"query": "...", "type": "single\|range", "data_type": "int\|float\|string"}` |
| `POST` | `/api/products/{id}/structures/{idx}/export` | Export data | Body: `{"format": "csv\|fixed\|tab\|custom", "delimiter": ","}` |
| `GET` | `/api/products/{id}/structures/{idx}/histogram` | Get histogram data | `?bins=50&kde=false` |
| `GET` | `/api/products/{id}/structures/{idx}/statistics` | Get basic statistics | `?region=full\|selection` |

#### WebSocket Channels

| Channel | Purpose | Message Format |
|---|---|---|
| `ws://host/ws/products/{id}/image` | Real-time image interactions | `{"action": "zoom\|pan\|band_change", "params": {...}}` |
| `ws://host/ws/products/{id}/table` | Real-time table scrolling | `{"action": "scroll", "rows_start": N, "rows_end": M}` |

#### Response Format

All responses follow a standard envelope:

```json
{
  "status": "ok",
  "data": { ... },
  "pagination": {
    "total_rows": 1000000,
    "returned_rows": 100,
    "offset": 0
  }
}
```

### 6.4 Frontend Component Architecture

```mermaid
graph TB
    subgraph "Application Shell"
        APP[App Router]
        THEME[ThemeManager<br/>Light / Dark]
        SHARE[ShareableURLManager<br/>Encode/Decode State]
    end

    subgraph "Product Explorer"
        PE[ProductExplorer]
        FO[FileOpener<br/>Pick / URL / Drag-Drop]
        RF[RecentFiles]
    end

    subgraph "Core Views"
        SS[StructureSummary<br/>Index, Name, Type, Dims, Actions]
        LV[LabelViewer<br/>Tree + XML + Sections + Search]
        TV[TableViewer<br/>Virtual Grid + Groups + Search + Tooltips]
        IV[ImageViewer<br/>Canvas + Colormap + Scale + Zoom/Pan]
        PV[PlotViewer<br/>Interactive Charts + Series Mgmt]
        HV[HistogramViewer<br/>Standard + KDE]
        HDV[HeaderViewer<br/>Searchable Text]
    end

    subgraph "Shared Components"
        CB[ColorbarWidget]
        CM[ColormapPicker]
        SP[ScaleParametersDialog]
        SR[SearchDialog]
        EX[ExportDialog]
        BN[BandNavigator<br/>Next/Prev/Direct]
        SYNC[SpatialSync<br/>Image-Table Link]
    end

    APP --> PE
    APP --> THEME
    APP --> SHARE

    PE --> FO
    PE --> RF
    PE --> SS

    SS --> LV
    SS --> TV
    SS --> IV
    SS --> PV
    SS --> HV
    SS --> HDV

    IV --> CB
    IV --> CM
    IV --> SP
    IV --> BN
    IV --> SYNC

    TV --> SR
    TV --> EX
    TV --> SYNC

    LV --> SR

    style APP fill:#4A90D9,color:#fff
    style SS fill:#2ECC71,color:#fff
    style IV fill:#E74C3C,color:#fff
    style TV fill:#F39C12,color:#fff
    style PV fill:#9B59B6,color:#fff
```

### 6.5 State Management

| State Layer | Scope | Persistence | Technology |
|---|---|---|---|
| **URL State** | View state per product | Shareable via URL | URL query parameters (base64 encoded JSON) |
| **Client State** | UI state, active views, user preferences | Browser session/localStorage | Zustand or Redux |
| **Server Session State** | Opened product data, cached computations | Server memory with TTL | In-memory dict with configurable TTL (default 30 min for cloud, unlimited for local) |
| **User Preferences** | Theme, default settings, recent files | Persisted across sessions | localStorage (client) + optional backend user profile |

**URL State Encoding Example:**

```
https://pds-viewer.example.com/view?
  p=https://example.com/product.xml&
  s=0&
  v=image&
  cm=gray&
  scale=log&
  band=5&
  zoom=2,2
```

Decoded: Open product from URL, show structure 0 as image with gray colormap, log scaling, band 5, 2× zoom.

---

## 7. Tech Stack Trade Study

### Candidate Stacks

| Option | Backend | Frontend | Visualization |
|---|---|---|---|
| **A** | Python + FastAPI | React + TypeScript | Plotly.js, OpenSeadragon/Canvas |
| **B** | Python + FastAPI | Vue.js + TypeScript | Plotly.js, OpenSeadragon/Canvas |
| **C** | Python + Flask/Django | React + TypeScript | Plotly.js, D3.js |
| **D** | Node.js + Express | React + TypeScript | Plotly.js, deck.gl |
| **E** | Rust + Axum | React + TypeScript | WebGL/Canvas, Plotly.js |
| **F** | Python + FastAPI | Svelte/SvelteKit | Plotly.js, Canvas |

### Scoring Matrix

Scale: 1 (poor) – 5 (excellent)

| Category | Weight | A | B | C | D | E | F |
|---|---|---|---|---|---|---|---|
| **Technical Performance** | 3× | 4 | 4 | 3 | 3 | 5 | 4 |
| **User Experience** | 3× | 5 | 4 | 5 | 5 | 4 | 4 |
| **Installation Experience** | 3× | 5 | 5 | 4 | 3 | 4 | 5 |
| **Development Cost** | 2× | 4 | 4 | 3 | 2 | 2 | 3 |
| **Maintenance Cost** | 3× | 4 | 4 | 3 | 3 | 3 | 3 |
| **Scalability** | 2× | 4 | 4 | 3 | 4 | 5 | 4 |
| **Extensibility** | 2× | 5 | 4 | 4 | 3 | 3 | 4 |
| **Community & Ecosystem** | 2× | 5 | 4 | 5 | 5 | 3 | 3 |
| **Security** | 1.5× | 4 | 4 | 4 | 3 | 5 | 4 |
| **Licensing & Operational Cost** | 1× | 5 | 5 | 5 | 5 | 5 | 5 |
| **PDS Ecosystem Integration** | 2× | 5 | 5 | 5 | 2 | 2 | 5 |
| **Portability / Deployment Parity** | 3× | 5 | 5 | 4 | 4 | 4 | 5 |

### Weighted Scores (out of 100)

| Option | Raw Weighted Sum | Normalized Score |
|---|---|---|
| **A — Python FastAPI + React** | 115.0 | **88.5** |
| **B — Python FastAPI + Vue** | 109.0 | 83.8 |
| **C — Python Flask + React** | 99.5 | 76.5 |
| **D — Node.js + React** | 85.5 | 65.8 |
| **E — Rust + React** | 91.5 | 70.4 |
| **F — Python FastAPI + Svelte** | 105.0 | 80.8 |

### Justifications

**Technical Performance (3×)**
- A/B/F: FastAPI is one of the fastest Python frameworks (async, ASGI). Python is adequate for I/O-bound data serving. Score: 4.
- C: Flask/Django are synchronous by default. Score: 3.
- D: Node.js is fast but lacks NumPy ecosystem for scientific data. Score: 3.
- E: Rust is fastest but adds build complexity and limits contributor pool. Score: 5.

**User Experience (3×)**
- A/D: React has the largest ecosystem of UI component libraries, best-in-class virtual scrolling (react-virtuoso, TanStack Virtual), and mature interactive chart libraries. Score: 5.
- B: Vue ecosystem is capable but slightly fewer ready-made scientific UI components. Score: 4.
- E: Same React frontend, but Rust backend may slow feature iteration. Score: 4.
- F: Svelte is performant but smaller component ecosystem for complex UIs. Score: 4.

**Installation Experience (3×)**
- A/B/F: `pip install` or `docker run` for backend; frontend is browser-based. Python is pre-installed on most scientific computing environments. Single `pip install` possible via bundled frontend assets. Score: 5.
- C: Same Python advantage but Flask/Django packaging is slightly more complex. Score: 4.
- D: Requires Node.js runtime, which is less common in science environments. Score: 3.
- E: Requires distributing compiled binaries per platform; no `pip install`. Score: 4.

**Development Cost (2×)**
- A/B: Python + existing `pds4_tools` library means reader code is largely already written. FastAPI auto-generates API docs. Score: 4.
- C: More boilerplate than FastAPI. Score: 3.
- D: Must rewrite all PDS4 reader logic in JavaScript. Score: 2.
- E: Must rewrite reader in Rust. Score: 2.
- F: Svelte has steeper learning curve for most teams. Score: 3.

**Maintenance Cost (3×)**
- A/B: Python is widely known in the PDS community. TypeScript ensures frontend type safety. Score: 4.
- C: Django has higher maintenance overhead. Score: 3.
- D/E: Smaller contributor pool for PDS-specific maintenance. Score: 3.
- F: Svelte community is growing but smaller talent pool. Score: 3.

**PDS Ecosystem Integration (2×)**
- A/B/C/F: Python backend can directly import `pds4_tools` as a library. Existing PDS tools (validate, MILabel, transform) are Java/Python. Score: 5.
- D/E: No direct `pds4_tools` integration; requires FFI or reimplementation. Score: 2.

**Portability / Deployment Parity (3×)**
- A/B/F: Single Python package serves both local and cloud. Docker for cloud. Frontend is identical in both modes. Score: 5.
- C: Flask requires more config for production deployment. Score: 4.
- D/E: Score: 4.

### Recommendation

**Option A: Python (FastAPI) + React (TypeScript) + Plotly.js/Canvas**

This stack scores highest across all weighted categories. Key advantages:

1. **Reuses existing code**: `pds4_tools` is directly importable as the reader implementation, dramatically reducing development cost.
2. **Easiest installation**: `pip install pds-viewer` with bundled static frontend assets. No separate frontend server needed.
3. **Largest talent pool**: React + Python is the most common full-stack combination in scientific computing.
4. **Best visualization ecosystem**: Plotly.js provides interactive charts with zoom, pan, and export built in. OpenSeadragon or Canvas API handles large image rendering with tiling.
5. **FastAPI advantages**: Automatic OpenAPI docs, async support, WebSocket built-in, dependency injection, and Pydantic validation.

---

## 8. Client-Side vs. Server-Side Reader Trade Study

A key architectural question is whether to build a new JavaScript/TypeScript PDS4 reader library to enable fully client-side data viewing, or to keep data parsing on a Python backend. This section analyzes the tradeoffs.

### Option 1: Full Client-Side (JS PDS4 Reader)

Build a new `pds4-tools-js` npm package that handles PDS4 label parsing, binary data extraction, and structure rendering entirely in the browser.

**Advantages:**

| Advantage | Detail |
|---|---|
| Zero backend deployment | Entire viewer could be a static site hosted on GitHub Pages, S3, or any CDN — no server infrastructure |
| No server costs | All compute happens in the user's browser; cloud hosting is just static file serving |
| Offline-capable | Works as a Progressive Web App (PWA) with local files via the File API |
| Lower latency | No network round-trip for data access once the file is loaded into the browser |
| Simpler architecture | No WebSocket, no session management, no server scaling concerns |
| Embeddable | Can be embedded as a `<script>` tag in any web page (PDS portal, OLAF, mission sites) |

**Disadvantages:**

| Disadvantage | Detail |
|---|---|
| Browser memory ceiling | Browsers typically cap at 2–4 GB heap. A 1 GB FITS cube consumes most of that budget after parsing + display buffers. Python can memory-map files and stream slices; JS must load into `ArrayBuffer` |
| PDS4 label complexity | PDS4 labels are XML with namespace-qualified Schematron validation, XPath-based pointer resolution, and cross-references to Display/Spectral dictionaries. Correct reimplementation in JS is a 6–12 month effort |
| Binary format parsing | `Table_Binary` requires byte-level offset calculations with MSB/LSB handling, scaling/offset transforms, and Special_Constants masking. NumPy does this natively; in JS you need `DataView` + manual struct unpacking |
| No code reuse | The Python `pds4_tools` library already handles all PDS4 data types correctly. A JS reader starts from zero with no shared validation against the existing test suite |
| Large file reality | PDS data products routinely hit 500 MB–2 GB (HiRISE images, radar cubes, spectral data). These cannot be loaded fully client-side |
| Maintenance burden | Two reader implementations (Python + JS) must be kept in sync with PDS4 Information Model updates (released every 6 months) |

### Option 2: Server-Side Only (Python Backend)

Keep all data parsing on a Python backend using the existing `pds4_tools` library. The browser receives only rendered outputs (image tiles, paginated table rows, chart data).

This is the approach recommended in Section 7 (Option A: FastAPI + React).

**Advantages:** Maximum code reuse, handles arbitrarily large files, single reader implementation to maintain.

**Disadvantages:** Requires a running backend (even for local mode), adds deployment complexity, server costs for cloud mode.

### Option 3: Tiered Hybrid (Recommended)

Combine both approaches based on file size and use case:

| File Size | Strategy | Reader | Rationale |
|---|---|---|---|
| **< 50 MB** | Client-side JS | `pds4-tools-js` (new) | Fast, no backend needed; covers browse products, small tables, document products |
| **50 MB – 2 GB** | Server-side Python | `pds4_tools` (existing) | Stream tiles/pages to browser; handles most observational products |
| **> 2 GB** | Server-side + cloud-optimized | `pds4_tools` + COG/Zarr | Partial reads from cloud storage; Phase 2+ |

#### Recommended JS Library Scope

Rather than reimplementing the full `pds4_tools` data reader in JavaScript, build a **focused, lightweight JS library** with a limited but high-value scope:

| Capability | Include in JS? | Rationale |
|---|---|---|
| PDS4 XML label parsing | Yes | Enables instant label browsing with zero backend. XML parsing is well-supported in browsers via `DOMParser`. |
| Label section extraction | Yes | Identification Area, Observation Area, etc. — pure XML operations |
| Display Dictionary reading | Yes | Needed to correctly orient images client-side |
| Table_Delimited (CSV) reading | Yes | Trivial to parse; many PDS4 tables are delimited |
| Small Array reading (< 50 MB) | Yes | `ArrayBuffer` + `DataView` for fixed-size numeric arrays |
| Table_Binary reading | Partial | Support common cases (fixed-width numeric fields); defer complex cases (groups, bit fields) to server |
| Table_Character reading | Yes | Fixed-width text parsing is straightforward in JS |
| Special_Constants masking | Yes | Required for correct data display |
| Spectral Dictionary reading | No | Too specialized; defer to server |
| PDS3 label parsing | No | Legacy format; server-only |
| Large file streaming | No | Browser limitations make this impractical |

#### Architecture with Tiered Reader

```mermaid
graph TB
    subgraph "Browser"
        FE[Frontend SPA]
        JSR[pds4-tools-js<br/>Client-Side Reader<br/>Labels + Small Files]
    end

    subgraph "Backend (Optional for small files)"
        API[FastAPI Server]
        PYR[pds4_tools<br/>Server-Side Reader<br/>All Files]
    end

    subgraph "Data Sources"
        LOCAL[Local Files<br/>via File API]
        URL[HTTP/HTTPS URLs]
        S3[Cloud Storage<br/>Phase 2+]
    end

    FE -->|small files < 50 MB| JSR
    FE -->|large files / complex types| API
    API --> PYR

    JSR --> LOCAL
    JSR --> URL
    PYR --> LOCAL
    PYR --> URL
    PYR --> S3

    style JSR fill:#F39C12,color:#fff
    style PYR fill:#2ECC71,color:#fff
    style FE fill:#4A90D9,color:#fff
```

#### Development Phasing

| Phase | JS Library Scope | Backend Dependency |
|---|---|---|
| **v1** | Label parsing + section extraction only | Required for all data viewing |
| **v1.x** | Add Table_Delimited + small Array reading | Optional for small files |
| **Phase 2+** | Add Table_Character, Table_Binary (common cases) | Optional for files < 50 MB |

This tiered approach allows the viewer to work as a **zero-install static site for label browsing and small file viewing** while retaining the Python backend for the heavy lifting that browsers cannot handle. The JS library also becomes a reusable community asset — embeddable in PDS portals, OLAF, mission-specific tools, and Jupyter notebooks (via a JS kernel or WebAssembly bridge).

---

## 9. PDS Ecosystem Integration Diagram

```mermaid
graph LR
    subgraph "PDS Product Viewer (New)"
        VIEWER[PDS Product Viewer<br/>Web / Local]
    end

    subgraph "PDS Core Libraries"
        PDS4T[pds4_tools<br/>Python Reader Library]
        JPARSER[pds4-jparser<br/>Java Reader Library]
    end

    subgraph "PDS Engineering Tools"
        VALIDATE[Validate Tool<br/>Label + Data Validation]
        MILABEL[MILabel<br/>Label Generation]
        TRANSFORM[Transform Tool<br/>Format Conversion]
        LDDTOOL[LDD Tool<br/>Dictionary Generation]
    end

    subgraph "PDS Web Services"
        REGISTRY[PDS Registry API<br/>Product Search + Discovery]
        WEBMOD[PDS Web Modernization<br/>Next-gen Portal]
    end

    subgraph "PDS Archiving"
        OLAF[OLAF<br/>Online Archiving Facility]
        HARVEST[Harvest<br/>Metadata Extraction]
    end

    subgraph "Community / Mission Tools"
        ISIS3[ISIS3 / ASP<br/>Heavy Processing]
        JMARS[JMARS<br/>Mars Visualization]
        MARSTREK[Mars Trek<br/>Web Exploration]
        ODE[Mars ODE<br/>Orbital Data Explorer]
    end

    subgraph "Data Standards"
        IM[PDS4 Information Model<br/>XSD + Schematron]
        DISP[Display Dictionary<br/>disp:]
        SPEC[Spectral Dictionary<br/>sp:]
        CART[Cartography Dictionary<br/>cart:]
    end

    VIEWER -->|reads data via| PDS4T
    VIEWER -.->|future: search| REGISTRY
    VIEWER -.->|future: validate before view| VALIDATE

    OLAF -->|validates with| VALIDATE
    OLAF -.->|could embed viewer| VIEWER

    WEBMOD -.->|could embed viewer| VIEWER
    REGISTRY -->|product metadata| WEBMOD

    PDS4T -->|implements| IM
    PDS4T -->|reads| DISP
    PDS4T -->|reads| SPEC
    VALIDATE -->|validates against| IM
    LDDTOOL -->|generates| IM

    ISIS3 -->|produces products viewed by| VIEWER
    JMARS -.->|complementary: heavy analysis| VIEWER
    MARSTREK -.->|complementary: geospatial| VIEWER

    style VIEWER fill:#E74C3C,color:#fff,stroke:#fff,stroke-width:2px
    style PDS4T fill:#2ECC71,color:#fff
    style REGISTRY fill:#4A90D9,color:#fff
    style IM fill:#F39C12,color:#fff
```

**Integration Points:**

| Integration | Phase | Description |
|---|---|---|
| **pds4_tools** (reader) | v1 | Direct Python import as the primary reader implementation. The viewer wraps `pds4_read()`, `Structure`, `Meta_Data`, and `Label` classes. |
| **PDS Registry API** | Phase 2+ | Search dialog to find products by keyword, mission, instrument. Returns product URLs that can be opened directly. |
| **OLAF** | Phase 2+ | Embed viewer widget in archiving workflow for quick data preview during submission. |
| **PDS Web Modernization** | Phase 2+ | Provide embeddable viewer component for the next-generation PDS portal. |
| **Validate Tool** | Phase 2+ | Optional pre-validation before viewing; display validation results alongside data. |
| **ISIS3 / ASP** | Complementary | Heavy processing (map projection, photogrammetry) produces PDS4 products viewed in this tool. |
| **Display Dictionary** | v1 | Read `Display_Direction`, `Color_Display_Settings`, `Movie_Display_Settings` for image orientation and RGB band mapping. |
| **Spectral Dictionary** | v1 | Read `Spectral_Characteristics` for spectral axis identification and unit display. |
| **Cartography Dictionary** | Phase 2+ | Read map projection parameters for coordinate overlay support. |

---

## 10. UI/UX Design Principles

### Progressive Disclosure

The viewer must serve three distinct user populations:

| User Level | Needs | UI Strategy |
|---|---|---|
| **Casual browser** | Quick look at data | Open → auto-select best view → sensible defaults |
| **Data provider** | Verify archive correctness | Label section filters, field format toggle, table search |
| **Scientist** | Analyze data | Full colormap control, scale parameters, plotting, statistics |

**Implementation:**
- Default view opens with minimal controls; advanced options are in expandable panels or menus
- Toolbar shows most-used actions; full menus provide all options
- Keyboard shortcuts for power users (documented in Help)

### Sensible Defaults

| Setting | Default | Rationale |
|---|---|---|
| Colormap | `gray` | Most common for scientific imagery |
| Normalization | Linear | No transformation surprises |
| Interpolation | None | Preserve original pixel values |
| Colorbar | Hidden | Maximize image area |
| Axis ticks | Hidden | Clean default view |
| Table format | Formatted | Show human-readable values |
| Image orientation | Display Dictionary | Respect data producer's intent |
| Special constants | Masked | Show scientifically valid data |

### Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+O` / `Cmd+O` | Open file |
| `Ctrl+S` / `Cmd+S` | Save/export |
| `Ctrl+F` / `Cmd+F` | Search |
| `+` / `-` | Zoom in/out |
| `←` `→` | Previous/next band |
| `Home` | Reset view |
| `1` `2` `3` `4` | Switch to Label/Table/Image/Plot tab |
| `L` / `D` | Toggle light/dark theme |

### Responsive Design

- **Desktop (1200px+):** Side-by-side panels (summary + data view)
- **Tablet (768–1199px):** Stacked panels with collapsible summary
- **Mobile (< 768px):** Single panel with tab navigation (limited functionality)

### Accessibility

- Color is never the sole indicator (combine with icons, patterns, labels)
- All interactive elements have focus indicators
- Screen reader support via ARIA labels
- Minimum contrast ratio 4.5:1 for text
- Resizable text up to 200% without loss of content

---

## 11. Migration Path

### User Transition

| Current Tool | Migration Strategy |
|---|---|
| **pds-view-legacy** | Full feature parity in v1. Same file formats supported. Desktop users run `pip install pds-viewer` and open files via browser instead of Qt window. Drag-and-drop works the same way. |
| **pds4_tools viewer** | Full feature parity in v1. Users who call `pds4_tools.view()` programmatically can call equivalent `pds_viewer.view()`. URL-open capability preserved. Plot and export features maintained. |
| **ds-view (Java)** | Feature parity achieved through combined pds-view-legacy + pds4_tools feature set. Java users benefit from no Java dependency. |

### Feature Parity Checklist

A formal parity checklist should be maintained during development, tracking each feature from Section 3 as "implemented", "partially implemented", or "not yet implemented".

### Known Gaps and Workarounds

| Gap | Workaround | Resolution Phase |
|---|---|---|
| PDS3 support | Use legacy pds-view-legacy for PDS3 files | Phase 2+ (FR-PDS3-001) |
| PyInstaller single-binary packaging | `pip install` or Docker; no single executable initially | v1.x (evaluate PyInstaller or Nuitka for Python backend + bundled frontend) |
| Offline mode | Local mode works offline for local files; URL-open requires network | v1 (by design) |
| FITS-specific features | Header view covers FITS headers; specialized FITS tools (ds9, etc.) for advanced analysis | Phase 2+ |

---

## 12. Risks and Mitigations

| # | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| 1 | **Large file handling in browser** — Files > 500 MB may cause browser memory issues | High | High | Server-side rendering for images (return rendered PNG/tiles, not raw arrays). Stream table data with pagination. Use WebSocket for incremental updates. |
| 2 | **WebSocket reliability** — Dropped connections during real-time interactions | Medium | Medium | Implement automatic reconnection with exponential backoff. Fall back to HTTP polling when WebSocket is unavailable. |
| 3 | **PDS4 standards evolution** — New data types or dictionary changes | Medium | Medium | Reader Interface abstraction (Section 6.2) isolates the viewer from reader changes. Automated CI tests against latest PDS4 IM schema. |
| 4 | **Browser compatibility for advanced visualization** — WebGL/Canvas differences | Medium | Low | Use well-tested libraries (Plotly.js, OpenSeadragon). Progressive enhancement: fall back to static images if Canvas is unavailable. |
| 5 | **pds4_tools API stability** — Breaking changes in upstream library | Low | High | Pin version in requirements. Adapter layer in Reader Interface absorbs API changes. Contribute upstream tests. |
| 6 | **Cloud deployment security** — Malicious product files | Medium | High | Strict input validation. Sandbox file parsing. Resource limits (CPU, memory, disk) per session. No arbitrary file system access beyond product paths. |
| 7 | **Performance for 1M+ row tables** — Virtual scrolling must remain smooth | Medium | Medium | Only transfer visible rows via API pagination. Client-side virtual scrolling with row recycling. Server-side indexing for search operations. |
| 8 | **Adoption risk** — Users reluctant to move from familiar tools | Low | Medium | Feature parity ensures no capability loss. Provide migration guides. Browser-based UX is more accessible than Qt/Tk. |
| 9 | **Dependency on matplotlib in backend** — Rendering performance | Medium | Medium | For v1, use server-side matplotlib for image rendering. Evaluate client-side Canvas/WebGL rendering for v1.x to reduce backend load. |
| 10 | **Cloud cost for large-scale usage** — Memory and compute for many concurrent sessions | Low | Medium | Session TTL and eviction. Lazy loading by default. Serverless / auto-scaling container deployment. |

---

## 13. Glossary

| Term | Definition |
|---|---|
| **Array** | A multi-dimensional data structure in PDS4. Subtypes include `Array_2D_Image`, `Array_3D_Spectrum`, `Array_3D_Image`, `Array_2D_Map`, `Array_1D_Spectrum`. |
| **Axis_Array** | PDS4 metadata element describing one axis of an array, including name, elements, and sequence number. |
| **Band** | A single 2D slice of a 3D data cube, typically along the spectral or temporal axis. |
| **Bundle** | The highest-level PDS4 aggregate, containing one or more Collections. |
| **Collection** | A PDS4 aggregate containing related Products (e.g., all images from one instrument). |
| **Color_Display_Settings** | PDS4 Display Dictionary element specifying which axis represents color (RGB) channels and their mapping. |
| **Colormap** | A mapping from scalar data values to colors, used for rendering monochrome images (e.g., gray, hot, jet). |
| **COG** | Cloud Optimized GeoTIFF — a GeoTIFF format optimized for HTTP range requests, enabling partial reads from cloud storage. |
| **Display Dictionary** | PDS4 discipline dictionary (`disp:` namespace) defining how data should be oriented and displayed. Key classes: `Display_Settings`, `Display_Direction`, `Color_Display_Settings`, `Movie_Display_Settings`. |
| **Display_Direction** | PDS4 element specifying horizontal and vertical display axes and their directions (left-to-right, top-to-bottom, etc.). |
| **Header** | A parsable text block within a data file (e.g., a FITS header). Represented in PDS4 as a Header data structure. |
| **KDE** | Kernel Density Estimation — a non-parametric method to estimate the probability density function of a dataset. Used for smooth histogram overlays. |
| **Label** | An XML file conforming to the PDS4 Information Model that describes the structure, content, and context of a data product. |
| **Lazy Loading** | Deferring the read of actual data bytes until explicitly requested, loading only metadata initially. |
| **LID** | Logical Identifier — a unique, permanent identifier for a PDS4 product (e.g., `urn:nasa:pds:bundle:collection:product`). |
| **LIDVID** | Logical Identifier + Version ID, uniquely identifying a specific version of a product. |
| **Normalization** | Mathematical transformation of image pixel values to a display range. Common modes: Linear, Logarithmic, Square Root, Squared. |
| **PDS3** | The legacy (pre-2010) PDS data standard using keyword=value label syntax. |
| **PDS4** | The current (2010+) PDS data standard using XML-based labels conforming to the PDS4 Information Model. |
| **PDS4 Information Model (IM)** | The XML Schema and Schematron rules defining all valid PDS4 label structures. Versioned (e.g., 1.25.0.0). |
| **Product** | A PDS4 entity representing a labeled data file. Types include `Product_Observational`, `Product_Document`, `Product_Browse`, etc. |
| **Progressive Disclosure** | UI design pattern where advanced features are hidden by default and revealed as needed, keeping the interface simple for casual users. |
| **Special_Constants** | PDS4 metadata defining reserved values in data (e.g., missing data = -9999, saturated = 255). These values are masked during scientific analysis. |
| **Spectral Characteristics** | PDS4 Spectral Dictionary element (`sp:` namespace) describing the spectral properties of a data structure, including wavelength axes and units. |
| **Spectral Dictionary** | PDS4 discipline dictionary (`sp:` namespace) for spectral data metadata. |
| **Structure** | A single data object within a PDS4 product — an Array, Table, or Header. A product may contain multiple structures. |
| **StructureList** | A container object (from `pds4_tools`) holding all data structures parsed from a single product label. |
| **Table** | A tabular data structure in PDS4. Subtypes: `Table_Character` (fixed-width ASCII), `Table_Binary` (binary columns), `Table_Delimited` (CSV-like). |
| **Virtual Scrolling** | UI technique for rendering only the visible portion of a large dataset, creating/destroying DOM elements as the user scrolls. Essential for million-row tables. |
| **Zarr** | A cloud-native format for chunked, compressed N-dimensional arrays. Optimized for parallel and partial reads. |
| **Z-scale** | An auto-scaling algorithm (from IRAF) that selects display min/max values to show the most interesting range of an image, rejecting outliers. |

---

*End of Document*
