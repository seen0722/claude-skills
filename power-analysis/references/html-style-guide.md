# HTML Report Style Guide

Generate a self-contained HTML file with all CSS inline. No external dependencies.

## CSS Custom Properties (Dark Theme)

```css
:root {
  --bg: #0f1117;
  --surface: #1a1d27;
  --surface2: #232734;
  --border: #2e3348;
  --text: #e0e2eb;
  --text-dim: #8b8fa5;
  --accent: #6c8cff;
  --accent-dim: #4a5e99;
  --red: #ff6b6b;
  --red-dim: #5c2a2a;
  --amber: #ffb347;
  --amber-dim: #5c4a1f;
  --green: #6bcf7f;
  --green-dim: #1f4a2a;
  --cyan: #6bcfcf;
}
```

## Page Structure

```html
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Power Management Analysis Report — <Device></title>
  <style>/* all CSS here */</style>
</head>
<body>
  <header>
    <div class="container">
      <h1>Title</h1>
      <div class="meta-grid"><!-- device/build/date info --></div>
    </div>
  </header>

  <nav class="toc"><!-- sticky table of contents --></nav>

  <div class="container">
    <div class="summary-cards"><!-- 4 summary cards --></div>
    <!-- sections with h2, tables, callouts, charts -->
  </div>
</body>
</html>
```

## Component Patterns

### Summary Cards (top of page)
```html
<div class="summary-cards">
  <div class="card">
    <div class="card-label">Reports Analyzed</div>
    <div class="card-value">3</div>
  </div>
  <div class="card card-danger">
    <div class="card-label">Deep Doze Rate Range</div>
    <div class="card-value">50.5 – 93.0 mAh/h</div>
    <div class="card-sub">Ideal: &lt; 20 mAh/h</div>
  </div>
  <!-- ... -->
</div>
```

CSS for cards:
```css
.summary-cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1rem;
  margin-bottom: 2rem;
}
.card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 8px;
  padding: 1.2rem;
}
.card-label { font-size: 0.78rem; color: var(--text-dim); text-transform: uppercase; letter-spacing: 0.05em; }
.card-value { font-size: 1.6rem; font-weight: 700; color: #fff; margin: 0.3rem 0; font-variant-numeric: tabular-nums; }
.card-sub { font-size: 0.78rem; color: var(--text-dim); }
.card-danger { border-left: 3px solid var(--red); }
.card-warn { border-left: 3px solid var(--amber); }
.card-ok { border-left: 3px solid var(--green); }
.card-info { border-left: 3px solid var(--accent); }
```

### Severity Badges
```html
<span class="badge badge-critical">Critical</span>
<span class="badge badge-warning">Warning</span>
<span class="badge badge-ok">OK</span>
<span class="badge badge-info">Info</span>
```

```css
.badge {
  display: inline-block;
  padding: 0.15rem 0.55rem;
  border-radius: 4px;
  font-size: 0.72rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.04em;
}
.badge-critical { background: var(--red-dim); color: var(--red); }
.badge-warning { background: var(--amber-dim); color: var(--amber); }
.badge-ok { background: var(--green-dim); color: var(--green); }
.badge-info { background: var(--surface2); color: var(--accent); }
```

### Tables
```css
.table-wrap { overflow-x: auto; margin: 0.8rem 0 1.2rem; }
table { width: 100%; border-collapse: collapse; font-size: 0.85rem; white-space: nowrap; }
th {
  background: var(--surface2);
  color: var(--text-dim);
  font-weight: 600;
  text-align: left;
  padding: 0.55rem 0.8rem;
  border-bottom: 2px solid var(--border);
  text-transform: uppercase;
  font-size: 0.72rem;
  letter-spacing: 0.04em;
}
td {
  padding: 0.5rem 0.8rem;
  border-bottom: 1px solid var(--border);
  font-variant-numeric: tabular-nums;
}
tr:hover td { background: rgba(108, 140, 255, 0.04); }
tr.highlight td { background: rgba(255, 107, 107, 0.08); }
tr.highlight-amber td { background: rgba(255, 179, 71, 0.08); }
```

### Visual Bar Charts
Convert ASCII bar charts to HTML bars:
```html
<div class="bar-chart">
  <div class="bar-row">
    <span class="bar-label">Phone-ANR</span>
    <div class="bar-track">
      <div class="bar-fill bar-danger" style="width: 54%"></div>
    </div>
    <span class="bar-value">50.5 mAh/h</span>
  </div>
  <!-- more rows -->
</div>
```

```css
.bar-chart { margin: 1rem 0; }
.bar-row { display: flex; align-items: center; margin-bottom: 0.6rem; }
.bar-label { width: 120px; font-size: 0.82rem; color: var(--text-dim); flex-shrink: 0; }
.bar-track { flex: 1; height: 22px; background: var(--surface2); border-radius: 4px; overflow: hidden; margin: 0 0.8rem; }
.bar-fill { height: 100%; border-radius: 4px; transition: width 0.3s; }
.bar-fill.bar-danger { background: linear-gradient(90deg, var(--red) 0%, #ff8888 100%); }
.bar-fill.bar-warn { background: linear-gradient(90deg, var(--amber) 0%, #ffd080 100%); }
.bar-fill.bar-ok { background: linear-gradient(90deg, var(--green) 0%, #90e0a0 100%); }
.bar-fill.bar-info { background: linear-gradient(90deg, var(--accent) 0%, #90b0ff 100%); }
.bar-value { width: 100px; font-size: 0.82rem; font-weight: 600; color: var(--text); text-align: right; flex-shrink: 0; font-variant-numeric: tabular-nums; }
```

### Callout Boxes
```html
<div class="callout">Neutral observation</div>
<div class="callout callout-warn">Warning-level observation</div>
<div class="callout callout-danger">Critical finding</div>
<div class="callout callout-ok">Positive finding</div>
```

```css
.callout {
  background: var(--surface2);
  border-left: 3px solid var(--accent);
  padding: 0.8rem 1rem;
  margin: 1rem 0;
  border-radius: 0 6px 6px 0;
  font-size: 0.88rem;
  color: var(--text-dim);
}
.callout strong { color: var(--text); }
.callout-warn { border-left-color: var(--amber); }
.callout-danger { border-left-color: var(--red); }
.callout-ok { border-left-color: var(--green); }
```

### Sticky TOC (sidebar on wide screens)
```css
.toc {
  position: fixed;
  top: 1rem;
  right: 1rem;
  width: 220px;
  max-height: 90vh;
  overflow-y: auto;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 8px;
  padding: 1rem;
  font-size: 0.75rem;
  z-index: 100;
}
.toc a {
  display: block;
  color: var(--text-dim);
  text-decoration: none;
  padding: 0.25rem 0;
  border-left: 2px solid transparent;
  padding-left: 0.5rem;
}
.toc a:hover { color: var(--accent); border-left-color: var(--accent); }

@media (max-width: 1400px) { .toc { display: none; } }
@media print {
  .toc { display: none; }
  body { background: white; color: #333; }
  .card, table, .callout { break-inside: avoid; }
}
```

### Recommendation Priority Sections
Use colored left border on h3:
```css
h3.p0 { border-left: 3px solid var(--red); padding-left: 0.8rem; }
h3.p1 { border-left: 3px solid var(--amber); padding-left: 0.8rem; }
h3.p2 { border-left: 3px solid var(--accent); padding-left: 0.8rem; }
h3.p3 { border-left: 3px solid var(--text-dim); padding-left: 0.8rem; }
```
