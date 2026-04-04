## [2026-04-04 14:15] - STYLE

### Files Modified
- `index.html`

### Changes Made
- Added `border: 1px solid #ddd` on `.preview-frame` so the preview region is outlined (matches control input borders).

### Impact
- Preview area has a visible frame on the light gray page background.

### Testing Notes
- Resize the window and confirm the border follows the rounded corners.

---

## [2026-04-04 14:00] - STYLE

### Files Modified
- `index.html`

### Changes Made
- Removed `background: #424242` from `.preview-frame` so the live preview sits on the same page background as the rest of the app (`#f5f5f5` from `body`).

### Impact
- Preview panel no longer shows a dark gray chrome around the banner.

### Testing Notes
- Open `index.html` and confirm the preview area looks correct with padding unchanged.

---

## [2026-04-04 13:00] - STYLE

### Files Modified
- `banner.html`

### Changes Made
- Added `border-bottom: 1px dashed var(--color)` on `.bottom-border`.
- Removed the footer’s `border-top` so the lockup/footer divider is a single dashed line (not dashed plus solid).

### Impact
- The separator between the headline block and the tagline row is now dashed instead of solid.

### Testing Notes
- Confirm spacing still matches the intended 140px banner height.

---

## [2026-04-04 12:45] - STYLE

### Files Modified
- `banner.html`

### Changes Made
- Set `line-height: normal` on `.copyright-cell` so those labels no longer use the banner-wide `line-height: 100%` rule (and use the browser default line height for 11px text).

### Impact
- Copyright badge text may sit slightly looser vertically than other banner text.

### Testing Notes
- Check the © / 20 / 26 cells still align in the 16px-tall badge.

---

## [2026-04-04 12:30] - STYLE

### Files Modified
- `banner.html`

### Changes Made
- Set `line-height: 100%` on `.banner` and `.banner *` so each element resolves against its own `font-size` (a single rule on `.banner` would inherit a fixed pixel line-height and break the headline scale); removed old per-element `line-height` values.

### Impact
- Tighter vertical rhythm (100% vs previous 1.6 on copyright and 1 on other text). Layout may shift slightly where multi-line text or padding interacted with line boxes.

### Testing Notes
- Visually check copyright badge, headline, and footer alignment after the change.

---

## [2026-04-04 12:15] - STYLE

### Files Modified
- `banner.html`

### Changes Made
- Removed `background: #424242` from `.banner` so the banner area is transparent and shows through whatever is behind it (e.g. page default or parent).

### Impact
- Logo block, grid strip, and other nested backgrounds are unchanged; only the main banner container no longer fills with gray.

### Testing Notes
- Open `banner.html` and confirm the banner rectangle shows the page background through the lockup/footer areas.

---

## [2026-04-04 12:00] - STYLE

### Files Modified
- `banner.html`

### Changes Made
- Removed the dark gray (`#2a2a2a`) background from the `body` so the page uses the browser default (typically white) behind the centered banner.

### Impact
- Only the outer page chrome was no longer tinted.

### Testing Notes
- Open `banner.html` in a browser and confirm the area around the banner is no longer dark gray.

---
