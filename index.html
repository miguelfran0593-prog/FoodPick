<!DOCTYPE html>
<html lang="it">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#14532d" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <title>OrtoPick — Gestionale Ordini &amp; Banco Ortofrutta</title>
  <style>
    /* ==========================================================================
       DESIGN TOKENS & PALETTE VERDE BOSCO / AGRUME / BIANCO AD ALTO CONTRASTO
       ========================================================================== */
    :root {
      --green-950: #052e16;
      --green-900: #14532d;
      --green-800: #166534;
      --green-700: #15803d;
      --green-600: #16a34a;
      --green-100: #dcfce7;
      --green-50: #f0fdf4;
      --cream-100: #fbf9f2;
      --cream-200: #f3efe2;
      --amber-800: #92400e;
      --amber-700: #b45309;
      --amber-600: #d97706;
      --amber-500: #f59e0b;
      --amber-100: #fef3c7;
      --amber-50: #fffbeb;
      --red-800: #991b1b;
      --red-700: #b91c1c;
      --red-600: #dc2626;
      --red-100: #fee2e2;
      --red-50: #fef2f2;
      --slate-950: #020617;
      --slate-900: #0f172a;
      --slate-800: #1e293b;
      --slate-700: #334155;
      --slate-600: #475569;
      --slate-500: #64748b;
      --slate-400: #94a3b8;
      --slate-300: #cbd5e1;
      --slate-200: #e2e8f0;
      --slate-100: #f1f5f9;
      --white: #ffffff;
      --radius-sm: 10px;
      --radius-md: 14px;
      --radius-lg: 18px;
      --shadow-sm: 0 1px 4px rgba(15, 23, 42, 0.08);
      --shadow-md: 0 4px 14px rgba(15, 23, 42, 0.14);
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background-color: var(--cream-100);
      color: var(--slate-900);
      font-size: 16px;
      line-height: 1.4;
      overscroll-behavior-y: none;
    }

    /* ==========================================================================
       HEADER FISSO
       ========================================================================== */
    .app-header {
      position: sticky;
      top: 0;
      z-index: 40;
      background: linear-gradient(135deg, var(--green-950), var(--green-800));
      color: var(--white);
      padding: calc(12px + env(safe-area-inset-top)) 16px 12px 16px;
      box-shadow: var(--shadow-md);
    }

    .header-inner {
      max-width: 680px;
      margin: 0 auto;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .brand-icon {
      width: 40px;
      height: 40px;
      border-radius: 12px;
      background: var(--amber-500);
      color: var(--slate-950);
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 900;
      box-shadow: inset 0 -2px 0 rgba(0, 0, 0, 0.18);
      flex-shrink: 0;
    }

    .brand-title {
      font-size: 1.24rem;
      font-weight: 900;
      letter-spacing: -0.02em;
      margin: 0;
      line-height: 1.1;
    }

    .brand-sub {
      font-size: 0.74rem;
      color: var(--green-100);
      margin: 2px 0 0 0;
      font-weight: 600;
    }

    .header-pill {
      background: var(--amber-500);
      color: var(--slate-950);
      font-weight: 900;
      font-size: 0.8rem;
      padding: 7px 12px;
      border-radius: 999px;
      white-space: nowrap;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.24);
      cursor: pointer;
      border: none;
    }

    /* ==========================================================================
       CONTENITORE PRINCIPALE & PANNELLI TAB
       ========================================================================== */
    .app-container {
      max-width: 680px;
      margin: 0 auto;
      padding: 14px 14px calc(104px + env(safe-area-inset-bottom)) 14px;
    }

    .tab-panel {
      display: none;
    }

    .tab-panel.active {
      display: block;
      animation: fadeIn 0.16s ease-out;
    }

    @keyframes fadeIn {
      from { opacity: 0.45; transform: translateY(4px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* ==========================================================================
       CARD & FORM TOUCH-FRIENDLY
       ========================================================================== */
    .card {
      background: var(--white);
      border: 1.5px solid var(--cream-200);
      border-radius: var(--radius-lg);
      padding: 16px;
      margin-bottom: 14px;
      box-shadow: var(--shadow-sm);
    }

    .card-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      margin-bottom: 12px;
      flex-wrap: wrap;
    }

    .step-title {
      font-size: 0.84rem;
      font-weight: 900;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: var(--green-800);
      display: flex;
      align-items: center;
      gap: 8px;
      margin: 0;
    }

    .step-badge {
      width: 25px;
      height: 25px;
      border-radius: 50%;
      background: var(--green-800);
      color: var(--white);
      font-size: 0.76rem;
      font-weight: 900;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    label.field-label {
      display: block;
      font-size: 0.82rem;
      font-weight: 700;
      color: var(--slate-700);
      margin-bottom: 5px;
    }

    input[type="text"],
    input[type="tel"],
    input[type="date"],
    input[type="number"],
    select,
    textarea {
      width: 100%;
      min-height: 48px;
      padding: 11px 13px;
      font-size: 1rem;
      font-weight: 600;
      font-family: inherit;
      color: var(--slate-900);
      background-color: var(--slate-100);
      border: 2px solid var(--slate-200);
      border-radius: var(--radius-md);
      outline: none;
      transition: border-color 0.15s, background-color 0.15s;
    }

    input:focus, select:focus, textarea:focus {
      border-color: var(--green-700);
      background-color: var(--white);
    }

    textarea {
      resize: vertical;
      min-height: 118px;
      font-weight: 500;
      line-height: 1.45;
    }

    .grid-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    /* ==========================================================================
       PULSANTI (MIN 48PX TOUCH TARGET)
       ========================================================================== */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      min-height: 48px;
      border: none;
      border-radius: var(--radius-md);
      font-family: inherit;
      font-weight: 800;
      font-size: 0.94rem;
      padding: 10px 15px;
      cursor: pointer;
      transition: transform 0.08s, background-color 0.15s, opacity 0.15s;
      text-decoration: none;
      user-select: none;
      touch-action: manipulation;
    }

    .btn:active {
      transform: scale(0.98);
    }

    .btn:disabled {
      opacity: 0.55;
      cursor: not-allowed;
    }

    .btn-sm {
      min-height: 40px;
      padding: 8px 12px;
      font-size: 0.82rem;
    }

    .btn-primary {
      background: var(--green-700);
      color: var(--white);
      width: 100%;
      font-size: 1.02rem;
      box-shadow: 0 3px 8px rgba(21, 128, 61, 0.25);
    }

    .btn-primary:hover:not(:disabled) {
      background: var(--green-800);
    }

    .btn-amber {
      background: var(--amber-600);
      color: var(--white);
      width: 100%;
      font-size: 1.02rem;
      box-shadow: 0 3px 8px rgba(217, 119, 6, 0.25);
    }

    .btn-secondary {
      background: var(--slate-100);
      color: var(--slate-800);
      border: 1.5px solid var(--slate-200);
    }

    .btn-soft-green {
      background: var(--green-100);
      color: var(--green-900);
    }

    .btn-soft-amber {
      background: var(--amber-100);
      color: var(--amber-800);
    }

    .btn-danger-soft {
      background: var(--red-100);
      color: var(--red-700);
    }

    .btn-danger {
      background: var(--red-600);
      color: var(--white);
    }

    /* ==========================================================================
       BANNER CLIENTE & RIGHE BOZZA EDITABILI
       ========================================================================== */
    .selected-client-banner {
      margin-top: 10px;
      padding: 11px 13px;
      background: var(--green-50);
      border: 1.5px solid var(--green-600);
      border-radius: var(--radius-md);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }

    .selected-client-banner strong {
      display: block;
      color: var(--green-950);
      font-size: 0.98rem;
    }

    .selected-client-banner span {
      display: block;
      color: var(--green-800);
      font-size: 0.8rem;
      margin-top: 2px;
    }

    .draft-item-card {
      background: var(--cream-100);
      border: 1.5px solid var(--slate-200);
      border-radius: var(--radius-md);
      padding: 11px;
      margin-bottom: 10px;
    }

    .draft-row-top {
      display: grid;
      grid-template-columns: 74px 128px 1fr 44px;
      gap: 6px;
      align-items: center;
    }

    .draft-row-top input,
    .draft-row-top select {
      min-height: 44px;
      padding: 8px 8px;
      font-size: 0.92rem;
      background: var(--white);
    }

    .draft-row-note {
      margin-top: 7px;
    }

    .draft-row-note input {
      min-height: 40px;
      padding: 7px 10px;
      font-size: 0.85rem;
      font-weight: 500;
      background: var(--white);
      border-style: dashed;
    }

    /* ==========================================================================
       BANCO: RIEPILOGO INCASSO GIORNALIERO & PULIZIA RAPIDA
       ========================================================================== */
    .daily-cash-card {
      background: linear-gradient(135deg, var(--green-950), var(--green-900));
      color: var(--white);
      border-radius: var(--radius-lg);
      padding: 16px;
      margin-bottom: 14px;
      box-shadow: var(--shadow-md);
    }

    .daily-cash-top {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 10px;
      margin-bottom: 12px;
    }

    .daily-cash-amount {
      font-size: 2rem;
      font-weight: 900;
      color: var(--amber-500);
      line-height: 1.1;
      margin: 4px 0;
    }

    .cleanup-bar {
      background: var(--white);
      border: 1.5px solid var(--cream-200);
      border-radius: var(--radius-md);
      padding: 10px 12px;
      margin-bottom: 14px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      flex-wrap: wrap;
    }

    .filter-bar {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 6px;
      margin-bottom: 14px;
    }

    .filter-pill {
      min-height: 44px;
      padding: 8px 4px;
      border-radius: var(--radius-md);
      border: 1.5px solid var(--slate-200);
      background: var(--white);
      color: var(--slate-700);
      font-weight: 800;
      font-size: 0.78rem;
      cursor: pointer;
      text-align: center;
      touch-action: manipulation;
    }

    .filter-pill.active {
      background: var(--green-800);
      color: var(--white);
      border-color: var(--green-800);
    }

    /* Card Ordini nel Banco */
    .order-card {
      background: var(--white);
      border: 2px solid var(--slate-200);
      border-radius: var(--radius-lg);
      padding: 15px;
      margin-bottom: 12px;
      box-shadow: var(--shadow-sm);
    }

    .order-card.pending {
      border-left: 6px solid var(--amber-500);
    }

    .order-card.completed {
      border-left: 6px solid var(--green-600);
    }

    .order-card.cancelled {
      border-left: 6px solid var(--red-600);
      opacity: 0.88;
      background: var(--red-50);
    }

    .order-card-top {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 10px;
      margin-bottom: 8px;
    }

    .order-client-name {
      font-size: 1.12rem;
      font-weight: 900;
      color: var(--slate-900);
      margin: 0;
    }

    .order-meta {
      font-size: 0.82rem;
      color: var(--slate-600);
      margin: 3px 0 0 0;
    }

    .status-badge {
      font-size: 0.74rem;
      font-weight: 900;
      padding: 5px 10px;
      border-radius: 999px;
      white-space: nowrap;
    }

    .status-badge.pending {
      background: var(--amber-100);
      color: var(--amber-800);
    }

    .status-badge.completed {
      background: var(--green-100);
      color: var(--green-900);
    }

    .status-badge.cancelled {
      background: var(--red-100);
      color: var(--red-800);
    }

    .order-note-banner {
      background: var(--amber-50);
      border: 1px solid var(--amber-500);
      color: var(--amber-800);
      font-size: 0.82rem;
      font-weight: 700;
      padding: 6px 10px;
      border-radius: 10px;
      margin-bottom: 9px;
    }

    .order-preview-tags {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin: 10px 0 13px 0;
    }

    .item-chip {
      background: var(--slate-100);
      color: var(--slate-800);
      font-size: 0.8rem;
      font-weight: 700;
      padding: 4px 9px;
      border-radius: 8px;
    }

    /* ==========================================================================
       TOTALE MERCE AGGREGATO
       ========================================================================== */
    .agg-row {
      display: flex;
      align-items: center;
      gap: 12px;
      min-height: 60px;
      background: var(--white);
      border: 2px solid var(--slate-200);
      border-radius: var(--radius-md);
      padding: 12px 14px;
      margin-bottom: 9px;
      cursor: pointer;
      transition: background-color 0.12s, border-color 0.12s;
      touch-action: manipulation;
    }

    .agg-row.checked {
      background: var(--green-50);
      border-color: var(--green-600);
      opacity: 0.74;
    }

    .agg-row.checked .agg-name {
      text-decoration: line-through;
      color: var(--green-900);
    }

    .big-checkbox {
      width: 30px;
      height: 30px;
      border-radius: 8px;
      border: 2.5px solid var(--slate-400);
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
      background: var(--white);
    }

    .agg-row.checked .big-checkbox {
      background: var(--green-700);
      border-color: var(--green-700);
      color: var(--white);
    }

    .agg-qty-badge {
      background: var(--green-100);
      color: var(--green-900);
      font-weight: 900;
      font-size: 1.06rem;
      padding: 6px 11px;
      border-radius: 10px;
      white-space: nowrap;
      margin-left: auto;
    }

    /* ==========================================================================
       CLIENTI CRM
       ========================================================================== */
    .client-card {
      background: var(--white);
      border: 1.5px solid var(--cream-200);
      border-radius: var(--radius-lg);
      padding: 15px;
      margin-bottom: 11px;
      box-shadow: var(--shadow-sm);
    }

    .client-stats-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      margin-top: 12px;
      padding-top: 10px;
      border-top: 1px solid var(--slate-100);
      text-align: center;
    }

    .stat-box span {
      display: block;
      font-size: 0.7rem;
      font-weight: 800;
      color: var(--slate-500);
      text-transform: uppercase;
    }

    .stat-box strong {
      display: block;
      font-size: 0.98rem;
      font-weight: 900;
      color: var(--slate-900);
      margin-top: 2px;
    }

    /* ==========================================================================
       BOTTOM NAVIGATION BAR FISSA
       ========================================================================== */
    .bottom-nav {
      position: fixed;
      bottom: 0;
      left: 0;
      right: 0;
      z-index: 900;
      background: var(--white);
      border-top: 2px solid var(--slate-200);
      padding-bottom: env(safe-area-inset-bottom);
      box-shadow: 0 -4px 16px rgba(15, 23, 42, 0.08);
    }

    .bottom-nav-inner {
      max-width: 680px;
      margin: 0 auto;
      display: grid;
      grid-template-columns: repeat(4, 1fr);
    }

    .nav-item {
      appearance: none;
      -webkit-appearance: none;
      background: transparent;
      border: none;
      border-top: 4px solid transparent;
      min-height: 62px;
      padding: 8px 4px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 4px;
      color: var(--slate-500);
      font-family: inherit;
      font-size: 0.78rem;
      font-weight: 800;
      cursor: pointer;
      position: relative;
      touch-action: manipulation;
    }

    .nav-item.active {
      color: var(--green-800);
      border-top-color: var(--green-700);
      background-color: var(--green-50);
    }

    .nav-icon-wrap {
      position: relative;
      display: inline-flex;
      align-items: center;
      justify-content: center;
    }

    .nav-badge {
      position: absolute;
      top: -5px;
      right: -13px;
      background: var(--amber-600);
      color: var(--white);
      font-size: 0.68rem;
      font-weight: 900;
      min-width: 18px;
      height: 18px;
      padding: 0 4px;
      border-radius: 999px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
    }

    .nav-badge.hidden {
      display: none;
    }

    /* ==========================================================================
       MODALI & DIALOGHI CONFERMA PERSONALIZZATI
       ========================================================================== */
    .modal-overlay {
      display: none;
      position: fixed;
      inset: 0;
      z-index: 1000;
      background: rgba(2, 6, 23, 0.78);
      align-items: flex-end;
      justify-content: center;
    }

    .modal-overlay.open {
      display: flex;
    }

    .modal-overlay.top-layer {
      z-index: 1250;
      align-items: center;
      padding: 16px;
    }

    @media (min-width: 600px) {
      .modal-overlay {
        align-items: center;
        padding: 16px;
      }
    }

    .modal-sheet {
      background: var(--white);
      width: 100%;
      max-width: 620px;
      max-height: 92vh;
      border-radius: 22px 22px 0 0;
      display: flex;
      flex-direction: column;
      overflow: hidden;
      box-shadow: 0 -8px 30px rgba(0, 0, 0, 0.25);
    }

    .modal-overlay.top-layer .modal-sheet {
      max-width: 440px;
      border-radius: 22px;
    }

    @media (min-width: 600px) {
      .modal-sheet {
        border-radius: 22px;
      }
    }

    .modal-header {
      background: var(--green-900);
      color: var(--white);
      padding: 15px 16px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      flex-shrink: 0;
    }

    .modal-body {
      padding: 16px;
      overflow-y: auto;
      flex: 1;
    }

    /* ==========================================================================
       MODALITÀ BANCO FULLSCREEN (MANI SPORCHE - ALTO CONTRASTO)
       ========================================================================== */
    .banco-screen {
      display: none;
      position: fixed;
      inset: 0;
      z-index: 1100;
      background: var(--slate-950);
      color: var(--white);
      flex-direction: column;
    }

    .banco-screen.open {
      display: flex;
    }

    .banco-topbar {
      background: var(--green-900);
      padding: calc(10px + env(safe-area-inset-top)) 12px 10px 12px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
      border-bottom: 2px solid var(--green-700);
      flex-shrink: 0;
      flex-wrap: wrap;
    }

    .banco-client-strip {
      background: var(--slate-900);
      padding: 14px 16px;
      border-bottom: 1px solid var(--slate-800);
      flex-shrink: 0;
    }

    .banco-fs-notes {
      margin-top: 8px;
      background: var(--amber-800);
      color: var(--white);
      font-size: 0.92rem;
      font-weight: 800;
      padding: 7px 11px;
      border-radius: 10px;
    }

    .banco-progress-track {
      width: 100%;
      height: 10px;
      background: var(--slate-800);
      border-radius: 999px;
      overflow: hidden;
      margin-top: 10px;
    }

    .banco-progress-fill {
      height: 100%;
      background: var(--green-600);
      width: 0%;
      transition: width 0.2s ease;
    }

    .banco-items-scroll {
      flex: 1;
      overflow-y: auto;
      padding: 14px;
    }

    .banco-item-btn {
      width: 100%;
      min-height: 72px;
      text-align: left;
      background: var(--slate-900);
      border: 3px solid var(--slate-700);
      border-radius: 18px;
      padding: 16px;
      margin-bottom: 12px;
      color: var(--white);
      display: flex;
      align-items: center;
      gap: 14px;
      cursor: pointer;
      transition: background-color 0.12s, border-color 0.12s;
      touch-action: manipulation;
    }

    .banco-item-btn.checked {
      background: var(--green-950);
      border-color: var(--green-600);
    }

    .banco-check-box {
      width: 46px;
      height: 46px;
      border-radius: 12px;
      border: 3px solid var(--slate-400);
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
      background: var(--slate-800);
    }

    .banco-item-btn.checked .banco-check-box {
      background: var(--green-600);
      border-color: var(--green-600);
      color: var(--white);
    }

    .banco-unit-pill {
      display: inline-block;
      background: var(--amber-500);
      color: var(--slate-950);
      font-size: 1.25rem;
      font-weight: 900;
      padding: 3px 10px;
      border-radius: 10px;
      margin-bottom: 4px;
    }

    .banco-item-btn.checked .banco-unit-pill {
      background: var(--green-700);
      color: var(--white);
    }

    .banco-item-name {
      font-size: 1.42rem;
      font-weight: 800;
      color: var(--white);
      line-height: 1.2;
    }

    .banco-item-btn.checked .banco-item-name {
      text-decoration: line-through;
      color: #86efac;
    }

    .banco-item-note {
      display: inline-block;
      margin-top: 6px;
      background: var(--amber-700);
      color: var(--white);
      font-size: 0.94rem;
      font-weight: 700;
      padding: 4px 10px;
      border-radius: 8px;
    }

    .banco-footer {
      background: var(--slate-900);
      border-top: 2px solid var(--slate-700);
      padding: 14px 16px calc(14px + env(safe-area-inset-bottom)) 16px;
      flex-shrink: 0;
    }

    .euro-input-row {
      display: flex;
      align-items: center;
      gap: 10px;
      margin-bottom: 10px;
    }

    .euro-input-wrap {
      position: relative;
      flex: 1;
    }

    .euro-input-wrap input {
      background: var(--white);
      color: var(--slate-950);
      font-size: 1.7rem;
      font-weight: 900;
      text-align: right;
      padding: 12px 42px 12px 14px;
      border: 3px solid var(--amber-500);
      border-radius: 14px;
    }

    .euro-symbol {
      position: absolute;
      right: 14px;
      top: 50%;
      transform: translateY(-50%);
      font-size: 1.5rem;
      font-weight: 900;
      color: var(--slate-600);
    }

    /* ==========================================================================
       TOAST NOTIFICHE & STATO VUOTO
       ========================================================================== */
    .toast-box {
      position: fixed;
      top: calc(68px + env(safe-area-inset-top));
      left: 50%;
      transform: translateX(-50%);
      z-index: 2000;
      background: var(--slate-900);
      color: var(--white);
      padding: 12px 18px;
      border-radius: 14px;
      font-weight: 800;
      font-size: 0.92rem;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.3);
      max-width: 92vw;
      text-align: center;
      pointer-events: none;
      opacity: 0;
      transition: opacity 0.2s;
    }

    .toast-box.show {
      opacity: 1;
    }

    .empty-state {
      text-align: center;
      padding: 30px 16px;
      color: var(--slate-500);
      background: var(--white);
      border-radius: var(--radius-lg);
      border: 1.5px dashed var(--slate-300);
    }

    .empty-state strong {
      display: block;
      font-size: 1.05rem;
      color: var(--slate-800);
      margin-bottom: 4px;
    }
  </style>
</head>
<body>

  <!-- ==================== HEADER FISSO ==================== -->
  <header class="app-header">
    <div class="header-inner">
      <div class="brand">
        <div class="brand-icon" aria-hidden="true">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
            <path d="M11 20A7 7 0 0 1 9.8 6.1C15.5 5 17 4.48 19 2c1 2 2 4.18 2 8 0 5.5-4.78 10-10 10Z"/>
            <path d="M2 21c0-3 1.85-5.36 5.08-6C9.5 14.52 12 13 13 12"/>
          </svg>
        </div>
        <div>
          <h1 class="brand-title">OrtoPick</h1>
          <p class="brand-sub">Ordini WhatsApp &amp; Banco Ortofrutta • 100% Offline</p>
        </div>
      </div>
      <button type="button" id="header-pending-pill" class="header-pill">0 da preparare</button>
    </div>
  </header>

  <!-- TOAST NOTIFICHE -->
  <div id="toast-box" class="toast-box" role="status" aria-live="polite"></div>

  <!-- ==================== CONTENITORE PRINCIPALE ==================== -->
  <main class="app-container">

    <!-- ==================== 1. TAB NUOVO ORDINE ==================== -->
    <section id="panel-nuovo" class="tab-panel active">
      <!-- Step 1: Cliente -->
      <div class="card">
        <div class="card-header">
          <h2 class="step-title"><span class="step-badge">1</span> Cliente</h2>
          <button type="button" id="btn-open-new-client-top" class="btn btn-soft-green btn-sm">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3"><path d="M12 5v14M5 12h14"/></svg>
            + Nuovo Cliente
          </button>
        </div>

        <label class="field-label" for="client-filter-input">Cerca rapido (nome o telefono WhatsApp)</label>
        <input type="text" id="client-filter-input" placeholder="Digita per filtrare i clienti..." autocomplete="off" style="margin-bottom: 8px;" />

        <label class="field-label" for="client-select">Seleziona dalla lista</label>
        <select id="client-select">
          <option value="">-- Seleziona un cliente --</option>
        </select>

        <div id="selected-client-banner" class="selected-client-banner" style="display: none;">
          <div>
            <strong id="sel-client-title">Nome Cliente</strong>
            <span id="sel-client-details">Telefono • Note fisse</span>
          </div>
          <span style="background: var(--green-700); color: white; font-size: 0.74rem; font-weight: 900; padding: 4px 9px; border-radius: 8px;">OK</span>
        </div>
      </div>

      <!-- Step 2: Date -->
      <div class="card">
        <div class="card-header">
          <h2 class="step-title"><span class="step-badge">2</span> Date Ordine</h2>
        </div>
        <div class="grid-2">
          <div>
            <label class="field-label" for="input-date-received">Data Ricezione</label>
            <input type="date" id="input-date-received" />
          </div>
          <div>
            <label class="field-label" for="input-date-prep">Data Preparazione / Consegna</label>
            <input type="date" id="input-date-prep" />
          </div>
        </div>
        <div style="display: flex; gap: 8px; margin-top: 9px;">
          <button type="button" id="btn-prep-today" class="btn btn-secondary btn-sm" style="flex:1;">Oggi</button>
          <button type="button" id="btn-prep-tomorrow" class="btn btn-secondary btn-sm" style="flex:1;">Domani</button>
        </div>
      </div>

      <!-- Step 3: Incolla Messaggio WhatsApp -->
      <div class="card">
        <div class="card-header">
          <h2 class="step-title"><span class="step-badge">3</span> Incolla Messaggio WhatsApp</h2>
          <button type="button" id="btn-insert-sample" class="btn btn-soft-amber btn-sm">
            Esempio WhatsApp
          </button>
        </div>

        <textarea id="whatsapp-textarea" placeholder="Incolla qui il messaggio del cliente (es. Ciao! Mezzo kg di pomodorini (non troppo grandi), 1 finocchio 2 arance 7 limoni, 2 barattoli di pelati, 1 pagnotta integrale, 3 lattine di coca...)"></textarea>

        <div style="display: flex; gap: 8px; margin-top: 10px;">
          <button type="button" id="btn-paste-clipboard" class="btn btn-secondary btn-sm" style="flex: 1;">
            Incolla Appunti
          </button>
          <button type="button" id="btn-clear-whatsapp" class="btn btn-danger-soft btn-sm" style="flex: 1;">
            Pulisci Testo
          </button>
        </div>

        <div style="display: flex; gap: 8px; margin-top: 10px;">
          <button type="button" id="btn-parse-message" class="btn btn-primary" style="flex: 2.2;">
            <svg width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M12 3l1.9 5.8L20 11l-6.1 2.2L12 19l-1.9-5.8L4 11l6.1-2.2L12 3z"/></svg>
            Analizza Messaggio
          </button>
          <button type="button" id="btn-add-manual-row-init" class="btn btn-secondary" style="flex: 1; font-size: 0.84rem;">
            + Riga Manuale
          </button>
        </div>
      </div>

      <!-- Step 4: Tabella Righe Ordine Modificabile & Note Generali -->
      <div id="draft-order-card" class="card" style="display: none; border: 2px solid var(--green-700);">
        <div class="card-header">
          <div>
            <h2 class="step-title"><span class="step-badge">4</span> Righe Ordine (Modificabile)</h2>
            <p style="font-size: 0.78rem; color: var(--slate-500); margin: 3px 0 0 0;">Controlla quantità, unità (17 disponibili), prodotto e note</p>
          </div>
          <button type="button" id="btn-add-manual-row" class="btn btn-soft-green btn-sm">+ Aggiungi Riga Manuale</button>
        </div>

        <div id="draft-items-container"></div>

        <div style="margin-top: 10px; margin-bottom: 12px;">
          <label class="field-label" for="input-order-general-notes">Note Generali Ordine (opzionale)</label>
          <input type="text" id="input-order-general-notes" placeholder="Es. Consegna alle 18:30, citofono Rossi, buste doppie..." />
        </div>

        <button type="button" id="btn-save-order" class="btn btn-primary" style="font-size: 1.06rem; min-height: 54px;">
          <svg width="21" height="21" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3"><path d="M20 6L9 17l-5-5"/></svg>
          Salva Ordine
        </button>
      </div>
    </section>

    <!-- ==================== 2. TAB BANCO (MANI SPORCHE & INCASSO) ==================== -->
    <section id="panel-banco" class="tab-panel">
      <!-- Selettore Data di Preparazione -->
      <div class="card" style="padding: 12px 14px;">
        <label class="field-label" for="banco-date-input">Data Preparazione Banco</label>
        <div style="display: flex; align-items: center; gap: 6px; margin-bottom: 8px;">
          <button type="button" id="btn-banco-prev-day" class="btn btn-secondary btn-sm" style="min-width: 46px;" aria-label="Giorno precedente">◀</button>
          <input type="date" id="banco-date-input" style="flex: 1;" />
          <button type="button" id="btn-banco-next-day" class="btn btn-secondary btn-sm" style="min-width: 46px;" aria-label="Giorno successivo">▶</button>
        </div>
        <div style="display: flex; gap: 6px;">
          <button type="button" id="btn-banco-today" class="btn btn-soft-green btn-sm" style="flex: 1;">Oggi</button>
          <button type="button" id="btn-banco-tomorrow" class="btn btn-secondary btn-sm" style="flex: 1;">Domani</button>
        </div>
      </div>

      <!-- Riepilogo Incasso Giornaliero e Chiusura Giornata -->
      <div class="daily-cash-card">
        <div class="daily-cash-top">
          <div>
            <span style="font-size: 0.75rem; font-weight: 800; text-transform: uppercase; letter-spacing: 0.04em; color: var(--green-100);">
              Incasso Giornata (<span id="cash-date-label">--/--/----</span>)
            </span>
            <div id="cash-daily-total" class="daily-cash-amount">0,00 €</div>
            <div id="cash-daily-sub" style="font-size: 0.8rem; color: var(--green-100);">
              0 / 0 ordini completati
            </div>
          </div>
          <button type="button" id="btn-open-sales-history-banco" class="btn btn-sm" style="background: rgba(255,255,255,0.16); color: white; border: 1px solid rgba(255,255,255,0.3);">
            Storico Incassi (€)
          </button>
        </div>

        <div style="display: flex; align-items: center; justify-content: space-between; gap: 10px; flex-wrap: wrap;">
          <span id="cash-saved-badge" style="font-size: 0.78rem; color: #fde68a; font-weight: 700;">
            Chiusura non ancora salvata
          </span>
          <button type="button" id="btn-save-daily-cash" class="btn btn-sm" style="background: var(--amber-500); color: var(--slate-950); font-weight: 900;">
            Salva / Chiudi Giornata
          </button>
        </div>
      </div>

      <!-- Barra Pulizia Rapida Ordini -->
      <div class="cleanup-bar">
        <span style="font-size: 0.78rem; font-weight: 800; color: var(--slate-600); text-transform: uppercase;">
          Pulizia rapida:
        </span>
        <div style="display: flex; gap: 6px; flex-wrap: wrap;">
          <button type="button" id="btn-clean-cancelled" class="btn btn-danger-soft btn-sm">
            Elimina Annullati
          </button>
          <button type="button" id="btn-clean-old" class="btn btn-secondary btn-sm">
            Pulisci Vecchi
          </button>
        </div>
      </div>

      <!-- Filtri Stato -->
      <div class="filter-bar">
        <button type="button" class="filter-pill active" data-banco-filter="pending">Da preparare</button>
        <button type="button" class="filter-pill" data-banco-filter="completed">Completati</button>
        <button type="button" class="filter-pill" data-banco-filter="cancelled">Annullati</button>
        <button type="button" class="filter-pill" data-banco-filter="all">Tutti</button>
      </div>

      <div id="banco-orders-list"></div>
    </section>

    <!-- ==================== 3. TAB TOTALE MERCE AGGREGATA ==================== -->
    <section id="panel-totale" class="tab-panel">
      <div class="card">
        <div class="card-header">
          <h2 class="step-title">Riepilogo Merce / Magazzino</h2>
          <button type="button" id="btn-copy-shopping-list" class="btn btn-soft-green btn-sm">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4"><rect x="9" y="9" width="13" height="13" rx="2"/><path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"/></svg>
            Copia Lista Spesa
          </button>
        </div>
        <div class="grid-2" style="align-items: end;">
          <div>
            <label class="field-label" for="totale-date-input">Data Preparazione</label>
            <input type="date" id="totale-date-input" />
          </div>
          <div style="display: flex; gap: 6px;">
            <button type="button" id="btn-totale-today" class="btn btn-secondary" style="flex:1; padding: 10px 8px;">Oggi</button>
            <button type="button" id="btn-totale-tomorrow" class="btn btn-secondary" style="flex:1; padding: 10px 8px;">Domani</button>
          </div>
        </div>
      </div>

      <div id="totale-aggregate-list"></div>
    </section>

    <!-- ==================== 4. TAB CLIENTI & BACKUP ==================== -->
    <section id="panel-clienti" class="tab-panel">
      <div style="display: flex; gap: 8px; margin-bottom: 12px;">
        <input type="text" id="crm-search-input" placeholder="Cerca cliente per nome o telefono..." style="flex: 1;" />
        <button type="button" id="btn-open-new-client-crm" class="btn btn-primary" style="width: auto; padding: 10px 16px; white-space: nowrap;">
          + Nuovo Cliente
        </button>
      </div>

      <div id="crm-clients-list"></div>

      <!-- Sezione Backup & Ripristino Dati -->
      <div class="card" style="margin-top: 20px;">
        <h3 class="step-title" style="margin-bottom: 6px;">Backup &amp; Ripristino Dati</h3>
        <p style="font-size: 0.82rem; color: var(--slate-600); margin: 0 0 12px 0;">
          Esporta o importa un file <strong>.json</strong> completo (clienti, ordini, chiusure cassa).
        </p>
        <div class="grid-2">
          <button type="button" id="btn-export-json" class="btn btn-secondary">
            Esporta Backup (.json)
          </button>
          <label class="btn btn-secondary" style="margin: 0; cursor: pointer;">
            Importa Backup (.json)
            <input type="file" id="input-import-json" accept=".json" style="display: none;" />
          </label>
        </div>
        <div style="margin-top: 12px; text-align: right;">
          <button type="button" id="btn-reset-demo" class="btn btn-soft-amber btn-sm">
            Carica Dati Demo
          </button>
        </div>
      </div>
    </section>

  </main>

  <!-- ==================== BOTTOM NAVIGATION BAR FISSA ==================== -->
  <nav class="bottom-nav" aria-label="Menu principale">
    <div class="bottom-nav-inner">
      <button type="button" class="nav-item active" id="nav-tab-nuovo" data-tab="nuovo">
        <span class="nav-icon-wrap">
          <svg width="23" height="23" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><path d="M12 8v8M8 12h8"/></svg>
        </span>
        <span>Nuovo</span>
      </button>

      <button type="button" class="nav-item" id="nav-tab-banco" data-tab="banco">
        <span class="nav-icon-wrap">
          <svg width="23" height="23" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><path d="M9 11l3 3L22 4"/><path d="M21 12v7a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11"/></svg>
          <span id="nav-banco-badge" class="nav-badge hidden">0</span>
        </span>
        <span>Banco</span>
      </button>

      <button type="button" class="nav-item" id="nav-tab-totale" data-tab="totale">
        <span class="nav-icon-wrap">
          <svg width="23" height="23" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><path d="M6 2L3 6v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V6l-3-4z"/><line x1="3" y1="6" x2="21" y2="6"/><path d="M16 10a4 4 0 0 1-8 0"/></svg>
        </span>
        <span>Totale</span>
      </button>

      <button type="button" class="nav-item" id="nav-tab-clienti" data-tab="clienti">
        <span class="nav-icon-wrap">
          <svg width="23" height="23" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></svg>
        </span>
        <span>Clienti</span>
      </button>
    </div>
  </nav>

  <!-- ==================== MODALITÀ BANCO FULLSCREEN (MANI SPORCHE) ==================== -->
  <div id="banco-fullscreen" class="banco-screen" role="dialog" aria-modal="true">
    <div class="banco-topbar">
      <button type="button" id="btn-close-banco" class="btn btn-sm" style="background: var(--green-800); color: white;">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.8"><path d="M19 12H5M12 19l-7-7 7-7"/></svg>
        Chiudi
      </button>

      <button type="button" id="btn-toggle-wakelock" class="btn btn-sm" style="background: var(--slate-900); color: #86efac; border: 1.5px solid var(--green-600);">
        <span id="wakelock-status-text">Schermo Acceso: OFF</span>
      </button>
    </div>

    <div class="banco-client-strip">
      <div style="display: flex; justify-content: space-between; align-items: flex-start; gap: 10px;">
        <div>
          <span id="banco-fs-status-label" style="font-size: 0.74rem; font-weight: 900; text-transform: uppercase; color: var(--amber-500);">Preparazione Ordine</span>
          <h2 id="banco-fs-client-name" style="margin: 2px 0; font-size: 1.5rem; font-weight: 900;">Cliente</h2>
          <p id="banco-fs-client-sub" style="margin: 0; font-size: 0.9rem; color: var(--slate-300);">Tel • Note</p>
        </div>
        <div style="text-align: right;">
          <span id="banco-fs-counter" style="display: inline-block; background: var(--green-700); padding: 6px 12px; border-radius: 12px; font-size: 1.05rem; font-weight: 900;">0 / 0</span>
        </div>
      </div>
      <div id="banco-fs-notes-box" class="banco-fs-notes" style="display: none;"></div>
      <div class="banco-progress-track">
        <div id="banco-fs-progress-bar" class="banco-progress-fill"></div>
      </div>
    </div>

    <div id="banco-fs-items-list" class="banco-items-scroll"></div>

    <div class="banco-footer">
      <div class="euro-input-row">
        <label for="banco-fs-euro-input" style="font-weight: 900; font-size: 0.95rem; color: var(--slate-200); white-space: nowrap;">
          Totale Scontrino (€):
        </label>
        <div class="euro-input-wrap">
          <input type="number" id="banco-fs-euro-input" inputmode="decimal" step="0.01" min="0" placeholder="0.00" />
          <span class="euro-symbol">€</span>
        </div>
      </div>

      <button type="button" id="btn-complete-banco-order" class="btn btn-primary" style="font-size: 1.1rem; min-height: 56px; margin-bottom: 8px;">
        <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3"><path d="M20 6L9 17l-5-5"/></svg>
        Completa Ordine (€)
      </button>

      <div class="grid-2">
        <button type="button" id="btn-fs-cancel-order" class="btn btn-soft-amber btn-sm" style="min-height: 44px;">
          Segna Annullato
        </button>
        <button type="button" id="btn-fs-delete-order" class="btn btn-danger btn-sm" style="min-height: 44px;">
          Elimina Ordine
        </button>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL STORICO INCASSI GIORNALIERI (€) ==================== -->
  <div id="modal-sales-history" class="modal-overlay" role="dialog" aria-modal="true">
    <div class="modal-sheet">
      <div class="modal-header">
        <div>
          <h3 style="margin: 0; font-size: 1.15rem; font-weight: 900;">Storico Incassi (€)</h3>
          <p style="margin: 2px 0 0 0; font-size: 0.78rem; color: var(--green-100);">Chiusure cassa giornaliere salvate</p>
        </div>
        <button type="button" id="btn-close-sales-history" class="btn btn-sm" style="background: var(--green-800); color: white;">✕</button>
      </div>
      <div class="modal-body" style="background: var(--cream-100);">
        <div id="sales-history-summary" class="card" style="background: var(--green-50); border-color: var(--green-600); text-align: center;"></div>
        <div id="sales-history-list"></div>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL CREA / MODIFICA CLIENTE ==================== -->
  <div id="modal-client-form" class="modal-overlay" role="dialog" aria-modal="true">
    <div class="modal-sheet">
      <div class="modal-header">
        <h3 id="modal-client-form-title" style="margin: 0; font-size: 1.15rem; font-weight: 900;">Nuovo Cliente</h3>
        <button type="button" id="btn-close-client-form" class="btn btn-sm" style="background: var(--green-800); color: white;">✕</button>
      </div>
      <div class="modal-body">
        <input type="hidden" id="form-client-id" />
        <div style="margin-bottom: 12px;">
          <label class="field-label" for="form-client-nome">Nome / Nominativo *</label>
          <input type="text" id="form-client-nome" placeholder="Es. Maria Rossi" />
        </div>
        <div style="margin-bottom: 12px;">
          <label class="field-label" for="form-client-telefono">Telefono / WhatsApp</label>
          <input type="tel" id="form-client-telefono" placeholder="Es. 333 1234567" />
        </div>
        <div style="margin-bottom: 16px;">
          <label class="field-label" for="form-client-note">Note Fisse Cliente (indirizzo, preferenze...)</label>
          <input type="text" id="form-client-note" placeholder="Es. Via Roma 15, Int. 2 - Non ama banane troppo mature" />
        </div>
        <div class="grid-2">
          <button type="button" id="btn-cancel-client-form" class="btn btn-secondary">Annulla</button>
          <button type="button" id="btn-save-client-form" class="btn btn-primary">Salva Cliente</button>
        </div>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL DETTAGLIO & STORICO CLIENTE ==================== -->
  <div id="modal-client-detail" class="modal-overlay" role="dialog" aria-modal="true">
    <div class="modal-sheet">
      <div class="modal-header">
        <div>
          <h3 id="detail-client-name" style="margin: 0; font-size: 1.2rem; font-weight: 900;">Cliente</h3>
          <p id="detail-client-info" style="margin: 3px 0 0 0; font-size: 0.8rem; color: var(--green-100);">Tel • Note</p>
        </div>
        <div style="display: flex; gap: 6px;">
          <button type="button" id="btn-edit-detail-client" class="btn btn-sm" style="background: var(--green-800); color: white;">Modifica</button>
          <button type="button" id="btn-delete-detail-client" class="btn btn-danger btn-sm">Elimina</button>
          <button type="button" id="btn-close-client-detail" class="btn btn-sm" style="background: var(--green-800); color: white;">✕</button>
        </div>
      </div>
      <div class="modal-body" style="background: var(--cream-100);">
        <div class="client-stats-grid" style="background: white; padding: 12px; border-radius: 14px; border: 1px solid var(--slate-200); margin-top: 0; margin-bottom: 14px;">
          <div class="stat-box">
            <span>Ordini Effettuati</span>
            <strong id="detail-stat-orders">0</strong>
          </div>
          <div class="stat-box">
            <span>Scontrino Medio</span>
            <strong id="detail-stat-avg" style="color: var(--amber-800);">0,00 €</strong>
          </div>
          <div class="stat-box">
            <span>Spesa Anno Corrente</span>
            <strong id="detail-stat-year" style="color: var(--green-700);">0,00 €</strong>
          </div>
        </div>

        <h4 style="margin: 0 0 10px 0; font-size: 0.85rem; text-transform: uppercase; color: var(--slate-600);">Storico Ordini Cliente</h4>
        <div id="detail-orders-list"></div>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL CONFERMA PERSONALIZZATO (NO NATIVE CONFIRM) ==================== -->
  <div id="modal-confirm-dialog" class="modal-overlay top-layer" role="dialog" aria-modal="true">
    <div class="modal-sheet">
      <div class="modal-header" style="background: var(--slate-900);">
        <h3 id="confirm-dialog-title" style="margin: 0; font-size: 1.1rem; font-weight: 900;">Conferma azione</h3>
      </div>
      <div class="modal-body">
        <p id="confirm-dialog-message" style="margin: 0 0 16px 0; font-size: 0.96rem; color: var(--slate-800); line-height: 1.45;"></p>
        <div id="confirm-dialog-buttons" style="display: flex; flex-direction: column; gap: 8px;"></div>
      </div>
    </div>
  </div>

  <script>
    (function () {
      'use strict';

      // =========================================================================
      // COSTANTI & STATO APPLICAZIONE (100% OFFLINE)
      // =========================================================================
      var STORAGE_CLIENTS = 'ortopick_clients_offline_v1';
      var STORAGE_ORDERS = 'ortopick_orders_offline_v1';
      var STORAGE_SALES = 'ortopick_sales_offline_v1';
      var STORAGE_INIT = 'ortopick_init_offline_v1';

      // Tutte e 17 le unità di misura richieste
      var ALLOWED_UNITS = [
        'kg',
        'hg',
        'g',
        'pz',
        'mazzo',
        'cespo',
        'pianta',
        'cassetta',
        'busta',
        'sacchetto',
        'barattolo',
        'pagnotta',
        'confezione',
        'lattina',
        'bottiglietta',
        'vaschetta',
        'retina'
      ];

      var clients = [];
      var orders = [];
      var dailySales = [];
      var draftItems = [];
      var currentBancoFilter = 'pending';
      var activeBancoOrderId = null;
      var activeDetailClientId = null;
      var wakeLockSentinel = null;
      var checkedAggregateKeys = {};
      var sampleIndex = 0;

      // =========================================================================
      // UTILITY DATE, FORMATTAZIONE & UI FEEDBACK
      // =========================================================================
      function getLocalDateStr(offsetDays) {
        var d = new Date();
        if (offsetDays) {
          d.setDate(d.getDate() + offsetDays);
        }
        var year = d.getFullYear();
        var month = String(d.getMonth() + 1).padStart(2, '0');
        var day = String(d.getDate()).padStart(2, '0');
        return year + '-' + month + '-' + day;
      }

      function shiftIsoDate(isoDate, deltaDays) {
        var parts = (isoDate || getLocalDateStr(0)).split('-');
        var d = new Date(Number(parts[0]), Number(parts[1]) - 1, Number(parts[2]));
        d.setDate(d.getDate() + deltaDays);
        var year = d.getFullYear();
        var month = String(d.getMonth() + 1).padStart(2, '0');
        var day = String(d.getDate()).padStart(2, '0');
        return year + '-' + month + '-' + day;
      }

      function formatDateIT(isoDate) {
        if (!isoDate) return '-';
        var parts = isoDate.split('-');
        if (parts.length !== 3) return isoDate;
        return parts[2] + '/' + parts[1] + '/' + parts[0];
      }

      function formatEuro(val) {
        var num = Number(val) || 0;
        return num.toFixed(2).replace('.', ',') + ' €';
      }

      function generateId(prefix) {
        return prefix + '_' + Date.now() + '_' + Math.floor(Math.random() * 10000);
      }

      function escapeHtml(str) {
        return String(str || '')
          .replace(/&/g, '&amp;')
          .replace(/</g, '&lt;')
          .replace(/>/g, '&gt;')
          .replace(/"/g, '&quot;');
      }

      function showToast(msg) {
        var box = document.getElementById('toast-box');
        if (!box) return;
        box.textContent = msg;
        box.classList.add('show');
        clearTimeout(box._timer);
        box._timer = setTimeout(function () {
          box.classList.remove('show');
        }, 3000);
      }

      function triggerHaptic() {
        try {
          if (navigator.vibrate) {
            navigator.vibrate(25);
          }
        } catch (e) {}
      }

      function openConfirmDialog(title, message, actions) {
        var modal = document.getElementById('modal-confirm-dialog');
        document.getElementById('confirm-dialog-title').textContent = title;
        document.getElementById('confirm-dialog-message').textContent = message;

        var btnContainer = document.getElementById('confirm-dialog-buttons');
        btnContainer.innerHTML = '';

        for (var i = 0; i < actions.length; i++) {
          (function (act) {
            var btn = document.createElement('button');
            btn.type = 'button';
            btn.className = 'btn ' + (act.className || 'btn-secondary');
            btn.style.width = '100%';
            btn.textContent = act.label;
            btn.addEventListener('click', function () {
              modal.classList.remove('open');
              if (typeof act.onClick === 'function') {
                act.onClick();
              }
            });
            btnContainer.appendChild(btn);
          })(actions[i]);
        }

        modal.classList.add('open');
      }

      // =========================================================================
      // PERSISTENZA DATI & DATI DEMO INIZIALI
      // =========================================================================
      function loadSeedData() {
        var today = getLocalDateStr(0);

        clients = [
          {
            id: 'cli_1',
            nome: 'Elena Marchetti',
            telefono: '338 4512908',
            noteFisse: 'Via Cavour 24, Int. 2 - Suonare forte'
          },
          {
            id: 'cli_2',
            nome: 'Giuseppe Ferretti',
            telefono: '347 9081123',
            noteFisse: 'Corso Cairoli 88 - Ritiro ore 12:30'
          }
        ];

        orders = [
          {
            id: 'ord_1',
            clientId: 'cli_1',
            dateReceived: today,
            datePrep: today,
            status: 'pending',
            totalEuro: 0,
            generalNotes: 'Buste doppie per i barattoli',
            rawText: 'Ciao! Mi prepari 2 kg di patate, mezzo kg di pomodorini (non troppo grandi), 1 finocchio 2 arance 7 limoni, 2 barattoli di pelati e 1 pagnotta integrale?',
            items: [
              { id: 'i_101', name: 'Patate', qty: 2, unit: 'kg', note: '', checked: false },
              { id: 'i_102', name: 'Pomodorini', qty: 0.5, unit: 'kg', note: 'non troppo grandi', checked: false },
              { id: 'i_103', name: 'Finocchio', qty: 1, unit: 'pz', note: '', checked: false },
              { id: 'i_104', name: 'Arance', qty: 2, unit: 'pz', note: '', checked: false },
              { id: 'i_105', name: 'Limoni', qty: 7, unit: 'pz', note: '', checked: false },
              { id: 'i_106', name: 'Pelati', qty: 2, unit: 'barattolo', note: '', checked: false },
              { id: 'i_107', name: 'Pagnotta integrale', qty: 1, unit: 'pagnotta', note: '', checked: false }
            ]
          },
          {
            id: 'ord_2',
            clientId: 'cli_2',
            dateReceived: today,
            datePrep: today,
            status: 'pending',
            totalEuro: 0,
            generalNotes: '',
            rawText: 'Buongiorno, per oggi 1 cassetta di clementine, 2 cespi di lattuga - puliti, 3 lattine di coca, 2 bottigliette acqua naturale e 1 mazzo di prezzemolo',
            items: [
              { id: 'i_201', name: 'Clementine', qty: 1, unit: 'cassetta', note: '', checked: false },
              { id: 'i_202', name: 'Lattuga', qty: 2, unit: 'cespo', note: 'puliti', checked: false },
              { id: 'i_203', name: 'Coca', qty: 3, unit: 'lattina', note: '', checked: false },
              { id: 'i_204', name: 'Acqua naturale', qty: 2, unit: 'bottiglietta', note: '', checked: false },
              { id: 'i_205', name: 'Prezzemolo', qty: 1, unit: 'mazzo', note: '', checked: false }
            ]
          }
        ];

        dailySales = [];

        saveData();
        localStorage.setItem(STORAGE_INIT, '1');
      }

      function loadData() {
        try {
          var initialized = localStorage.getItem(STORAGE_INIT);
          var rawClients = localStorage.getItem(STORAGE_CLIENTS);
          var rawOrders = localStorage.getItem(STORAGE_ORDERS);
          var rawSales = localStorage.getItem(STORAGE_SALES);

          if (!initialized || !rawClients || !rawOrders) {
            loadSeedData();
          } else {
            clients = JSON.parse(rawClients) || [];
            orders = JSON.parse(rawOrders) || [];
            dailySales = rawSales ? (JSON.parse(rawSales) || []) : [];
          }
        } catch (err) {
          loadSeedData();
        }
      }

      function saveData() {
        try {
          localStorage.setItem(STORAGE_CLIENTS, JSON.stringify(clients));
          localStorage.setItem(STORAGE_ORDERS, JSON.stringify(orders));
          localStorage.setItem(STORAGE_SALES, JSON.stringify(dailySales));
        } catch (err) {
          showToast('Errore nel salvataggio locale');
        }
        updatePendingCounters();
      }

      function getClientById(id) {
        for (var i = 0; i < clients.length; i++) {
          if (clients[i].id === id) return clients[i];
        }
        return { id: '', nome: 'Cliente Rimosso', telefono: '', noteFisse: '' };
      }

      function updatePendingCounters() {
        var pendingCount = 0;
        for (var i = 0; i < orders.length; i++) {
          if (orders[i].status === 'pending') pendingCount++;
        }

        var headerPill = document.getElementById('header-pending-pill');
        if (headerPill) {
          headerPill.textContent = pendingCount + ' da preparare';
        }

        var navBadge = document.getElementById('nav-banco-badge');
        if (navBadge) {
          navBadge.textContent = String(pendingCount);
          if (pendingCount > 0) {
            navBadge.classList.remove('hidden');
          } else {
            navBadge.classList.add('hidden');
          }
        }
      }

      // =========================================================================
      // NAVIGAZIONE BOTTOM BAR (SEMPRE SBLOCCATA)
      // =========================================================================
      function switchTab(tabName) {
        var panels = document.querySelectorAll('.tab-panel');
        for (var i = 0; i < panels.length; i++) {
          panels[i].classList.remove('active');
        }

        var navItems = document.querySelectorAll('.nav-item');
        for (var j = 0; j < navItems.length; j++) {
          navItems[j].classList.remove('active');
        }

        var targetPanel = document.getElementById('panel-' + tabName);
        var targetNav = document.getElementById('nav-tab-' + tabName);

        if (targetPanel) targetPanel.classList.add('active');
        if (targetNav) targetNav.classList.add('active');

        window.scrollTo(0, 0);

        if (tabName === 'banco') {
          renderBancoView();
        } else if (tabName === 'totale') {
          renderAggregateTotals();
        } else if (tabName === 'clienti') {
          renderClientsList();
        }
      }

      // =========================================================================
      // PARSER LOCALE AVANZATO 100% OFFLINE (17 UNITÀ, FRAZIONI, IMPLICITI, NOTE)
      // =========================================================================
      function parseWhatsAppTextOffline(rawText) {
        var wordNumbers = {
          'un': 1, 'uno': 1, 'una': 1, "un'": 1,
          'due': 2, 'tre': 3, 'quattro': 4, 'cinque': 5,
          'sei': 6, 'sette': 7, 'otto': 8, 'nove': 9, 'dieci': 10,
          'undici': 11, 'dodici': 12,
          'mezzo': 0.5, 'mezza': 0.5
        };

        // Regole per tutte le 17 unità (singolari, plurali, abbreviazioni e punti)
        var unitRules = [
          { regex: /^(?:chili|chilo|kili|kilo|kg\.?)(?=\s|$)/i, unit: 'kg' },
          { regex: /^(?:etti|etto|hg\.?)(?=\s|$)/i, unit: 'hg' },
          { regex: /^(?:grammi|grammo|gr\.?|g\.?)(?=\s|$)/i, unit: 'g' },
          { regex: /^(?:mazzi|mazzo)(?=\s|$)/i, unit: 'mazzo' },
          { regex: /^(?:cespi|cespo)(?=\s|$)/i, unit: 'cespo' },
          { regex: /^(?:piante|pianta)(?=\s|$)/i, unit: 'pianta' },
          { regex: /^(?:cassette|cassetta)(?=\s|$)/i, unit: 'cassetta' },
          { regex: /^(?:buste|busta)(?=\s|$)/i, unit: 'busta' },
          { regex: /^(?:sacchetti|sacchetto)(?=\s|$)/i, unit: 'sacchetto' },
          { regex: /^(?:barattoli|barattolo)(?=\s|$)/i, unit: 'barattolo' },
          { regex: /^(?:pagnotte|pagnotta)(?=\s|$)/i, unit: 'pagnotta', defaultName: 'Pagnotta' },
          { regex: /^(?:confezioni|confezione|conf\.?)(?=\s|$)/i, unit: 'confezione' },
          { regex: /^(?:lattine|lattina)(?=\s|$)/i, unit: 'lattina' },
          { regex: /^(?:bottigliette|bottiglietta|bottiglie|bottiglia)(?=\s|$)/i, unit: 'bottiglietta' },
          { regex: /^(?:vaschette|vaschetta)(?=\s|$)/i, unit: 'vaschetta' },
          { regex: /^(?:retine|retina)(?=\s|$)/i, unit: 'retina' },
          { regex: /^(?:pezzi|pezzo|pz\.?)(?=\s|$)/i, unit: 'pz' }
        ];

        var noteQualifiersRegex = /\b(non troppo matur[aei]|ben matur[aei]|poco matur[aei]|matur[aei]|non troppo grand[ei]|bell[aei] grand[ei]|grand[ei]|piccol[aei]|medi[aei]|pulit[aei]|da sugo|per sugo|da insalata|per insalata|freschissim[aei]|biologic[aei]|bio|senza semi|integrale|integrali)\b/i;

        var text = rawText
          .replace(/\r\n/g, '\n')
          .replace(/^(?:ciao|buongiorno|buonasera|salve|ehi)[^a-zA-Z0-9\n]*[,!.]?\s*/i, '');

        // Normalizza frazioni comuni ("1/2", "1/4", "3/4", "un chilo e mezzo", "un paio di")
        text = text.replace(/\b1\s*\/\s*2\b/g, '0.5');
        text = text.replace(/\b1\s*\/\s*4\b/g, '0.25');
        text = text.replace(/\b3\s*\/\s*4\b/g, '0.75');
        text = text.replace(/\b(un|uno|1)\s+(chilo|kg\.?)\s+e\s+mezzo\b/gi, '1.5 kg');
        text = text.replace(/\b(due|2)\s+(chili|kg\.?)\s+e\s+mezzo\b/gi, '2.5 kg');
        text = text.replace(/\b(tre|3)\s+(chili|kg\.?)\s+e\s+mezzo\b/gi, '3.5 kg');
        text = text.replace(/\bun\s+paio\s+di\b/gi, '2 pz');

        // Separa sequenze implicite sulla stessa riga es: "1 finocchio 2 arance 7 limoni"
        text = text.replace(/([a-zA-Zàèéìòù]{3,})\s+(\d+(?:[.,]\d+)?)\s+(?=[a-zA-Zàèéìòù]{2,})/g, '$1\n$2 ');

        // Separa per a capo, virgola, punto e virgola o trattino con spazio (" - ")
        var rawSegments = text
          .replace(/\s+e\s+(?=(?:\d+|un|uno|una|un'|due|tre|quattro|cinque|sei|sette|otto|nove|dieci|mezzo|mezza)\b)/gi, '\n')
          .split(/[\n,;]+|\s+-\s+/);

        var results = [];

        for (var i = 0; i < rawSegments.length; i++) {
          var seg = rawSegments[i].trim();
          if (!seg) continue;

          // Rimuove eventuali elenchi puntati iniziali (-, *, •)
          seg = seg.replace(/^[-*•]+\s*/, '').trim();

          // Rimuove verbi introduttivi cortesi
          seg = seg.replace(/^(?:ciao|buongiorno|buonasera|mi prepari|mi dai|vorrei|segnami|dammi|prendo|aggiungi|anche|poi|inoltre|per favore|grazie mille|grazie)\s+/gi, '').trim();
          seg = seg.replace(/^(?:mi prepari|mi dai|vorrei|segnami|dammi)\s+/gi, '').trim();
          seg = seg.replace(/[.!?]+$/, '').trim();

          if (!seg || seg.length < 2) continue;
          if (/^(?:grazie|a dopo|a presto|fammi sapere|ok|va bene)$/i.test(seg)) continue;

          var extractedNotes = [];

          // 1. Estrae note tra parentesi es. "(non troppo grandi)"
          seg = seg.replace(/\(([^)]+)\)/g, function (_, inside) {
            if (inside && inside.trim()) {
              extractedNotes.push(inside.trim());
            }
            return ' ';
          }).trim();

          // 2. Estrae note dopo due punti es. "pomodori: maturissimi"
          var colonIdx = seg.indexOf(':');
          if (colonIdx > 0) {
            var afterColon = seg.slice(colonIdx + 1).trim();
            if (afterColon) {
              extractedNotes.push(afterColon);
            }
            seg = seg.slice(0, colonIdx).trim();
          }

          // 3. Estrae qualificatori naturali se presenti
          var qualMatch = seg.match(noteQualifiersRegex);
          if (qualMatch) {
            if (!/pagnott/i.test(seg) || !/^integral/i.test(qualMatch[1])) {
              extractedNotes.push(qualMatch[1].trim());
              seg = seg.replace(noteQualifiersRegex, ' ').replace(/\s{2,}/g, ' ').trim();
            }
          }

          // 4. Estrae quantità (numeri decimali con virgola/punto o parole numeriche)
          var qty = 1;
          var unit = 'pz';
          var defaultProductName = '';

          var numMatch = seg.match(/^(\d+(?:[.,]\d+)?)\s*(.*)$/);
          if (numMatch) {
            qty = parseFloat(numMatch[1].replace(',', '.'));
            seg = numMatch[2].trim();
          } else {
            var wordMatch = seg.match(/^([a-zA-Zàèéìòù']+)\s+(.*)$/);
            if (wordMatch) {
              var wLower = wordMatch[1].toLowerCase();
              if (Object.prototype.hasOwnProperty.call(wordNumbers, wLower)) {
                qty = wordNumbers[wLower];
                seg = wordMatch[2].trim();
              }
            }
          }

          // 5. Estrae unità di misura (tra le 17 supportate, altrimenti resta 'pz')
          for (var u = 0; u < unitRules.length; u++) {
            var rule = unitRules[u];
            var uMatch = seg.match(rule.regex);
            if (uMatch) {
              unit = rule.unit;
              if (rule.defaultName) defaultProductName = rule.defaultName;
              seg = seg.slice(uMatch[0].length).trim();
              break;
            }
          }

          // Rimuove preposizioni iniziali ("di", "d'", "del", "della", "delle", "degli", "dei")
          seg = seg.replace(/^(?:di\s+|d'|del\s+|della\s+|delle\s+|degli\s+|dei\s+)/i, '').trim();

          if (!seg && defaultProductName) {
            seg = defaultProductName;
          } else if (seg && defaultProductName === 'Pagnotta' && !/^pagnott/i.test(seg)) {
            seg = 'Pagnotta ' + seg;
          }

          if (!seg) continue;

          var cleanName = seg.charAt(0).toUpperCase() + seg.slice(1);

          results.push({
            id: generateId('item'),
            name: cleanName,
            qty: qty || 1,
            unit: unit,
            note: extractedNotes.join(', '),
            checked: false
          });
        }

        return results;
      }

      function analyzeTextMessage() {
        var raw = document.getElementById('whatsapp-textarea').value.trim();
        if (!raw) {
          showToast('Incolla o scrivi prima un messaggio WhatsApp');
          return;
        }

        var extracted = parseWhatsAppTextOffline(raw);
        if (extracted.length === 0) {
          showToast('Nessun prodotto riconosciuto, aggiungi una riga manuale');
          addEmptyDraftRow();
          return;
        }

        draftItems = extracted;
        renderDraftItems();
        triggerHaptic();
        showToast('Riconosciuti ' + extracted.length + ' articoli!');
        document.getElementById('draft-order-card').scrollIntoView({ behavior: 'smooth', block: 'start' });
      }

      // =========================================================================
      // TAB 1: NUOVO ORDINE
      // =========================================================================
      function populateClientSelect(filterText, selectedIdToKeep) {
        var select = document.getElementById('client-select');
        if (!select) return;

        var query = (filterText || '').toLowerCase().trim();
        var currentVal = selectedIdToKeep !== undefined ? selectedIdToKeep : select.value;

        select.innerHTML = '<option value="">-- Seleziona un cliente --</option>';

        var sorted = clients.slice().sort(function (a, b) {
          return (a.nome || '').localeCompare(b.nome || '');
        });

        for (var i = 0; i < sorted.length; i++) {
          var c = sorted[i];
          var fullText = ((c.nome || '') + ' ' + (c.telefono || '') + ' ' + (c.noteFisse || '')).toLowerCase();
          if (query && fullText.indexOf(query) === -1) continue;

          var opt = document.createElement('option');
          opt.value = c.id;
          opt.textContent = c.nome + (c.telefono ? ' (' + c.telefono + ')' : '');
          select.appendChild(opt);
        }

        if (currentVal) {
          select.value = currentVal;
        }
        updateSelectedClientBanner();
      }

      function updateSelectedClientBanner() {
        var select = document.getElementById('client-select');
        var banner = document.getElementById('selected-client-banner');
        if (!select || !banner) return;

        var cid = select.value;
        if (!cid) {
          banner.style.display = 'none';
          return;
        }

        var c = getClientById(cid);
        document.getElementById('sel-client-title').textContent = c.nome;
        document.getElementById('sel-client-details').textContent =
          (c.telefono || 'Nessun telefono') + (c.noteFisse ? ' • ' + c.noteFisse : '');
        banner.style.display = 'flex';
      }

      function renderDraftItems() {
        var card = document.getElementById('draft-order-card');
        var container = document.getElementById('draft-items-container');
        if (!card || !container) return;

        if (draftItems.length === 0) {
          card.style.display = 'none';
          container.innerHTML = '';
          return;
        }

        card.style.display = 'block';
        container.innerHTML = '';

        for (var i = 0; i < draftItems.length; i++) {
          (function (index) {
            var item = draftItems[index];
            var rowDiv = document.createElement('div');
            rowDiv.className = 'draft-item-card';

            var topRow = document.createElement('div');
            topRow.className = 'draft-row-top';

            var qtyInput = document.createElement('input');
            qtyInput.type = 'number';
            qtyInput.step = '0.01';
            qtyInput.min = '0';
            qtyInput.value = item.qty;
            qtyInput.setAttribute('aria-label', 'Quantità');
            qtyInput.addEventListener('input', function () {
              draftItems[index].qty = parseFloat(this.value) || 0;
            });

            var unitSelect = document.createElement('select');
            unitSelect.setAttribute('aria-label', 'Unità di misura');
            for (var u = 0; u < ALLOWED_UNITS.length; u++) {
              var opt = document.createElement('option');
              opt.value = ALLOWED_UNITS[u];
              opt.textContent = ALLOWED_UNITS[u];
              if (ALLOWED_UNITS[u] === item.unit) opt.selected = true;
              unitSelect.appendChild(opt);
            }
            unitSelect.addEventListener('change', function () {
              draftItems[index].unit = this.value;
            });

            var nameInput = document.createElement('input');
            nameInput.type = 'text';
            nameInput.value = item.name;
            nameInput.placeholder = 'Prodotto';
            nameInput.addEventListener('input', function () {
              draftItems[index].name = this.value;
            });

            var delBtn = document.createElement('button');
            delBtn.type = 'button';
            delBtn.className = 'btn btn-danger-soft';
            delBtn.style.minHeight = '44px';
            delBtn.style.padding = '0';
            delBtn.innerHTML = '✕';
            delBtn.setAttribute('aria-label', 'Elimina riga');
            delBtn.addEventListener('click', function () {
              draftItems.splice(index, 1);
              renderDraftItems();
            });

            topRow.appendChild(qtyInput);
            topRow.appendChild(unitSelect);
            topRow.appendChild(nameInput);
            topRow.appendChild(delBtn);

            var noteWrap = document.createElement('div');
            noteWrap.className = 'draft-row-note';
            var noteInput = document.createElement('input');
            noteInput.type = 'text';
            noteInput.value = item.note || '';
            noteInput.placeholder = 'Note prodotto (es. maturi, non troppo grandi, puliti...)';
            noteInput.addEventListener('input', function () {
              draftItems[index].note = this.value;
            });
            noteWrap.appendChild(noteInput);

            rowDiv.appendChild(topRow);
            rowDiv.appendChild(noteWrap);
            container.appendChild(rowDiv);
          })(i);
        }
      }

      function addEmptyDraftRow() {
        draftItems.push({
          id: generateId('item'),
          name: '',
          qty: 1,
          unit: 'pz',
          note: '',
          checked: false
        });
        renderDraftItems();
      }

      function saveOrderToQueue() {
        var clientId = document.getElementById('client-select').value;
        if (!clientId) {
          showToast('Seleziona o crea prima un cliente!');
          document.getElementById('client-select').focus();
          return;
        }

        var validItems = [];
        for (var i = 0; i < draftItems.length; i++) {
          var it = draftItems[i];
          if (it.name && it.name.trim().length > 0) {
            validItems.push({
              id: it.id || generateId('item'),
              name: it.name.trim(),
              qty: Number(it.qty) || 1,
              unit: it.unit || 'pz',
              note: (it.note || '').trim(),
              checked: false
            });
          }
        }

        if (validItems.length === 0) {
          showToast('Aggiungi almeno un prodotto all\'ordine');
          return;
        }

        var dateReceived = document.getElementById('input-date-received').value || getLocalDateStr(0);
        var datePrep = document.getElementById('input-date-prep').value || getLocalDateStr(0);
        var generalNotes = document.getElementById('input-order-general-notes').value.trim();
        var rawText = document.getElementById('whatsapp-textarea').value.trim();

        var newOrder = {
          id: generateId('ord'),
          clientId: clientId,
          dateReceived: dateReceived,
          datePrep: datePrep,
          status: 'pending',
          totalEuro: 0,
          generalNotes: generalNotes,
          rawText: rawText,
          items: validItems
        };

        orders.unshift(newOrder);
        saveData();

        document.getElementById('banco-date-input').value = datePrep;

        draftItems = [];
        renderDraftItems();
        document.getElementById('whatsapp-textarea').value = '';
        document.getElementById('input-order-general-notes').value = '';
        triggerHaptic();
        showToast('Ordine salvato in coda Banco!');
        switchTab('banco');
      }

      // =========================================================================
      // TAB 2: BANCO, INCASSO GIORNALIERO & PULIZIA RAPIDA
      // =========================================================================
      function calculateDailySalesMetrics(targetDate) {
        var sum = 0;
        var completedCount = 0;
        var activeTotalCount = 0;

        for (var i = 0; i < orders.length; i++) {
          var o = orders[i];
          if (o.datePrep !== targetDate) continue;
          if (o.status !== 'cancelled') {
            activeTotalCount++;
          }
          if (o.status === 'completed') {
            completedCount++;
            sum += Number(o.totalEuro) || 0;
          }
        }

        return {
          totalEuro: Math.round(sum * 100) / 100,
          completedCount: completedCount,
          activeTotalCount: activeTotalCount
        };
      }

      function getSavedDailyRecord(targetDate) {
        for (var i = 0; i < dailySales.length; i++) {
          if (dailySales[i].date === targetDate) return dailySales[i];
        }
        return null;
      }

      function renderDailyCashSummary() {
        var targetDate = document.getElementById('banco-date-input').value || getLocalDateStr(0);
        var metrics = calculateDailySalesMetrics(targetDate);
        var savedRecord = getSavedDailyRecord(targetDate);

        document.getElementById('cash-date-label').textContent = formatDateIT(targetDate);
        document.getElementById('cash-daily-total').textContent = formatEuro(metrics.totalEuro);
        document.getElementById('cash-daily-sub').textContent =
          metrics.completedCount + ' / ' + metrics.activeTotalCount + ' ordini completati';

        var badge = document.getElementById('cash-saved-badge');
        if (savedRecord) {
          badge.textContent = 'Chiusura salvata: ' + formatEuro(savedRecord.totalEuro) + ' (' + savedRecord.ordersCount + ' ordini)';
          badge.style.color = '#86efac';
        } else {
          badge.textContent = 'Chiusura cassa non ancora salvata';
          badge.style.color = '#fde68a';
        }
      }

      function saveCurrentDayClosing() {
        var targetDate = document.getElementById('banco-date-input').value || getLocalDateStr(0);
        var metrics = calculateDailySalesMetrics(targetDate);

        var existingIdx = -1;
        for (var i = 0; i < dailySales.length; i++) {
          if (dailySales[i].date === targetDate) {
            existingIdx = i;
            break;
          }
        }

        var record = {
          date: targetDate,
          totalEuro: metrics.totalEuro,
          ordersCount: metrics.completedCount,
          savedAt: new Date().toISOString()
        };

        if (existingIdx >= 0) {
          dailySales[existingIdx] = record;
        } else {
          dailySales.push(record);
        }

        dailySales.sort(function (a, b) {
          return b.date.localeCompare(a.date);
        });

        saveData();
        renderDailyCashSummary();
        triggerHaptic();
        showToast('Chiusura giornata ' + formatDateIT(targetDate) + ' salvata: ' + formatEuro(metrics.totalEuro));
      }

      function openSalesHistoryModal() {
        var summaryBox = document.getElementById('sales-history-summary');
        var listBox = document.getElementById('sales-history-list');

        var grandTotal = 0;
        for (var i = 0; i < dailySales.length; i++) {
          grandTotal += Number(dailySales[i].totalEuro) || 0;
        }

        summaryBox.innerHTML =
          '<span style="font-size: 0.76rem; font-weight: 800; text-transform: uppercase; color: var(--green-800);">Totale Giornate Salvate</span>' +
          '<div style="font-size: 1.75rem; font-weight: 900; color: var(--green-900); margin-top: 2px;">' + formatEuro(grandTotal) + '</div>' +
          '<div style="font-size: 0.8rem; color: var(--slate-600);">' + dailySales.length + (dailySales.length === 1 ? ' giornata archiviata' : ' giornate archiviate') + '</div>';

        listBox.innerHTML = '';

        if (dailySales.length === 0) {
          listBox.innerHTML =
            '<div class="empty-state">' +
            '<strong>Nessuna chiusura salvata</strong>' +
            '<span>Usa "Salva / Chiudi Giornata" nella scheda Banco a fine giornata.</span>' +
            '</div>';
        } else {
          for (var j = 0; j < dailySales.length; j++) {
            (function (rec, idx) {
              var card = document.createElement('div');
              card.className = 'card';
              card.style.marginBottom = '10px';
              card.style.display = 'flex';
              card.style.justifyContent = 'space-between';
              card.style.alignItems = 'center';
              card.style.gap = '10px';

              var savedTime = '';
              if (rec.savedAt) {
                try {
                  var dt = new Date(rec.savedAt);
                  savedTime = ' • salvata alle ' + String(dt.getHours()).padStart(2, '0') + ':' + String(dt.getMinutes()).padStart(2, '0');
                } catch (e) {}
              }

              card.innerHTML =
                '<div>' +
                  '<strong style="font-size: 1.05rem; color: var(--slate-900);">' + formatDateIT(rec.date) + '</strong>' +
                  '<div style="font-size: 0.8rem; color: var(--slate-600);">' + rec.ordersCount + (rec.ordersCount === 1 ? ' ordine' : ' ordini') + savedTime + '</div>' +
                '</div>' +
                '<div style="display: flex; align-items: center; gap: 10px;">' +
                  '<strong style="font-size: 1.15rem; color: var(--green-700);">' + formatEuro(rec.totalEuro) + '</strong>' +
                '</div>';

              var delBtn = document.createElement('button');
              delBtn.type = 'button';
              delBtn.className = 'btn btn-danger-soft btn-sm';
              delBtn.textContent = 'Elimina';
              delBtn.addEventListener('click', function () {
                openConfirmDialog(
                  'Elimina chiusura giornaliera',
                  'Vuoi eliminare dal registro storico la chiusura del ' + formatDateIT(rec.date) + ' (' + formatEuro(rec.totalEuro) + ')?',
                  [
                    {
                      label: 'Elimina Chiusura',
                      className: 'btn-danger',
                      onClick: function () {
                        dailySales.splice(idx, 1);
                        saveData();
                        renderDailyCashSummary();
                        openSalesHistoryModal();
                        showToast('Chiusura giornaliera rimossa');
                      }
                    },
                    { label: 'Annulla', className: 'btn-secondary' }
                  ]
                );
              });

              card.lastElementChild.appendChild(delBtn);
              listBox.appendChild(card);
            })(dailySales[j], j);
          }
        }

        document.getElementById('modal-sales-history').classList.add('open');
      }

      function renderBancoView() {
        renderDailyCashSummary();
        renderBancoOrders();
      }

      function renderBancoOrders() {
        var container = document.getElementById('banco-orders-list');
        if (!container) return;

        var selectedDate = document.getElementById('banco-date-input').value || getLocalDateStr(0);

        var filtered = orders.filter(function (o) {
          if (o.datePrep !== selectedDate) return false;
          if (currentBancoFilter === 'pending') return o.status === 'pending';
          if (currentBancoFilter === 'completed') return o.status === 'completed';
          if (currentBancoFilter === 'cancelled') return o.status === 'cancelled';
          return true;
        });

        if (filtered.length === 0) {
          container.innerHTML =
            '<div class="empty-state">' +
            '<strong>Nessun ordine per il ' + formatDateIT(selectedDate) + ' in questo filtro</strong>' +
            '<span>Cambia data o filtro stato, oppure inserisci un nuovo ordine.</span>' +
            '</div>';
          return;
        }

        container.innerHTML = '';

        for (var i = 0; i < filtered.length; i++) {
          (function (order) {
            var client = getClientById(order.clientId);
            var isPending = order.status === 'pending';
            var isCancelled = order.status === 'cancelled';

            var checkedCount = 0;
            for (var k = 0; k < order.items.length; k++) {
              if (order.items[k].checked) checkedCount++;
            }

            var statusLabel = isPending
              ? 'Da preparare (' + checkedCount + '/' + order.items.length + ')'
              : (isCancelled ? 'Annullato' : 'Completato • ' + formatEuro(order.totalEuro));

            var card = document.createElement('div');
            card.className = 'order-card ' + order.status;

            var combinedNotes = [];
            if (client.noteFisse) combinedNotes.push(client.noteFisse);
            if (order.generalNotes) combinedNotes.push(order.generalNotes);

            var noteHtml = combinedNotes.length > 0
              ? '<div class="order-note-banner">Note: ' + escapeHtml(combinedNotes.join(' • ')) + '</div>'
              : '';

            var chipsHtml = '';
            var maxChips = Math.min(order.items.length, 5);
            for (var c = 0; c < maxChips; c++) {
              var it = order.items[c];
              chipsHtml += '<span class="item-chip">' + it.qty + ' ' + it.unit + ' ' + escapeHtml(it.name) + '</span>';
            }
            if (order.items.length > 5) {
              chipsHtml += '<span class="item-chip">+' + (order.items.length - 5) + ' altri</span>';
            }

            card.innerHTML =
              '<div class="order-card-top">' +
                '<div>' +
                  '<h3 class="order-client-name">' + escapeHtml(client.nome) + '</h3>' +
                  '<p class="order-meta">' +
                    order.items.length + (order.items.length === 1 ? ' articolo' : ' articoli') +
                    (client.telefono ? ' • Tel: ' + escapeHtml(client.telefono) : '') +
                  '</p>' +
                '</div>' +
                '<span class="status-badge ' + order.status + '">' + statusLabel + '</span>' +
              '</div>' +
              noteHtml +
              '<div class="order-preview-tags">' + chipsHtml + '</div>';

            var actionsDiv = document.createElement('div');
            actionsDiv.style.display = 'flex';
            actionsDiv.style.gap = '6px';
            actionsDiv.style.flexWrap = 'wrap';

            var openBtn = document.createElement('button');
            openBtn.type = 'button';
            openBtn.className = isPending ? 'btn btn-primary' : 'btn btn-secondary';
            openBtn.style.flex = '2';
            openBtn.style.minWidth = '155px';
            openBtn.innerHTML = isPending
              ? '<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.6"><path d="M15 3h6v6M9 21H3v-6M21 3l-7 7M3 21l7-7"/></svg> Prepara al Banco'
              : 'Apri Ordine';
            openBtn.addEventListener('click', function () {
              openBancoFullscreen(order.id);
            });
            actionsDiv.appendChild(openBtn);

            if (!isCancelled) {
              var cancelBtn = document.createElement('button');
              cancelBtn.type = 'button';
              cancelBtn.className = 'btn btn-soft-amber';
              cancelBtn.textContent = 'Annulla';
              cancelBtn.addEventListener('click', function () {
                confirmCancelSingleOrder(order.id);
              });
              actionsDiv.appendChild(cancelBtn);
            }

            var delBtn = document.createElement('button');
            delBtn.type = 'button';
            delBtn.className = 'btn btn-danger-soft';
            delBtn.textContent = 'Elimina';
            delBtn.addEventListener('click', function () {
              confirmDeleteSingleOrder(order.id);
            });
            actionsDiv.appendChild(delBtn);

            card.appendChild(actionsDiv);
            container.appendChild(card);
          })(filtered[i]);
        }
      }

      function confirmCancelSingleOrder(orderId) {
        var order = null;
        for (var i = 0; i < orders.length; i++) {
          if (orders[i].id === orderId) {
            order = orders[i];
            break;
          }
        }
        if (!order) return;

        openConfirmDialog(
          'Segna Ordine Annullato',
          'Vuoi contrassegnare questo ordine come Annullato? Non verrà conteggiato negli incassi né nel totale merce.',
          [
            {
              label: 'Segna Annullato',
              className: 'btn-amber',
              onClick: function () {
                order.status = 'cancelled';
                order.totalEuro = 0;
                saveData();
                if (activeBancoOrderId === orderId) {
                  closeBancoFullscreen();
                } else {
                  renderBancoView();
                }
                showToast('Ordine segnato come annullato');
              }
            },
            { label: 'Indietro', className: 'btn-secondary' }
          ]
        );
      }

      function confirmDeleteSingleOrder(orderId) {
        var order = null;
        for (var i = 0; i < orders.length; i++) {
          if (orders[i].id === orderId) {
            order = orders[i];
            break;
          }
        }
        if (!order) return;

        var client = getClientById(order.clientId);
        openConfirmDialog(
          'Elimina Ordine',
          'Sei sicuro di voler eliminare definitivamente l\'ordine di ' + client.nome + ' (' + formatDateIT(order.datePrep) + ')?',
          [
            {
              label: 'Elimina Ordine',
              className: 'btn-danger',
              onClick: function () {
                orders = orders.filter(function (o) { return o.id !== orderId; });
                saveData();
                if (activeBancoOrderId === orderId) {
                  closeBancoFullscreen();
                }
                renderBancoView();
                if (activeDetailClientId) {
                  openClientDetailModal(activeDetailClientId);
                }
                renderClientsList();
                showToast('Ordine eliminato');
              }
            },
            { label: 'Annulla', className: 'btn-secondary' }
          ]
        );
      }

      function openBancoFullscreen(orderId) {
        var order = null;
        for (var i = 0; i < orders.length; i++) {
          if (orders[i].id === orderId) {
            order = orders[i];
            break;
          }
        }
        if (!order) return;

        activeBancoOrderId = order.id;
        var client = getClientById(order.clientId);

        document.getElementById('banco-fs-client-name').textContent = client.nome;
        document.getElementById('banco-fs-client-sub').textContent =
          (client.telefono ? 'Tel: ' + client.telefono : 'Nessun telefono') +
          ' • Prep: ' + formatDateIT(order.datePrep);

        var notesBox = document.getElementById('banco-fs-notes-box');
        var allNotes = [];
        if (client.noteFisse) allNotes.push(client.noteFisse);
        if (order.generalNotes) allNotes.push(order.generalNotes);
        if (allNotes.length > 0) {
          notesBox.textContent = 'Note: ' + allNotes.join(' | ');
          notesBox.style.display = 'block';
        } else {
          notesBox.style.display = 'none';
        }

        var statusLbl = document.getElementById('banco-fs-status-label');
        if (order.status === 'cancelled') {
          statusLbl.textContent = 'Ordine Annullato';
          statusLbl.style.color = '#fca5a5';
        } else if (order.status === 'completed') {
          statusLbl.textContent = 'Ordine Completato';
          statusLbl.style.color = '#86efac';
        } else {
          statusLbl.textContent = 'Preparazione al Banco';
          statusLbl.style.color = 'var(--amber-500)';
        }

        var euroInput = document.getElementById('banco-fs-euro-input');
        euroInput.value = order.totalEuro > 0 ? order.totalEuro.toFixed(2) : '';

        renderBancoFullscreenItems(order);

        document.getElementById('banco-fullscreen').classList.add('open');
        enableWakeLock();
      }

      function renderBancoFullscreenItems(order) {
        var list = document.getElementById('banco-fs-items-list');
        if (!list) return;
        list.innerHTML = '';

        var checkedCount = 0;
        for (var i = 0; i < order.items.length; i++) {
          if (order.items[i].checked) checkedCount++;
        }

        var total = order.items.length;
        document.getElementById('banco-fs-counter').textContent = checkedCount + ' / ' + total;
        var pct = total > 0 ? Math.round((checkedCount / total) * 100) : 0;
        document.getElementById('banco-fs-progress-bar').style.width = pct + '%';

        for (var j = 0; j < order.items.length; j++) {
          (function (idx) {
            var item = order.items[idx];
            var btn = document.createElement('button');
            btn.type = 'button';
            btn.className = 'banco-item-btn' + (item.checked ? ' checked' : '');

            var checkSvg = item.checked
              ? '<svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3.5"><path d="M20 6L9 17l-5-5"/></svg>'
              : '';

            var noteHtml = item.note
              ? '<div class="banco-item-note">Nota: ' + escapeHtml(item.note) + '</div>'
              : '';

            btn.innerHTML =
              '<div class="banco-check-box">' + checkSvg + '</div>' +
              '<div style="flex: 1;">' +
                '<div class="banco-unit-pill">' + item.qty + ' ' + escapeHtml(item.unit) + '</div>' +
                '<div class="banco-item-name">' + escapeHtml(item.name) + '</div>' +
                noteHtml +
              '</div>';

            btn.addEventListener('click', function () {
              item.checked = !item.checked;
              triggerHaptic();
              saveData();
              renderBancoFullscreenItems(order);
            });

            list.appendChild(btn);
          })(j);
        }
      }

      function closeBancoFullscreen() {
        document.getElementById('banco-fullscreen').classList.remove('open');
        activeBancoOrderId = null;
        disableWakeLock();
        renderBancoView();
      }

      function completeCurrentBancoOrder() {
        if (!activeBancoOrderId) return;
        var order = null;
        for (var i = 0; i < orders.length; i++) {
          if (orders[i].id === activeBancoOrderId) {
            order = orders[i];
            break;
          }
        }
        if (!order) return;

        var euroVal = parseFloat(document.getElementById('banco-fs-euro-input').value);
        if (isNaN(euroVal) || euroVal <= 0) {
          showToast('Inserisci l\'importo Totale Scontrino (€) prima di completare!');
          document.getElementById('banco-fs-euro-input').focus();
          return;
        }

        order.totalEuro = Math.round(euroVal * 100) / 100;
        order.status = 'completed';
        for (var k = 0; k < order.items.length; k++) {
          order.items[k].checked = true;
        }

        saveData();
        triggerHaptic();
        showToast('Ordine completato: ' + formatEuro(order.totalEuro));
        closeBancoFullscreen();
      }

      async function enableWakeLock() {
        var lbl = document.getElementById('wakelock-status-text');
        try {
          if ('wakeLock' in navigator) {
            wakeLockSentinel = await navigator.wakeLock.request('screen');
            if (lbl) lbl.textContent = 'Schermo Acceso: ON';
            wakeLockSentinel.addEventListener('release', function () {
              if (lbl) lbl.textContent = 'Schermo Acceso: OFF';
            });
          } else {
            if (lbl) lbl.textContent = 'Schermo Acceso: ON (Visivo)';
          }
        } catch (err) {
          if (lbl) lbl.textContent = 'Schermo Acceso: ON (Visivo)';
        }
      }

      function disableWakeLock() {
        var lbl = document.getElementById('wakelock-status-text');
        try {
          if (wakeLockSentinel) {
            wakeLockSentinel.release();
            wakeLockSentinel = null;
          }
        } catch (e) {}
        if (lbl) lbl.textContent = 'Schermo Acceso: OFF';
      }

      // =========================================================================
      // TAB 3: TOTALE MERCE / MAGAZZINO (AGGREGATO PER DATA)
      // =========================================================================
      var currentAggregateEntries = [];

      function renderAggregateTotals() {
        var container = document.getElementById('totale-aggregate-list');
        if (!container) return;

        var targetDate = document.getElementById('totale-date-input').value || getLocalDateStr(0);

        var map = {};
        var matchingOrdersCount = 0;

        // Aggrega tutti gli ordini NON annullati della data selezionata
        for (var i = 0; i < orders.length; i++) {
          var o = orders[i];
          if (o.datePrep !== targetDate) continue;
          if (o.status === 'cancelled') continue;

          matchingOrdersCount++;
          var client = getClientById(o.clientId);

          for (var j = 0; j < o.items.length; j++) {
            var it = o.items[j];
            var normName = it.name.trim().toLowerCase();
            var key = normName + '__' + it.unit;

            if (!map[key]) {
              map[key] = {
                key: key,
                displayName: it.name.trim(),
                unit: it.unit,
                totalQty: 0,
                ordersCount: 0,
                notes: []
              };
            }
            map[key].totalQty += Number(it.qty) || 0;
            map[key].ordersCount += 1;
            if (it.note && it.note.trim()) {
              map[key].notes.push(client.nome + ' (' + it.qty + ' ' + it.unit + '): ' + it.note.trim());
            }
          }
        }

        var keys = Object.keys(map);
        currentAggregateEntries = [];

        if (keys.length === 0) {
          container.innerHTML =
            '<div class="empty-state">' +
            '<strong>Nessun articolo attivo per il ' + formatDateIT(targetDate) + '</strong>' +
            '<span>Seleziona un\'altra data oppure inserisci nuovi ordini.</span>' +
            '</div>';
          return;
        }

        keys.sort(function (a, b) {
          return map[a].displayName.localeCompare(map[b].displayName);
        });

        for (var s = 0; s < keys.length; s++) {
          currentAggregateEntries.push(map[keys[s]]);
        }

        container.innerHTML =
          '<p style="font-size: 0.82rem; font-weight: 700; color: var(--slate-600); margin: 0 0 10px 4px;">' +
          'Riepilogo su ' + matchingOrdersCount + (matchingOrdersCount === 1 ? ' ordine attivo' : ' ordini attivi') +
          ' • Tocca una riga per spuntarla:</p>';

        for (var k = 0; k < currentAggregateEntries.length; k++) {
          (function (entry) {
            var isChecked = !!checkedAggregateKeys[targetDate + '_' + entry.key];
            var row = document.createElement('div');
            row.className = 'agg-row' + (isChecked ? ' checked' : '');

            var formattedQty = Math.round(entry.totalQty * 100) / 100;
            var notesHtml = entry.notes.length > 0
              ? '<div style="font-size: 0.78rem; font-weight: 700; color: var(--amber-800); margin-top: 3px;">Note: ' + escapeHtml(entry.notes.join(' | ')) + '</div>'
              : '';

            row.innerHTML =
              '<div class="big-checkbox">' +
                (isChecked ? '<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3.5"><path d="M20 6L9 17l-5-5"/></svg>' : '') +
              '</div>' +
              '<div style="flex: 1;">' +
                '<div class="agg-name" style="font-weight: 800; font-size: 1.05rem;">' + escapeHtml(entry.displayName) + '</div>' +
                '<div style="font-size: 0.76rem; color: var(--slate-500);">In ' + entry.ordersCount + (entry.ordersCount === 1 ? ' ordine' : ' ordini') + '</div>' +
                notesHtml +
              '</div>' +
              '<div class="agg-qty-badge">' + formattedQty + ' ' + escapeHtml(entry.unit) + '</div>';

            row.addEventListener('click', function () {
              var fullKey = targetDate + '_' + entry.key;
              checkedAggregateKeys[fullKey] = !checkedAggregateKeys[fullKey];
              triggerHaptic();
         
