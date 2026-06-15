# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A single-file, client-side SPA for interview preparation targeting Java and Angular developers (Vietnamese language, middle-level curriculum). No build system, no dependencies, no server required.

**To run:** Open `index.html` directly in any modern browser. No compilation or installation needed.

## Architecture

Everything lives in `index.html` (~4,000+ lines) in three sequential sections:

1. **`<style>` (lines 7–220)** — CSS with custom properties for theming (`data-theme="dark/light"`), responsive layout, and component styles.

2. **`<body>` structure (lines ~223–256)** — Three-region layout:
   - Header: language tabs (Java/Angular), difficulty filter dropdown, quiz-mode toggle, theme toggle
   - Sidebar: search box + topic navigation with per-topic question counts
   - Main area: dynamically rendered question/answer cards

3. **`<script>` (lines ~258–end)** — All application logic:
   - `CURRICULUM` object — the entire question bank, organized as `CURRICULUM[lang][groupKey][topicKey][]` where each entry has `{ q, tag, answer, code, tip }`
   - DOM rendering functions that rebuild the sidebar and card list whenever the active tab, filter, or search term changes
   - Event handlers for expand/collapse, copy-code, quiz mode (reveal/mark known/review/unknown), and progress tracking
   - `localStorage` for persisting theme preference and quiz progress

## Data Model

```
CURRICULUM = {
  java: {
    "group_key": {
      "topic_key": [
        { q: "question text", tag: "basic|mid|adv", answer: "...", code: "...", tip: "..." }
      ]
    }
  },
  angular: { /* same shape */ }
}
```

`tag` values: `"basic"`, `"mid"`, `"adv"` — used by the difficulty filter.

## Key Patterns

- **Re-render on state change**: Every filter/tab/search change calls the render functions that wipe and rebuild DOM from `CURRICULUM`. There is no virtual DOM or diffing.
- **Quiz mode state**: Stored in a plain JS object keyed by question index; persisted to `localStorage` on change.
- **Theme**: Toggled by setting `document.documentElement.setAttribute("data-theme", ...)` and saved to `localStorage`.
- **Code blocks**: Syntax-highlighted via a lightweight inline highlighter; each block gets a "Copy" button wired up via event delegation.

## Editing the Curriculum

To add or modify questions, edit the `CURRICULUM` object in the `<script>` section. Follow the existing structure exactly — missing `answer`, `code`, or `tip` keys are safe (they're checked before rendering).
