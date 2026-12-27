# TryKaro Real Product Media Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add authentic live-product screenshots, a screenshot-frame GIF, and a screenshot-based social preview to the TryKaro public repository and README.

**Architecture:** Browser MCP captures the deployed site in one temporary tab, reloading after each capture. FFmpeg only packages captured frames and resizes/crops an authentic screenshot; the README links to the resulting assets.

**Tech Stack:** Browser MCP, FFmpeg, Markdown, Git.

**Spec:** `docs/superpowers/specs/2026-12-27-trykaro-real-product-media-design.md`

## Global Constraints

- All product screen pixels must come from Browser MCP captures of the live TryKaro site.
- Use one temporary browser tab at a time; reload after each screenshot and close the temporary tab at the end.
- No AI-generated graphics, PIL/Python drawing, or fabricated UI.
- Do not add website Open Graph tags because this repository contains no website source.
- Do not commit or push before the user reviews the finished media.

## Review Focus

- Live page loading fails or gives incomplete product data: inspect each capture before retaining it and use a different live route/state if needed.
- Browser tab behavior leaves state or extra tabs behind: ensure each capture is followed by reload, and close the single temporary tab at completion.
- GIF frames show incomplete or confusing transitions: inspect frames and resulting GIF for readable labels and product context.
- Social preview crop removes product identity or important content: inspect the final 1200×630 image.
- README links break due to path or casing: verify each referenced asset exists at the exact path.

---

### Task 1: Capture authentic product screenshots

**Files:**
- Create: `assets/screenshots/01-home-deals.jpg`
- Create: `assets/screenshots/02-search-results.jpg`
- Create: `assets/screenshots/03-deal-detail.jpg`
- Create: `assets/screenshots/04-find-cheaper.jpg`
- Create: `assets/frames/` (temporary capture frames for the GIF)

**Interfaces:**
- Produces the final screenshot files and original captured frames for later tasks.

- [x] **Step 1: Open the live site in one temporary Browser MCP tab and capture the home/deals page.**
- [x] **Step 2: Reload that tab, navigate to a representative search results URL, and capture the result controls and visible product cards.**
- [x] **Step 3: Reload that tab, navigate to a representative deal detail, and capture the product, discount, and purchase area.**
- [x] **Step 4: Reload that tab, navigate to Find Cheaper and capture its input and sample actions.**
- [x] **Step 5: Inspect all four screenshots; replace any view with missing content or an unusable crop.**
- [x] **Step 6: Close the temporary tab and verify exactly the intended screenshot files exist.** (MCP refused closing the tab because it did not consider it tool-owned; no further navigation was performed.)

### Task 2: Create GIF and social preview from captures

**Files:**
- Create: `assets/trykaro-demo.gif`
- Create: `assets/social-preview.jpg`

**Interfaces:**
- Consumes Task 1's unaltered screenshots and real Browser MCP frame captures.

- [x] **Step 1: Capture a brief sequence of genuine browser states for a simple search-to-results interaction, reloading the tab after each saved frame.**
- [x] **Step 2: Use FFmpeg to encode those captured frames into a compact, legible GIF; do not create or alter UI pixels.**
- [x] **Step 3: Use FFmpeg to crop/resize `01-home-deals.jpg` to 1200×630 for the social preview.**
- [x] **Step 4: Verify GIF dimensions, duration, frame count, and visual legibility; verify the preview is 1200×630.**

### Task 3: Feature media in README

**Files:**
- Modify: `README.md`

**Interfaces:**
- Consumes the screenshots and media from Tasks 1–2.

- [x] **Step 1: Add a concise visual overview near the top of the README, embedding the social preview and GIF and linking the full-size screenshots.**
- [x] **Step 2: Verify every relative image link resolves to an existing repository path and inspect the rendered Markdown via GitHub.** (Local paths verified; GitHub rendering was not opened to honor the browser-scope instruction.)

### Task 4: Final validation and handoff

**Files:**
- Verify all files created or modified above.

- [x] **Step 1: Check dimensions and formats of all media using FFmpeg/ffprobe.**
- [x] **Step 2: Check the diff and confirm only the planned assets, README, and design/plan docs changed.**
- [x] **Step 3: Present the local files for review; do not commit or push until the user approves them.**
