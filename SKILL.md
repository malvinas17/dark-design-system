---
name: dark-design-system
description: Unified dark-theme design system for matplotlib charts and HTML reports. Apply this whenever generating Python charts or HTML reports for a consistent visual identity.
---

# Dark Design System

A consistent dark visual style for **Python matplotlib charts** and **HTML reports**.
Same color tokens, two output targets.

---

## Color Palette

```python
# Python constants (matplotlib)
FIG_BG  = '#0f1117'   # page / figure background
AX_BG   = '#1a1d2e'   # card / axes background
BORDER  = '#2d3748'   # grid lines, borders, spines

TEXT    = '#e2e8f0'   # primary text, titles, bar labels
SUBTEXT = '#94a3b8'   # secondary text, tick labels, axis labels
GRID    = '#2d3748'   # grid lines (same as BORDER)

C1 = '#7c6af7'   # purple  — primary accent, first series
C2 = '#22d3ee'   # cyan    — second series, positive signal
C3 = '#f97316'   # orange  — warning, third series
C4 = '#4ade80'   # green   — growth, positive change
C5 = '#f43f5e'   # red     — negative change, alert
C6 = '#facc15'   # yellow  — highlight, annotation
```

```css
/* CSS variables (HTML reports) */
:root {
  --bg:     #0f1117;
  --card:   #1a1d2e;
  --border: #2d3748;
  --text:   #e2e8f0;
  --sub:    #94a3b8;
  --accent: #7c6af7;   /* = C1 purple */
  --bull:   #22d3ee;   /* = C2 cyan   */
  --warn:   #f97316;   /* = C3 orange */
  --green:  #4ade80;   /* = C4        */
  --bear:   #f43f5e;   /* = C5 red    */
  --yellow: #facc15;   /* = C6        */
}
```

---

## Matplotlib — Quick Start

### Setup

```python
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt

plt.rcParams['font.family'] = ['Arial', 'DejaVu Sans']
plt.rcParams['axes.unicode_minus'] = False
```

### Axes Styling (copy-paste)

```python
def style_ax(ax, title, xlabel=None, ylabel=None):
    ax.set_facecolor(AX_BG)
    for spine in ax.spines.values():
        spine.set_color(GRID)
    ax.tick_params(colors=SUBTEXT, labelsize=10)
    ax.set_title(title, color=TEXT, fontsize=13, fontweight='bold', pad=12)
    if xlabel:
        ax.set_xlabel(xlabel, color=SUBTEXT, fontsize=10)
    if ylabel:
        ax.set_ylabel(ylabel, color=SUBTEXT, fontsize=10)
    ax.grid(axis='y', color=GRID, linewidth=0.5, linestyle='--')
    ax.set_axisbelow(True)
# For horizontal bar charts, use axis='x' instead of axis='y'
```

### Figure Setup

```python
fig = plt.figure(figsize=(13, 14))
fig.patch.set_facecolor(FIG_BG)

# Title block
fig.text(0.5, 0.98, 'Main Title', ha='center', va='top',
         color=TEXT, fontsize=18, fontweight='bold')
fig.text(0.5, 0.96, 'Subtitle | metric 1  |  metric 2',
         ha='center', va='top', color=SUBTEXT, fontsize=11)
```

### Font Sizes

| Element | Size |
|---------|------|
| Figure title (suptitle) | 18 |
| Subtitle | 11 |
| Subplot title | 13 |
| Axis label | 10 |
| Tick label | 10 |
| Bar label | 10 |
| Legend | 9 |
| Annotation | 9 |

### Figure Sizing

| Layout | figsize |
|--------|---------|
| 1 plot | (9, 5) |
| 1×2 | (12, 5) |
| 2×2 | (12, 9) |
| 3×2 | (13, 14) |
| 4+ rows single-col | (12, rows × 3.5) |

### Bar Labels

```python
bars = ax.bar(x, y, color=C1, alpha=0.85, width=0.6, zorder=3)
ax.bar_label(bars, fmt='%.1f', color=TEXT, fontsize=10, padding=4)
```

### Legend (always pass these params)

```python
ax.legend(fontsize=9, facecolor=AX_BG, labelcolor=TEXT,
          framealpha=0.8, loc='upper right')
```

### Saving

```python
plt.savefig('output.png', dpi=150, bbox_inches='tight',
            facecolor=fig.get_facecolor())
```

### Pre-save Checklist

- [ ] Every `add_subplot()` is followed by `style_ax()`
- [ ] `invert_yaxis()` called exactly once per ax (not twice)
- [ ] Every legend has `facecolor=AX_BG, labelcolor=TEXT`
- [ ] Figure background is `#0f1117`
- [ ] `dpi=150` (not 72 or 300)
- [ ] All labels are English

---

## HTML Report — Quick Start

### Full Page Shell

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Report Title</title>
<style>
  :root {
    --bg: #0f1117; --card: #1a1d2e; --border: #2d3748;
    --text: #e2e8f0; --sub: #94a3b8; --accent: #7c6af7;
    --bull: #22d3ee; --bear: #f43f5e; --warn: #f97316;
    --green: #4ade80; --yellow: #facc15;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { background: var(--bg); color: var(--text);
         font-family: -apple-system, 'Segoe UI', sans-serif;
         font-size: 15px; line-height: 1.7; padding: 32px 24px;
         max-width: 1100px; margin: 0 auto; }
  h1 { font-size: 1.8rem; font-weight: 700; color: var(--bull); margin-bottom: 4px; }
  .meta { color: var(--sub); font-size: 0.85rem; margin-bottom: 40px; }
  .meta span { margin-right: 20px; }
  h2 { font-size: 1.25rem; font-weight: 600; color: var(--accent);
       margin: 48px 0 16px; padding-bottom: 8px; border-bottom: 1px solid var(--border); }
  h3 { font-size: 1rem; font-weight: 600; color: var(--yellow); margin: 20px 0 8px; }
  p  { color: var(--text); margin-bottom: 12px; }
  table { width: 100%; border-collapse: collapse; margin: 16px 0 24px; font-size: 0.9rem; }
  th { background: var(--card); color: var(--sub); font-weight: 600;
       text-align: left; padding: 8px 12px; border-bottom: 2px solid var(--border); }
  td { padding: 7px 12px; border-bottom: 1px solid var(--border); }
  tr:hover td { background: rgba(124,106,247,0.06); }
  .chart { width: 100%; border-radius: 10px; border: 1px solid var(--border); margin: 20px 0 28px; display: block; }
  .tag { display: inline-block; padding: 2px 8px; border-radius: 4px; font-size: 0.8rem; font-weight: 600; margin-right: 4px; }
  .tag-green  { background: rgba(74,222,128,0.15);  color: var(--green); }
  .tag-red    { background: rgba(244,63,94,0.15);   color: var(--bear); }
  .tag-blue   { background: rgba(34,211,238,0.15);  color: var(--bull); }
  .tag-warn   { background: rgba(249,115,22,0.15);  color: var(--warn); }
  .tag-purple { background: rgba(124,106,247,0.15); color: var(--accent); }
  .tag-yellow { background: rgba(250,204,21,0.15);  color: var(--yellow); }
  .alert   { background: var(--card); border-left: 3px solid var(--warn);   padding: 12px 16px; border-radius: 0 8px 8px 0; margin: 16px 0; }
  .insight { background: var(--card); border-left: 3px solid var(--accent); padding: 12px 16px; border-radius: 0 8px 8px 0; margin: 16px 0; }
  .rule    { background: var(--card); border-left: 3px solid var(--green);  padding: 12px 16px; border-radius: 0 8px 8px 0; margin: 16px 0; }
  code { background: var(--card); padding: 2px 6px; border-radius: 4px;
         font-family: 'JetBrains Mono', monospace; font-size: 0.85em; color: var(--yellow); }
  .grid2 { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; margin: 16px 0; }
  .stat-card { background: var(--card); border: 1px solid var(--border); border-radius: 8px; padding: 16px; }
  .stat-val  { font-size: 1.5rem; font-weight: 700; color: var(--bull); }
  .stat-lbl  { font-size: 0.82rem; color: var(--sub); margin-top: 4px; }
  footer { margin-top: 60px; padding-top: 20px; border-top: 1px solid var(--border);
           color: var(--sub); font-size: 0.8rem; text-align: center; }
  @media (max-width: 640px) { .grid2 { grid-template-columns: 1fr; } }
</style>
</head>
<body>

<h1>Report Title</h1>
<div class="meta"><span>2026-01-01</span><span>Source: Internal Data</span></div>

<!-- content here -->

<footer>Team · 2026-01-01</footer>
</body>
</html>
```

### Component Reference

| Component | Use case | HTML |
|-----------|----------|------|
| `.insight` (purple left border) | Key findings, conclusions | `<div class="insight">...</div>` |
| `.alert` (orange left border) | Risks, open questions | `<div class="alert">...</div>` |
| `.rule` (green left border) | Action rules, takeaways | `<div class="rule">...</div>` |
| `.stat-card` | Key metric display | see below |
| `.tag` | Inline colored labels | `<span class="tag tag-red">text</span>` |
| `.chart` | Full-width chart image | `<img src="chart.png" class="chart">` |
| `.grid2` | Two-column layout | `<div class="grid2">...</div>` |

**stat-card:**
```html
<div class="grid2">
  <div class="stat-card">
    <div class="stat-val">+12.4%</div>
    <div class="stat-lbl">Week-over-week growth</div>
  </div>
</div>
```

---

## Design Rationale

- **`#0f1117` not pure black** — Pure black (`#000`) creates harsh contrast against white text. This near-black reduces eye strain for long reading sessions.
- **`#1a1d2e` for cards** — Slight blue tint separates content panels from background without a visible border.
- **Purple (`#7c6af7`) as primary accent** — Stands out against both the dark background and warm chart colors (orange, red). Neutral enough not to imply positive/negative.
- **Cyan (`#22d3ee`) for positive signals** — Common convention in trading/finance dashboards. Paired with red (`#f43f5e`) for bear signals.
- **Absolute font sizes in matplotlib** — Font pt sizes don't scale with figsize. Keep figsize small (≤14 wide) so bars don't dwarf text; never compensate with giant fonts.
