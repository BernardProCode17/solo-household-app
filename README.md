<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Hearth — Solo OS: Linear Development Plan &amp; Live GitHub Tracker</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet" />
  <style>
    :root {
      --primary: #2563EB;
      --primary-hover: #1D4ED8;
      --primary-soft: #EFF6FF;
      --primary-border: #BFDBFE;
      --success: #16A34A;
      --success-soft: #F0FDF4;
      --success-border: #BBF7D0;
      --warning: #D97706;
      --warning-soft: #FFFBEB;
      --warning-border: #FDE68A;
      --error: #DC2626;
      --error-soft: #FEF2F2;
      --error-border: #FECACA;
      --surface: #FFFFFF;
      --surface-2: #F8FAFC;
      --surface-3: #F1F5F9;
      --border: #E2E8F0;
      --border-strong: #CBD5E1;
      --text: #0F172A;
      --text-2: #475569;
      --text-muted: #64748B;
      --font: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      --mono: 'JetBrains Mono', ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      --radius: 10px;
      --radius-sm: 6px;
      --radius-xs: 4px;
      --shadow-sm: 0 1px 2px rgba(15, 23, 42, 0.04);
      --shadow-md: 0 8px 24px rgba(15, 23, 42, 0.12);
    }

    *, *::before, *::after { box-sizing: border-box; }
    html, body {
      margin: 0;
      padding: 0;
      font-family: var(--font);
      background: var(--surface-2);
      color: var(--text);
      font-size: 14px;
      line-height: 1.5;
      -webkit-font-smoothing: antialiased;
    }

    button, input, textarea, select {
      font-family: inherit;
      font-size: inherit;
    }

    a { color: var(--primary); text-decoration: none; }
    a:hover { text-decoration: underline; }

    code, pre { font-family: var(--mono); }

    /* Top Header */
    .topbar {
      position: sticky;
      top: 0;
      z-index: 40;
      background: var(--surface);
      border-bottom: 1px solid var(--border);
    }
    .topbar-inner {
      max-width: 1220px;
      margin: 0 auto;
      padding: 12px 20px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      flex-wrap: wrap;
    }
    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
      min-width: 0;
    }
    .brand-mark {
      width: 34px;
      height: 34px;
      border-radius: 8px;
      background: var(--primary);
      color: #FFFFFF;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }
    .brand-text h1 {
      margin: 0;
      font-size: 15px;
      font-weight: 700;
      letter-spacing: -0.015em;
      color: var(--text);
      line-height: 1.2;
      white-space: nowrap;
    }
    .brand-text p {
      margin: 0;
      font-size: 12px;
      color: var(--text-muted);
      line-height: 1.2;
      white-space: nowrap;
    }

    .topbar-actions {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    /* Buttons */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      padding: 7px 12px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border-strong);
      background: var(--surface);
      color: var(--text);
      font-size: 13px;
      font-weight: 500;
      cursor: pointer;
      transition: background 0.12s ease, border-color 0.12s ease, color 0.12s ease;
      white-space: nowrap;
    }
    .btn:hover { background: var(--surface-2); border-color: #94A3B8; }
    .btn:active { background: var(--surface-3); }
    .btn-primary {
      background: var(--primary);
      border-color: var(--primary);
      color: #FFFFFF;
    }
    .btn-primary:hover { background: var(--primary-hover); border-color: var(--primary-hover); }
    .btn-soft {
      background: var(--primary-soft);
      border-color: var(--primary-border);
      color: var(--primary);
    }
    .btn-soft:hover { background: #DBEAFE; }
    .btn-success {
      background: var(--success-soft);
      border-color: var(--success-border);
      color: var(--success);
    }
    .btn-danger {
      background: var(--error-soft);
      border-color: var(--error-border);
      color: var(--error);
    }
    .btn-sm { padding: 5px 9px; font-size: 12px; }
    .btn-xs { padding: 3px 7px; font-size: 11px; border-radius: var(--radius-xs); }
    .btn svg { width: 14px; height: 14px; flex-shrink: 0; }

    .status-dot {
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background: var(--text-muted);
      display: inline-block;
      flex-shrink: 0;
    }
    .status-dot.connected { background: var(--success); }
    .status-dot.syncing { background: var(--warning); }
    .status-dot.error { background: var(--error); }

    /* Sub Navigation Tabs */
    .nav-tabs {
      max-width: 1220px;
      margin: 0 auto;
      padding: 0 20px;
      display: flex;
      gap: 4px;
      overflow-x: auto;
      border-top: 1px solid var(--border);
      scrollbar-width: none;
    }
    .nav-tabs::-webkit-scrollbar { display: none; }
    .nav-tab {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 10px 12px;
      border: none;
      border-bottom: 2px solid transparent;
      background: transparent;
      color: var(--text-2);
      font-size: 13px;
      font-weight: 500;
      cursor: pointer;
      white-space: nowrap;
      transition: color 0.12s ease, border-color 0.12s ease;
    }
    .nav-tab:hover { color: var(--text); }
    .nav-tab.active {
      color: var(--primary);
      border-bottom-color: var(--primary);
      font-weight: 600;
    }
    .tab-badge {
      font-size: 11px;
      font-weight: 600;
      padding: 1px 6px;
      border-radius: 999px;
      background: var(--surface-3);
      color: var(--text-2);
    }
    .nav-tab.active .tab-badge {
      background: var(--primary-soft);
      color: var(--primary);
    }

    /* Main Container */
    .container {
      max-width: 1220px;
      margin: 0 auto;
      padding: 20px;
    }
    .view-panel { display: none; }
    .view-panel.active { display: block; }

    /* Alert Banner */
    .banner {
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 12px;
      padding: 12px 14px;
      border-radius: var(--radius);
      border: 1px solid var(--border);
      background: var(--surface);
      margin-bottom: 16px;
      font-size: 13px;
    }
    .banner.info { background: var(--primary-soft); border-color: var(--primary-border); color: #1E3A8A; }
    .banner.error { background: var(--error-soft); border-color: var(--error-border); color: #991B1B; }
    .banner.warning { background: var(--warning-soft); border-color: var(--warning-border); color: #92400E; }
    .banner.success { background: var(--success-soft); border-color: var(--success-border); color: #166534; }
    .banner strong { font-weight: 600; }

    /* KPI Strip */
    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 12px;
      margin-bottom: 16px;
    }
    .kpi-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 14px 16px;
      box-shadow: var(--shadow-sm);
    }
    .kpi-label {
      font-size: 11px;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: var(--text-muted);
      margin-bottom: 6px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    .kpi-value {
      font-size: 22px;
      font-weight: 700;
      letter-spacing: -0.02em;
      color: var(--text);
      line-height: 1.2;
    }
    .kpi-sub {
      font-size: 12px;
      color: var(--text-2);
      margin-top: 4px;
    }
    .progress-bar {
      height: 6px;
      background: var(--surface-3);
      border-radius: 999px;
      overflow: hidden;
      margin-top: 8px;
    }
    .progress-fill {
      height: 100%;
      background: var(--primary);
      border-radius: 999px;
      transition: width 0.25s ease;
    }
    .progress-fill.green { background: var(--success); }

    /* What's Next Card */
    .next-card {
      background: var(--surface);
      border: 1px solid var(--primary-border);
      border-left: 4px solid var(--primary);
      border-radius: var(--radius);
      padding: 16px 18px;
      margin-bottom: 16px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
      flex-wrap: wrap;
      box-shadow: var(--shadow-sm);
    }
    .next-card.all-done {
      border-color: var(--success-border);
      border-left-color: var(--success);
      background: var(--success-soft);
    }
    .next-eyebrow {
      font-size: 11px;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: var(--primary);
      margin-bottom: 4px;
    }
    .next-card.all-done .next-eyebrow { color: var(--success); }
    .next-title {
      font-size: 16px;
      font-weight: 700;
      color: var(--text);
      margin: 0 0 3px 0;
    }
    .next-meta {
      font-size: 13px;
      color: var(--text-2);
      margin: 0;
    }
    .next-actions {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    /* Toolbar */
    .toolbar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 16px;
      flex-wrap: wrap;
    }
    .search-box {
      position: relative;
      flex: 1 1 240px;
      max-width: 380px;
    }
    .search-box input {
      width: 100%;
      padding: 8px 12px 8px 34px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border-strong);
      background: var(--surface);
      color: var(--text);
      font-size: 13px;
      outline: none;
    }
    .search-box input:focus {
      border-color: var(--primary);
      box-shadow: 0 0 0 3px var(--primary-soft);
    }
    .search-box svg {
      position: absolute;
      left: 10px;
      top: 50%;
      transform: translateY(-50%);
      width: 15px;
      height: 15px;
      color: var(--text-muted);
      pointer-events: none;
    }
    .filter-group {
      display: flex;
      align-items: center;
      gap: 6px;
      flex-wrap: wrap;
    }
    .pill-btn {
      padding: 5px 10px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text-2);
      font-size: 12px;
      font-weight: 500;
      cursor: pointer;
    }
    .pill-btn:hover { border-color: var(--border-strong); color: var(--text); }
    .pill-btn.active {
      background: var(--primary-soft);
      border-color: var(--primary-border);
      color: var(--primary);
      font-weight: 600;
    }

    /* Timeline & Chunk Cards */
    .timeline {
      position: relative;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }
    .chunk-item {
      position: relative;
      display: grid;
      grid-template-columns: 44px minmax(0, 1fr);
      gap: 12px;
      align-items: stretch;
    }
    .chunk-rail {
      display: flex;
      flex-direction: column;
      align-items: center;
    }
    .chunk-node {
      width: 34px;
      height: 34px;
      border-radius: 8px;
      border: 1.5px solid var(--border-strong);
      background: var(--surface);
      color: var(--text-2);
      font-family: var(--mono);
      font-size: 12px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
      z-index: 1;
    }
    .chunk-item.status-done .chunk-node {
      background: var(--success);
      border-color: var(--success);
      color: #FFFFFF;
    }
    .chunk-item.status-in_progress .chunk-node {
      background: var(--warning-soft);
      border-color: var(--warning);
      color: var(--warning);
    }
    .chunk-item.status-next .chunk-node {
      background: var(--primary);
      border-color: var(--primary);
      color: #FFFFFF;
    }
    .chunk-line {
      width: 2px;
      flex: 1;
      background: var(--border);
      margin: 4px 0 -8px 0;
    }
    .chunk-item:last-child .chunk-line { display: none; }
    .chunk-item.status-done .chunk-line { background: #86EFAC; }

    .chunk-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      box-shadow: var(--shadow-sm);
      overflow: hidden;
      transition: border-color 0.15s ease;
    }
    .chunk-item.status-next .chunk-card { border-color: var(--primary-border); }
    .chunk-item.status-done .chunk-card { border-color: var(--success-border); }
    .chunk-item.status-in_progress .chunk-card { border-color: var(--warning-border); }

    .chunk-header {
      padding: 14px 16px;
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 12px;
      cursor: pointer;
      user-select: none;
    }
    .chunk-header:hover { background: var(--surface-2); }
    .chunk-header-left { min-width: 0; flex: 1; }
    .chunk-title-row {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
      margin-bottom: 4px;
    }
    .chunk-title {
      font-size: 15px;
      font-weight: 600;
      color: var(--text);
      margin: 0;
      letter-spacing: -0.01em;
    }
    .chunk-summary {
      font-size: 13px;
      color: var(--text-2);
      margin: 0;
    }
    .chunk-meta-row {
      display: flex;
      align-items: center;
      gap: 6px;
      flex-wrap: wrap;
      margin-top: 8px;
    }
    .chunk-header-right {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-shrink: 0;
    }

    /* Badges */
    .badge {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      padding: 2px 8px;
      border-radius: 999px;
      font-size: 11px;
      font-weight: 600;
      line-height: 1.4;
      border: 1px solid transparent;
      white-space: nowrap;
    }
    .badge-done { background: var(--success-soft); color: var(--success); border-color: var(--success-border); }
    .badge-progress { background: var(--warning-soft); color: var(--warning); border-color: var(--warning-border); }
    .badge-next { background: var(--primary-soft); color: var(--primary); border-color: var(--primary-border); }
    .badge-pending { background: var(--surface-3); color: var(--text-2); border-color: var(--border); }
    .badge-screen { background: var(--surface-2); color: var(--text-2); border-color: var(--border); font-weight: 500; }
    .badge-table { background: #F1F5F9; color: #334155; border-color: #E2E8F0; font-family: var(--mono); font-size: 10.5px; font-weight: 500; }
    .badge-mono { font-family: var(--mono); font-size: 11px; }
    .badge-error { background: var(--error-soft); color: var(--error); border-color: var(--error-border); }

    .chevron {
      width: 18px;
      height: 18px;
      color: var(--text-muted);
      transition: transform 0.15s ease;
    }
    .chunk-card.open .chevron { transform: rotate(180deg); }

    .chunk-body {
      display: none;
      border-top: 1px solid var(--border);
      padding: 16px;
      background: #FFFFFF;
    }
    .chunk-card.open .chunk-body { display: block; }

    .chunk-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 12px;
      margin-bottom: 14px;
    }
    .sub-box {
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 12px;
      background: var(--surface-2);
    }
    .sub-box h4 {
      margin: 0 0 8px 0;
      font-size: 11px;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: var(--text-muted);
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    .sub-box ul {
      margin: 0;
      padding-left: 16px;
      font-size: 12.5px;
      color: var(--text-2);
    }
    .sub-box li { margin-bottom: 4px; }
    .sub-box li:last-child { margin-bottom: 0; }
    .scope-label {
      display: inline-block;
      font-size: 10px;
      font-weight: 700;
      text-transform: uppercase;
      padding: 1px 5px;
      border-radius: 3px;
      margin-right: 4px;
    }
    .scope-in { background: var(--success-soft); color: var(--success); }
    .scope-out { background: var(--error-soft); color: var(--error); }

    .file-chips {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
    }
    .file-chip {
      font-family: var(--mono);
      font-size: 11px;
      padding: 3px 7px;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 4px;
      color: var(--text);
    }

    /* Checklist */
    .checklist {
      display: flex;
      flex-direction: column;
      gap: 6px;
      margin-top: 6px;
    }
    .check-row {
      display: flex;
      align-items: flex-start;
      gap: 8px;
      padding: 7px 9px;
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      background: var(--surface);
      cursor: pointer;
      transition: background 0.1s ease;
    }
    .check-row:hover { background: var(--surface-2); }
    .check-row input[type="checkbox"] {
      margin: 2px 0 0 0;
      width: 15px;
      height: 15px;
      accent-color: var(--success);
      cursor: pointer;
      flex-shrink: 0;
    }
    .check-row.checked {
      background: var(--success-soft);
      border-color: var(--success-border);
    }
    .check-row.checked span {
      color: #166534;
      text-decoration: line-through;
      text-decoration-color: #86EFAC;
    }
    .check-row span {
      font-size: 12.5px;
      color: var(--text);
      line-height: 1.4;
    }

    /* Matched Commits inside Chunk */
    .commit-mini-list {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }
    .commit-mini {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      padding: 6px 9px;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      font-size: 12px;
    }
    .commit-sha {
      font-family: var(--mono);
      font-size: 11px;
      font-weight: 600;
      color: var(--primary);
      background: var(--primary-soft);
      padding: 1px 5px;
      border-radius: 3px;
      flex-shrink: 0;
    }
    .commit-msg {
      flex: 1;
      min-width: 0;
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
      color: var(--text);
    }
    .commit-time {
      font-size: 11px;
      color: var(--text-muted);
      white-space: nowrap;
    }

    /* Prompt Box */
    .prompt-box {
      margin-top: 14px;
      border: 1px solid var(--border-strong);
      border-radius: var(--radius-sm);
      overflow: hidden;
    }
    .prompt-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 8px 12px;
      background: var(--surface-3);
      border-bottom: 1px solid var(--border);
      font-size: 12px;
      font-weight: 600;
      color: var(--text);
      gap: 8px;
    }
    .prompt-pre {
      margin: 0;
      padding: 12px;
      background: #0F172A;
      color: #E2E8F0;
      font-family: var(--mono);
      font-size: 11.5px;
      line-height: 1.55;
      white-space: pre-wrap;
      word-break: break-word;
      max-height: 220px;
      overflow-y: auto;
    }

    .chunk-footer {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-top: 14px;
      padding-top: 12px;
      border-top: 1px solid var(--border);
      flex-wrap: wrap;
    }

    /* Section Card (for Schema, GitHub, Host tabs) */
    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 18px;
      margin-bottom: 16px;
      box-shadow: var(--shadow-sm);
    }
    .card-header {
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 12px;
      margin-bottom: 14px;
      flex-wrap: wrap;
    }
    .card-title {
      margin: 0;
      font-size: 15px;
      font-weight: 700;
      color: var(--text);
    }
    .card-sub {
      margin: 3px 0 0 0;
      font-size: 12.5px;
      color: var(--text-2);
    }

    /* SVG Pipeline Map */
    .svg-wrap {
      width: 100%;
      overflow-x: auto;
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      background: var(--surface-2);
      padding: 10px;
    }
    .map-node { cursor: pointer; }
    .map-node rect { transition: stroke 0.15s ease, fill 0.15s ease; }
    .map-node:hover rect { stroke: #2563EB; stroke-width: 2; }
    .map-detail {
      margin-top: 12px;
      padding: 12px 14px;
      border-radius: var(--radius-sm);
      background: var(--primary-soft);
      border: 1px solid var(--primary-border);
      font-size: 12.5px;
      color: #1E3A8A;
    }

    /* Tables */
    .table-wrap {
      width: 100%;
      overflow-x: auto;
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
    }
    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 12.5px;
      background: var(--surface);
    }
    th, td {
      text-align: left;
      padding: 9px 12px;
      border-bottom: 1px solid var(--border);
      vertical-align: top;
    }
    th {
      background: var(--surface-2);
      font-size: 11px;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: var(--text-muted);
      white-space: nowrap;
    }
    tr:last-child td { border-bottom: none; }
    tr:hover td { background: #FAFBFD; }

    /* Schema Cards */
    .schema-grid {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 12px;
    }
    .schema-card {
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 12px;
      background: var(--surface);
    }
    .schema-name {
      font-family: var(--mono);
      font-size: 13px;
      font-weight: 700;
      color: var(--primary);
      margin-bottom: 4px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
    }
    .schema-rls {
      font-size: 10px;
      font-weight: 600;
      padding: 1px 5px;
      border-radius: 3px;
      background: var(--success-soft);
      color: var(--success);
      border: 1px solid var(--success-border);
    }
    .schema-cols {
      font-family: var(--mono);
      font-size: 11px;
      color: var(--text-2);
      line-height: 1.55;
      margin: 8px 0;
    }
    .schema-fk {
      font-size: 11px;
      color: var(--text-muted);
      border-top: 1px solid var(--border);
      padding-top: 6px;
    }

    /* Repo Memory Files Grid */
    .memory-grid {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 12px;
      margin-bottom: 14px;
    }
    .memory-card {
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 12px;
      background: var(--surface-2);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }
    .memory-card.found { background: var(--success-soft); border-color: var(--success-border); }
    .memory-card.missing { background: var(--error-soft); border-color: var(--error-border); }

    /* Code Pre */
    .code-pre {
      margin: 0;
      padding: 12px;
      background: #0F172A;
      color: #E2E8F0;
      border-radius: var(--radius-sm);
      font-family: var(--mono);
      font-size: 11.5px;
      line-height: 1.55;
      overflow-x: auto;
      white-space: pre-wrap;
      word-break: break-word;
    }

    /* Steps (Host Guide) */
    .steps-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 14px;
      margin-bottom: 16px;
    }
    .step-card {
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 16px;
      background: var(--surface-2);
    }
    .step-card h4 {
      margin: 0 0 8px 0;
      font-size: 14px;
      font-weight: 700;
      color: var(--text);
    }
    .step-card ol {
      margin: 0;
      padding-left: 18px;
      font-size: 13px;
      color: var(--text-2);
    }
    .step-card li { margin-bottom: 6px; }

    /* Modal */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.45);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 100;
    }
    .modal-backdrop.open { display: flex; }
    .modal {
      width: 100%;
      max-width: 480px;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 12px;
      box-shadow: var(--shadow-md);
      overflow: hidden;
    }
    .modal-header {
      padding: 14px 18px;
      border-bottom: 1px solid var(--border);
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    .modal-header h3 {
      margin: 0;
      font-size: 15px;
      font-weight: 700;
    }
    .modal-body { padding: 16px 18px; }
    .modal-footer {
      padding: 12px 18px;
      border-top: 1px solid var(--border);
      background: var(--surface-2);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      flex-wrap: wrap;
    }
    .form-group { margin-bottom: 12px; }
    .form-group label {
      display: block;
      font-size: 12px;
      font-weight: 600;
      color: var(--text);
      margin-bottom: 4px;
    }
    .form-group input[type="text"],
    .form-group input[type="password"] {
      width: 100%;
      padding: 8px 10px;
      border: 1px solid var(--border-strong);
      border-radius: var(--radius-sm);
      font-size: 13px;
      color: var(--text);
      background: var(--surface);
      outline: none;
    }
    .form-group input:focus {
      border-color: var(--primary);
      box-shadow: 0 0 0 3px var(--primary-soft);
    }
    .form-hint {
      font-size: 11.5px;
      color: var(--text-muted);
      margin-top: 4px;
    }
    .checkbox-inline {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 13px;
      color: var(--text);
      cursor: pointer;
    }
    .checkbox-inline input { accent-color: var(--primary); }

    /* Toast */
    .toast-wrap {
      position: fixed;
      bottom: 20px;
      right: 20px;
      z-index: 200;
      display: flex;
      flex-direction: column;
      gap: 8px;
      pointer-events: none;
    }
    .toast {
      background: #0F172A;
      color: #FFFFFF;
      padding: 9px 14px;
      border-radius: 8px;
      font-size: 12.5px;
      font-weight: 500;
      box-shadow: var(--shadow-md);
      display: flex;
      align-items: center;
      gap: 8px;
    }
    .toast.success { background: #166534; }
    .toast.error { background: #991B1B; }

    /* Empty state */
    .empty-state {
      text-align: center;
      padding: 28px 16px;
      color: var(--text-muted);
      font-size: 13px;
      border: 1px dashed var(--border-strong);
      border-radius: var(--radius-sm);
      background: var(--surface);
    }

    /* Responsive */
    @media (max-width: 900px) {
      .kpi-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
      .schema-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
      .memory-grid { grid-template-columns: 1fr; }
      .steps-grid { grid-template-columns: 1fr; }
      .chunk-grid { grid-template-columns: 1fr; }
    }
    @media (max-width: 600px) {
      .topbar-inner { padding: 10px 14px; }
      .nav-tabs { padding: 0 14px; }
      .container { padding: 14px; }
      .kpi-grid { grid-template-columns: 1fr 1fr; gap: 8px; }
      .schema-grid { grid-template-columns: 1fr; }
      .chunk-item { grid-template-columns: 1fr; gap: 0; }
      .chunk-rail { display: none; }
      .brand-text p { display: none; }
    }
  </style>
</head>
<body>
  <header class="topbar">
    <div class="topbar-inner">
      <div class="brand">
        <div class="brand-mark" aria-hidden="true">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M3 10.5L12 3l9 7.5"></path>
            <path d="M5 9.5V20a1 1 0 0 0 1 1h12a1 1 0 0 0 1-1V9.5"></path>
            <path d="M9.5 21v-6h5v6"></path>
          </svg>
        </div>
        <div class="brand-text">
          <h1>Hearth — Solo OS</h1>
          <p>Linear Development Plan &amp; Live GitHub Tracker</p>
        </div>
      </div>
      <div class="topbar-actions">
        <button class="btn" id="btnOpenConnect" type="button">
          <span class="status-dot" id="connDot"></span>
          <span id="connBtnLabel">Connect GitHub</span>
        </button>
        <button class="btn btn-soft" id="btnCopyReview" type="button">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="9" y="9" width="13" height="13" rx="2"></rect><path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"></path></svg>
          <span>Copy Status for AI Review</span>
        </button>
      </div>
    </div>
    <nav class="nav-tabs" role="tablist" aria-label="Tracker Views">
      <button class="nav-tab active" data-tab="roadmap" role="tab" aria-selected="true" type="button">
        <span>Overview &amp; Roadmap</span>
        <span class="tab-badge" id="tabBadgeChunks">0/11</span>
      </button>
      <button class="nav-tab" data-tab="schema" role="tab" aria-selected="false" type="button">
        <span>Schema &amp; Connections</span>
        <span class="tab-badge">13 screens</span>
      </button>
      <button class="nav-tab" data-tab="github" role="tab" aria-selected="false" type="button">
        <span>Live GitHub Feed</span>
        <span class="tab-badge" id="tabBadgeCommits">0</span>
      </button>
      <button class="nav-tab" data-tab="host" role="tab" aria-selected="false" type="button">
        <span>Host &amp; Setup</span>
      </button>
    </nav>
  </header>

  <main class="container">
    <div id="globalBanner"></div>

    <!-- VIEW 1: OVERVIEW & ROADMAP -->
    <section class="view-panel active" id="view-roadmap">
      <div class="kpi-grid">
        <div class="kpi-card">
          <div class="kpi-label"><span>Overall Progress</span><span id="kpiPctText">0%</span></div>
          <div class="kpi-value" id="kpiDoneCount">0 / 11</div>
          <div class="kpi-sub">Sequential chunks completed</div>
          <div class="progress-bar"><div class="progress-fill green" id="kpiProgressBar" style="width:0%"></div></div>
        </div>
        <div class="kpi-card">
          <div class="kpi-label"><span>Acceptance Checks</span><span id="kpiCheckPct">0%</span></div>
          <div class="kpi-value" id="kpiCheckCount">0 / 0</div>
          <div class="kpi-sub">Manual &amp; verified items</div>
          <div class="progress-bar"><div class="progress-fill" id="kpiCheckBar" style="width:0%"></div></div>
        </div>
        <div class="kpi-card">
          <div class="kpi-label"><span>Matched Commits</span><span>GitHub</span></div>
          <div class="kpi-value" id="kpiCommits">0</div>
          <div class="kpi-sub" id="kpiCommitsSub">Local mode (no repo linked)</div>
        </div>
        <div class="kpi-card">
          <div class="kpi-label"><span>Repo Memory</span><span>3 Files</span></div>
          <div class="kpi-value" id="kpiMemory">—</div>
          <div class="kpi-sub" id="kpiMemorySub">PROJECT_SPEC · STATE · CONTRACTS</div>
        </div>
      </div>

      <div id="whatsNextContainer"></div>

      <div class="toolbar">
        <div class="search-box">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="11" cy="11" r="8"></circle><line x1="21" y1="21" x2="16.65" y2="16.65"></line></svg>
          <input type="text" id="chunkSearch" placeholder="Search chunks, screens, tables, files..." />
        </div>
        <div class="filter-group">
          <button class="pill-btn active" data-filter="all" type="button">All (11)</button>
          <button class="pill-btn" data-filter="next" type="button">Next Up</button>
          <button class="pill-btn" data-filter="in_progress" type="button">In Progress</button>
          <button class="pill-btn" data-filter="done" type="button">Done</button>
          <button class="pill-btn" data-filter="pending" type="button">Not Started</button>
          <button class="btn btn-sm" id="btnExpandAll" type="button">Expand All</button>
          <button class="btn btn-sm" id="btnCollapseAll" type="button">Collapse All</button>
        </div>
      </div>

      <div class="timeline" id="chunkTimeline"></div>
    </section>

    <!-- VIEW 2: SCHEMA & CONNECTIONS -->
    <section class="view-panel" id="view-schema">
      <div class="card">
        <div class="card-header">
          <div>
            <h2 class="card-title">Linear Dependency &amp; Data Connection Map</h2>
            <p class="card-sub">Click any chunk or layer node to inspect connected tables, routes, and Stitch screens.</p>
          </div>
          <span class="badge badge-next">Strict Linear C0 → C10</span>
        </div>
        <div class="svg-wrap">
          <svg viewBox="0 0 1120 340" width="1120" height="340" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Hearth Solo OS Linear Dependency Pipeline">
            <!-- Row labels -->
            <text x="14" y="34" font-size="11" font-weight="700" fill="#64748B" font-family="Inter, sans-serif">FOUNDATION</text>
            <text x="14" y="138" font-size="11" font-weight="700" fill="#64748B" font-family="Inter, sans-serif">CORE LOOP</text>
            <text x="14" y="242" font-size="11" font-weight="700" fill="#64748B" font-family="Inter, sans-serif">HUBS &amp; POLISH</text>

            <!-- Connectors Row 1 -->
            <line x1="250" y1="68" x2="290" y2="68" stroke="#94A3B8" stroke-width="2" />
            <polygon points="290,68 282,63 282,73" fill="#94A3B8" />
            <line x1="510" y1="68" x2="550" y2="68" stroke="#94A3B8" stroke-width="2" />
            <polygon points="550,68 542,63 542,73" fill="#94A3B8" />
            <line x1="770" y1="68" x2="810" y2="68" stroke="#94A3B8" stroke-width="2" />
            <polygon points="810,68 802,63 802,73" fill="#94A3B8" />
            <!-- Wrap Row 1 to Row 2 -->
            <path d="M920,98 L920,115 L140,115 L140,140" fill="none" stroke="#94A3B8" stroke-width="2" />
            <polygon points="140,142 135,134 145,134" fill="#94A3B8" />

            <!-- Connectors Row 2 -->
            <line x1="250" y1="172" x2="290" y2="172" stroke="#94A3B8" stroke-width="2" />
            <polygon points="290,172 282,167 282,177" fill="#94A3B8" />
            <line x1="510" y1="172" x2="550" y2="172" stroke="#94A3B8" stroke-width="2" />
            <polygon points="550,172 542,167 542,177" fill="#94A3B8" />
            <line x1="770" y1="172" x2="810" y2="172" stroke="#94A3B8" stroke-width="2" />
            <polygon points="810,172 802,167 802,177" fill="#94A3B8" />
            <!-- Wrap Row 2 to Row 3 -->
            <path d="M920,202 L920,220 L140,220 L140,244" fill="none" stroke="#94A3B8" stroke-width="2" />
            <polygon points="140,246 135,238 145,238" fill="#94A3B8" />

            <!-- Connectors Row 3 -->
            <line x1="295" y1="276" x2="355" y2="276" stroke="#94A3B8" stroke-width="2" />
            <polygon points="355,276 347,271 347,281" fill="#94A3B8" />
            <line x1="600" y1="276" x2="660" y2="276" stroke="#94A3B8" stroke-width="2" />
            <polygon points="660,276 652,271 652,281" fill="#94A3B8" />

            <!-- Row 1 Nodes: C0, C1, C2, C3 -->
            <g class="map-node" data-map-chunk="C0">
              <rect x="30" y="42" width="220" height="56" rx="8" fill="#FFFFFF" stroke="#CBD5E1" stroke-width="1.5" />
              <text x="44" y="63" font-size="11" font-weight="700" fill="#2563EB" font-family="JetBrains Mono, monospace">[C0] REPO &amp; TOKENS</text>
              <text x="44" y="81" font-size="12" fill="#0F172A" font-family="Inter, sans-serif">Expo · NativeWind · 3-File Memory</text>
            </g>
            <g class="map-node" data-map-chunk="C1">
              <rect x="290" y="42" width="220" height="56" rx="8" fill="#FFFFFF" stroke="#CBD5E1" stroke-width="1.5" />
              <text x="304" y="63" font-size="11" font-weight="700" fill="#2563EB" font-family="JetBrains Mono, monospace">[C1] AUTH &amp; DB SCHEMA</text>
              <text x="304" y="81" font-size="12" fill="#0F172A" font-family="Inter, sans-serif">11 Supabase Tables + RLS + Types</text>
            </g>
            <g class="map-node" data-map-chunk="C2">
              <rect x="550" y="42" width="220" height="56" rx="8" fill="#FFFFFF" stroke="#CBD5E1" stroke-width="1.5" />
              <text x="564" y="63" font-size="11" font-weight="700" fill="#2563EB" font-family="JetBrains Mono, monospace">[C2] NAV SHELL</text>
              <text x="564" y="81" font-size="12" fill="#0F172A" font-family="Inter, sans-serif">5-Tab Bar · + FAB · Stack Fixes</text>
            </g>
            <g class="map-node" data-map-chunk="C3">
              <rect x="810" y="42" width="220" height="56" rx="8" fill="#EFF6FF" stroke="#93C5FD" stroke-width="1.5" />
              <text x="824" y="63" font-size="11" font-weight="700" fill="#2563EB" font-family="JetBrains Mono, monospace">[C3] ONBOARDING (#1)</text>
              <text x="824" y="81" font-size="12" fill="#0F172A" font-family="Inter, sans-serif">Seeds tasks &amp; consumables</text>
            </g>

            <!-- Row 2 Nodes: C4, C5, C6, C7 -->
            <g class="map-node" data-map-chunk="C4">
              <rect x="30" y="144" width="220" height="56" rx="8" fill="#FFFFFF" stroke="#CBD5E1" stroke-width="1.5" />
              <text x="44" y="165" font-size="11" font-weight="700" fill="#2563EB" font-family="JetBrains Mono, monospace">[C4] TASKS &amp; TODAY (#2, #7)</text>
              <text x="44" y="183" font-size="12" fill="#0F172A" font-family="Inter, sans-serif">Energy filter · tasks + task_logs</text>
            </g>
            <g class="map-node" data-map-chunk="C5">
              <rect x="290" y="144" width="220" height="56" rx="8" fill="#FFFFFF" stroke="#CBD5E1" stroke-width="1.5" />
              <text x="304" y="165" font-size="11" font-weight="700" fill="#2563EB" font-family="JetBrains Mono, monospace">[C5] CALENDAR (#8)</text>
              <text x="304" y="183" font-size="12" fill="#0F172A" font-family="Inter, sans-serif">Dots: Tasks + Events + Bills</text>
            </g>
            <g class="map-node" data-map-chunk="C6">
              <rect x="550" y="144" width="220" height="56" rx="8" fill="#FFFFFF" stroke="#CBD5E1" stroke-width="1.5" />
              <text x="564" y="165" font-size="11" font-weight="700" fill="#16A34A" font-family="JetBrains Mono, monospace">[C6] BUDGET CAD (#9)</text>
              <text x="564" y="183" font-size="12" fill="#0F172A" font-family="Inter, sans-serif">Mark Paid → Today &amp; Calendar</text>
            </g>
            <g class="map-node" data-map-chunk="C7">
              <rect x="810" y="144" width="220" height="56" rx="8" fill="#EFF6FF" stroke="#93C5FD" stroke-width="1.5" />
              <text x="824" y="165" font-size="11" font-weight="700" fill="#2563EB" font-family="JetBrains Mono, monospace">[C7] QUICK CREATE (#3)</text>
              <text x="824" y="183" font-size="12" fill="#0F172A" font-family="Inter, sans-serif">5 wired flows from blue + FAB</text>
            </g>

            <!-- Row 3 Nodes: C8, C9, C10 -->
            <g class="map-node" data-map-chunk="C8">
              <rect x="30" y="248" width="265" height="56" rx="8" fill="#FFFFFF" stroke="#CBD5E1" stroke-width="1.5" />
              <text x="44" y="269" font-size="11" font-weight="700" fill="#2563EB" font-family="JetBrains Mono, monospace">[C8] MORE: SUPPLIES &amp; NOTES (#4,#10,#11)</text>
              <text x="44" y="287" font-size="12" fill="#0F172A" font-family="Inter, sans-serif">Tap-to-restock · Searchable cards</text>
            </g>
            <g class="map-node" data-map-chunk="C9">
              <rect x="355" y="248" width="245" height="56" rx="8" fill="#FFFFFF" stroke="#CBD5E1" stroke-width="1.5" />
              <text x="369" y="269" font-size="11" font-weight="700" fill="#D97706" font-family="JetBrains Mono, monospace">[C9] VAULT &amp; ICE (#5, #6)</text>
              <text x="369" y="287" font-size="12" fill="#0F172A" font-family="Inter, sans-serif">Storage PDF · Profile ICE sync</text>
            </g>
            <g class="map-node" data-map-chunk="C10">
              <rect x="660" y="248" width="370" height="56" rx="8" fill="#F0FDF4" stroke="#86EFAC" stroke-width="1.5" />
              <text x="674" y="269" font-size="11" font-weight="700" fill="#16A34A" font-family="JetBrains Mono, monospace">[C10] SETTINGS, PROFILE &amp; QA (#12, #13)</text>
              <text x="674" y="287" font-size="12" fill="#0F172A" font-family="Inter, sans-serif">&lt; Back fix · Digest alerts · Full data export</text>
            </g>
          </svg>
        </div>
        <div class="map-detail" id="mapDetail">
          Click any chunk box above to inspect its exact database tables, screen links, and handoff contract.
        </div>
      </div>

      <div class="card">
        <div class="card-header">
          <div>
            <h2 class="card-title">All 13 Finalized Stitch Screens</h2>
            <p class="card-sub">Every screen mapped to its owning chunk, Expo Router path, and Supabase tables.</p>
          </div>
        </div>
        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>#</th>
                <th>Screen Name</th>
                <th>Chunk</th>
                <th>Route / Presentation</th>
                <th>Connected Tables</th>
                <th>Key Behavior &amp; Nav Notes</th>
              </tr>
            </thead>
            <tbody id="screensTableBody"></tbody>
          </table>
        </div>
      </div>

      <div class="card">
        <div class="card-header">
          <div>
            <h2 class="card-title">Supabase Relational Schema (11 Tables + RLS)</h2>
            <p class="card-sub">Every table enforces <code>auth.uid() = user_id</code> row-level security. Copy the SQL starter for <code>[C1]</code>.</p>
          </div>
          <button class="btn btn-sm btn-soft" id="btnCopySql" type="button">Copy Schema SQL</button>
        </div>
        <div class="schema-grid" id="schemaGrid"></div>
      </div>
    </section>

    <!-- VIEW 3: LIVE GITHUB FEED -->
    <section class="view-panel" id="view-github">
      <div class="card">
        <div class="card-header">
          <div>
            <h2 class="card-title">GitHub Repository Sync &amp; Memory Check</h2>
            <p class="card-sub" id="ghMetaSub">Connect any public or private GitHub repository to auto-match commits to chunks [C0]–[C10].</p>
          </div>
          <div style="display:flex;gap:8px;flex-wrap:wrap;">
            <button class="btn btn-sm" id="btnLoadDemo" type="button">Preview Demo Commits</button>
            <button class="btn btn-sm btn-primary" id="btnRefreshGh" type="button">Sync Now</button>
            <button class="btn btn-sm" id="btnConfigureGh" type="button">Configure Repo</button>
          </div>
        </div>

        <div id="ghErrorBox"></div>

        <div class="memory-grid" id="memoryGrid"></div>

        <h3 style="margin:14px 0 8px 0;font-size:13px;font-weight:700;color:var(--text);">Live <code>STATE.md</code> Snapshot</h3>
        <pre class="code-pre" id="stateMdViewer">Connect a GitHub repository (or click "Preview Demo Commits") to display the live STATE.md file.</pre>
      </div>

      <div class="card">
        <div class="card-header">
          <div>
            <h2 class="card-title">Recent Commits Feed</h2>
            <p class="card-sub">Auto-detects tags like <code>[C0]</code>, <code>[C1]</code>, <code>chunk-2</code>, or <code>c3:</code> (case-insensitive).</p>
          </div>
          <div class="filter-group">
            <button class="pill-btn active" data-commit-filter="all" type="button">All</button>
            <button class="pill-btn" data-commit-filter="tagged" type="button">Tagged</button>
            <button class="pill-btn" data-commit-filter="untagged" type="button">Untagged</button>
          </div>
        </div>
        <div id="commitsFeed"></div>
      </div>
    </section>

    <!-- VIEW 4: HOST & SETUP -->
    <section class="view-panel" id="view-host">
      <div class="card">
        <div class="card-header">
          <div>
            <h2 class="card-title">2-Minute Free Live Hosting Guide ($0 Permanent URL)</h2>
            <p class="card-sub">This tracker is a single self-contained HTML file—no build step, no backend, no monthly fee.</p>
          </div>
          <button class="btn btn-primary btn-sm" id="btnDownloadHtml" type="button">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path><polyline points="7 10 12 15 17 10"></polyline><line x1="12" y1="15" x2="12" y2="3"></line></svg>
            Download <code>index.html</code>
          </button>
        </div>

        <div class="steps-grid">
          <div class="step-card">
            <h4>Option A: GitHub Pages (Recommended — Free Forever)</h4>
            <ol>
              <li>Click <strong>Download <code>index.html</code></strong> above.</li>
              <li>Create a public GitHub repo (e.g. <code>hearth-tracker</code>) or place it in <code>/docs/index.html</code> inside your main Hearth repo.</li>
              <li>Upload <code>index.html</code> and commit it to <code>main</code>.</li>
              <li>Go to <strong>Settings → Pages → Build and deployment</strong>, pick branch <code>main</code> (root or <code>/docs</code>), and click <strong>Save</strong>.</li>
              <li>Wait ~60 seconds. Your live URL will be <code>https://&lt;username&gt;.github.io/hearth-tracker/</code>.</li>
            </ol>
          </div>
          <div class="step-card">
            <h4>Option B: Netlify Drop or Vercel ($0 Drag &amp; Drop)</h4>
            <ol>
              <li>Click <strong>Download <code>index.html</code></strong> above and place it inside an empty folder.</li>
              <li>Open <strong>Netlify Drop</strong> (<code>app.netlify.com/drop</code>) or create a new static project on <strong>Vercel</strong>.</li>
              <li>Drag the folder onto the upload zone.</li>
              <li>You immediately get an HTTPS live URL you can bookmark on desktop and phone.</li>
              <li>Optional: open the tracker on your phone, tap <strong>Connect GitHub</strong>, and save your repo name once.</li>
            </ol>
          </div>
        </div>

        <div class="sub-box" style="margin-bottom:14px;">
          <h4>
            <span>COMMIT_CONVENTION.md (Copy into your repo root)</span>
            <button class="btn btn-xs btn-soft" id="btnCopyConvention" type="button">Copy Snippet</button>
          </h4>
          <pre class="code-pre" id="conventionSnippet"></pre>
        </div>

        <div class="sub-box">
          <h4>
            <span>STATE.md Starter (Copy into your repo root for live dashboard syncing)</span>
            <button class="btn btn-xs btn-soft" id="btnCopyStateStarter" type="button">Copy Snippet</button>
          </h4>
          <pre class="code-pre" id="stateStarterSnippet"></pre>
        </div>
      </div>
    </section>
  </main>

  <!-- GitHub Connection Modal -->
  <div class="modal-backdrop" id="connectModal" role="dialog" aria-modal="true" aria-labelledby="connectModalTitle">
    <div class="modal">
      <div class="modal-header">
        <h3 id="connectModalTitle">Connect GitHub Repository</h3>
        <button class="btn btn-xs" id="btnCloseModal" type="button" aria-label="Close">Close</button>
      </div>
      <div class="modal-body">
        <div class="form-group">
          <label for="inputRepo">Repository (<code>owner/repo</code>)</label>
          <input type="text" id="inputRepo" placeholder="username/hearth-solo-os" />
          <div class="form-hint">Public repositories work with no token.</div>
        </div>
        <div class="form-group">
          <label for="inputBranch">Branch</label>
          <input type="text" id="inputBranch" value="main" placeholder="main" />
        </div>
        <div class="form-group">
          <label for="inputToken">GitHub Personal Access Token (Optional)</label>
          <input type="password" id="inputToken" placeholder="ghp_... (only for private repos or higher rate limits)" />
          <div class="form-hint">Stored only in your browser <code>localStorage</code>. Never sent anywhere except <code>api.github.com</code>.</div>
        </div>
        <label class="checkbox-inline">
          <input type="checkbox" id="inputAutoRefresh" />
          <span>Auto-refresh every 60 seconds while this tab is open</span>
        </label>
      </div>
      <div class="modal-footer">
        <button class="btn btn-danger btn-sm" id="btnDisconnect" type="button">Disconnect / Use Local Demo</button>
        <div style="display:flex;gap:8px;">
          <button class="btn btn-sm" id="btnCancelModal" type="button">Cancel</button>
          <button class="btn btn-primary btn-sm" id="btnSaveConnect" type="button">Connect &amp; Sync</button>
        </div>
      </div>
    </div>
  </div>

  <div class="toast-wrap" id="toastWrap"></div>

  <script>
    (function () {
      'use strict';

      // ---------- DATA: 11 STRICTLY LINEAR CHUNKS ----------
      var CHUNKS = [
        {
          id: 'C0',
          num: 0,
          title: 'Repo Setup, Expo + TS + NativeWind & 3-File Repo Memory',
          summary: 'Bootstrap the Expo TypeScript app, Inter font, Hearth design tokens, and persistent AI context files.',
          screens: ['Design Tokens (all screens)'],
          tables: [],
          dependsOn: 'None (Starting point)',
          feedsInto: '[C1] Supabase Auth & Schema, [C2] Navigation Shell',
          scopeIn: [
            'Expo SDK + TypeScript strict mode + Expo Router setup',
            'NativeWind / Gluestack UI configured with Hearth palette (#2563EB, #EFF6FF, #16A34A, #D97706, #DC2626, #F8FAFC, #E2E8F0, #CBD5E1, #0F172A, #475569)',
            'Load Inter font family via @expo-google-fonts/inter and default CAD currency helper',
            'Create PROJECT_SPEC.md, STATE.md, and CONTRACTS.md in repo root'
          ],
          scopeOut: [
            'No Supabase queries or auth screens yet',
            'No bottom tab navigation or feature UI yet',
            'No gradients, glassmorphism, or dark mode clutter'
          ],
          files: [
            'package.json',
            'tailwind.config.js',
            'app/_layout.tsx',
            'src/theme/tokens.ts',
            'src/utils/currency.ts',
            'PROJECT_SPEC.md',
            'STATE.md',
            'CONTRACTS.md'
          ],
          criteria: [
            'App boots cleanly on Expo Go / simulator with Inter font rendered',
            'All Hearth palette tokens exported from src/theme/tokens.ts',
            'formatCAD(amount) formats amounts in Canadian Dollars (e.g. $1,250.00 CAD)',
            'PROJECT_SPEC.md, STATE.md, and CONTRACTS.md committed in repo root',
            'TypeScript check (npx tsc --noEmit) passes with zero errors'
          ],
          prompt: 'Read PROJECT_SPEC.md, STATE.md, and CONTRACTS.md if they exist (otherwise create them first). We are starting Chunk [C0] of Hearth — Solo OS.\n\nGoal: Set up Expo + TypeScript (strict) + Expo Router + NativeWind/Gluestack UI, load Inter font, define our exact Hearth utilitarian tokens (#2563EB primary, #EFF6FF soft, #16A34A success, #D97706 amber, #DC2626 red, #FFFFFF surface, #F8FAFC secondary, #E2E8F0 hairline, #CBD5E1 strong border, #0F172A / #475569 text), and add a formatCAD helper.\n\nDo NOT build Supabase auth or tab screens yet.\n\nWhen finished: run npx tsc --noEmit, update STATE.md (mark [C0] done and list files created), and commit with prefix "[C0] setup expo, nativewind, tokens, and 3-file repo memory".'
        },
        {
          id: 'C1',
          num: 1,
          title: 'Supabase Auth, Core Database Schema & Shared TypeScript Contracts',
          summary: 'Stand up Supabase client, email/magic-link auth, all 11 relational tables with RLS, and strict shared TS contracts.',
          screens: ['Auth Gate (pre-Onboarding)'],
          tables: ['profiles', 'home_profile', 'tasks', 'task_logs', 'calendar_events', 'budget_bills', 'expenses', 'notes', 'consumables', 'documents', 'emergency_card'],
          dependsOn: '[C0] Repo Setup & Design Tokens',
          feedsInto: '[C2] Nav Shell auth guard, [C3]–[C10] all data modules',
          scopeIn: [
            'Supabase client configured via EXPO_PUBLIC_SUPABASE_URL & EXPO_PUBLIC_SUPABASE_ANON_KEY with AsyncStorage session persistence',
            'Single SQL migration creating all 11 tables with exact FK links and RLS (auth.uid() = user_id)',
            'Shared TypeScript interfaces in src/types/contracts.ts and mirrored in CONTRACTS.md',
            'AuthContext hook (useAuth) providing session, signIn, signUp, signOut'
          ],
          scopeOut: [
            'No feature CRUD screens yet',
            'No Supabase Storage uploads yet (deferred to [C9])',
            'No push notifications yet (deferred to [C10])'
          ],
          files: [
            'src/lib/supabase.ts',
            'src/context/AuthContext.tsx',
            'src/types/contracts.ts',
            'supabase/migrations/001_initial_schema.sql',
            'CONTRACTS.md',
            'STATE.md'
          ],
          criteria: [
            'All 11 tables created with proper foreign keys (user_id, home_profile, task_id, bill_id)',
            'RLS enabled on every table with SELECT/INSERT/UPDATE/DELETE scoped to auth.uid()',
            'src/types/contracts.ts matches SQL schema 1-to-1 and is summarized in CONTRACTS.md',
            'Sign in / sign up / sign out persists session across app reloads',
            'No secrets or service_role keys committed to git'
          ],
          prompt: 'Read PROJECT_SPEC.md, STATE.md, and CONTRACTS.md first. Execute Chunk [C1] of Hearth — Solo OS.\n\nGoal: Configure Supabase client with AsyncStorage, create AuthContext, and write supabase/migrations/001_initial_schema.sql defining all 11 tables (profiles, home_profile, tasks, task_logs, calendar_events, budget_bills, expenses, notes, consumables, documents, emergency_card) with exact foreign keys and RLS policies (auth.uid() = user_id). Mirror all row/insert/update interfaces in src/types/contracts.ts and CONTRACTS.md.\n\nDo NOT build feature UI screens yet.\n\nWhen finished: verify tsc passes, update CONTRACTS.md and STATE.md, and commit with prefix "[C1] supabase auth, 11-table schema, rls, and contracts".'
        },
        {
          id: 'C2',
          num: 2,
          title: 'Navigation Shell, 5-Tab Bar, Stack Fixes & UI Primitives',
          summary: 'Build the Expo Router skeleton for all 13 finalized screens, centered blue + FAB, back links, and reusable primitives.',
          screens: ['#2 Today', '#3 Quick Create (trigger)', '#7/#8 Plan', '#9 Budget', '#11 More', '#12 Settings', '#13 Profile'],
          tables: ['profiles', 'home_profile'],
          dependsOn: '[C1] Supabase Auth & Contracts',
          feedsInto: '[C3] Onboarding, [C4]–[C10] all feature screens',
          scopeIn: [
            '5-tab bottom bar: Today, Plan, centered blue + Quick Create trigger, Budget, More',
            'Stack routes for More sub-screens (Supplies, Notes, Vault, Safety & ICE Card) with < More back headers',
            'Settings gear icon on Today and More headers → /settings',
            'EXPLICIT FIX: Add missing < Back arrow to Settings (#12) header and support hidden tab bar to match Profile (#13)',
            'Profile sub-page route (/settings/profile) with < Settings header and hidden bottom tab bar',
            'Reusable UI primitives: Card, HairlineRow, StatusBadge, EnergyPill, EmptyState, ScreenHeader'
          ],
          scopeOut: [
            'No live CRUD forms yet (placeholder views acceptable for unbuilt chunks)',
            'No Quick Create sheet actions yet (wired in [C7])'
          ],
          files: [
            'app/(tabs)/_layout.tsx',
            'app/(tabs)/today.tsx',
            'app/(tabs)/plan.tsx',
            'app/(tabs)/budget.tsx',
            'app/(tabs)/more.tsx',
            'app/more/supplies.tsx',
            'app/more/notes.tsx',
            'app/more/vault.tsx',
            'app/more/ice.tsx',
            'app/settings/index.tsx',
            'app/settings/profile.tsx',
            'src/components/ui/Primitives.tsx'
          ],
          criteria: [
            'Centered blue #2563EB + FAB sits cleanly inside 5-tab bar without clipping',
            'All 13 finalized Stitch screen routes exist and navigate cleanly without dead links',
            'Settings (#12) includes the < Back arrow and hidden tab bar option matching Profile (#13)',
            'More sub-screens show < More back button consistently',
            'Auth redirect sends unauthenticated users to login and un-onboarded users to Onboarding'
          ],
          prompt: 'Read PROJECT_SPEC.md, STATE.md, and CONTRACTS.md first. Execute Chunk [C2] of Hearth — Solo OS.\n\nGoal: Build the Expo Router navigation shell with the 5-tab bar (Today, Plan, centered blue + Quick Create trigger, Budget, More), stack routes for Supplies/Notes/Vault/ICE (< More back links), Settings gear icons on Today and More, and Profile (/settings/profile, < Settings, hidden tab bar). IMPORTANT FIX: Add the missing < Back arrow to Settings (#12) and allow hiding the bottom tab bar to match Profile (#13). Build reusable Hearth UI primitives (Card, Badge, EnergyPill, ScreenHeader, EmptyState).\n\nWhen finished: verify every route navigates cleanly, update STATE.md, and commit with prefix "[C2] nav shell, 5-tab bar, settings back fix, and ui primitives".'
        },
        {
          id: 'C3',
          num: 3,
          title: 'Onboarding — Home Setup (30-Second Wizard & Auto-Seed)',
          summary: 'Implement Screen #1 wizard capturing home type, laundry, and pets to persist home_profile and seed starter tasks & supplies.',
          screens: ['#1 Onboarding — Home Setup'],
          tables: ['home_profile', 'tasks', 'consumables'],
          dependsOn: '[C2] Navigation Shell & UI Primitives',
          feedsInto: '[C4] Tasks Engine & Today View, [C8] Supplies',
          scopeIn: [
            '3-step 30-second Home Setup wizard: (1) Home type (Apartment/Condo/House), (2) Laundry setup (In-unit/Shared/Offsite), (3) Pets (None/Cat/Dog/Other)',
            'Persist answers to home_profile with onboarding_completed = true',
            'Idempotent starter seeder inserting relevant starter tasks and consumables based on answers',
            'Redirect to Today (#2) upon completion; editable later from Settings (#12)'
          ],
          scopeOut: [
            'No complex multi-room inventory builder',
            'No calendar events or budget bills seeded automatically'
          ],
          files: [
            'app/onboarding/index.tsx',
            'src/features/onboarding/seedStarterData.ts',
            'src/features/onboarding/useHomeProfile.ts'
          ],
          criteria: [
            'Completing the 3 steps persists a row in home_profile with onboarding_completed = true',
            'Starter tasks and consumables match selected home type, laundry, and pet options',
            'Running the seeder twice does not duplicate rows (idempotent guard)',
            'After finishing, app routes straight to Today (#2) and stays there on relaunch'
          ],
          prompt: 'Read PROJECT_SPEC.md, STATE.md, and CONTRACTS.md first. Execute Chunk [C3] of Hearth — Solo OS.\n\nGoal: Implement Screen #1 Onboarding — Home Setup (30-second 3-step wizard: home type, laundry, pets). Persist to Supabase home_profile and run an idempotent seeder to populate starter tasks and consumables matching the user\'s selections. Route to Today (#2) when complete.\n\nWhen finished: verify tsc + duplicate-seed safety, update STATE.md, and commit with prefix "[C3] onboarding home setup wizard and starter seeder".'
        },
        {
          id: 'C4',
          num: 4,
          title: 'Tasks Engine, Energy Filter & Today / Plan — Tasks Views',
          summary: 'Wire core daily loop across Screen #2 (Today) and Screen #7 (Plan — Tasks) with Low/Medium/High energy filtering and task_logs.',
          screens: ['#2 Today', '#7 Plan — Tasks View'],
          tables: ['tasks', 'task_logs', 'home_profile'],
          dependsOn: '[C3] Onboarding seeded tasks',
          feedsInto: '[C5] Calendar Unified Agenda, [C7] Quick Create (New Task)',
          scopeIn: [
            'Today (#2): Low / Medium / High energy filter chips, daily task list, complete/undo toggling writing to task_logs',
            'Placeholder slot on Today (#2) for "Next upcoming bill" (wired live in [C6])',
            'Plan — Tasks (#7): segmented control with Today, Upcoming, Recurring tabs + shared energy filter',
            'Recurring task helper that computes next due_date on completion'
          ],
          scopeOut: [
            'No Calendar monthly grid yet (built in [C5])',
            'No Quick Create bottom sheet yet (built in [C7])'
          ],
          files: [
            'app/(tabs)/today.tsx',
            'app/(tabs)/plan.tsx',
            'src/features/tasks/useTasks.ts',
            'src/features/tasks/TaskRow.tsx',
            'src/features/tasks/EnergyFilterBar.tsx'
          ],
          criteria: [
            'Energy filter (All / Low / Medium / High) filters both Today and Plan — Tasks smoothly',
            'Completing a task updates status immediately and writes a timestamped row in task_logs',
            'Recurring tasks advance to their next due_date cleanly upon completion',
            'Today displays empty-state calm message when no tasks match the selected energy level'
          ],
          prompt: 'Read PROJECT_SPEC.md, STATE.md, and CONTRACTS.md first. Execute Chunk [C4] of Hearth — Solo OS.\n\nGoal: Build the Tasks Engine powering Screen #2 (Today) and Screen #7 (Plan — Tasks View). Implement Low/Medium/High energy filter pills, completion toggles that log to task_logs, recurring due-date advancement, and Today/Upcoming/Recurring segments in Plan. Keep a clean slot on Today for "Next upcoming bill" (wired in [C6]).\n\nWhen finished: verify CRUD + energy filtering, update STATE.md, and commit with prefix "[C4] tasks engine, energy filter, today and plan tasks views".'
        },
        {
          id: 'C5',
          num: 5,
          title: 'Calendar Events & Unified Monthly Agenda',
          summary: 'Build Screen #8 (Plan — Calendar View) with a monthly dot grid merging tasks, calendar_events, and bill due dates.',
          screens: ['#8 Plan — Calendar View'],
          tables: ['calendar_events', 'tasks', 'budget_bills'],
          dependsOn: '[C4] Tasks Engine',
          feedsInto: '[C6] Budget bill due dots, [C7] Quick Create (New Event)',
          scopeIn: [
            'Segmented toggle inside Plan switching between Tasks (#7) and Calendar (#8)',
            'Monthly calendar grid showing colored dot indicators: Tasks (Blue), Events (Slate/Amber), Bills Due (Green/Red)',
            'Selected-day agenda list aggregating tasks, calendar_events, and budget_bills due that day',
            'Respects Start of Week preference (Sun/Mon) from settings'
          ],
          scopeOut: [
            'No external Google/Apple Calendar sync',
            'No bill creation/payment UI yet (built in [C6])'
          ],
          files: [
            'src/features/calendar/useCalendarAgenda.ts',
            'src/features/calendar/MonthGrid.tsx',
            'src/features/calendar/AgendaList.tsx',
            'app/(tabs)/plan.tsx'
          ],
          criteria: [
            'Tapping any date highlights the day and displays matching tasks, events, and bills',
            'Dot indicators accurately reflect item types present on each calendar date',
            'Month navigation (Prev / Next / Today jump) works cleanly across year boundaries',
            'Agenda handles empty days gracefully without layout shifts'
          ],
          prompt: 'Read PROJECT_SPEC.md, STATE.md, and CONTRACTS.md first. Execute Chunk [C5] of Hearth — Solo OS.\n\nGoal: Implement Screen #8 (Plan — Calendar View) inside the Plan tab. Create a clean monthly calendar grid with dot indicators merging tasks, calendar_events, and budget_bills due dates, plus a selected-day agenda below. Respect Sunday/Monday start-of-week preference.\n\nWhen finished: verify date aggregation across months, update STATE.md, and commit with prefix "[C5] calendar events and unified monthly agenda".'
        },
        {
          id: 'C6',
          num: 6,
          title: 'Budget, Upcoming Bills & Expenses (CAD)',
          summary: 'Implement Screen #9 (Budget) with CAD summary card, Mark Paid → green ✓ Paid badge, syncing to Today and Calendar.',
          screens: ['#9 Budget', '#2 Today (bill card)', '#8 Calendar (bill dots)'],
          tables: ['budget_bills', 'expenses'],
          dependsOn: '[C5] Calendar Unified Agenda',
          feedsInto: '[C7] Quick Create (New Expense/Bill)',
          scopeIn: [
            'Monthly CAD summary card showing Income, Spent, and Remaining (using formatCAD)',
            'Upcoming Bills list with one-tap Mark Paid action turning badge to green ✓ Paid (#16A34A) and recording paid_at',
            'Recent Expenses list with category tags and monthly totals',
            'Wire Today (#2) "Next upcoming bill" card to the earliest unpaid bill in budget_bills',
            'Sync paid/unpaid status with Calendar (#8) bill dot indicators'
          ],
          scopeOut: [
            'No Plaid/bank account auto-sync',
            'No multi-currency conversion engine (default CAD with editable display preference)'
          ],
          files: [
            'app/(tabs)/budget.tsx',
            'src/features/budget/useBudget.ts',
            'src/features/budget/BudgetSummaryCard.tsx',
            'src/features/budget/BillRow.tsx',
            'app/(tabs)/today.tsx'
          ],
          criteria: [
            'CAD summary card recalculates Spent and Remaining immediately when a bill is marked paid or expense added',
            'Tapping Mark Paid displays green ✓ Paid badge and persists to Supabase',
            'Today (#2) "Next upcoming bill" card automatically advances to the next unpaid bill',
            'Calendar (#8) dot colors reflect paid vs unpaid due dates'
          ],
          prompt: 'Read PROJECT_SPEC.md, STATE.md, and CONTRACTS.md first. Execute Chunk [C6] of Hearth — Solo OS.\n\nGoal: Build Screen #9 (Budget) with a monthly CAD summary card (Income / Spent / Remaining), Upcoming Bills with Mark Paid → green ✓ Paid badge, and Recent Expenses. Wire Today (#2) "Next upcoming bill" to the next unpaid bill and sync status to Calendar (#8) bill dots.\n\nWhen finished: verify math accuracy and cross-tab sync, update STATE.md, and commit with prefix "[C6] budget cad summary, bills mark paid, and expenses".'
        },
        {
          id: 'C7',
          num: 7,
          title: 'Quick Create Bottom Sheet (Centered Blue + FAB)',
          summary: 'Wire Screen #3 bottom sheet to all 5 creation flows with optimistic UI updates across Today, Plan, Budget, and More.',
          screens: ['#3 Quick Create Bottom Sheet'],
          tables: ['tasks', 'calendar_events', 'budget_bills', 'expenses', 'notes', 'consumables', 'documents'],
          dependsOn: '[C4] Tasks, [C5] Calendar, [C6] Budget',
          feedsInto: '[C8] Supplies & Notes, [C9] Vault',
          scopeIn: [
            'Clean modal bottom sheet triggered by the centered blue #2563EB + FAB from any tab',
            '5 wired actions: New Task, New Event, New Expense/Bill, New Note, Add Supply/Document',
            'Inline lightweight forms with clear validation and instant save',
            'Shared query/state invalidation so newly created items appear immediately on their target screens'
          ],
          scopeOut: [
            'No voice-to-task AI parsing',
            'No drag-and-drop reordering inside the sheet'
          ],
          files: [
            'src/components/quick-create/QuickCreateSheet.tsx',
            'src/components/quick-create/QuickForms.tsx',
            'app/(tabs)/_layout.tsx'
          ],
          criteria: [
            'Tapping + FAB opens the sheet smoothly from Today, Plan, Budget, or More',
            'All 5 creation flows persist to the correct Supabase table without errors',
            'Creating a task, event, or bill refreshes Today, Calendar, or Budget immediately',
            'Sheet closes cleanly on Save, backdrop tap, or Android hardware back button'
          ],
          prompt: 'Read PROJECT_SPEC.md, STATE.md, and CONTRACTS.md first. Execute Chunk [C7] of Hearth — Solo OS.\n\nGoal: Build Screen #3 Quick Create Bottom Sheet triggered by the centered blue + FAB. Wire all 5 actions (New Task, New Event, New Expense/Bill, New Note, Add Supply/Document) directly to Supabase with lightweight validation and immediate refresh across tabs.\n\nWhen finished: test all 5 creation paths end-to-end, update STATE.md, and commit with prefix "[C7] quick create bottom sheet wired to all 5 flows".'
        },
        {
          id: 'C8',
          num: 8,
          title: 'More Hub — Supplies & Reference Notes',
          summary: 'Implement Screen #11 (More Hub), Screen #4 (Supplies tap-to-restock), and Screen #10 (searchable Notes).',
          screens: ['#11 More', '#4 Supplies', '#10 Notes'],
          tables: ['consumables', 'notes'],
          dependsOn: '[C3] Seeded consumables, [C7] Quick Create',
          feedsInto: '[C9] Vault & Safety/ICE Card',
          scopeIn: [
            'More (#11): clean hub linking to Supplies, Notes, Vault, Safety & ICE Card, plus top-right gear → Settings (#12)',
            'Supplies (#4): consumables list with low-stock indicator, tap-to-restock updating last_restocked_at & status, < More header',
            'Notes (#10): searchable reference notes cards, + New button, pin/edit/delete, < More header'
          ],
          scopeOut: [
            'No rich-text markdown toolbar (keep Notes clean plain-text cards)',
            'No barcode scanner or grocery API integrations'
          ],
          files: [
            'app/(tabs)/more.tsx',
            'app/more/supplies.tsx',
            'app/more/notes.tsx',
            'src/features/supplies/useSupplies.ts',
            'src/features/notes/useNotes.ts'
          ],
          criteria: [
            'More hub routes cleanly to all 4 sub-pages and Settings gear opens #12',
            'Supplies tap-to-restock toggles item state and updates last_restocked_at in Supabase',
            'Notes search filters title and body text instantaneously',
            '+ New on Notes creates a note visible after reload'
          ],
          prompt: 'Read PROJECT_SPEC.md, STATE.md, and CONTRACTS.md first. Execute Chunk [C8] of Hearth — Solo OS.\n\nGoal: Build Screen #11 (More Hub), Screen #4 (Supplies with tap-to-restock consumables), and Screen #10 (Notes with search and + New). Keep < More back headers consistent and connect top-right gear icon on More to Settings (#12).\n\nWhen finished: verify restock and note CRUD, update STATE.md, and commit with prefix "[C8] more hub, supplies tap-to-restock, and notes".'
        },
        {
          id: 'C9',
          num: 9,
          title: 'More Hub — Vault & Safety/ICE Card (Storage + PDF)',
          summary: 'Build Screen #5 (Vault via Supabase Storage) and Screen #6 (Safety & ICE Card synced with Profile + offline PDF export).',
          screens: ['#5 Vault', '#6 Safety & ICE Card'],
          tables: ['documents', 'emergency_card', 'profiles'],
          dependsOn: '[C8] More Hub, [C1] Supabase Storage config',
          feedsInto: '[C10] Settings, Profile & Final QA',
          scopeIn: [
            'Vault (#5): upload/pick home documents (PDF/image) to private Supabase Storage bucket, metadata search, add/delete, < More',
            'Safety & ICE Card (#6): medical/allergies, emergency contacts, pet care, home entry notes, < More',
            'Sync default emergency contact with profiles table',
            'One-tap offline-friendly PDF export (expo-print / expo-sharing) for Safety & ICE Card'
          ],
          scopeOut: [
            'No OCR scanning of uploaded PDFs',
            'No public file sharing links (strict private signed URLs only)'
          ],
          files: [
            'app/more/vault.tsx',
            'app/more/ice.tsx',
            'src/features/vault/useVault.ts',
            'src/features/ice/useEmergencyCard.ts',
            'src/features/ice/exportIcePdf.ts'
          ],
          criteria: [
            'Vault uploads go to a private user-scoped Storage path and open via signed URL',
            'Vault search filters documents by title, category, or tags',
            'Safety & ICE Card displays and syncs default emergency contact from profiles',
            'PDF export generates a clean printable Safety & ICE Card PDF via share sheet'
          ],
          prompt: 'Read PROJECT_SPEC.md, STATE.md, and CONTRACTS.md first. Execute Chunk [C9] of Hearth — Solo OS.\n\nGoal: Build Screen #5 (Vault using private Supabase Storage bucket with search, add, delete) and Screen #6 (Safety & ICE Card with medical/allergies, emergency contacts, pet care, entry notes, synced with profiles default contact, plus offline PDF export via expo-print).\n\nWhen finished: verify RLS storage rules and PDF export, update STATE.md, and commit with prefix "[C9] vault documents storage and safety ice card pdf".'
        },
        {
          id: 'C10',
          num: 10,
          title: 'Settings, Profile, Anti-Nag Digest Alerts & Final QA',
          summary: 'Finish Screen #12 (Settings w/ < Back fix), Screen #13 (Profile), Expo Notifications digest, full data export, and QA smoke tests.',
          screens: ['#12 Settings', '#13 Profile sub-page'],
          tables: ['profiles', 'home_profile', 'emergency_card'],
          dependsOn: '[C9] Vault & Safety/ICE Card',
          feedsInto: 'Release Candidate (v1.0)',
          scopeIn: [
            'Settings (#12): Profile card, Home Setup toggles, Preferences (Quiet Hours, Default Energy, CAD currency, Start of Week), Data & Safety, Cloud Sync status, Sign Out — WITH < Back arrow & optional hidden tab bar matching Profile',
            'Profile (#13): < Settings header, avatar/photo upload, name, email, phone, address, emergency default contact, Save Changes, hidden bottom tab bar',
            'Anti-nag single daily digest notification via expo-notifications respecting Quiet Hours',
            'Full JSON data export across user tables & cross-module smoke test checklist'
          ],
          scopeOut: [
            'No paid subscription/billing wall yet',
            'No multi-user household sharing yet (Solo OS focus)'
          ],
          files: [
            'app/settings/index.tsx',
            'app/settings/profile.tsx',
            'src/features/notifications/digestScheduler.ts',
            'src/features/export/exportAllData.ts',
            'STATE.md',
            'PROJECT_SPEC.md'
          ],
          criteria: [
            'Settings (#12) has < Back arrow, hidden tab bar parity with Profile, and working Home Setup/Preference toggles',
            'Profile (#13) saves photo, contact details, and syncs default emergency contact back to Safety & ICE Card (#6)',
            'Daily digest notification skips Quiet Hours window and avoids nagging repeats',
            'Full JSON data export downloads cleanly',
            'Cross-module smoke test passes across all 13 finalized Stitch screens with zero TypeScript errors'
          ],
          prompt: 'Read PROJECT_SPEC.md, STATE.md, and CONTRACTS.md first. Execute Chunk [C10] — Final Polish of Hearth — Solo OS.\n\nGoal: Complete Screen #12 Settings (Profile card, Home Setup toggles, Quiet Hours, Default Energy, CAD currency, Start of Week, Data & Safety, Cloud Sync, Sign Out, with < Back arrow + hidden tab bar parity), Screen #13 Profile (< Settings, avatar upload, contact fields, emergency default contact sync, Save Changes), Expo Notifications anti-nag daily digest, full JSON data export, and cross-module QA check.\n\nWhen finished: run npx tsc --noEmit, update STATE.md to v1.0 RC, and commit with prefix "[C10] settings, profile, digest notifications, export, and qa".'
        }
      ];

      // ---------- DATA: 13 FINALIZED STITCH SCREENS ----------
      var SCREENS = [
        { num: 1, name: 'Onboarding — Home Setup', chunk: 'C3', route: 'app/onboarding/index.tsx', tables: 'home_profile, tasks, consumables', notes: '30-sec wizard (home type, laundry, pets) auto-seeding starter tasks & supplies.' },
        { num: 2, name: 'Today', chunk: 'C4', route: 'app/(tabs)/today.tsx', tables: 'tasks, task_logs, budget_bills', notes: 'Energy filter Low/Med/High, daily tasks, next upcoming bill ([C6]), gear → Settings.' },
        { num: 3, name: 'Quick Create Bottom Sheet', chunk: 'C7', route: 'QuickCreateSheet.tsx (modal)', tables: 'tasks, calendar_events, budget_bills, expenses, notes, consumables, documents', notes: 'Centered blue + FAB trigger wired to all 5 creation flows.' },
        { num: 4, name: 'Supplies', chunk: 'C8', route: 'app/more/supplies.tsx', tables: 'consumables', notes: 'Tap-to-restock consumables, < More back header.' },
        { num: 5, name: 'Vault', chunk: 'C9', route: 'app/more/vault.tsx', tables: 'documents (+ Storage)', notes: 'Home documents upload, search, add, delete, < More back header.' },
        { num: 6, name: 'Safety & ICE Card', chunk: 'C9', route: 'app/more/ice.tsx', tables: 'emergency_card, profiles', notes: 'Medical/allergies, contacts, pet care, entry notes, PDF export, < More.' },
        { num: 7, name: 'Plan — Tasks View', chunk: 'C4', route: 'app/(tabs)/plan.tsx', tables: 'tasks, task_logs', notes: 'Today, Upcoming, Recurring segments with shared energy filter.' },
        { num: 8, name: 'Plan — Calendar View', chunk: 'C5', route: 'app/(tabs)/plan.tsx', tables: 'calendar_events, tasks, budget_bills', notes: 'Monthly grid w/ colored dots + selected day agenda (tasks + events + bills).' },
        { num: 9, name: 'Budget', chunk: 'C6', route: 'app/(tabs)/budget.tsx', tables: 'budget_bills, expenses', notes: 'Monthly CAD summary (Income/Spent/Remaining), Mark Paid → green ✓ Paid.' },
        { num: 10, name: 'Notes', chunk: 'C8', route: 'app/more/notes.tsx', tables: 'notes', notes: 'Searchable reference note cards, + New, < More back header.' },
        { num: 11, name: 'More', chunk: 'C8', route: 'app/(tabs)/more.tsx', tables: '— (hub route)', notes: 'Hub linking Supplies, Notes, Vault, Safety & ICE Card, top-right gear → Settings.' },
        { num: 12, name: 'Settings', chunk: 'C10', route: 'app/settings/index.tsx', tables: 'profiles, home_profile', notes: 'INCLUDES FIX: Add missing < Back arrow + optional hidden tab bar matching Profile.' },
        { num: 13, name: 'Profile sub-page', chunk: 'C10', route: 'app/settings/profile.tsx', tables: 'profiles, emergency_card', notes: '< Settings back, avatar/photo, contact info, emergency default contact, Save Changes, hidden tab bar.' }
      ];

      // ---------- DATA: 11 SUPABASE TABLES ----------
      var SCHEMA_TABLES = [
        { name: 'profiles', cols: 'id (PK, FK auth.users)\nfull_name text\nemail text\nphone text\naddress text\navatar_url text\ndefault_ice_contact_id uuid\ncurrency text default \'CAD\'\ndefault_energy text\nquiet_hours_start text\nquiet_hours_end text\nstart_of_week int default 0', fk: 'PK references auth.users(id)' },
        { name: 'home_profile', cols: 'id (PK)\nuser_id (FK auth.users)\nhome_type text\nlaundry_type text\nhas_pets boolean\npet_details text\nonboarding_completed boolean\nupdated_at timestamptz', fk: 'user_id → auth.users(id)' },
        { name: 'tasks', cols: 'id (PK)\nuser_id (FK auth.users)\ntitle text\ndue_date date\nenergy_level text (low|med|high)\nis_recurring boolean\nrecurrence_rule text\nstatus text (open|done)\ncreated_at timestamptz', fk: 'user_id → auth.users(id)' },
        { name: 'task_logs', cols: 'id (PK)\nuser_id (FK auth.users)\ntask_id (FK tasks)\ncompleted_at timestamptz\nenergy_used text', fk: 'task_id → tasks(id) ON DELETE CASCADE' },
        { name: 'calendar_events', cols: 'id (PK)\nuser_id (FK auth.users)\ntitle text\nevent_date date\nstart_time text\nend_time text\nlocation text\nnotes text', fk: 'user_id → auth.users(id)' },
        { name: 'budget_bills', cols: 'id (PK)\nuser_id (FK auth.users)\ntitle text\namount_cad numeric(10,2)\ndue_date date\nis_recurring boolean\nstatus text (unpaid|paid)\npaid_at timestamptz\ncategory text', fk: 'user_id → auth.users(id)' },
        { name: 'expenses', cols: 'id (PK)\nuser_id (FK auth.users)\nbill_id (FK budget_bills, null)\ntitle text\namount_cad numeric(10,2)\nspent_date date\ncategory text', fk: 'bill_id → budget_bills(id) ON DELETE SET NULL' },
        { name: 'notes', cols: 'id (PK)\nuser_id (FK auth.users)\ntitle text\nbody text\ncategory text\nis_pinned boolean\nupdated_at timestamptz', fk: 'user_id → auth.users(id)' },
        { name: 'consumables', cols: 'id (PK)\nuser_id (FK auth.users)\nname text\ncategory text\nstatus text (ok|low|out)\nlast_restocked_at timestamptz\nrestock_cadence_days int', fk: 'user_id → auth.users(id)' },
        { name: 'documents', cols: 'id (PK)\nuser_id (FK auth.users)\ntitle text\ncategory text\nstorage_path text\nmime_type text\nfile_size_bytes int\ncreated_at timestamptz', fk: 'user_id → auth.users(id) + Private Storage RLS' },
        { name: 'emergency_card', cols: 'id (PK)\nuser_id (FK auth.users)\nmedical_notes text\nallergies text\npet_care_notes text\nhome_entry_notes text\ncontacts_json jsonb\nupdated_at timestamptz', fk: 'user_id → auth.users(id) · Syncs w/ profiles' }
      ];

      var SQL_STARTER = `-- Hearth — Solo OS Initial Schema [C1]
-- Run in Supabase SQL Editor. All tables use auth.uid() = user_id RLS.

create table if not exists public.profiles (
  id uuid primary key references auth.users(id) on delete cascade,
  full_name text,
  email text,
  phone text,
  address text,
  avatar_url text,
  default_ice_contact_id uuid,
  currency text not null default 'CAD',
  default_energy text not null default 'medium',
  quiet_hours_start text default '22:00',
  quiet_hours_end text default '07:00',
  start_of_week int not null default 0,
  updated_at timestamptz default now()
);

create table if not exists public.home_profile (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade unique,
  home_type text not null,
  laundry_type text not null,
  has_pets boolean not null default false,
  pet_details text,
  onboarding_completed boolean not null default false,
  updated_at timestamptz default now()
);

create table if not exists public.tasks (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade,
  title text not null,
  due_date date not null default current_date,
  energy_level text not null check (energy_level in ('low','medium','high')) default 'medium',
  is_recurring boolean not null default false,
  recurrence_rule text,
  status text not null check (status in ('open','done')) default 'open',
  created_at timestamptz default now()
);

create table if not exists public.task_logs (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade,
  task_id uuid not null references public.tasks(id) on delete cascade,
  completed_at timestamptz not null default now(),
  energy_used text
);

create table if not exists public.calendar_events (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade,
  title text not null,
  event_date date not null,
  start_time text,
  end_time text,
  location text,
  notes text,
  created_at timestamptz default now()
);

create table if not exists public.budget_bills (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade,
  title text not null,
  amount_cad numeric(10,2) not null,
  due_date date not null,
  is_recurring boolean not null default true,
  status text not null check (status in ('unpaid','paid')) default 'unpaid',
  paid_at timestamptz,
  category text default 'Housing'
);

create table if not exists public.expenses (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade,
  bill_id uuid references public.budget_bills(id) on delete set null,
  title text not null,
  amount_cad numeric(10,2) not null,
  spent_date date not null default current_date,
  category text default 'General'
);

create table if not exists public.notes (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade,
  title text not null,
  body text not null default '',
  category text default 'Home',
  is_pinned boolean not null default false,
  updated_at timestamptz default now()
);

create table if not exists public.consumables (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade,
  name text not null,
  category text default 'Household',
  status text not null check (status in ('ok','low','out')) default 'ok',
  last_restocked_at timestamptz default now(),
  restock_cadence_days int default 30
);

create table if not exists public.documents (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade,
  title text not null,
  category text default 'Home',
  storage_path text not null,
  mime_type text,
  file_size_bytes int,
  created_at timestamptz default now()
);

create table if not exists public.emergency_card (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade unique,
  medical_notes text default '',
  allergies text default '',
  pet_care_notes text default '',
  home_entry_notes text default '',
  contacts_json jsonb not null default '[]'::jsonb,
  updated_at timestamptz default now()
);`;

      var CONVENTION_MD = `# Hearth — Solo OS Commit Convention

Prefix every commit message with its chunk tag so the Live GitHub Tracker updates automatically:

- [C0] setup expo, nativewind, inter font, tokens, and 3-file memory
- [C1] supabase auth, 11-table schema, rls, and contracts
- [C2] nav shell, 5-tab bar, settings back fix, and ui primitives
- [C3] onboarding home setup wizard and starter seeder
- [C4] tasks engine, energy filter, today and plan tasks views
- [C5] calendar events and unified monthly agenda
- [C6] budget cad summary, bills mark paid, and expenses
- [C7] quick create bottom sheet wired to all 5 flows
- [C8] more hub, supplies tap-to-restock, and notes
- [C9] vault documents storage and safety ice card pdf
- [C10] settings, profile, digest notifications, export, and qa

Matcher accepts: [C0]..[C10], chunk-0..chunk-10, or c0:..c10: (case-insensitive).`;

      var STATE_STARTER_MD = `# Hearth — Solo OS: STATE.md

- **Current Phase:** Chunk [C0] — Repo Setup & Tokens
- **Last Completed:** None
- **Next Up:** [C0] Bootstrap Expo + TypeScript + NativeWind + Inter font
- **Active Screens Done:** 0 / 13
- **Known Fixes Queued:**
  - Settings (#12): add missing \`< Back\` arrow + optional hidden tab bar to match Profile (#13)
- **Last Updated:** 2026-12-17`;

      // ---------- STATE MANAGEMENT ----------
      var STORAGE_KEY = 'hearth_tracker_state_v1';
      var defaultState = {
        repo: '',
        branch: 'main',
        token: '',
        autoRefresh: false,
        manualDone: {},      // { C0: true }
        manualChecks: {},    // { 'C0:0': true }
        openChunks: { C0: true },
        activeFilter: 'all',
        commitFilter: 'all',
        search: '',
        isDemo: false
      };

      var state = loadState();
      var liveData = {
        connected: false,
        syncing: false,
        lastSync: null,
        error: null,
        commits: [],
        memoryFiles: null, // { 'PROJECT_SPEC.md': bool, ... }
        stateMd: null
      };
      var autoRefreshTimer = null;

      function loadState() {
        try {
          var raw = localStorage.getItem(STORAGE_KEY);
          if (!raw) return JSON.parse(JSON.stringify(defaultState));
          var parsed = JSON.parse(raw);
          return Object.assign({}, defaultState, parsed, {
            manualDone: parsed.manualDone || {},
            manualChecks: parsed.manualChecks || {},
            openChunks: parsed.openChunks || { C0: true }
          });
        } catch (e) {
          return JSON.parse(JSON.stringify(defaultState));
        }
      }

      function saveState() {
        try {
          localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
        } catch (e) {
          // Ignore storage quota / sandbox restrictions
        }
      }

      // ---------- HELPERS ----------
      function escapeHtml(str) {
        return String(str == null ? '' : str)
          .replace(/&/g, '&amp;')
          .replace(/</g, '&lt;')
          .replace(/>/g, '&gt;')
          .replace(/"/g, '&quot;')
          .replace(/'/g, '&#39;');
      }

      function relativeTime(isoStr) {
        if (!isoStr) return '';
        var then = new Date(isoStr).getTime();
        if (isNaN(then)) return '';
        var diff = Math.max(0, Date.now() - then);
        var s = Math.floor(diff / 1000);
        if (s < 60) return 'just now';
        var m = Math.floor(s / 60);
        if (m < 60) return m + 'm ago';
        var h = Math.floor(m / 60);
        if (h < 24) return h + 'h ago';
        var d = Math.floor(h / 24);
        if (d < 30) return d + 'd ago';
        return new Date(isoStr).toLocaleDateString();
      }

      function parseChunkTags(message) {
        if (!message) return [];
        var found = {};
        var patterns = [
          /\[C(10|[0-9])\]/gi,
          /\bchunk[-_ ](10|[0-9])\b/gi,
          /(?:^|\s)c(10|[0-9]):/gi
        ];
        patterns.forEach(function (re) {
          var m;
          while ((m = re.exec(message)) !== null) {
            found['C' + m[1]] = true;
          }
        });
        return Object.keys(found);
      }

      function copyText(text, successMsg) {
        var done = function () {
          showToast(successMsg || 'Copied to clipboard', 'success');
        };
        if (navigator.clipboard && navigator.clipboard.writeText) {
          navigator.clipboard.writeText(text).then(done).catch(function () {
            fallbackCopy(text, done);
          });
        } else {
          fallbackCopy(text, done);
        }
      }

      function fallbackCopy(text, cb) {
        try {
          var ta = document.createElement('textarea');
          ta.value = text;
          ta.style.position = 'fixed';
          ta.style.opacity = '0';
          document.body.appendChild(ta);
          ta.focus();
          ta.select();
          document.execCommand('copy');
          document.body.removeChild(ta);
          if (cb) cb();
        } catch (e) {
          showToast('Could not copy automatically', 'error');
        }
      }

      function showToast(msg, type) {
        var wrap = document.getElementById('toastWrap');
        if (!wrap) return;
        var el = document.createElement('div');
        el.className = 'toast' + (type ? ' ' + type : '');
        el.textContent = msg;
        wrap.appendChild(el);
        setTimeout(function () {
          if (el.parentNode) el.parentNode.removeChild(el);
        }, 2600);
      }

      function getCommitsByChunk() {
        var map = {};
        CHUNKS.forEach(function (c) { map[c.id] = []; });
        liveData.commits.forEach(function (commit) {
          var tags = parseChunkTags(commit.message);
          tags.forEach(function (t) {
            if (map[t]) map[t].push(commit);
          });
        });
        return map;
      }

      function computeChunkStatuses() {
        var commitsByChunk = getCommitsByChunk();
        var statuses = {};
        var firstIncomplete = null;

        CHUNKS.forEach(function (c) {
          var matched = commitsByChunk[c.id] || [];
          var manual = !!state.manualDone[c.id];
          var checkedCount = 0;
          c.criteria.forEach(function (_, idx) {
            if (state.manualChecks[c.id + ':' + idx]) checkedCount++;
          });
          var allChecked = checkedCount === c.criteria.length && c.criteria.length > 0;
          var isDone = manual || allChecked || matched.length > 0;
          var isInProgress = !isDone && checkedCount > 0;

          if (isDone) {
            statuses[c.id] = 'done';
          } else if (isInProgress) {
            statuses[c.id] = 'in_progress';
            if (!firstIncomplete) firstIncomplete = c.id;
          } else {
            statuses[c.id] = 'pending';
            if (!firstIncomplete) firstIncomplete = c.id;
          }
        });

        if (firstIncomplete && statuses[firstIncomplete] === 'pending') {
          statuses[firstIncomplete] = 'next';
        }
        return { statuses: statuses, firstIncomplete: firstIncomplete, commitsByChunk: commitsByChunk };
      }

      // ---------- RENDERING ----------
      function renderAll() {
        var info = computeChunkStatuses();
        renderHeaderStatus();
        renderGlobalBanner();
        renderKpis(info);
        renderWhatsNext(info);
        renderChunks(info);
        renderSchemaTab();
        renderGitHubTab(info);
      }

      function renderHeaderStatus() {
        var dot = document.getElementById('connDot');
        var label = document.getElementById('connBtnLabel');
        if (liveData.syncing) {
          dot.className = 'status-dot syncing';
          label.textContent = 'Syncing...';
        } else if (liveData.connected && state.repo) {
          dot.className = 'status-dot connected';
          label.textContent = state.repo + (liveData.lastSync ? ' · ' + relativeTime(liveData.lastSync) : '');
        } else if (state.isDemo) {
          dot.className = 'status-dot connected';
          label.textContent = 'Demo Mode · sample';
        } else if (liveData.error) {
          dot.className = 'status-dot error';
          label.textContent = 'Sync Error';
        } else {
          dot.className = 'status-dot';
          label.textContent = 'Connect GitHub';
        }
      }

      function renderGlobalBanner() {
        var box = document.getElementById('globalBanner');
        if (liveData.error) {
          box.innerHTML = '<div class="banner error"><div><strong>GitHub Sync Error:</strong> ' + escapeHtml(liveData.error) + '</div><button class="btn btn-xs" id="btnBannerRetry" type="button">Configure</button></div>';
          var retry = document.getElementById('btnBannerRetry');
          if (retry) retry.addEventListener('click', openConnectModal);
          return;
        }
        if (state.isDemo) {
          box.innerHTML = '<div class="banner info"><div><strong>Previewing Local Demo Commits</strong> ([C0]–[C2] simulated). Connect your real GitHub repository anytime to track live commits and <code>STATE.md</code>.</div><button class="btn btn-xs btn-primary" id="btnBannerConnect" type="button">Connect Repo</button></div>';
          var btn = document.getElementById('btnBannerConnect');
          if (btn) btn.addEventListener('click', openConnectModal);
          return;
        }
        box.innerHTML = '';
      }

      function renderKpis(info) {
        var doneCount = 0;
        var totalChecks = 0;
        var checkedTotal = 0;
        var matchedCommitIds = {};

        CHUNKS.forEach(function (c) {
          if (info.statuses[c.id] === 'done') doneCount++;
          totalChecks += c.criteria.length;
          c.criteria.forEach(function (_, idx) {
            if (state.manualChecks[c.id + ':' + idx]) checkedTotal++;
          });
          (info.commitsByChunk[c.id] || []).forEach(function (cm) {
            matchedCommitIds[cm.sha] = true;
          });
        });

        var pct = Math.round((doneCount / CHUNKS.length) * 100);
        var checkPct = totalChecks ? Math.round((checkedTotal / totalChecks) * 100) : 0;
        var matchedTotal = Object.keys(matchedCommitIds).length;

        document.getElementById('kpiPctText').textContent = pct + '%';
        document.getElementById('kpiDoneCount').textContent = doneCount + ' / ' + CHUNKS.length;
        document.getElementById('kpiProgressBar').style.width = pct + '%';
        document.getElementById('kpiCheckPct').textContent = checkPct + '%';
        document.getElementById('kpiCheckCount').textContent = checkedTotal + ' / ' + totalChecks;
        document.getElementById('kpiCheckBar').style.width = checkPct + '%';
        document.getElementById('kpiCommits').textContent = matchedTotal;
        document.getElementById('kpiCommitsSub').textContent = liveData.connected
          ? (liveData.commits.length + ' commits fetched from ' + state.branch)
          : (state.isDemo ? 'From demo commit preview' : 'Connect repo to auto-match');

        document.getElementById('tabBadgeChunks').textContent = doneCount + '/' + CHUNKS.length;
        document.getElementById('tabBadgeCommits').textContent = liveData.commits.length;

        if (liveData.memoryFiles) {
          var mfKeys = ['PROJECT_SPEC.md', 'STATE.md', 'CONTRACTS.md'];
          var mfCount = mfKeys.filter(function (k) { return !!liveData.memoryFiles[k]; }).length;
          document.getElementById('kpiMemory').textContent = mfCount + ' / 3';
          document.getElementById('kpiMemorySub').textContent = mfCount === 3 ? 'All repo memory files found' : 'Missing: ' + mfKeys.filter(function (k) { return !liveData.memoryFiles[k]; }).join(', ');
        } else {
          document.getElementById('kpiMemory').textContent = '—';
          document.getElementById('kpiMemorySub').textContent = 'PROJECT_SPEC · STATE · CONTRACTS';
        }
      }

      function renderWhatsNext(info) {
        var el = document.getElementById('whatsNextContainer');
        if (!info.firstIncomplete) {
          el.innerHTML =
            '<div class="next-card all-done">' +
              '<div>' +
                '<div class="next-eyebrow">All Chunks Complete</div>' +
                '<h2 class="next-title">Hearth — Solo OS (v1.0 RC) is built end-to-end</h2>' +
                '<p class="next-meta">All 11 sequential chunks and 13 finalized Stitch screens are marked complete. Copy your status summary for a final QA review.</p>' +
              '</div>' +
              '<div class="next-actions">' +
                '<button class="btn btn-success" id="btnNextCopyReview" type="button">Copy Final Review Summary</button>' +
              '</div>' +
            '</div>';
          document.getElementById('btnNextCopyReview').addEventListener('click', copyReviewSummary);
          return;
        }

        var chunk = CHUNKS.find(function (c) { return c.id === info.firstIncomplete; });
        if (!chunk) { el.innerHTML = ''; return; }

        el.innerHTML =
          '<div class="next-card">' +
            '<div style="min-width:0;flex:1 1 300px;">' +
              '<div class="next-eyebrow">What\'s Next · ' + escapeHtml(chunk.id) + '</div>' +
              '<h2 class="next-title">' + escapeHtml(chunk.title) + '</h2>' +
              '<p class="next-meta">' + escapeHtml(chunk.summary) + '</p>' +
            '</div>' +
            '<div class="next-actions">' +
              '<button class="btn btn-primary" id="btnNextCopyPrompt" type="button">Copy AI Prompt</button>' +
              '<button class="btn" id="btnNextJump" type="button">Jump to [' + escapeHtml(chunk.id) + ']</button>' +
              '<button class="btn btn-soft" id="btnNextMarkDone" type="button">Mark Done</button>' +
            '</div>' +
          '</div>';

        document.getElementById('btnNextCopyPrompt').addEventListener('click', function () {
          copyText(chunk.prompt, 'Copied [' + chunk.id + '] AI prompt');
        });
        document.getElementById('btnNextJump').addEventListener('click', function () {
          state.openChunks[chunk.id] = true;
          state.activeFilter = 'all';
          saveState();
          renderChunks(computeChunkStatuses());
          var target = document.getElementById('chunk-card-' + chunk.id);
          if (target) target.scrollIntoView({ behavior: 'smooth', block: 'center' });
        });
        document.getElementById('btnNextMarkDone').addEventListener('click', function () {
          state.manualDone[chunk.id] = true;
          saveState();
          renderAll();
          showToast('Marked [' + chunk.id + '] as Done', 'success');
        });
      }

      function renderChunks(info) {
        var wrap = document.getElementById('chunkTimeline');
        var q = (state.search || '').trim().toLowerCase();
        var f = state.activeFilter || 'all';

        var filtered = CHUNKS.filter(function (c) {
          var st = info.statuses[c.id];
          if (f !== 'all' && st !== f) return false;
          if (!q) return true;
          var haystack = [
            c.id, c.title, c.summary, c.dependsOn, c.feedsInto,
            c.screens.join(' '), c.tables.join(' '), c.files.join(' '),
            c.scopeIn.join(' '), c.criteria.join(' ')
          ].join(' ').toLowerCase();
          return haystack.indexOf(q) !== -1;
        });

        if (!filtered.length) {
          wrap.innerHTML = '<div class="empty-state">No chunks match your current search or filter. <button class="btn btn-xs" id="btnClearFilters" type="button" style="margin-left:8px;">Clear Filters</button></div>';
          var clr = document.getElementById('btnClearFilters');
          if (clr) {
            clr.addEventListener('click', function () {
              state.search = '';
              state.activeFilter = 'all';
              document.getElementById('chunkSearch').value = '';
              saveState();
              renderAll();
            });
          }
          return;
        }

        var html = filtered.map(function (c) {
          var st = info.statuses[c.id];
          var isOpen = !!state.openChunks[c.id];
          var matched = info.commitsByChunk[c.id] || [];
          var checkedCount = 0;
          c.criteria.forEach(function (_, idx) {
            if (state.manualChecks[c.id + ':' + idx]) checkedCount++;
          });

          var statusBadge = st === 'done'
            ? '<span class="badge badge-done">✓ Done</span>'
            : st === 'in_progress'
              ? '<span class="badge badge-progress">In Progress</span>'
              : st === 'next'
                ? '<span class="badge badge-next">Next Up</span>'
                : '<span class="badge badge-pending">Not Started</span>';

          var nodeContent = st === 'done' ? '✓' : c.id;

          var screenTags = c.screens.map(function (s) {
            return '<span class="badge badge-screen">' + escapeHtml(s) + '</span>';
          }).join('');
          var tableTags = c.tables.slice(0, 4).map(function (t) {
            return '<span class="badge badge-table">' + escapeHtml(t) + '</span>';
          }).join('');
          if (c.tables.length > 4) {
            tableTags += '<span class="badge badge-table">+' + (c.tables.length - 4) + ' tables</span>';
          }

          var commitPill = matched.length
            ? '<span class="badge badge-done">' + matched.length + ' commit' + (matched.length === 1 ? '' : 's') + '</span>'
            : '';

          var scopeInHtml = c.scopeIn.map(function (s) { return '<li><span class="scope-label scope-in">IN</span>' + escapeHtml(s) + '</li>'; }).join('');
          var scopeOutHtml = c.scopeOut.map(function (s) { return '<li><span class="scope-label scope-out">OUT</span>' + escapeHtml(s) + '</li>'; }).join('');
          var filesHtml = c.files.map(function (fn) { return '<span class="file-chip">' + escapeHtml(fn) + '</span>'; }).join('');

          var checksHtml = c.criteria.map(function (crit, idx) {
            var key = c.id + ':' + idx;
            var isChk = !!state.manualChecks[key];
            return (
              '<label class="check-row' + (isChk ? ' checked' : '') + '">' +
                '<input type="checkbox" data-check-key="' + key + '"' + (isChk ? ' checked' : '') + ' />' +
                '<span>' + escapeHtml(crit) + '</span>' +
              '</label>'
            );
          }).join('');

          var matchedCommitsHtml = matched.length
            ? '<div class="sub-box" style="margin-top:12px;"><h4><span>Matched GitHub Commits (' + matched.length + ')</span></h4><div class="commit-mini-list">' +
                matched.map(function (cm) {
                  var link = cm.url
                    ? '<a class="commit-sha" href="' + escapeHtml(cm.url) + '" target="_blank" rel="noopener noreferrer">' + escapeHtml(cm.sha.slice(0, 7)) + '</a>'
                    : '<span class="commit-sha">' + escapeHtml(cm.sha.slice(0, 7)) + '</span>';
                  return '<div class="commit-mini">' + link + '<span class="commit-msg">' + escapeHtml(cm.message.split('\n')[0]) + '</span><span class="commit-time">' + escapeHtml(relativeTime(cm.date)) + '</span></div>';
                }).join('') +
              '</div></div>'
            : '';

          var isManualDone = !!state.manualDone[c.id];

          return (
            '<div class="chunk-item status-' + st + '" id="chunk-card-' + c.id + '">' +
              '<div class="chunk-rail">' +
                '<div class="chunk-node">' + nodeContent + '</div>' +
                '<div class="chunk-line"></div>' +
              '</div>' +
              '<div class="chunk-card' + (isOpen ? ' open' : '') + '">' +
                '<div class="chunk-header" data-toggle-chunk="' + c.id + '">' +
                  '<div class="chunk-header-left">' +
                    '<div class="chunk-title-row">' +
                      '<span class="badge badge-mono badge-pending">[' + c.id + ']</span>' +
                      '<h3 class="chunk-title">' + escapeHtml(c.title) + '</h3>' +
                      statusBadge +
                      commitPill +
                    '</div>' +
                    '<p class="chunk-summary">' + escapeHtml(c.summary) + '</p>' +
                    '<div class="chunk-meta-row">' + screenTags + tableTags + '</div>' +
                  '</div>' +
                  '<div class="chunk-header-right">' +
                    '<span class="badge badge-pending">' + checkedCount + '/' + c.criteria.length + '</span>' +
                    '<svg class="chevron" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="6 9 12 15 18 9"></polyline></svg>' +
                  '</div>' +
                '</div>' +
                '<div class="chunk-body">' +
                  '<div class="chunk-grid">' +
                    '<div class="sub-box">' +
                      '<h4>Goal &amp; Scope Boundary</h4>' +
                      '<ul>' + scopeInHtml + scopeOutHtml + '</ul>' +
                    '</div>' +
                    '<div class="sub-box">' +
                      '<h4>Dependencies &amp; Files</h4>' +
                      '<p style="margin:0 0 6px 0;font-size:12.5px;color:var(--text-2);"><strong>Depends On:</strong> ' + escapeHtml(c.dependsOn) + '</p>' +
                      '<p style="margin:0 0 10px 0;font-size:12.5px;color:var(--text-2);"><strong>Feeds Into:</strong> ' + escapeHtml(c.feedsInto) + '</p>' +
                      '<div class="file-chips">' + filesHtml + '</div>' +
                    '</div>' +
                  '</div>' +
                  '<div class="sub-box">' +
                    '<h4><span>Done When Checklist</span><span>' + checkedCount + ' / ' + c.criteria.length + ' checked</span></h4>' +
                    '<div class="checklist">' + checksHtml + '</div>' +
                  '</div>' +
                  matchedCommitsHtml +
                  '<div class="prompt-box">' +
                    '<div class="prompt-head">' +
                      '<span>AI Coding Prompt Starter (Cline / GitHub Copilot Free)</span>' +
                      '<button class="btn btn-xs btn-primary" data-copy-prompt="' + c.id + '" type="button">Copy Prompt</button>' +
                    '</div>' +
                    '<pre class="prompt-pre">' + escapeHtml(c.prompt) + '</pre>' +
                  '</div>' +
                  '<div class="chunk-footer">' +
                    '<div style="font-size:12px;color:var(--text-muted);">Commit tag format: <code>[' + c.id + '] short description</code></div>' +
                    '<div style="display:flex;gap:8px;flex-wrap:wrap;">' +
                      (isManualDone
                        ? '<button class="btn btn-sm" data-manual-toggle="' + c.id + '" type="button">Unmark Manual Done</button>'
                        : '<button class="btn btn-sm btn-success" data-manual-toggle="' + c.id + '" type="button">✓ Mark Chunk Done</button>') +
                    '</div>' +
                  '</div>' +
                '</div>' +
              '</div>' +
            '</div>'
          );
        }).join('');

        wrap.innerHTML = html;

        // Bind dynamic listeners
        wrap.querySelectorAll('[data-toggle-chunk]').forEach(function (el) {
          el.addEventListener('click', function () {
            var id = el.getAttribute('data-toggle-chunk');
            state.openChunks[id] = !state.openChunks[id];
            saveState();
            renderChunks(computeChunkStatuses());
          });
        });

        wrap.querySelectorAll('[data-check-key]').forEach(function (chk) {
          chk.addEventListener('change', function () {
            var key = chk.getAttribute('data-check-key');
            if (chk.checked) state.manualChecks[key] = true;
            else delete state.manualChecks[key];
            saveState();
            renderAll();
          });
        });

        wrap.querySelectorAll('[data-copy-prompt]').forEach(function (btn) {
          btn.addEventListener('click', function (e) {
            e.stopPropagation();
            var id = btn.getAttribute('data-copy-prompt');
            var c = CHUNKS.find(function (x) { return x.id === id; });
            if (c) copyText(c.prompt, 'Copied [' + id + '] prompt starter');
          });
        });

        wrap.querySelectorAll('[data-manual-toggle]').forEach(function (btn) {
          btn.addEventListener('click', function () {
            var id = btn.getAttribute('data-manual-toggle');
            if (state.manualDone[id]) {
              delete state.manualDone[id];
              showToast('Cleared manual done for [' + id + ']');
            } else {
              state.manualDone[id] = true;
              showToast('Marked [' + id + '] as Done', 'success');
            }
            saveState();
            renderAll();
          });
        });
      }

      function renderSchemaTab() {
        var sBody = document.getElementById('screensTableBody');
        sBody.innerHTML = SCREENS.map(function (s) {
          var isFix = s.num === 12;
          return (
            '<tr>' +
              '<td><strong>#' + s.num + '</strong></td>' +
              '<td><strong>' + escapeHtml(s.name) + '</strong></td>' +
              '<td><span class="badge badge-next badge-mono">[' + escapeHtml(s.chunk) + ']</span></td>' +
              '<td><code>' + escapeHtml(s.route) + '</code></td>' +
              '<td style="font-family:var(--mono);font-size:11px;color:var(--text-2);">' + escapeHtml(s.tables) + '</td>' +
              '<td>' + (isFix ? '<span class="badge badge-progress" style="margin-right:4px;">Nav Fix</span>' : '') + escapeHtml(s.notes) + '</td>' +
            '</tr>'
          );
        }).join('');

        var g = document.getElementById('schemaGrid');
        g.innerHTML = SCHEMA_TABLES.map(function (t) {
          return (
            '<div class="schema-card">' +
              '<div class="schema-name"><span>' + escapeHtml(t.name) + '</span><span class="schema-rls">RLS</span></div>' +
              '<div class="schema-cols">' + escapeHtml(t.cols).replace(/\n/g, '<br/>') + '</div>' +
              '<div class="schema-fk"><strong>FK:</strong> ' + escapeHtml(t.fk) + '</div>' +
            '</div>'
          );
        }).join('');
      }

      function renderGitHubTab(info) {
        var metaSub = document.getElementById('ghMetaSub');
        if (liveData.connected && state.repo) {
          metaSub.textContent = 'Connected to ' + state.repo + ' (' + state.branch + ') · Last synced ' + relativeTime(liveData.lastSync);
        } else if (state.isDemo) {
          metaSub.textContent = 'Showing local demo commits to preview auto-matching. Click "Configure Repo" to link GitHub.';
        } else {
          metaSub.textContent = 'Connect any public or private GitHub repository to auto-match commits to chunks [C0]–[C10].';
        }

        var errBox = document.getElementById('ghErrorBox');
        errBox.innerHTML = liveData.error
          ? '<div class="banner error" style="margin-bottom:14px;"><div><strong>Could not sync repository:</strong> ' + escapeHtml(liveData.error) + '</div></div>'
          : '';

        var mfGrid = document.getElementById('memoryGrid');
        var mfNames = ['PROJECT_SPEC.md', 'STATE.md', 'CONTRACTS.md'];
        mfGrid.innerHTML = mfNames.map(function (name) {
          var status = liveData.memoryFiles ? (liveData.memoryFiles[name] ? 'found' : 'missing') : '';
          var badge = liveData.memoryFiles
            ? (liveData.memoryFiles[name]
                ? '<span class="badge badge-done">Found</span>'
                : '<span class="badge badge-error">Missing</span>')
            : '<span class="badge badge-pending">Not checked</span>';
          return (
            '<div class="memory-card ' + status + '">' +
              '<div><strong style="font-family:var(--mono);font-size:12px;">' + name + '</strong><div style="font-size:11px;color:var(--text-muted);">Repo root memory file</div></div>' +
              badge +
            '</div>'
          );
        }).join('');

        var stateViewer = document.getElementById('stateMdViewer');
        if (liveData.stateMd) {
          stateViewer.textContent = liveData.stateMd;
        } else if (liveData.connected) {
          stateViewer.textContent = 'No STATE.md found at ' + state.repo + '/' + state.branch + '. Copy the starter snippet from the "Host & Setup" tab into your repo root.';
        } else {
          stateViewer.textContent = 'Connect a GitHub repository (or click "Preview Demo Commits") to display the live STATE.md file.';
        }

        var feed = document.getElementById('commitsFeed');
        var cf = state.commitFilter || 'all';
        var list = liveData.commits.filter(function (cm) {
          var tags = parseChunkTags(cm.message);
          if (cf === 'tagged') return tags.length > 0;
          if (cf === 'untagged') return tags.length === 0;
          return true;
        });

        if (!list.length) {
          feed.innerHTML = '<div class="empty-state">' +
            (liveData.commits.length
              ? 'No commits match the selected filter.'
              : 'No commits loaded yet. Connect a GitHub repository or click <strong>Preview Demo Commits</strong>.') +
            '</div>';
          return;
        }

        feed.innerHTML =
          '<div class="table-wrap"><table>' +
            '<thead><tr><th>SHA</th><th>Tag</th><th>Commit Message</th><th>Author</th><th>Date</th></tr></thead>' +
            '<tbody>' +
              list.map(function (cm) {
                var tags = parseChunkTags(cm.message);
                var tagHtml = tags.length
                  ? tags.map(function (t) { return '<span class="badge badge-done badge-mono">[' + escapeHtml(t) + ']</span>'; }).join(' ')
                  : '<span class="badge badge-pending">Untagged</span>';
                var shaHtml = cm.url
                  ? '<a href="' + escapeHtml(cm.url) + '" target="_blank" rel="noopener noreferrer" class="commit-sha">' + escapeHtml(cm.sha.slice(0, 7)) + '</a>'
                  : '<span class="commit-sha">' + escapeHtml(cm.sha.slice(0, 7)) + '</span>';
                var titleLine = (cm.message || '').split('\n')[0];
                return (
                  '<tr>' +
                    '<td>' + shaHtml + '</td>' +
                    '<td>' + tagHtml + '</td>' +
                    '<td>' + escapeHtml(titleLine) + '</td>' +
                    '<td style="color:var(--text-2);white-space:nowrap;">' + escapeHtml(cm.author || 'Unknown') + '</td>' +
                    '<td style="color:var(--text-muted);white-space:nowrap;">' + escapeHtml(relativeTime(cm.date)) + '</td>' +
                  '</tr>'
                );
              }).join('') +
            '</tbody>' +
          '</table></div>';
      }

      // ---------- GITHUB LIVE SYNC ----------
      function getHeaders() {
        var h = { 'Accept': 'application/vnd.github+json' };
        if (state.token && state.token.trim()) {
          h['Authorization'] = 'Bearer ' + state.token.trim();
        }
        return h;
      }

      function syncGitHub() {
        if (!state.repo || !state.repo.includes('/')) {
          liveData.connected = false;
          liveData.error = 'Please enter a valid repository in owner/repo format (e.g. username/hearth-solo-os).';
          renderAll();
          return;
        }

        state.isDemo = false;
        saveState();
        liveData.syncing = true;
        liveData.error = null;
        renderHeaderStatus();

        var repo = state.repo.trim();
        var branch = (state.branch || 'main').trim();
        var headers = getHeaders();

        var commitsUrl = 'https://api.github.com/repos/' + encodeURIComponent(repo.split('/')[0]) + '/' + encodeURIComponent(repo.split('/')[1]) + '/commits?sha=' + encodeURIComponent(branch) + '&per_page=30';
        var contentsUrl = 'https://api.github.com/repos/' + encodeURIComponent(repo.split('/')[0]) + '/' + encodeURIComponent(repo.split('/')[1]) + '/contents/?ref=' + encodeURIComponent(branch);
        var stateRawUrl = 'https://raw.githubusercontent.com/' + encodeURIComponent(repo.split('/')[0]) + '/' + encodeURIComponent(repo.split('/')[1]) + '/' + encodeURIComponent(branch) + '/STATE.md';

        fetch(commitsUrl, { headers: headers })
          .then(function (res) {
            if (!res.ok) {
              if (res.status === 404) throw new Error('Repository or branch not found (404). If the repo is private, add a GitHub Personal Access Token.');
              if (res.status === 403) throw new Error('GitHub API rate limit reached or access forbidden (403). Add a token or wait a few minutes.');
              if (res.status === 401) throw new Error('Invalid GitHub Personal Access Token (401).');
              throw new Error('GitHub API returned HTTP ' + res.status + '.');
            }
            return res.json();
          })
          .then(function (data) {
            liveData.commits = Array.isArray(data) ? data.map(function (item) {
              return {
                sha: item.sha || '',
                message: (item.commit && item.commit.message) || '',
                author: (item.commit && item.commit.author && item.commit.author.name) || (item.author && item.author.login) || 'Unknown',
                date: (item.commit && item.commit.author && item.commit.author.date) || '',
                url: item.html_url || ''
              };
            }) : [];
            liveData.connected = true;
            liveData.lastSync = new Date().toISOString();

            // Fetch root contents & STATE.md in parallel (best-effort)
            var pContents = fetch(contentsUrl, { headers: headers })
              .then(function (r) { return r.ok ? r.json() : null; })
              .then(function (files) {
                if (Array.isArray(files)) {
                  var names = {};
                  files.forEach(function (f) { if (f && f.name) names[f.name] = true; });
                  liveData.memoryFiles = {
                    'PROJECT_SPEC.md': !!names['PROJECT_SPEC.md'],
                    'STATE.md': !!names['STATE.md'],
                    'CONTRACTS.md': !!names['CONTRACTS.md']
                  };
                }
              })
              .catch(function () { /* ignore */ });

            var pState = fetch(stateRawUrl)
              .then(function (r) { return r.ok ? r.text() : null; })
              .then(function (txt) { liveData.stateMd = txt; })
              .catch(function () { liveData.stateMd = null; });

            return Promise.all([pContents, pState]);
          })
          .then(function () {
            liveData.syncing = false;
            showToast('Synced ' + liveData.commits.length + ' commits from ' + repo, 'success');
            renderAll();
          })
          .catch(function (err) {
            liveData.syncing = false;
            liveData.connected = false;
            liveData.error = err.message || 'Network error reaching GitHub API.';
            showToast('GitHub sync failed', 'error');
            renderAll();
          });
      }

      function loadDemoCommits() {
        state.isDemo = true;
        liveData.connected = false;
        liveData.error = null;
        liveData.lastSync = new Date().toISOString();
        var now = Date.now();
        liveData.commits = [
          {
            sha: 'a8f31c9e4b2d001122',
            message: '[C2] nav shell, 5-tab bar, settings back fix, and ui primitives',
            author: 'solo-builder',
            date: new Date(now - 2 * 3600 * 1000).toISOString(),
            url: ''
          },
          {
            sha: '4d91b7c2f5a1004455',
            message: '[C1] supabase auth, 11-table schema, rls, and contracts',
            author: 'solo-builder',
            date: new Date(now - 19 * 3600 * 1000).toISOString(),
            url: ''
          },
          {
            sha: '11c0a2e9d8f3007788',
            message: '[C0] setup expo, nativewind, inter font, tokens, and 3-file repo memory',
            author: 'solo-builder',
            date: new Date(now - 46 * 3600 * 1000).toISOString(),
            url: ''
          },
          {
            sha: '09b772e1c4a0009911',
            message: 'chore: update README with local dev setup notes',
            author: 'solo-builder',
            date: new Date(now - 72 * 3600 * 1000).toISOString(),
            url: ''
          }
        ];
        liveData.memoryFiles = {
          'PROJECT_SPEC.md': true,
          'STATE.md': true,
          'CONTRACTS.md': true
        };
        liveData.stateMd = '# Hearth — Solo OS: STATE.md (Demo Preview)\n\n- **Current Phase:** Chunk [C3] — Onboarding Home Setup\n- **Last Completed:** [C2] Navigation Shell & Settings < Back Fix\n- **Next Up:** [C3] 30-second Home Setup wizard + starter seeder\n- **Active Screens Done:** Shell ready for 13 / 13 Stitch screens\n- **Last Updated:** ' + new Date().toISOString().slice(0, 10);
        saveState();
        renderAll();
        showToast('Loaded demo commits ([C0]–[C2])', 'success');
      }

      function setupAutoRefresh() {
        if (autoRefreshTimer) {
          clearInterval(autoRefreshTimer);
          autoRefreshTimer = null;
        }
        if (state.autoRefresh && state.repo && !state.isDemo) {
          autoRefreshTimer = setInterval(function () {
            if (document.visibilityState === 'visible') syncGitHub();
          }, 60000);
        }
      }

      // ---------- COPY STATUS FOR AI REVIEW ----------
      function copyReviewSummary() {
        var info = computeChunkStatuses();
        var doneList = [];
        var progList = [];
        var pendingList = [];
        CHUNKS.forEach(function (c) {
          var s = info.statuses[c.id];
          if (s === 'done') doneList.push(c.id);
          else if (s === 'in_progress') progList.push(c.id);
          else pendingList.push(c.id);
        });

        var mfText = liveData.memoryFiles
          ? ['PROJECT_SPEC.md', 'STATE.md', 'CONTRACTS.md'].map(function (k) { return k + ': ' + (liveData.memoryFiles[k] ? 'Present' : 'MISSING'); }).join(', ')
          : 'Not checked (no GitHub repo connected)';

        var recentCommits = liveData.commits.slice(0, 6).map(function (cm) {
          return '- `' + cm.sha.slice(0, 7) + '` ' + (cm.message || '').split('\n')[0];
        }).join('\n') || '- None fetched';

        var summary = [
          '# Hearth — Solo OS Status Snapshot (for AI Code Review)',
          '- **Repo:** ' + (state.repo ? ('https://github.com/' + state.repo + ' (branch: ' + state.branch + ')') : (state.isDemo ? 'Local Demo Mode' : 'Not connected')),
          '- **Progress:** ' + doneList.length + ' / ' + CHUNKS.length + ' chunks done',
          '- **Done:** ' + (doneList.join(', ') || 'None'),
          '- **In Progress:** ' + (progList.join(', ') || 'None'),
          '- **Next Up:** ' + (info.firstIncomplete ? '[' + info.firstIncomplete + ']' : 'All complete!'),
          '- **Repo Memory Files:** ' + mfText,
          '',
          '## Latest Commits',
          recentCommits,
          '',
          '## STATE.md Snapshot',
          liveData.stateMd ? liveData.stateMd.slice(0, 1200) : '(Not loaded)'
        ].join('\n');

        copyText(summary, 'Copied status summary for AI code review');
      }

      // ---------- MODAL CONTROLS ----------
      function openConnectModal() {
        document.getElementById('inputRepo').value = state.repo || '';
        document.getElementById('inputBranch').value = state.branch || 'main';
        document.getElementById('inputToken').value = state.token || '';
        document.getElementById('inputAutoRefresh').checked = !!state.autoRefresh;
        document.getElementById('connectModal').classList.add('open');
      }

      function closeConnectModal() {
        document.getElementById('connectModal').classList.remove('open');
      }

      // ---------- DOWNLOAD SELF ----------
      function downloadSelfHtml() {
        try {
          var docHtml = '<!DOCTYPE html>\n' + document.documentElement.outerHTML;
          var blob = new Blob([docHtml], { type: 'text/html;charset=utf-8' });
          var url = URL.createObjectURL(blob);
          var a = document.createElement('a');
          a.href = url;
          a.download = 'index.html';
          document.body.appendChild(a);
          a.click();
          document.body.removeChild(a);
          setTimeout(function () { URL.revokeObjectURL(url); }, 1000);
          showToast('Downloaded index.html', 'success');
        } catch (e) {
          showToast('Download failed in this browser context', 'error');
        }
      }

      // ---------- EVENT BINDINGS ----------
      document.querySelectorAll('.nav-tab').forEach(function (tab) {
        tab.addEventListener('click', function () {
          var target = tab.getAttribute('data-tab');
          document.querySelectorAll('.nav-tab').forEach(function (t) {
            t.classList.remove('active');
            t.setAttribute('aria-selected', 'false');
          });
          document.querySelectorAll('.view-panel').forEach(function (p) {
            p.classList.remove('active');
          });
          tab.classList.add('active');
          tab.setAttribute('aria-selected', 'true');
          var panel = document.getElementById('view-' + target);
          if (panel) panel.classList.add('active');
        });
      });

      document.getElementById('chunkSearch').addEventListener('input', function (e) {
        state.search = e.target.value;
        saveState();
        renderChunks(computeChunkStatuses());
      });

      document.querySelectorAll('[data-filter]').forEach(function (btn) {
        btn.addEventListener('click', function () {
          state.activeFilter = btn.getAttribute('data-filter');
          document.querySelectorAll('[data-filter]').forEach(function (b) { b.classList.remove('active'); });
          btn.classList.add('active');
          saveState();
          renderChunks(computeChunkStatuses());
        });
      });

      document.querySelectorAll('[data-commit-filter]').forEach(function (btn) {
        btn.addEventListener('click', function () {
          state.commitFilter = btn.getAttribute('data-commit-filter');
          document.querySelectorAll('[data-commit-filter]').forEach(function (b) { b.classList.remove('active'); });
          btn.classList.add('active');
          saveState();
          renderGitHubTab(computeChunkStatuses());
        });
      });

      document.getElementById('btnExpandAll').addEventListener('click', function () {
        CHUNKS.forEach(function (c) { state.openChunks[c.id] = true; });
        saveState();
        renderChunks(computeChunkStatuses());
      });

      document.getElementById('btnCollapseAll').addEventListener('click', function () {
        state.openChunks = {};
        saveState();
        renderChunks(computeChunkStatuses());
      });

      // SVG Pipeline Map clicks
      document.querySelectorAll('[data-map-chunk]').forEach(function (node) {
        node.addEventListener('click', function () {
          var id = node.getAttribute('data-map-chunk');
          var chunk = CHUNKS.find(function (c) { return c.id === id; });
          if (!chunk) return;
          document.getElementById('mapDetail').innerHTML =
            '<strong>[' + escapeHtml(chunk.id) + '] ' + escapeHtml(chunk.title) + '</strong><br/>' +
            '<span><strong>Screens:</strong> ' + escapeHtml(chunk.screens.join(', ')) + '</span> · ' +
            '<span><strong>Tables:</strong> ' + escapeHtml(chunk.tables.length ? chunk.tables.join(', ') : 'None (setup)') + '</span><br/>' +
            '<span><strong>Depends On:</strong> ' + escapeHtml(chunk.dependsOn) + ' → <strong>Feeds Into:</strong> ' + escapeHtml(chunk.feedsInto) + '</span>';
        });
      });

      // Buttons
      document.getElementById('btnOpenConnect').addEventListener('click', openConnectModal);
      document.getElementById('btnConfigureGh').addEventListener('click', openConnectModal);
      document.getElementById('btnCloseModal').addEventListener('click', closeConnectModal);
      document.getElementById('btnCancelModal').addEventListener('click', closeConnectModal);
      document.getElementById('connectModal').addEventListener('click', function (e) {
        if (e.target === e.currentTarget) closeConnectModal();
      });

      document.getElementById('btnSaveConnect').addEventListener('click', function () {
        state.repo = document.getElementById('inputRepo').value.trim();
        state.branch = document.getElementById('inputBranch').value.trim() || 'main';
        state.token = document.getElementById('inputToken').value.trim();
        state.autoRefresh = document.getElementById('inputAutoRefresh').checked;
        saveState();
        closeConnectModal();
        setupAutoRefresh();
        syncGitHub();
      });

      document.getElementById('btnDisconnect').addEventListener('click', function () {
        state.repo = '';
        state.token = '';
        state.autoRefresh = false;
        state.isDemo = false;
        liveData.connected = false;
        liveData.error = null;
        liveData.commits = [];
        liveData.memoryFiles = null;
        liveData.stateMd = null;
        saveState();
        setupAutoRefresh();
        closeConnectModal();
        renderAll();
        showToast('Disconnected repository (local mode)');
      });

      document.getElementById('btnRefreshGh').addEventListener('click', function () {
        if (state.repo) syncGitHub();
        else openConnectModal();
      });
      document.getElementById('btnLoadDemo').addEventListener('click', loadDemoCommits);
      document.getElementById('btnCopyReview').addEventListener('click', copyReviewSummary);
      document.getElementById('btnCopySql').addEventListener('click', function () {
        copyText(SQL_STARTER, 'Copied 11-table Supabase schema SQL');
      });
      document.getElementById('btnCopyConvention').addEventListener('click', function () {
        copyText(CONVENTION_MD, 'Copied COMMIT_CONVENTION.md');
      });
      document.getElementById('btnCopyStateStarter').addEventListener('click', function () {
        copyText(STATE_STARTER_MD, 'Copied STATE.md starter');
      });
      document.getElementById('btnDownloadHtml').addEventListener('click', downloadSelfHtml);

      // Populate static snippets
      document.getElementById('conventionSnippet').textContent = CONVENTION_MD;
      document.getElementById('stateStarterSnippet').textContent = STATE_STARTER_MD;

      // Sync UI from saved state
      document.getElementById('chunkSearch').value = state.search || '';
      document.querySelectorAll('[data-filter]').forEach(function (b) {
        b.classList.toggle('active', b.getAttribute('data-filter') === state.activeFilter);
      });

      renderAll();

      // Auto-sync on load if repo already configured
      if (state.repo && !state.isDemo) {
        setupAutoRefresh();
        syncGitHub();
      }
    })();
  </script>
</body>
</html>
