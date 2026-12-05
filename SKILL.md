---
name: catalog-qr-notion-pipeline
description: Use when extracting QR codes from factory product PDF catalogs, scraping WeChat or Clewm SPA pages for product media and spec tables, matching Excel product cutout images, and syncing multi-factory catalogs into Notion with zero-trust auditing.
---

# Catalog QR-to-Notion Pipeline

## Overview

End-to-end 5-stage pipeline for turning factory PDF/Excel product catalogs with QR codes into a structured, media-rich Notion database with zero-omission recall and zero-trust verification.

**Core rule:** Never trust scraped QR pages or Notion writes blindly. Isolate factory QR errata, parse HTML tables as native Notion `table` blocks, backstop every SKU with its official Excel white-background cutout image, and verify the live Notion database in an independent subagent.

## Pipeline Architecture

```
Step 1: PDF + Excel Scan  ──►  manifest.json (QR URLs, errata flags, Excel row binding)
Step 2: Browser Fetch     ──►  meta.json + raw/ (WeChat DOM & Clewm SPA via ego-browser)
Step 3: Media & Specs     ──►  processed.json + processed/ (catalog_00, faststart MP4, tables)
Step 4: Notion Sync       ──►  Live Notion DB + notion_sync_state.json + manual_video_queue
Step 5: Zero-Trust Audit  ──►  Independent subagent checks A0–A6 against live Notion + Excel
```

## Stage-by-Stage Engineering Patterns

### Step 1: PDF QR Scan & Cross-Model Errata Quarantine

- Bind every SKU 1:1 to its authoritative Excel row (`excel_row`, `sn`, `brand`, `category`). Allow multi-row SKUs when an Excel catalog legitimately lists multiple variants under one SKU.
- Decode QR codes from PDF pages (PyMuPDF render + QR decoder) and filter out generic company homepages/mini-programs (`generic_homepage_qr`).
- Maintain an explicit `PDF_QR_ERRATA` config per factory before scraping:
  - **`swaps`**: Factory printed two adjacent SKUs' QR codes swapped on the PDF artwork — swap `qr_url` at manifest build time.
  - **`misprints`**: QR code on PDF genuinely points to a different car model — mark `misprint_quarantined = True`, clear `raw/` media, set `QR素材状态 = "原厂画册印错码"`, add a yellow warning callout, and retain **only** the SKU's own official Excel image.

### Step 2: WeChat & Clewm Fetching (`ego-browser`)

- **WeChat articles (`mp.weixin.qq.com`)**:
  - Use a **single-pass DOM tree walker** inside `#js_content` so `<table>` elements never leak into flat text/heading lines.
  - Promote `colspan=1` table section headers (e.g., `产品参数信息 / Product information`) cleanly to `heading_2`.
  - Capture `meta[property="og:image"]` (`raw_cover_01.<ext>`) when distinct from body images.
  - Follow `"账号已迁移"` / `"该公众号已迁移"` redirects up to **2 hops** (`访问文章` / `wechat_redirect`).
  - Detect deleted/unsynced articles (`该内容已被发布者删除`, `未将文章素材同步至新账号`) explicitly as `deleted_article`.
  - Guard `page.goto` with retries, `task.newPage()` recovery, and per-URL `refreshed_urls` resume state (never crash the whole batch on one transient timeout).
- **Clewm SPAs (`qr61.cn` / `cli.im`)**:
  - Wait for actual rendered content; **never** cache an empty SPA shell (`\u200e` title, 0 media, 0 markdown) as `status: "ok"`.
  - Detect workspace permission locks explicitly as `status: "team_locked"` (`QR素材状态 = "原厂外链受限"`).
  - Add a Python `urllib` / HTTP/1.1 fallback if `ncstatic.clewm.net` drops HTTP/2 browser fetches.

### Step 3: Media Processing, Official Cutouts & Specs

- **Official Excel white-bg cutouts (`catalog_00`)**: Extract embedded `ws._images` anchored to each SKU's `excel_row` and place `catalog_00` **first** in the product gallery (`ordered_blocks`). Every SKU—including `no_qr`, `deleted_article`, `team_locked`, and `misprint_quarantined`—has at least its official product photo.
- **Global GIF deduplication**: Hash all `.gif` files across the factory; drop high-frequency decorative/logo/QR-footer GIFs (`gif_audit.json`).
- **Video normalization**: Normalize MP4s with `ffmpeg -movflags +faststart` and reuse existing normalized files across incremental runs.
- **Spec extraction**: Parse `net_weight`, `gross_weight`, and `package_size` from structured HTML `<table>` rows first, falling back to OCR text on spec images, and populate Notion's `包装与重量` column.

### Step 4: Notion Sync, Rate-Limit Stability & Heavy Videos

- **Rate-limit & timeout protection (`ntn` CLI)**:
  - Wrap every `subprocess.run(["ntn", ...])` with `timeout=120` and `10` jittered exponential retries for `429` / `5xx` / `TimeoutExpired`.
  - Serialize `ntn api` (`GET`/`PATCH`/`POST`/`DELETE`) starts with a global `0.30s` pacing lock (`~3.3 req/s`) to stay under Notion's rate limit without `429` storms.
  - Wrap long runs in `caffeinate -i` on macOS so idle sleep never leaves half-open sockets.
- **Idempotent page updates**:
  - Skip `archived` or `in_trash` blocks when deleting old blocks, and ignore `"Can't edit block that is archived"` errors from retried `DELETE` calls.
  - Render HTML tables via native Notion `table` blocks (`table_width` uniform across all `table_row`s, cells padded to match).
  - Place product images **before** spec tables.
- **Heavy-video split (`--max-video-mb 20`)**:
  - Preserve already-uploaded `>20 MiB` Notion `video` blocks on existing pages (`preserve_existing_videos=True`, inserting prefix blocks via `position: {"type": "start"}` and appending suffix blocks after).
  - Defer un-uploaded `>20 MiB` videos to `manual_video_queue.json`, generate `manual_video_queue.md` + `_manual_large_videos/` symlinks named `{SN:03d}_{SKU}_{short_page_id}__{filename}`, and set Notion `QR素材状态 = "待传大视频"` for easy filtering.
  - Rebuild `manual_video_queue.json` from the full `notion_sync_state.json` (not just the current partial run's `results`) so resumed runs never wipe the queue.

### Step 5: Independent Zero-Trust Audit (`A0–A6`)

Always run the audit in a fresh subagent against live Notion API + Excel ground truth + local `meta.json`:

| Gate | What It Verifies |
|---|---|
| `A0_recall` | Notion row count per factory == Excel row count, zero missing/extra rows |
| `A1_binding` | Brand & category properties match Excel ground truth |
| `A2_media` | Native `file` storage (no external hotlinks), live block counts == DB property counts, no 0-media pages, no silent 0-media Clewm SPA `"ok"` |
| `A3_text_naming` | Compliant `[Brand] Model Year \| Category \| SKU` title, semantic filenames, zero banned UI noise tokens |
| `A4_directory` | Required filter/grouping select properties populated |
| `A5_cross_model` | Quarantined misprints have `原厂画册印错码` + warning callout + 0 wrong-car media; Clewm headings match catalog/shared SKUs |
| `A6_table_formatting` | Source HTML tables rendered as native Notion `table` blocks (never flattened into 10+ `heading_3` lines) |

## Common Mistakes

- **Masking `ThreadPoolExecutor` exceptions**: On an unhandled exception inside `for fut in as_completed(futs): fut.result()`, Python exits the `with ThreadPoolExecutor` block and blocks in `shutdown(wait=True)` until all queued futures finish, making logs appear frozen while workers keep mutating state. Handle retries inside workers so single transient errors don't abort a 700-SKU batch.
- **Caching empty SPA renders**: Never write `status: "ok"` when an SPA returns empty body/title and 0 assets.
- **Partial-run queue overwrite**: Always aggregate `manual_video_queue.json` from persisted `notion_sync_state.json`, never only from `results` of the latest `--skus` / resumed batch.
