# Drawing ID Batch Copier / 图纸编号批量复制工具

A single-file, zero-dependency, offline HTML tool for duplicating Tekla / structural drawing sets under new IDs. Double-click to run — no installation, no server, no CDN.

单文件、零依赖、离线可用的 HTML 工具：以一份母版图纸为模板，批量复制出多个新编号的整套图纸。双击即用，无需安装、无需服务器、不联网。

---

## Features / 功能

- **One master → many copies**: `E01` → `E02, E03, E04` or a range `E02-E06`, or arbitrary IDs such as `H1 → H2, H3`.
  一份母版 → 多份副本：支持逗号列表、范围写法（如 `E02-E06`）、任意字符串编号（如 `H1 → H2, H3`）。
- **4 file formats**, folder names and file names are updated too, folder structure preserved:
  **支持 4 种格式**，同时替换文件夹名与文件名，保留目录结构：

  | Format | What gets replaced / 替换范围 | Protection / 保护机制 |
  |---|---|---|
  | **PDF** | Plain text, CID-encoded subset-font text, `/Title` metadata | Incremental update; auto fallback to full font when glyph missing |
  | **DXF** | Attribute text, TEXT/MTEXT, layer & block names | Skips `$VERSIONGUID`, GUIDs and entity handle codes |
  | **XML** | BOM text nodes and attribute values | Skips tag names and `{UUID}` values; preserves encoding |
  | **IFC** | STEP single-quoted strings (`FILE_NAME`, element names, etc.) | Skips 22-char GlobalId GUIDs; preserves encoding |

- **Original files untouched**: results are packaged into a ZIP for download.
  原件不改动，结果打包为 ZIP 下载。
- **Bilingual UI (中文 / English)**: auto-detects browser language; switch with the top-right button.
  中英双语界面：自动识别浏览器语言，右上角按钮可随时切换。
- **All processing runs in a Web Worker** — the page stays responsive even on large batches.
  全部处理在 Web Worker 中完成，大批量时页面不卡顿。

## Quick start / 快速开始

1. Download `drawing-id-batch-copier.html` and **double-click** it to open in Chrome / Edge / Firefox / Safari.
   下载 `drawing-id-batch-copier.html`，**双击**用 Chrome / Edge / Firefox / Safari 打开。
2. Enter the **Master ID** (e.g. `E01`) and **Copy as** targets (e.g. `E02,E03,E04` or `E02-E06`).
   填写「母版编号」（如 `E01`）和「复制为」（如 `E02,E03,E04` 或 `E02-E06`）。
3. Click **Select Folder** (to keep the whole Tekla folder tree) or **Select PDF / DXF / XML / IFC Files**, or drag & drop files.
   点「选择整个文件夹」保留完整目录结构，或「选择多个文件」，也可直接拖放。
4. When the log shows `Done`, click **Download Result ZIP**, then unzip.
   日志出现 `Done / 完成` 后，点「下载结果 ZIP」并解压即可。

## Requirements / 运行环境

- Modern browser with Web Streams and Web Workers: Chrome / Edge 90+, Firefox 113+, Safari 16.4+.
  支持 Web Streams 与 Web Workers 的现代浏览器：Chrome / Edge 90+、Firefox 113+、Safari 16.4+。
- ASCII IDs only for DXF / XML / IFC (byte-level replacement preserves ANSI_1252 / iso-8859-1 encoding).
  DXF / XML / IFC 仅支持 ASCII 编号（字节级替换以保留原编码）。
- Equal-length IDs (e.g. `E01` → `E02`) guarantee zero layout shift in PDF; unequal lengths are supported and checked visually.
  等长编号（如 `E01` → `E02`）可保证 PDF 布局零变化；不等长也可用，界面徽章会提示。

## Notes / 注意事项

- Browser sandbox cannot overwrite files on disk in place, so output is delivered as a ZIP copy.
  浏览器沙箱无法原地覆盖磁盘文件，因此以 ZIP 副本输出。
- GUIDs / GlobalIds / entity handles are deliberately preserved to keep BIM/CAD references intact.
  GUID / GlobalId / 实体句柄会被刻意保留，以免破坏 BIM/CAD 引用关系。
- Verify generated drawings in your CAD/BIM viewer before issuing them to fabrication.
  正式下料或发图前，请在 CAD/BIM 软件中复核生成结果。

## License

MIT — see [LICENSE](LICENSE).
