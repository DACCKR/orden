<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <meta name="theme-color" content="#8C4A1F" />
  <meta name="color-scheme" content="light dark" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="default" />
  <meta name="apple-mobile-web-app-title" content="Cuentas Café" />
  <meta name="description" content="Control de Cuentas - Cafetería: agenda de fiados, historial de pagos en Bolivianos (Bs) y alertas diarias con sonido." />
  <title>Control de Cuentas - Cafetería</title>

  <style>
    /* ==========================================================================
       1. TOKENS DE DISEÑO APPLE HIG (MODO CLARO Y OSCURO AUTOMÁTICO)
       ========================================================================== */
    :root {
      --bg-grouped: #F2F2F7;
      --bg-card: #FFFFFF;
      --bg-elevated: #FFFFFF;
      --bg-input: rgba(118, 118, 128, 0.12);
      --bg-bar: rgba(249, 249, 251, 0.84);
      --bg-bar-solid: #F9F9FB;
      --text-primary: #1C1C1E;
      --text-secondary: #5C5C60;
      --text-tertiary: #8E8E93;
      --separator: rgba(60, 60, 67, 0.14);
      --accent: #8C4A1F;
      --accent-soft: rgba(140, 74, 31, 0.12);
      --accent-contrast: #FFFFFF;

      --green: #1B7F37;
      --green-soft: rgba(27, 127, 55, 0.12);
      --amber: #A84B00;
      --amber-soft: rgba(168, 75, 0, 0.13);
      --red: #C62828;
      --red-soft: rgba(198, 40, 40, 0.12);
      --wa-bg: #128C7E;
      --wa-text: #FFFFFF;

      --shadow-sm: 0 1px 3px rgba(0, 0, 0, 0.05);
      --shadow-md: 0 8px 28px rgba(0, 0, 0, 0.12);
      --shadow-banner: 0 12px 32px rgba(0, 0, 0, 0.22);

      --radius-sm: 10px;
      --radius-md: 14px;
      --radius-lg: 18px;
      --radius-sheet: 22px;

      --safe-top: env(safe-area-inset-top, 0px);
      --safe-bottom: env(safe-area-inset-bottom, 0px);
      --tab-height: 62px;
      --font-sans: -apple-system, BlinkMacSystemFont, "SF Pro Text", "SF Pro Display", "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    }

    @media (prefers-color-scheme: dark) {
      :root {
        --bg-grouped: #000000;
        --bg-card: #1C1C1E;
        --bg-elevated: #2C2C2E;
        --bg-input: rgba(118, 118, 128, 0.26);
        --bg-bar: rgba(28, 28, 30, 0.84);
        --bg-bar-solid: #1C1C1E;
        --text-primary: #FFFFFF;
        --text-secondary: #AEAEB2;
        --text-tertiary: #8E8E93;
        --separator: rgba(255, 255, 255, 0.14);
        --accent: #E5955B;
        --accent-soft: rgba(229, 149, 91, 0.18);
        --accent-contrast: #1C1C1E;

        --green: #30D158;
        --green-soft: rgba(48, 209, 88, 0.16);
        --amber: #FF9F0A;
        --amber-soft: rgba(255, 159, 10, 0.18);
        --red: #FF453A;
        --red-soft: rgba(255, 69, 58, 0.18);
        --wa-bg: #1FA855;
        --wa-text: #FFFFFF;

        --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.35);
        --shadow-md: 0 12px 34px rgba(0, 0, 0, 0.55);
        --shadow-banner: 0 14px 38px rgba(0, 0, 0, 0.65);
      }
    }

    /* ==========================================================================
       2. RESET Y BASE TIPOGRÁFICA
       ========================================================================== */
    *, *::before, *::after {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      margin: 0;
      padding: 0;
      font-family: var(--font-sans);
      font-size: 17px;
      line-height: 1.4;
      background-color: var(--bg-grouped);
      color: var(--text-primary);
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
      overscroll-behavior-y: none;
    }

    body {
      min-height: 100dvh;
      display: flex;
      flex-direction: column;
    }

    .tabular {
      font-variant-numeric: tabular-nums;
    }

    button, input, textarea, select {
      font-family: inherit;
      font-size: inherit;
      color: inherit;
    }

    button {
      cursor: pointer;
      border: none;
      background: none;
      padding: 0;
      min-height: 44px;
      touch-action: manipulation;
    }

    button:focus-visible, input:focus-visible, select:focus-visible, textarea:focus-visible {
      outline: 2px solid var(--accent);
      outline-offset: 2px;
    }

    /* ==========================================================================
       3. BARRA SUPERIOR Y BARRA DE PESTAÑAS INFERIOR (GLASS TRANSLÚCIDO)
       ========================================================================== */
    .app-header {
      position: sticky;
      top: 0;
      z-index: 40;
      padding: calc(10px + var(--safe-top)) 16px 10px;
      background-color: var(--bg-bar);
      -webkit-backdrop-filter: blur(20px) saturate(180%);
      backdrop-filter: blur(20px) saturate(180%);
      border-bottom: 0.5px solid var(--separator);
    }

    .header-inner {
      max-width: 680px;
      margin: 0 auto;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .header-title-wrap {
      display: flex;
      flex-direction: column;
      min-width: 0;
    }

    .header-kicker {
      font-size: 12px;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: var(--accent);
    }

    .header-title {
      margin: 0;
      font-size: 28px;
      font-weight: 700;
      letter-spacing: -0.02em;
      line-height: 1.15;
      color: var(--text-primary);
    }

    .tab-bar {
      position: fixed;
      left: 0;
      right: 0;
      bottom: 0;
      z-index: 50;
      background-color: var(--bg-bar);
      -webkit-backdrop-filter: blur(20px) saturate(180%);
      backdrop-filter: blur(20px) saturate(180%);
      border-top: 0.5px solid var(--separator);
      padding-bottom: var(--safe-bottom);
    }

    @media (prefers-reduced-transparency: reduce) {
      .app-header, .tab-bar {
        background-color: var(--bg-bar-solid);
        -webkit-backdrop-filter: none;
        backdrop-filter: none;
      }
    }

    .tab-bar-inner {
      max-width: 680px;
      margin: 0 auto;
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      height: var(--tab-height);
    }

    .tab-btn {
      position: relative;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 3px;
      color: var(--text-secondary);
      font-size: 11px;
      font-weight: 600;
      min-height: 44px;
      transition: color 0.15s ease, transform 0.12s ease;
    }

    .tab-btn:active {
      transform: scale(0.95);
    }

    .tab-btn.active {
      color: var(--accent);
    }

    .tab-icon-wrap {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
      width: 28px;
      height: 26px;
    }

    .tab-badge {
      position: absolute;
      top: -4px;
      right: -10px;
      min-width: 18px;
      height: 18px;
      padding: 0 5px;
      border-radius: 999px;
      background-color: var(--red);
      color: #FFFFFF;
      font-size: 11px;
      font-weight: 700;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      line-height: 1;
    }

    /* ==========================================================================
       4. CONTENEDOR PRINCIPAL Y TARJETAS ESTILO iOS
       ========================================================================== */
    .app-main {
      flex: 1;
      width: 100%;
      max-width: 680px;
      margin: 0 auto;
      padding: 14px 16px calc(var(--tab-height) + var(--safe-bottom) + 96px);
    }

    .view {
      display: none;
    }

    .view.active {
      display: block;
    }

    .card {
      background-color: var(--bg-card);
      border-radius: var(--radius-lg);
      padding: 16px;
      box-shadow: var(--shadow-sm);
      border: 0.5px solid var(--separator);
    }

    .card + .card {
      margin-top: 12px;
    }

    .section-label {
      font-size: 13px;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.03em;
      color: var(--text-secondary);
      margin: 18px 4px 8px;
    }

    /* ==========================================================================
       5. BOTONES, INSIGNIAS, INPUTS Y CHIPS
       ========================================================================== */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      min-height: 46px;
      padding: 0 16px;
      border-radius: var(--radius-md);
      font-size: 15px;
      font-weight: 600;
      transition: transform 0.12s ease, opacity 0.15s ease;
      text-decoration: none;
    }

    .btn:active {
      transform: scale(0.98);
      opacity: 0.88;
    }

    .btn-primary {
      background-color: var(--accent);
      color: var(--accent-contrast);
    }

    .btn-secondary {
      background-color: var(--bg-input);
      color: var(--text-primary);
    }

    .btn-green {
      background-color: var(--green);
      color: #FFFFFF;
    }

    .btn-wa {
      background-color: var(--wa-bg);
      color: var(--wa-text);
    }

    .btn-danger {
      background-color: var(--red-soft);
      color: var(--red);
    }

    .btn-sm {
      min-height: 44px;
      padding: 0 12px;
      font-size: 14px;
      border-radius: 12px;
    }

    .btn-block {
      width: 100%;
    }

    .input-field {
      width: 100%;
      min-height: 44px;
      padding: 10px 14px;
      border-radius: 12px;
      border: 1px solid transparent;
      background-color: var(--bg-input);
      color: var(--text-primary);
      font-size: 16px;
    }

    .input-field:focus {
      outline: none;
      border-color: var(--accent);
      background-color: var(--bg-card);
    }

    .search-wrap {
      position: relative;
      margin-bottom: 12px;
    }

    .search-wrap svg {
      position: absolute;
      left: 12px;
      top: 50%;
      transform: translateY(-50%);
      color: var(--text-secondary);
      pointer-events: none;
    }

    .search-wrap .input-field {
      padding-left: 40px;
    }

    .badge {
      display: inline-flex;
      align-items: center;
      gap: 5px;
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 700;
      line-height: 1.2;
      white-space: nowrap;
    }

    .badge-hoy {
      background-color: var(--green-soft);
      color: var(--green);
    }

    .badge-ayer {
      background-color: var(--amber-soft);
      color: var(--amber);
    }

    .badge-dias {
      background-color: var(--red-soft);
      color: var(--red);
    }

    .chip-row {
      display: flex;
      flex-wrap: nowrap;
      overflow-x: auto;
      gap: 8px;
      padding: 2px 0 6px;
      scrollbar-width: none;
    }

    .chip-row::-webkit-scrollbar {
      display: none;
    }

    .chip {
      flex: 0 0 auto;
      min-height: 38px;
      padding: 6px 14px;
      border-radius: 999px;
      background-color: var(--bg-input);
      color: var(--text-primary);
      font-size: 14px;
      font-weight: 600;
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .chip.active {
      background-color: var(--accent);
      color: var(--accent-contrast);
    }

    /* ==========================================================================
       6. COMPONENTES ESPECÍFICOS DE PANTALLAS
       ========================================================================== */
    .summary-hero {
      background: linear-gradient(135deg, var(--accent) 0%, #683312 100%);
      color: #FFFFFF;
      border: none;
      margin-bottom: 12px;
    }

    @media (prefers-color-scheme: dark) {
      .summary-hero {
        background: linear-gradient(135deg, #5A2E12 0%, #3A1D0B 100%);
        border: 0.5px solid rgba(229, 149, 91, 0.35);
      }
    }

    .summary-hero-label {
      font-size: 13px;
      font-weight: 600;
      opacity: 0.88;
      text-transform: uppercase;
      letter-spacing: 0.04em;
    }

    .summary-hero-amount {
      font-size: 36px;
      font-weight: 800;
      letter-spacing: -0.02em;
      margin: 4px 0 2px;
      line-height: 1.1;
    }

    .summary-hero-sub {
      font-size: 14px;
      opacity: 0.9;
    }

    .notif-banner {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      background-color: var(--accent-soft);
      border: 1px solid var(--accent);
      border-radius: var(--radius-md);
      padding: 12px 14px;
      margin-bottom: 12px;
    }

    .notif-banner-text {
      font-size: 14px;
      color: var(--text-primary);
    }

    .notif-banner-text strong {
      display: block;
      font-size: 15px;
      margin-bottom: 2px;
    }

    .notif-pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 6px 12px;
      border-radius: 999px;
      background-color: var(--green-soft);
      color: var(--green);
      font-size: 13px;
      font-weight: 600;
      margin-bottom: 12px;
    }

    /* Tarjeta de deudor */
    .debtor-card {
      padding: 14px 16px;
      cursor: pointer;
    }

    .debtor-top {
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 10px;
    }

    .debtor-name {
      font-size: 18px;
      font-weight: 700;
      margin: 0 0 4px;
      color: var(--text-primary);
    }

    .debtor-amount {
      font-size: 21px;
      font-weight: 800;
      color: var(--text-primary);
      text-align: right;
      white-space: nowrap;
    }

    .debtor-preview {
      margin: 8px 0 12px;
      font-size: 14px;
      color: var(--text-secondary);
      display: -webkit-box;
      -webkit-line-clamp: 2;
      -webkit-box-orient: vertical;
      overflow: hidden;
    }

    .debtor-actions {
      display: grid;
      grid-template-columns: 1fr 1fr auto;
      gap: 8px;
    }

    /* Cuadrícula de productos en + Anotar */
    .product-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 10px;
      margin-top: 10px;
    }

    @media (min-width: 520px) {
      .product-grid {
        grid-template-columns: repeat(3, 1fr);
      }
    }

    .product-tile {
      background-color: var(--bg-card);
      border: 1px solid var(--separator);
      border-radius: var(--radius-md);
      padding: 12px;
      text-align: left;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      min-height: 92px;
      box-shadow: var(--shadow-sm);
      transition: transform 0.12s ease, border-color 0.15s ease;
    }

    .product-tile:active {
      transform: scale(0.97);
      border-color: var(--accent);
    }

    .product-tile-name {
      font-size: 15px;
      font-weight: 700;
      color: var(--text-primary);
      line-height: 1.25;
      margin-bottom: 6px;
    }

    .product-tile-price {
      font-size: 14px;
      font-weight: 700;
      color: var(--accent);
    }

    .product-tile-meta {
      font-size: 12px;
      color: var(--text-secondary);
      margin-top: 2px;
    }

    /* Carrito flotante en + Anotar */
    .cart-dock {
      position: fixed;
      left: 12px;
      right: 12px;
      bottom: calc(var(--tab-height) + var(--safe-bottom) + 10px);
      z-index: 45;
      max-width: 656px;
      margin: 0 auto;
      background-color: var(--bg-elevated);
      border: 1px solid var(--separator);
      border-radius: var(--radius-lg);
      box-shadow: var(--shadow-md);
      padding: 12px 14px;
    }

    .cart-items-mini {
      max-height: 150px;
      overflow-y: auto;
      margin-bottom: 10px;
      border-bottom: 0.5px solid var(--separator);
      padding-bottom: 6px;
    }

    .cart-item-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      padding: 5px 0;
      font-size: 14px;
    }

    .stepper {
      display: inline-flex;
      align-items: center;
      background-color: var(--bg-input);
      border-radius: 10px;
      overflow: hidden;
    }

    .stepper button {
      min-width: 38px;
      min-height: 38px;
      font-size: 18px;
      font-weight: 700;
      display: inline-flex;
      align-items: center;
      justify-content: center;
    }

    .stepper span {
      min-width: 28px;
      text-align: center;
      font-weight: 700;
      font-size: 15px;
    }

    /* Resumen financiero Pagados */
    .stats-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
      margin-bottom: 12px;
    }

    .stat-card {
      background-color: var(--bg-card);
      border-radius: var(--radius-md);
      padding: 14px;
      border: 0.5px solid var(--separator);
      box-shadow: var(--shadow-sm);
    }

    .stat-label {
      font-size: 12px;
      font-weight: 600;
      color: var(--text-secondary);
      text-transform: uppercase;
    }

    .stat-value {
      font-size: 22px;
      font-weight: 800;
      color: var(--green);
      margin-top: 4px;
    }

    /* Listas estilo iOS Settings */
    .ios-list {
      background-color: var(--bg-card);
      border-radius: var(--radius-lg);
      border: 0.5px solid var(--separator);
      overflow: hidden;
    }

    .ios-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding: 12px 16px;
      min-height: 52px;
      border-bottom: 0.5px solid var(--separator);
    }

    .ios-row:last-child {
      border-bottom: none;
    }

    .ios-row-title {
      font-size: 16px;
      font-weight: 600;
      color: var(--text-primary);
    }

    .ios-row-sub {
      font-size: 13px;
      color: var(--text-secondary);
      margin-top: 2px;
    }

    /* Switch estilo iOS */
    .ios-switch {
      position: relative;
      width: 51px;
      height: 31px;
      flex-shrink: 0;
    }

    .ios-switch input {
      opacity: 0;
      width: 0;
      height: 0;
    }

    .ios-slider {
      position: absolute;
      inset: 0;
      background-color: var(--bg-input);
      border-radius: 999px;
      transition: background-color 0.2s ease;
      cursor: pointer;
    }

    .ios-slider::before {
      content: "";
      position: absolute;
      width: 27px;
      height: 27px;
      left: 2px;
      top: 2px;
      background-color: #FFFFFF;
      border-radius: 50%;
      box-shadow: 0 2px 5px rgba(0, 0, 0, 0.2);
      transition: transform 0.2s ease;
    }

    .ios-switch input:checked + .ios-slider {
      background-color: var(--green);
    }

    .ios-switch input:checked + .ios-slider::before {
      transform: translateX(20px);
    }

    /* ==========================================================================
       7. HOJAS MODALES INFERIORES (BOTTOM SHEETS), TOAST Y BANNER HEADS-UP
       ========================================================================== */
    .sheet-backdrop {
      position: fixed;
      inset: 0;
      z-index: 80;
      background-color: rgba(0, 0, 0, 0.48);
      display: none;
      align-items: flex-end;
      justify-content: center;
    }

    .sheet-backdrop.open {
      display: flex;
    }

    .sheet-panel {
      width: 100%;
      max-width: 680px;
      max-height: 90dvh;
      background-color: var(--bg-elevated);
      border-radius: var(--radius-sheet) var(--radius-sheet) 0 0;
      padding: 10px 16px calc(20px + var(--safe-bottom));
      overflow-y: auto;
      box-shadow: var(--shadow-md);
      animation: sheetUp 0.22s ease-out;
    }

    @keyframes sheetUp {
      from { transform: translateY(24px); opacity: 0.6; }
      to { transform: translateY(0); opacity: 1; }
    }

    .sheet-grabber {
      width: 40px;
      height: 5px;
      border-radius: 999px;
      background-color: var(--separator);
      margin: 0 auto 12px;
    }

    .sheet-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 14px;
    }

    .sheet-title {
      margin: 0;
      font-size: 20px;
      font-weight: 700;
    }

    .sheet-close {
      min-width: 44px;
      min-height: 44px;
      border-radius: 999px;
      background-color: var(--bg-input);
      color: var(--text-primary);
      font-size: 15px;
      font-weight: 600;
      padding: 0 14px;
    }

    /* Segmented control iOS */
    .segmented {
      display: grid;
      grid-template-columns: 1fr 1fr;
      background-color: var(--bg-input);
      padding: 3px;
      border-radius: 12px;
      margin-bottom: 14px;
    }

    .segmented button {
      min-height: 40px;
      border-radius: 9px;
      font-size: 14px;
      font-weight: 600;
      color: var(--text-secondary);
    }

    .segmented button.active {
      background-color: var(--bg-card);
      color: var(--text-primary);
      box-shadow: var(--shadow-sm);
    }

    /* Checkboxes táctiles 44px para cobro por partes */
    .check-row {
      display: flex;
      align-items: center;
      gap: 12px;
      padding: 10px 12px;
      min-height: 52px;
      border-radius: 12px;
      border: 1px solid var(--separator);
      margin-bottom: 8px;
      cursor: pointer;
    }

    .check-row input[type="checkbox"] {
      width: 24px;
      height: 24px;
      accent-color: var(--accent);
      flex-shrink: 0;
    }

    /* Notificación flotante Heads-Up estilo iOS */
    .heads-up {
      position: fixed;
      top: calc(10px + var(--safe-top));
      left: 12px;
      right: 12px;
      max-width: 540px;
      margin: 0 auto;
      z-index: 100;
      background-color: var(--bg-elevated);
      border: 1px solid var(--separator);
      border-radius: 18px;
      padding: 12px 14px;
      box-shadow: var(--shadow-banner);
      display: none;
      align-items: center;
      gap: 12px;
      animation: dropIn 0.25s ease-out;
    }

    .heads-up.show {
      display: flex;
    }

    @keyframes dropIn {
      from { transform: translateY(-20px); opacity: 0; }
      to { transform: translateY(0); opacity: 1; }
    }

    .heads-up-icon {
      width: 40px;
      height: 40px;
      border-radius: 12px;
      background-color: var(--accent);
      color: var(--accent-contrast);
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    /* Toast con Deshacer */
    .toast {
      position: fixed;
      left: 16px;
      right: 16px;
      bottom: calc(var(--tab-height) + var(--safe-bottom) + 14px);
      max-width: 520px;
      margin: 0 auto;
      z-index: 95;
      background-color: #1C1C1E;
      color: #FFFFFF;
      border-radius: 14px;
      padding: 12px 16px;
      display: none;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      box-shadow: var(--shadow-md);
      font-size: 15px;
    }

    @media (prefers-color-scheme: dark) {
      .toast {
        background-color: #2C2C2E;
        border: 0.5px solid var(--separator);
      }
    }

    .toast.show {
      display: flex;
    }

    .toast-undo {
      color: #E5955B;
      font-weight: 700;
      min-height: 36px;
      padding: 0 8px;
    }

    .empty-state {
      text-align: center;
      padding: 36px 20px;
      color: var(--text-secondary);
    }

    .empty-state h3 {
      margin: 12px 0 6px;
      font-size: 19px;
      color: var(--text-primary);
    }

    .empty-state p {
      margin: 0 0 18px;
      font-size: 15px;
    }

    details.guide-box {
      background-color: var(--bg-card);
      border-radius: var(--radius-lg);
      border: 0.5px solid var(--separator);
      padding: 14px 16px;
    }

    details.guide-box summary {
      font-weight: 700;
      font-size: 16px;
      cursor: pointer;
      list-style: none;
      display: flex;
      align-items: center;
      justify-content: space-between;
      min-height: 36px;
    }

    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after {
        animation-duration: 0.01ms !important;
        transition-duration: 0.01ms !important;
      }
    }
  </style>
</head>
<body>
  <!-- Notificación Flotante Heads-Up en pantalla -->
  <div id="headsUpBanner" class="heads-up" role="alert" aria-live="assertive">
    <div class="heads-up-icon" aria-hidden="true">
      <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M18 8A6 6 0 0 0 6 8c0 7-3 9-3 9h18s-3-2-3-9"/><path d="M13.73 21a2 2 0 0 1-3.46 0"/></svg>
    </div>
    <div style="flex:1; min-width:0;">
      <div id="headsUpTitle" style="font-weight:700; font-size:15px;">Recordatorio de cobro</div>
      <div id="headsUpBody" style="font-size:14px; color:var(--text-secondary);"></div>
    </div>
    <button id="headsUpAction" class="btn btn-primary btn-sm" type="button">Ver</button>
    <button id="headsUpClose" class="sheet-close" style="min-width:36px; min-height:36px; padding:0;" aria-label="Cerrar aviso" type="button">✕</button>
  </div>

  <!-- Barra superior fija con efecto glass -->
  <header class="app-header">
    <div class="header-inner">
      <div class="header-title-wrap">
        <span class="header-kicker">Control de Cuentas · Cafetería</span>
        <h1 id="headerTitle" class="header-title">Pendientes</h1>
      </div>
      <div id="headerRight"></div>
    </div>
  </header>

  <!-- Contenido principal -->
  <main class="app-main">
    <!-- ==================== VISTA 1: PENDIENTES ==================== -->
    <section id="view-pendientes" class="view active" aria-label="Clientes pendientes de pago">
      <div class="card summary-hero">
        <div class="summary-hero-label">Total por cobrar</div>
        <div id="totalPorCobrar" class="summary-hero-amount tabular">0.00 Bs</div>
        <div id="totalClientesSub" class="summary-hero-sub">0 clientes pendientes</div>
      </div>

      <div id="notifStatusArea"></div>

      <div class="search-wrap">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"><circle cx="11" cy="11" r="8"/><path d="m21 21-4.3-4.3"/></svg>
        <input id="searchPending" class="input-field" type="search" placeholder="Buscar cliente por nombre..." autocomplete="off" />
      </div>

      <div id="pendingList"></div>
    </section>

    <!-- ==================== VISTA 2: + ANOTAR ==================== -->
    <section id="view-anotar" class="view" aria-label="Anotar consumo">
      <div class="card">
        <label for="clientNameInput" style="display:block; font-size:14px; font-weight:700; margin-bottom:6px;">Cliente</label>
        <input id="clientNameInput" class="input-field" type="text" placeholder="Ej. María López" autocomplete="off" />
        <div id="existingClientsChips" class="chip-row" style="margin-top:8px;"></div>

        <label for="clientPhoneInput" style="display:block; font-size:13px; font-weight:600; color:var(--text-secondary); margin:10px 0 4px;">WhatsApp opcional (Bolivia +591)</label>
        <input id="clientPhoneInput" class="input-field" type="tel" placeholder="Ej. 70012345" autocomplete="off" />
      </div>

      <div class="section-label">Toca para agregar productos</div>
      <div id="productGrid" class="product-grid"></div>
    </section>

    <!-- Carrito flotante solo visible en + Anotar cuando hay ítems -->
    <div id="cartDock" class="cart-dock" style="display:none;">
      <div id="cartItemsMini" class="cart-items-mini"></div>
      <button id="saveOrderBtn" class="btn btn-primary btn-block tabular" type="button">
        Guardar en cuenta (0.00 Bs)
      </button>
    </div>

    <!-- ==================== VISTA 3: PAGADOS ==================== -->
    <section id="view-pagados" class="view" aria-label="Historial de pagos realizados">
      <div class="stats-grid">
        <div class="stat-card">
          <div class="stat-label">Cobrado hoy</div>
          <div id="statToday" class="stat-value tabular">0.00 Bs</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">Cobrado este mes</div>
          <div id="statMonth" class="stat-value tabular">0.00 Bs</div>
        </div>
      </div>

      <div class="chip-row" id="paidFilterChips" style="margin-bottom:8px;">
        <button class="chip active" data-filter="all" type="button">Todos</button>
        <button class="chip" data-filter="today" type="button">Hoy</button>
        <button class="chip" data-filter="week" type="button">Esta semana</button>
        <button class="chip" data-filter="month" type="button">Este mes</button>
      </div>

      <div style="display:grid; grid-template-columns:1fr auto; gap:8px; margin-bottom:12px;">
        <input id="searchPaid" class="input-field" type="search" placeholder="Buscar cliente..." autocomplete="off" />
        <input id="filterPaidDate" class="input-field" type="date" aria-label="Filtrar por fecha exacta" style="width:auto;" />
      </div>

      <div id="paidList"></div>
    </section>

    <!-- ==================== VISTA 4: AJUSTES ==================== -->
    <section id="view-ajustes" class="view" aria-label="Ajustes y respaldo">
      <div class="section-label" style="margin-top:4px;">Notificaciones y sonido</div>
      <div class="ios-list">
        <div class="ios-row">
          <div>
            <div class="ios-row-title">Alertas diarias con sonido</div>
            <div id="permStatusText" class="ios-row-sub">Estado: Sin activar</div>
          </div>
          <label class="ios-switch" aria-label="Activar alertas diarias">
            <input id="toggleNotif" type="checkbox" />
            <span class="ios-slider"></span>
          </label>
        </div>
        <div class="ios-row">
          <div>
            <div class="ios-row-title">Hora de recordatorio diario</div>
            <div class="ios-row-sub">Para deudas de 2 o más días</div>
          </div>
          <input id="alertTimeInput" class="input-field" type="time" value="09:00" style="width:auto; min-height:40px; padding:6px 10px;" />
        </div>
        <div class="ios-row">
          <div>
            <div class="ios-row-title">Tono de alerta</div>
            <div class="ios-row-sub">Campana Web Audio offline</div>
          </div>
          <select id="alertToneSelect" class="input-field" style="width:auto; min-height:40px; padding:6px 10px;">
            <option value="bell">Campana clara</option>
            <option value="chime">Timbre doble</option>
            <option value="urgent">Alerta fuerte</option>
          </select>
        </div>
        <div class="ios-row" style="display:block;">
          <button id="testNotifBtn" class="btn btn-primary btn-block" type="button">
            Probar notificación con sonido
          </button>
        </div>
      </div>

      <div class="section-label">Catálogo de productos</div>
      <div class="ios-list">
        <div class="ios-row">
          <div>
            <div class="ios-row-title">Editar catálogo y precios</div>
            <div id="catalogCountSub" class="ios-row-sub">13 productos cargados</div>
          </div>
          <button id="openCatalogEditorBtn" class="btn btn-secondary btn-sm" type="button">Editar</button>
        </div>
      </div>

      <div class="section-label">Copia de seguridad (Offline)</div>
      <div class="ios-list">
        <div class="ios-row">
          <div>
            <div class="ios-row-title">Exportar respaldo (.json)</div>
            <div class="ios-row-sub">Guarda clientes, deudas, pagos y catálogo</div>
          </div>
          <button id="exportBackupBtn" class="btn btn-secondary btn-sm" type="button">Exportar</button>
        </div>
        <div class="ios-row">
          <div>
            <div class="ios-row-title">Importar respaldo (.json)</div>
            <div class="ios-row-sub">Restaura tus datos desde un archivo</div>
          </div>
          <button id="importBackupBtn" class="btn btn-secondary btn-sm" type="button">Importar</button>
          <input id="importFileInput" type="file" accept="application/json,.json" style="display:none;" />
        </div>
        <div class="ios-row">
          <div>
            <div class="ios-row-title">Datos de prueba</div>
            <div class="ios-row-sub">Crea cuentas de Hoy, Ayer y Hace 3 días</div>
          </div>
          <button id="loadSamplesBtn" class="btn btn-secondary btn-sm" type="button">Cargar</button>
        </div>
        <div class="ios-row">
          <div>
            <div class="ios-row-title" style="color:var(--red);">Borrar todos los datos</div>
            <div class="ios-row-sub">Elimina cuentas e historial del teléfono</div>
          </div>
          <button id="clearAllBtn" class="btn btn-danger btn-sm" type="button">Borrar</button>
        </div>
      </div>

      <div class="section-label">Instalar como App (PWA / APK Capacitor)</div>
      <details class="guide-box">
        <summary>
          <span>Guía rápida Android, iPhone y Capacitor</span>
          <span style="color:var(--accent); font-size:14px;">Ver</span>
        </summary>
        <div style="margin-top:10px; font-size:14px; color:var(--text-secondary); line-height:1.5;">
          <p style="margin:0 0 8px;"><strong style="color:var(--text-primary);">Android (Chrome):</strong> Abre el menú (⋮) y toca <em>"Instalar aplicación"</em> o <em>"Agregar a pantalla principal"</em>.</p>
          <p style="margin:0 0 8px;"><strong style="color:var(--text-primary);">iPhone (Safari):</strong> Toca el botón Compartir y elige <em>"Agregar a inicio"</em> (iOS 16.4+ soporta notificaciones en apps instaladas).</p>
          <p style="margin:0 0 12px;"><strong style="color:var(--text-primary);">Compilar en APK (Capacitor):</strong> Coloca este archivo como <code>www/index.html</code>, instala <code>@capacitor/local-notifications</code> y ejecuta <code>npx cap sync android</code>. La app detecta automáticamente el plugin nativo y crea el canal de alta prioridad.</p>
          <div style="display:flex; gap:8px; flex-wrap:wrap;">
            <button id="downloadSwBtn" class="btn btn-secondary btn-sm" type="button">Descargar sw.js</button>
            <button id="downloadManifestBtn" class="btn btn-secondary btn-sm" type="button">Descargar manifest.json</button>
          </div>
        </div>
      </details>
    </section>
  </main>

  <!-- Barra de navegación inferior fija (4 secciones) -->
  <nav class="tab-bar" aria-label="Navegación principal">
    <div class="tab-bar-inner">
      <button class="tab-btn active" data-tab="pendientes" type="button">
        <span class="tab-icon-wrap">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M22 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></svg>
          <span id="pendingBadge" class="tab-badge" style="display:none;">0</span>
        </span>
        <span>Pendientes</span>
      </button>

      <button class="tab-btn" data-tab="anotar" type="button">
        <span class="tab-icon-wrap">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><path d="M12 8v8"/><path d="M8 12h8"/></svg>
        </span>
        <span>+ Anotar</span>
      </button>

      <button class="tab-btn" data-tab="pagados" type="button">
        <span class="tab-icon-wrap">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"/><polyline points="22 4 12 14.01 9 11.01"/></svg>
        </span>
        <span>Pagados</span>
      </button>

      <button class="tab-btn" data-tab="ajustes" type="button">
        <span class="tab-icon-wrap">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 1 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 1 1-2.83-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 1 1 2.83-2.83l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 1 1 2.83 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z"/></svg>
        </span>
        <span>Ajustes</span>
      </button>
    </div>
  </nav>

  <!-- Hoja modal inferior reutilizable (Bottom Sheet) -->
  <div id="sheetBackdrop" class="sheet-backdrop" role="dialog" aria-modal="true" aria-hidden="true">
    <div class="sheet-panel" id="sheetPanel">
      <div class="sheet-grabber" aria-hidden="true"></div>
      <div class="sheet-header">
        <h2 id="sheetTitle" class="sheet-title">Detalle</h2>
        <button id="sheetCloseBtn" class="sheet-close" type="button">Cerrar</button>
      </div>
      <div id="sheetBody"></div>
    </div>
  </div>

  <!-- Toast con acción Deshacer -->
  <div id="toast" class="toast" role="status" aria-live="polite">
    <span id="toastText"></span>
    <button id="toastUndoBtn" class="toast-undo" style="display:none;" type="button">Deshacer</button>
  </div>

  <script>
    (() => {
      'use strict';

      /* ========================================================================
         1. CATÁLOGO PRECARGADO (13 PRODUCTOS EXACTOS EN BOLIVIANOS)
         ======================================================================== */
      const DEFAULT_CATALOG = [
        { id: 'frappe', name: 'Frappé', prices: [14, 7], customName: false, customPrice: false, noteLabel: '', suggestions: [] },
        { id: 'malteadas', name: 'Malteadas', prices: [15], customName: false, customPrice: false, noteLabel: '', suggestions: [] },
        { id: 'ensalada', name: 'Ensalada de fruta', prices: [15], customName: false, customPrice: false, noteLabel: '', suggestions: [] },
        { id: 'cafe', name: 'Café', prices: [], customName: true, customPrice: true, noteLabel: 'Tipo de café', suggestions: ['Café con leche', 'Expreso', 'Capuchino', 'Café americano', 'Mokaccino'] },
        { id: 'waffle', name: 'Waffle', prices: [15, 7.5], customName: false, customPrice: false, noteLabel: '', suggestions: [] },
        { id: 'panqueques', name: 'Panqueques', prices: [3], customName: false, customPrice: false, noteLabel: '', suggestions: [] },
        { id: 'jugo_vit', name: 'Jugo vitaminado de fruta', prices: [12], customName: false, customPrice: false, noteLabel: '', suggestions: [] },
        { id: 'jugo_leche', name: 'Jugo de fruta con leche', prices: [10], customName: false, customPrice: false, noteLabel: 'Fruta', suggestions: ['Papaya', 'Frutilla', 'Plátano', 'Durazno', 'Mora'] },
        { id: 'jugo_agua', name: 'Jugo de fruta con agua', prices: [8], customName: false, customPrice: false, noteLabel: 'Fruta', suggestions: ['Papaya', 'Frutilla', 'Plátano', 'Naranja', 'Limón'] },
        { id: 'huevo_esp', name: 'Huevo con espinaca', prices: [4], customName: false, customPrice: false, noteLabel: '', suggestions: [] },
        { id: 'huevo', name: 'Huevo', prices: [4], customName: false, customPrice: false, noteLabel: '', suggestions: [] },
        { id: 'tostada', name: 'Tostada', prices: [4], customName: false, customPrice: false, noteLabel: '', suggestions: [] },
        { id: 'gelatina', name: 'Gelatina', prices: [2, 3], customName: false, customPrice: false, noteLabel: 'Sabor', suggestions: ['Frutilla', 'Limón', 'Piña', 'Uva', 'Naranja'] }
      ];

      /* ========================================================================
         2. ESTADO GLOBAL Y PERSISTENCIA DUAL (IndexedDB + localStorage)
         ======================================================================== */
      const STORAGE_KEY = 'cafeteria_cuentas_v1';
      const DB_NAME = 'CafeteriaCuentasDB';
      const STORE_NAME = 'appState';

      let state = {
        clients: [], // { id, name, phone, items: [{ id, name, unitPrice, qty, createdAt }] }
        paidHistory: [], // { id, clientName, phone, items, total, firstCreditedAt, lastCreditedAt, paidAt }
        catalog: structuredClone ? structuredClone(DEFAULT_CATALOG) : JSON.parse(JSON.stringify(DEFAULT_CATALOG)),
        settings: {
          notificationsEnabled: false,
          dailyAlertTime: '09:00',
          alertTone: 'bell',
          notifiedLog: {} // { "YYYY-MM-DD": [clientId, ...] }
        }
      };

      let currentTab = 'pendientes';
      let cart = []; // [{ tempId, name, unitPrice, qty }]
      let paidFilter = 'all';
      let undoSnapshot = null;
      let toastTimer = null;
      let headsUpTimer = null;
      let swRegistration = null;
      let audioCtx = null;

      function openIDB() {
        return new Promise((resolve, reject) => {
          if (!('indexedDB' in window)) return reject(new Error('No IndexedDB'));
          const req = indexedDB.open(DB_NAME, 1);
          req.onupgradeneeded = () => {
            const db = req.result;
            if (!db.objectStoreNames.contains(STORE_NAME)) {
              db.createObjectStore(STORE_NAME);
            }
          };
          req.onsuccess = () => resolve(req.result);
          req.onerror = () => reject(req.error);
        });
      }

      async function saveState() {
        try {
          localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
        } catch (e) {
          console.warn('localStorage error:', e);
        }
        try {
          const db = await openIDB();
          const tx = db.transaction(STORE_NAME, 'readwrite');
          tx.objectStore(STORE_NAME).put(state, 'main');
        } catch (e) {
          // Respaldo en localStorage ya guardado
        }
      }

      async function loadState() {
        let loaded = null;
        try {
          const db = await openIDB();
          loaded = await new Promise((resolve) => {
            const tx = db.transaction(STORE_NAME, 'readonly');
            const req = tx.objectStore(STORE_NAME).get('main');
            req.onsuccess = () => resolve(req.result || null);
            req.onerror = () => resolve(null);
          });
        } catch (e) {
          loaded = null;
        }
        if (!loaded) {
          try {
            const raw = localStorage.getItem(STORAGE_KEY);
            if (raw) loaded = JSON.parse(raw);
          } catch (e) {
            loaded = null;
          }
        }
        if (loaded && typeof loaded === 'object') {
          state.clients = Array.isArray(loaded.clients) ? loaded.clients : [];
          state.paidHistory = Array.isArray(loaded.paidHistory) ? loaded.paidHistory : [];
          state.catalog = Array.isArray(loaded.catalog) && loaded.catalog.length ? loaded.catalog : JSON.parse(JSON.stringify(DEFAULT_CATALOG));
          state.settings = Object.assign({
            notificationsEnabled: false,
            dailyAlertTime: '09:00',
            alertTone: 'bell',
            notifiedLog: {}
          }, loaded.settings || {});
        }
      }

      /* ========================================================================
         3. UTILIDADES SEGURAS (HTML ESCAPE, MONEDA Bs Y FECHAS LOCALES)
         ======================================================================== */
      function escapeHtml(str) {
        return String(str ?? '')
          .replace(/&/g, '&amp;')
          .replace(/</g, '&lt;')
          .replace(/>/g, '&gt;')
          .replace(/"/g, '&quot;')
          .replace(/'/g, '&#39;');
      }

      function uid() {
        return Date.now().toString(36) + Math.random().toString(36).slice(2, 8);
      }

      function formatBs(num) {
        const val = Number(num) || 0;
        return val.toFixed(2) + ' Bs';
      }

      // Clave local YYYY-MM-DD sin errores de zona horaria UTC
      function getLocalDateKey(dateInput) {
        const d = new Date(dateInput);
        const y = d.getFullYear();
        const m = String(d.getMonth() + 1).padStart(2, '0');
        const day = String(d.getDate()).padStart(2, '0');
        return `${y}-${m}-${day}`;
      }

      // Diferencia exacta en días calendario locales
      function getCalendarDaysDiff(fromTimestamp, toDate = new Date()) {
        const a = new Date(fromTimestamp);
        const startA = new Date(a.getFullYear(), a.getMonth(), a.getDate());
        const startB = new Date(toDate.getFullYear(), toDate.getMonth(), toDate.getDate());
        return Math.max(0, Math.round((startB - startA) / 86400000));
      }

      function formatShortDateTime(ts) {
        const d = new Date(ts);
        const months = ['ene', 'feb', 'mar', 'abr', 'may', 'jun', 'jul', 'ago', 'sep', 'oct', 'nov', 'dic'];
        const day = d.getDate();
        const mon = months[d.getMonth()];
        const hh = String(d.getHours()).padStart(2, '0');
        const mm = String(d.getMinutes()).padStart(2, '0');
        return `${day} ${mon} · ${hh}:${mm}`;
      }

      function formatDateOnly(ts) {
        const d = new Date(ts);
        const months = ['ene', 'feb', 'mar', 'abr', 'may', 'jun', 'jul', 'ago', 'sep', 'oct', 'nov', 'dic'];
        return `${d.getDate()} ${months[d.getMonth()]} ${d.getFullYear()}`;
      }

      function getClientTotal(client) {
        return client.items.reduce((sum, it) => sum + (Number(it.unitPrice) * Number(it.qty)), 0);
      }

      function getOldestItemTs(client) {
        if (!client.items.length) return Date.now();
        return Math.min(...client.items.map(it => it.createdAt));
      }

      function getAgeMeta(days) {
        if (days <= 0) return { label: 'Hoy', cls: 'badge-hoy', icon: '●' };
        if (days === 1) return { label: 'Ayer', cls: 'badge-ayer', icon: '▲' };
        return { label: `Debe hace ${days} días`, cls: 'badge-dias', icon: '!' };
      }

      /* ========================================================================
         4. PWA MANIFEST DINÁMICO, SERVICE WORKER, CAPACITOR Y SONIDO WEB AUDIO
         ======================================================================== */
      const APP_ICON_SVG = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512"><rect width="512" height="512" rx="112" fill="#8C4A1F"/><path d="M136 192h184v112a80 80 0 0 1-80 80h-24a80 80 0 0 1-80-80V192z" fill="#FFFFFF"/><path d="M320 216h34a46 46 0 0 1 0 92h-34" fill="none" stroke="#FFFFFF" stroke-width="28" stroke-linecap="round"/><path d="M196 142c0-20 18-24 18-44M256 142c0-20 18-24 18-44" fill="none" stroke="#F5D7BE" stroke-width="18" stroke-linecap="round"/></svg>`;

      function getManifestJSON() {
        const iconData = 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(APP_ICON_SVG);
        return JSON.stringify({
          name: 'Control de Cuentas - Cafetería',
          short_name: 'Cuentas Café',
          start_url: './',
          display: 'standalone',
          background_color: '#F2F2F7',
          theme_color: '#8C4A1F',
          lang: 'es-BO',
          icons: [
            { src: iconData, sizes: '192x192', type: 'image/svg+xml', purpose: 'any maskable' },
            { src: iconData, sizes: '512x512', type: 'image/svg+xml', purpose: 'any maskable' }
          ]
        }, null, 2);
      }

      function getServiceWorkerCode() {
        return `
self.addEventListener('install', (e) => self.skipWaiting());
self.addEventListener('activate', (e) => e.waitUntil(self.clients.claim()));
self.addEventListener('notificationclick', (event) => {
  event.notification.close();
  event.waitUntil(
    self.clients.matchAll({ type: 'window', includeUncontrolled: true }).then((clients) => {
      if (clients.length > 0) return clients[0].focus();
      return self.clients.openWindow('./');
    })
  );
});
self.addEventListener('message', (event) => {
  if (event.data && event.data.type === 'SHOW_ALERT') {
    const { title, body, tag } = event.data;
    self.registration.showNotification(title, {
      body,
      tag: tag || 'cafeteria-alert',
      renotify: true,
      requireInteraction: true,
      vibrate: [250, 120, 250, 120, 400]
    });
  }
});
`;
      }

      function setupPWAMetadata() {
        try {
          const manifestBlob = new Blob([getManifestJSON()], { type: 'application/manifest+json' });
          const manifestUrl = URL.createObjectURL(manifestBlob);
          const link = document.createElement('link');
          link.rel = 'manifest';
          link.href = manifestUrl;
          document.head.appendChild(link);

          const iconLink = document.createElement('link');
          iconLink.rel = 'apple-touch-icon';
          iconLink.href = 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(APP_ICON_SVG);
          document.head.appendChild(iconLink);
        } catch (e) {
          console.warn('Manifest setup:', e);
        }
      }

      async function registerServiceWorker() {
        if (!('serviceWorker' in navigator)) return null;
        try {
          const swBlob = new Blob([getServiceWorkerCode()], { type: 'application/javascript' });
          const swUrl = URL.createObjectURL(swBlob);
          swRegistration = await navigator.serviceWorker.register(swUrl);
          return swRegistration;
        } catch (e) {
          // Algunos entornos preview restringen SW por blob; la app continúa con Web Notification + Heads-Up
          return null;
        }
      }

      function unlockAudio() {
        const AudioContextClass = window.AudioContext || window.webkitAudioContext;
        if (!AudioContextClass) return null;
        if (!audioCtx) audioCtx = new AudioContextClass();
        if (audioCtx.state === 'suspended') audioCtx.resume();
        return audioCtx;
      }

      function playAlertSound(tone = state.settings.alertTone) {
        try {
          const ctx = unlockAudio();
          if (!ctx) return;
          const now = ctx.currentTime;

          const playTone = (freq, start, dur, vol = 0.28, type = 'sine') => {
            const osc = ctx.createOscillator();
            const gain = ctx.createGain();
            osc.type = type;
            osc.frequency.setValueAtTime(freq, start);
            gain.gain.setValueAtTime(0.001, start);
            gain.gain.exponentialRampToValueAtTime(vol, start + 0.02);
            gain.gain.exponentialRampToValueAtTime(0.0001, start + dur);
            osc.connect(gain);
            gain.connect(ctx.destination);
            osc.start(start);
            osc.stop(start + dur);
          };

          if (tone === 'chime') {
            playTone(880, now, 0.35, 0.28, 'sine');
            playTone(1174.66, now + 0.16, 0.45, 0.28, 'sine');
          } else if (tone === 'urgent') {
            playTone(987.77, now, 0.18, 0.32, 'triangle');
            playTone(1318.5, now + 0.2, 0.18, 0.32, 'triangle');
            playTone(987.77, now + 0.42, 0.28, 0.32, 'triangle');
          } else {
            // Campana clara por defecto
            playTone(1046.5, now, 0.55, 0.28, 'sine');
            playTone(1567.98, now + 0.06, 0.45, 0.18, 'sine');
          }

          if ('vibrate' in navigator) {
            navigator.vibrate([250, 120, 250, 120, 400]);
          }
        } catch (e) {
          console.warn('Audio error:', e);
        }
      }

      function showHeadsUp(title, body, clientId = null) {
        const banner = document.getElementById('headsUpBanner');
        document.getElementById('headsUpTitle').textContent = title;
        document.getElementById('headsUpBody').textContent = body;
        const actBtn = document.getElementById('headsUpAction');
        actBtn.onclick = () => {
          banner.classList.remove('show');
          if (clientId) {
            switchTab('pendientes');
            openClientDetailSheet(clientId);
          }
        };
        banner.classList.add('show');
        clearTimeout(headsUpTimer);
        headsUpTimer = setTimeout(() => banner.classList.remove('show'), 7000);
      }

      async function fireFloatingNotification(title, body, tag, clientId = null) {
        playAlertSound();
        showHeadsUp(title, body, clientId);

        // 1. Soporte nativo Capacitor (APK Android/iOS)
        try {
          const capLocal = window.Capacitor && window.Capacitor.Plugins && window.Capacitor.Plugins.LocalNotifications;
          if (capLocal) {
            await capLocal.createChannel({
              id: 'cafeteria_cobros',
              name: 'Recordatorios de Cobro',
              description: 'Alertas flotantes diarias de cuentas pendientes',
              importance: 5,
              visibility: 1,
              vibration: true
            });
            await capLocal.schedule({
              notifications: [{
                id: Math.floor(Math.random() * 100000),
                title,
                body,
                channelId: 'cafeteria_cobros',
                schedule: { at: new Date(Date.now() + 200) }
              }]
            });
            return;
          }
        } catch (e) {
          console.warn('Capacitor LocalNotifications:', e);
        }

        // 2. Service Worker / Web Notification API
        if ('Notification' in window && Notification.permission === 'granted') {
          try {
            if (swRegistration && swRegistration.showNotification) {
              await swRegistration.showNotification(title, {
                body,
                tag: tag || 'cafeteria-alert',
                renotify: true,
                requireInteraction: true,
                vibrate: [250, 120, 250, 120, 400]
              });
            } else {
              new Notification(title, { body, tag: tag || 'cafeteria-alert', requireInteraction: true });
            }
          } catch (e) {
            // El banner Heads-Up y sonido ya se mostraron
          }
        }
      }

      async function activateNotifications() {
        unlockAudio();
        await registerServiceWorker();

        // Capacitor
        const capLocal = window.Capacitor && window.Capacitor.Plugins && window.Capacitor.Plugins.LocalNotifications;
        if (capLocal && capLocal.requestPermissions) {
          try { await capLocal.requestPermissions(); } catch (e) {}
        }

        if ('Notification' in window && Notification.permission !== 'granted') {
          try {
            await Notification.requestPermission();
          } catch (e) {}
        }

        state.settings.notificationsEnabled = true;
        await saveState();
        playAlertSound();
        renderAll();
        showToast('Notificaciones y sonido activados');
        checkDueNotifications();
      }

      // Reglas exactas de alerta diaria (Regla 1: Ayer, Regla 2: 2+ días a la hora configurada)
      function checkDueNotifications() {
        if (!state.settings.notificationsEnabled) return;
        const now = new Date();
        const todayKey = getLocalDateKey(now);
        const notifiedToday = Array.isArray(state.settings.notifiedLog[todayKey]) ? state.settings.notifiedLog[todayKey] : [];

        const [targetH, targetM] = (state.settings.dailyAlertTime || '09:00').split(':').map(Number);
        const reachedDailyTime = (now.getHours() > targetH) || (now.getHours() === targetH && now.getMinutes() >= targetM);

        let triggered = false;
        for (const client of state.clients) {
          if (!client.items.length) continue;
          if (notifiedToday.includes(client.id)) continue;

          const days = getCalendarDaysDiff(getOldestItemTs(client), now);
          const total = formatBs(getClientTotal(client));

          // Regla 1: Paso al día siguiente (1 día)
          if (days === 1) {
            fireFloatingNotification(
              'Cuenta pendiente desde ayer',
              `${client.name} debe ${total} desde ayer`,
              `debt-${client.id}-${todayKey}`,
              client.id
            );
            notifiedToday.push(client.id);
            triggered = true;
            break; // Una alerta clara a la vez para no saturar
          }

          // Regla 2: 2 o más días a la hora configurada
          if (days >= 2 && reachedDailyTime) {
            fireFloatingNotification(
              'Recordatorio de deuda acumulada',
              `${client.name} debe ${total} hace ${days} días`,
              `debt-${client.id}-${todayKey}`,
              client.id
            );
            notifiedToday.push(client.id);
            triggered = true;
            break;
          }
        }

        if (triggered) {
          state.settings.notifiedLog = { [todayKey]: notifiedToday };
          saveState();
        }
      }

      /* ========================================================================
         5. UI: TOAST, BOTTOM SHEET Y NAVEGACIÓN
         ======================================================================== */
      function showToast(message, undoCallback = null) {
        const el = document.getElementById('toast');
        document.getElementById('toastText').textContent = message;
        const undoBtn = document.getElementById('toastUndoBtn');
        if (undoCallback) {
          undoSnapshot = undoCallback;
          undoBtn.style.display = 'inline-block';
        } else {
          undoSnapshot = null;
          undoBtn.style.display = 'none';
        }
        el.classList.add('show');
        clearTimeout(toastTimer);
        toastTimer = setTimeout(() => {
          el.classList.remove('show');
          undoSnapshot = null;
        }, 5000);
      }

      function openSheet(title, htmlContent) {
        document.getElementById('sheetTitle').textContent = title;
        const body = document.getElementById('sheetBody');
        body.innerHTML = htmlContent;
        const backdrop = document.getElementById('sheetBackdrop');
        backdrop.classList.add('open');
        backdrop.setAttribute('aria-hidden', 'false');
      }

      function closeSheet() {
        const backdrop = document.getElementById('sheetBackdrop');
        backdrop.classList.remove('open');
        backdrop.setAttribute('aria-hidden', 'true');
      }

      function switchTab(tab) {
        currentTab = tab;
        document.querySelectorAll('.view').forEach(v => v.classList.remove('active'));
        document.getElementById(`view-${tab}`).classList.add('active');

        document.querySelectorAll('.tab-btn').forEach(b => {
          b.classList.toggle('active', b.dataset.tab === tab);
        });

        const titles = {
          pendientes: 'Pendientes',
          anotar: 'Anotar consumo',
          pagados: 'Pagados',
          ajustes: 'Ajustes'
        };
        document.getElementById('headerTitle').textContent = titles[tab] || 'Cafetería';
        renderCartDock();
        window.scrollTo({ top: 0, behavior: 'instant' });
      }

      /* ========================================================================
         6. RENDERIZADO DE PANTALLAS
         ======================================================================== */
      function renderAll() {
        renderPending();
        renderAnotar();
        renderPaid();
        renderSettings();
      }

      function renderPending() {
        const query = (document.getElementById('searchPending').value || '').trim().toLowerCase();
        const activeClients = state.clients.filter(c => c.items.length > 0);
        const totalAll = activeClients.reduce((s, c) => s + getClientTotal(c), 0);

        document.getElementById('totalPorCobrar').textContent = formatBs(totalAll);
        document.getElementById('totalClientesSub').textContent =
          activeClients.length === 1 ? '1 cliente pendiente' : `${activeClients.length} clientes pendientes`;

        const badge = document.getElementById('pendingBadge');
        if (activeClients.length > 0) {
          badge.textContent = activeClients.length;
          badge.style.display = 'inline-flex';
        } else {
          badge.style.display = 'none';
        }

        // Banner o estado de notificaciones
        const notifArea = document.getElementById('notifStatusArea');
        if (!state.settings.notificationsEnabled) {
          notifArea.innerHTML = `
            <div class="notif-banner">
              <div class="notif-banner-text">
                <strong>Recordatorios con sonido</strong>
                Recibe alertas flotantes cuando una cuenta pase al día siguiente.
              </div>
              <button id="bannerActivateNotif" class="btn btn-primary btn-sm" type="button" style="white-space:nowrap;">
                Activar notificaciones y sonido
              </button>
            </div>`;
          document.getElementById('bannerActivateNotif').onclick = activateNotifications;
        } else {
          notifArea.innerHTML = `
            <div class="notif-pill">
              <span aria-hidden="true">●</span>
              Alertas diarias activas · ${escapeHtml(state.settings.dailyAlertTime)}
            </div>`;
        }

        const filtered = activeClients
          .filter(c => !query || c.name.toLowerCase().includes(query))
          .sort((a, b) => getOldestItemTs(a) - getOldestItemTs(b));

        const listEl = document.getElementById('pendingList');
        if (!filtered.length) {
          listEl.innerHTML = `
            <div class="card empty-state">
              <svg width="44" height="44" viewBox="0 0 24 24" fill="none" stroke="var(--accent)" stroke-width="1.8" stroke-linecap="round"><path d="M17 8h1a4 4 0 1 1 0 8h-1"/><path d="M3 8h14v9a4 4 0 0 1-4 4H7a4 4 0 0 1-4-4Z"/><line x1="6" x2="6" y1="2" y2="4"/><line x1="10" x2="10" y1="2" y2="4"/><line x1="14" x2="14" y1="2" y2="4"/></svg>
              <h3>${query ? 'Sin coincidencias' : 'No hay cuentas pendientes'}</h3>
              <p>${query ? 'Prueba con otro nombre.' : 'Cuando un cliente fíe un producto, aparecerá aquí ordenado por antigüedad.'}</p>
              <div style="display:flex; flex-direction:column; gap:10px; max-width:280px; margin:0 auto;">
                <button id="emptyAddBtn" class="btn btn-primary" type="button">+ Anotar primera cuenta</button>
                ${!query ? '<button id="emptySampleBtn" class="btn btn-secondary btn-sm" type="button">Cargar ejemplos de prueba</button>' : ''}
              </div>
            </div>`;
          document.getElementById('emptyAddBtn').onclick = () => switchTab('anotar');
          const sampleBtn = document.getElementById('emptySampleBtn');
          if (sampleBtn) sampleBtn.onclick = loadSampleData;
          return;
        }

        listEl.innerHTML = filtered.map(client => {
          const total = getClientTotal(client);
          const days = getCalendarDaysDiff(getOldestItemTs(client));
          const age = getAgeMeta(days);
          const preview = client.items.map(it => `${it.qty}x ${it.name}`).join(', ');
          const itemCount = client.items.reduce((s, it) => s + it.qty, 0);

          return `
            <article class="card debtor-card" data-client-id="${escapeHtml(client.id)}">
              <div class="debtor-top">
                <div style="min-width:0;">
                  <h3 class="debtor-name">${escapeHtml(client.name)}</h3>
                  <span class="badge ${age.cls}">
                    <span aria-hidden="true">${age.icon}</span> ${escapeHtml(age.label)}
                  </span>
                </div>
                <div>
                  <div class="debtor-amount tabular">${formatBs(total)}</div>
                  <div style="font-size:12px; color:var(--text-secondary); text-align:right;">${itemCount} ${itemCount === 1 ? 'producto' : 'productos'}</div>
                </div>
              </div>
              <div class="debtor-preview">${escapeHtml(preview)}</div>
              <div class="debtor-actions">
                <button class="btn btn-secondary btn-sm js-add-more" data-id="${escapeHtml(client.id)}" type="button">+ Agregar</button>
                <button class="btn btn-green btn-sm js-pay-client" data-id="${escapeHtml(client.id)}" type="button">Pagado</button>
                <button class="btn btn-wa btn-sm js-wa-client" data-id="${escapeHtml(client.id)}" type="button" aria-label="Enviar resumen por WhatsApp">
                  <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z"/></svg>
                </button>
              </div>
            </article>`;
        }).join('');

        listEl.querySelectorAll('.debtor-card').forEach(card => {
          card.addEventListener('click', (e) => {
            if (e.target.closest('button')) return;
            openClientDetailSheet(card.dataset.clientId);
          });
        });

        listEl.querySelectorAll('.js-add-more').forEach(btn => {
          btn.onclick = () => preselectClientForOrder(btn.dataset.id);
        });
        listEl.querySelectorAll('.js-pay-client').forEach(btn => {
          btn.onclick = () => openPaymentSheet(btn.dataset.id);
        });
        listEl.querySelectorAll('.js-wa-client').forEach(btn => {
          btn.onclick = () => openWhatsAppSummary(btn.dataset.id);
        });
      }

      function renderAnotar() {
        // Chips de clientes existentes
        const chipsWrap = document.getElementById('existingClientsChips');
        const names = state.clients.filter(c => c.items.length > 0);
        if (names.length) {
          chipsWrap.innerHTML = names.map(c =>
            `<button class="chip js-pick-client" data-name="${escapeHtml(c.name)}" data-phone="${escapeHtml(c.phone || '')}" type="button">${escapeHtml(c.name)}</button>`
          ).join('');
          chipsWrap.querySelectorAll('.js-pick-client').forEach(b => {
            b.onclick = () => {
              document.getElementById('clientNameInput').value = b.dataset.name;
              document.getElementById('clientPhoneInput').value = b.dataset.phone;
            };
          });
        } else {
          chipsWrap.innerHTML = '';
        }

        // Cuadrícula de productos
        const grid = document.getElementById('productGrid');
        grid.innerHTML = state.catalog.map(p => {
          let priceText = '';
          if (p.customPrice) {
            priceText = 'Precio manual';
          } else if (p.prices.length === 1) {
            priceText = formatBs(p.prices[0]);
          } else {
            priceText = p.prices.map(pr => `${pr} Bs`).join(' / ');
          }

          let meta = '';
          if (p.customName) meta = 'Nombre editable';
          else if (p.noteLabel) meta = `Elegir ${p.noteLabel.toLowerCase()}`;
          else if (p.prices.length > 1) meta = 'Elegir tamaño/precio';

          return `
            <button class="product-tile" data-pid="${escapeHtml(p.id)}" type="button">
              <div class="product-tile-name">${escapeHtml(p.name)}</div>
              <div>
                <div class="product-tile-price tabular">${escapeHtml(priceText)}</div>
                ${meta ? `<div class="product-tile-meta">${escapeHtml(meta)}</div>` : ''}
              </div>
            </button>`;
        }).join('');

        grid.querySelectorAll('.product-tile').forEach(tile => {
          tile.onclick = () => handleProductTap(tile.dataset.pid);
        });

        renderCartDock();
      }

      function handleProductTap(productId) {
        const p = state.catalog.find(x => x.id === productId);
        if (!p) return;

        const needsConfig = p.customName || p.customPrice || Boolean(p.noteLabel) || p.prices.length !== 1;
        if (!needsConfig) {
          addToCart(p.name, p.prices[0], 1);
          showToast(`+1 ${p.name} (${formatBs(p.prices[0])})`);
          return;
        }

        // Abrir hoja rápida de configuración del producto
        let selectedPrice = p.prices.length ? p.prices[0] : '';
        let qty = 1;

        const priceButtonsHtml = p.prices.length > 1
          ? `<div style="margin-bottom:14px;">
               <div style="font-size:14px; font-weight:700; margin-bottom:6px;">Elige precio</div>
               <div style="display:flex; gap:8px; flex-wrap:wrap;">
                 ${p.prices.map((pr, idx) => `<button type="button" class="chip js-var-price ${idx === 0 ? 'active' : ''}" data-price="${pr}">${formatBs(pr)}</button>`).join('')}
               </div>
             </div>`
          : '';

        const customPriceHtml = p.customPrice
          ? `<div style="margin-bottom:14px;">
               <label for="cfgPriceInput" style="display:block; font-size:14px; font-weight:700; margin-bottom:6px;">Precio en Bs</label>
               <input id="cfgPriceInput" class="input-field tabular" type="number" step="0.5" min="0.5" inputmode="decimal" placeholder="Ej. 8.00" />
             </div>`
          : '';

        const textFieldLabel = p.customName ? (p.noteLabel || 'Nombre del producto') : p.noteLabel;
        const textFieldHtml = textFieldLabel
          ? `<div style="margin-bottom:14px;">
               <label for="cfgNoteInput" style="display:block; font-size:14px; font-weight:700; margin-bottom:6px;">${escapeHtml(textFieldLabel)}</label>
               <input id="cfgNoteInput" class="input-field" type="text" placeholder="${p.customName ? 'Ej. Café con leche' : 'Escribir ' + textFieldLabel.toLowerCase() + '...'}" />
               ${p.suggestions && p.suggestions.length ? `
                 <div class="chip-row" style="margin-top:8px;">
                   ${p.suggestions.map(s => `<button type="button" class="chip js-var-sug" data-val="${escapeHtml(s)}">${escapeHtml(s)}</button>`).join('')}
                 </div>` : ''}
             </div>`
          : '';

        openSheet(p.name, `
          ${priceButtonsHtml}
          ${customPriceHtml}
          ${textFieldHtml}
          <div style="display:flex; align-items:center; justify-content:space-between; margin-bottom:16px;">
            <span style="font-size:15px; font-weight:700;">Cantidad</span>
            <div class="stepper">
              <button type="button" id="cfgMinus" aria-label="Menos">−</button>
              <span id="cfgQty" class="tabular">1</span>
              <button type="button" id="cfgPlus" aria-label="Más">+</button>
            </div>
          </div>
          <button type="button" id="cfgConfirmBtn" class="btn btn-primary btn-block">Agregar al pedido</button>
        `);

        const body = document.getElementById('sheetBody');
        body.querySelectorAll('.js-var-price').forEach(btn => {
          btn.onclick = () => {
            body.querySelectorAll('.js-var-price').forEach(b => b.classList.remove('active'));
            btn.classList.add('active');
            selectedPrice = Number(btn.dataset.price);
          };
        });

        body.querySelectorAll('.js-var-sug').forEach(btn => {
          btn.onclick = () => {
            const inp = document.getElementById('cfgNoteInput');
            if (inp) inp.value = btn.dataset.val;
          };
        });

        document.getElementById('cfgMinus').onclick = () => {
          if (qty > 1) { qty--; document.getElementById('cfgQty').textContent = qty; }
        };
        document.getElementById('cfgPlus').onclick = () => {
          qty++; document.getElementById('cfgQty').textContent = qty;
        };

        document.getElementById('cfgConfirmBtn').onclick = () => {
          let finalPrice = selectedPrice;
          if (p.customPrice) {
            finalPrice = parseFloat(document.getElementById('cfgPriceInput').value);
            if (!finalPrice || finalPrice <= 0) {
              showToast('Ingresa un precio válido en Bs');
              document.getElementById('cfgPriceInput').focus();
              return;
            }
          }
          const noteVal = document.getElementById('cfgNoteInput') ? document.getElementById('cfgNoteInput').value.trim() : '';
          let finalName = p.name;
          if (p.customName) {
            finalName = noteVal || p.name;
          } else if (noteVal) {
            finalName = `${p.name} (${noteVal})`;
          }

          addToCart(finalName, finalPrice, qty);
          closeSheet();
          showToast(`Agregado: ${qty}x ${finalName}`);
        };
      }

      function addToCart(name, unitPrice, qty = 1) {
        const existing = cart.find(i => i.name === name && Number(i.unitPrice) === Number(unitPrice));
        if (existing) {
          existing.qty += qty;
        } else {
          cart.push({ tempId: uid(), name, unitPrice: Number(unitPrice), qty });
        }
        renderCartDock();
      }

      function renderCartDock() {
        const dock = document.getElementById('cartDock');
        if (currentTab !== 'anotar' || !cart.length) {
          dock.style.display = 'none';
          return;
        }
        dock.style.display = 'block';
        const total = cart.reduce((s, i) => s + i.unitPrice * i.qty, 0);
        document.getElementById('saveOrderBtn').textContent = `Guardar en cuenta (${formatBs(total)})`;

        const wrap = document.getElementById('cartItemsMini');
        wrap.innerHTML = cart.map(item => `
          <div class="cart-item-row">
            <div style="flex:1; min-width:0;">
              <div style="font-weight:600; white-space:nowrap; overflow:hidden; text-overflow:ellipsis;">${escapeHtml(item.name)}</div>
              <div style="font-size:12px; color:var(--text-secondary);" class="tabular">${formatBs(item.unitPrice)} c/u</div>
            </div>
            <div class="stepper">
              <button type="button" class="js-cart-dec" data-id="${item.tempId}" aria-label="Quitar uno">−</button>
              <span class="tabular">${item.qty}</span>
              <button type="button" class="js-cart-inc" data-id="${item.tempId}" aria-label="Sumar uno">+</button>
            </div>
          </div>`).join('');

        wrap.querySelectorAll('.js-cart-dec').forEach(b => {
          b.onclick = () => {
            const it = cart.find(x => x.tempId === b.dataset.id);
            if (!it) return;
            it.qty--;
            if (it.qty <= 0) cart = cart.filter(x => x.tempId !== it.tempId);
            renderCartDock();
          };
        });
        wrap.querySelectorAll('.js-cart-inc').forEach(b => {
          b.onclick = () => {
            const it = cart.find(x => x.tempId === b.dataset.id);
            if (it) { it.qty++; renderCartDock(); }
          };
        });
      }

      async function saveOrderToClient() {
        const name = document.getElementById('clientNameInput').value.trim();
        const phone = document.getElementById('clientPhoneInput').value.trim();
        if (!name) {
          showToast('Escribe el nombre del cliente');
          document.getElementById('clientNameInput').focus();
          return;
        }
        if (!cart.length) return;

        const now = Date.now();
        let client = state.clients.find(c => c.name.toLowerCase() === name.toLowerCase());
        if (!client) {
          client = { id: uid(), name, phone, items: [] };
          state.clients.push(client);
        } else if (phone) {
          client.phone = phone;
        }

        const addedTotal = cart.reduce((s, i) => s + i.unitPrice * i.qty, 0);
        cart.forEach(item => {
          client.items.push({
            id: uid(),
            name: item.name,
            unitPrice: item.unitPrice,
            qty: item.qty,
            createdAt: now
          });
        });

        cart = [];
        document.getElementById('clientNameInput').value = '';
        document.getElementById('clientPhoneInput').value = '';
        await saveState();
        renderAll();
        switchTab('pendientes');
        showToast(`Guardado ${formatBs(addedTotal)} a ${client.name}`);
      }

      function preselectClientForOrder(clientId) {
        const client = state.clients.find(c => c.id === clientId);
        if (!client) return;
        closeSheet();
        document.getElementById('clientNameInput').value = client.name;
        document.getElementById('clientPhoneInput').value = client.phone || '';
        switchTab('anotar');
      }

      /* ========================================================================
         7. DETALLE DE CLIENTE, COBRO TOTAL / POR PARTES Y WHATSAPP
         ======================================================================== */
      function openClientDetailSheet(clientId) {
        const client = state.clients.find(c => c.id === clientId);
        if (!client) return;
        const total = getClientTotal(client);
        const days = getCalendarDaysDiff(getOldestItemTs(client));
        const age = getAgeMeta(days);

        const itemsHtml = client.items
          .slice()
          .sort((a, b) => b.createdAt - a.createdAt)
          .map(it => `
            <div class="ios-row" style="padding:10px 0;">
              <div style="min-width:0; flex:1;">
                <div style="font-weight:600; font-size:15px;">${it.qty}x ${escapeHtml(it.name)}</div>
                <div style="font-size:12px; color:var(--text-secondary);">${formatShortDateTime(it.createdAt)} · ${formatBs(it.unitPrice)} c/u</div>
              </div>
              <div style="display:flex; align-items:center; gap:8px;">
                <strong class="tabular">${formatBs(it.unitPrice * it.qty)}</strong>
                <button type="button" class="btn btn-danger btn-sm js-del-item" data-iid="${it.id}" style="min-height:36px; padding:0 10px;" aria-label="Eliminar producto">✕</button>
              </div>
            </div>`).join('');

        openSheet(client.name, `
          <div style="display:flex; align-items:center; justify-content:space-between; margin-bottom:14px;">
            <span class="badge ${age.cls}">${age.icon} ${escapeHtml(age.label)}</span>
            <div style="font-size:26px; font-weight:800;" class="tabular">${formatBs(total)}</div>
          </div>
          <div style="margin-bottom:16px;">${itemsHtml}</div>
          <div style="display:grid; gap:8px;">
            <button type="button" id="detPayBtn" class="btn btn-green btn-block">Marcar como pagado</button>
            <div style="display:grid; grid-template-columns:1fr 1fr; gap:8px;">
              <button type="button" id="detAddBtn" class="btn btn-secondary">+ Agregar producto</button>
              <button type="button" id="detWaBtn" class="btn btn-wa">Enviar WhatsApp</button>
            </div>
          </div>
        `);

        document.getElementById('detPayBtn').onclick = () => openPaymentSheet(client.id);
        document.getElementById('detAddBtn').onclick = () => preselectClientForOrder(client.id);
        document.getElementById('detWaBtn').onclick = () => openWhatsAppSummary(client.id);

        document.querySelectorAll('.js-del-item').forEach(btn => {
          btn.onclick = async () => {
            const backup = JSON.parse(JSON.stringify(state));
            client.items = client.items.filter(x => x.id !== btn.dataset.iid);
            if (!client.items.length) {
              state.clients = state.clients.filter(c => c.id !== client.id);
              closeSheet();
            } else {
              openClientDetailSheet(client.id);
            }
            await saveState();
            renderAll();
            showToast('Producto eliminado', async () => {
              state = backup;
              await saveState();
              renderAll();
            });
          };
        });
      }

      function openPaymentSheet(clientId) {
        const client = state.clients.find(c => c.id === clientId);
        if (!client) return;
        const total = getClientTotal(client);

        openSheet(`Cobrar a ${client.name}`, `
          <div class="segmented">
            <button type="button" id="modeFullBtn" class="active">Cobrar total</button>
            <button type="button" id="modePartBtn">Cobro por partes</button>
          </div>

          <div id="payFullPane">
            <div style="text-align:center; padding:16px 0 20px;">
              <div style="font-size:14px; color:var(--text-secondary);">Total a cancelar</div>
              <div style="font-size:34px; font-weight:800; margin:6px 0;" class="tabular">${formatBs(total)}</div>
              <div style="font-size:13px; color:var(--text-secondary);">${client.items.length} registro(s) pendientes</div>
            </div>
            <button type="button" id="confirmFullPayBtn" class="btn btn-green btn-block">Confirmar pago total (${formatBs(total)})</button>
          </div>

          <div id="payPartPane" style="display:none;">
            <div style="font-size:13px; color:var(--text-secondary); margin-bottom:10px;">Marca los productos que está pagando ahora:</div>
            <div id="partialChecklist" style="max-height:42dvh; overflow-y:auto; margin-bottom:14px;">
              ${client.items.map(it => `
                <label class="check-row">
                  <input type="checkbox" class="js-part-chk" value="${it.id}" data-sub="${it.unitPrice * it.qty}" />
                  <div style="flex:1; min-width:0;">
                    <div style="font-weight:600; font-size:15px;">${it.qty}x ${escapeHtml(it.name)}</div>
                    <div style="font-size:12px; color:var(--text-secondary);">${formatShortDateTime(it.createdAt)}</div>
                  </div>
                  <strong class="tabular">${formatBs(it.unitPrice * it.qty)}</strong>
                </label>`).join('')}
            </div>
            <button type="button" id="confirmPartPayBtn" class="btn btn-green btn-block" disabled>Cobrar seleccionados (0.00 Bs)</button>
          </div>
        `);

        const modeFull = document.getElementById('modeFullBtn');
        const modePart = document.getElementById('modePartBtn');
        const fullPane = document.getElementById('payFullPane');
        const partPane = document.getElementById('payPartPane');

        modeFull.onclick = () => {
          modeFull.classList.add('active');
          modePart.classList.remove('active');
          fullPane.style.display = 'block';
          partPane.style.display = 'none';
        };
        modePart.onclick = () => {
          modePart.classList.add('active');
          modeFull.classList.remove('active');
          partPane.style.display = 'block';
          fullPane.style.display = 'none';
        };

        const updatePartialBtn = () => {
          const checked = Array.from(document.querySelectorAll('.js-part-chk:checked'));
          const sum = checked.reduce((s, el) => s + Number(el.dataset.sub), 0);
          const btn = document.getElementById('confirmPartPayBtn');
          btn.disabled = checked.length === 0;
          btn.textContent = `Cobrar seleccionados (${formatBs(sum)})`;
        };
        document.querySelectorAll('.js-part-chk').forEach(chk => chk.onchange = updatePartialBtn);

        document.getElementById('confirmFullPayBtn').onclick = () => processPayment(client.id, client.items.map(i => i.id));
        document.getElementById('confirmPartPayBtn').onclick = () => {
          const ids = Array.from(document.querySelectorAll('.js-part-chk:checked')).map(el => el.value);
          if (ids.length) processPayment(client.id, ids);
        };
      }

      async function processPayment(clientId, itemIds) {
        const client = state.clients.find(c => c.id === clientId);
        if (!client) return;

        const backup = JSON.parse(JSON.stringify(state));
        const paidItems = client.items.filter(it => itemIds.includes(it.id));
        if (!paidItems.length) return;

        const totalPaid = paidItems.reduce((s, it) => s + it.unitPrice * it.qty, 0);
        const firstTs = Math.min(...paidItems.map(it => it.createdAt));
        const lastTs = Math.max(...paidItems.map(it => it.createdAt));

        state.paidHistory.unshift({
          id: uid(),
          clientName: client.name,
          phone: client.phone || '',
          items: paidItems,
          total: totalPaid,
          firstCreditedAt: firstTs,
          lastCreditedAt: lastTs,
          paidAt: Date.now()
        });

        client.items = client.items.filter(it => !itemIds.includes(it.id));
        if (!client.items.length) {
          state.clients = state.clients.filter(c => c.id !== client.id);
        }

        await saveState();
        closeSheet();
        renderAll();
        showToast(`Cobro registrado: ${formatBs(totalPaid)}`, async () => {
          state = backup;
          await saveState();
          renderAll();
        });
      }

      function openWhatsAppSummary(clientId) {
        const client = state.clients.find(c => c.id === clientId);
        if (!client) return;
        const total = getClientTotal(client);
        const lines = client.items.map(it =>
          `• ${formatShortDateTime(it.createdAt)}: ${it.qty}x ${it.name} — ${formatBs(it.unitPrice * it.qty)}`
        ).join('\n');

        const msg = `Hola ${client.name}, te envío el resumen de tu cuenta pendiente en la Cafetería:\n\n${lines}\n\nTotal pendiente: ${formatBs(total)}\n¡Muchas gracias!`;
        const cleanPhone = (client.phone || '').replace(/\D/g, '');
        const fullPhone = cleanPhone ? (cleanPhone.startsWith('591') ? cleanPhone : '591' + cleanPhone) : '';
        const url = fullPhone
          ? `https://wa.me/${fullPhone}?text=${encodeURIComponent(msg)}`
          : `https://wa.me/?text=${encodeURIComponent(msg)}`;
        window.open(url, '_blank', 'noopener,noreferrer');
      }

      /* ========================================================================
         8. HISTORIAL DE PAGOS REALIZADOS (PAGADOS)
         ======================================================================== */
      function renderPaid() {
        const now = new Date();
        const todayKey = getLocalDateKey(now);
        const thisMonth = now.getFullYear() + '-' + String(now.getMonth() + 1).padStart(2, '0');

        let sumToday = 0;
        let sumMonth = 0;
        state.paidHistory.forEach(p => {
          const pKey = getLocalDateKey(p.paidAt);
          if (pKey === todayKey) sumToday += Number(p.total);
          if (pKey.startsWith(thisMonth)) sumMonth += Number(p.total);
        });

        document.getElementById('statToday').textContent = formatBs(sumToday);
        document.getElementById('statMonth').textContent = formatBs(sumMonth);

        const q = (document.getElementById('searchPaid').value || '').trim().toLowerCase();
        const dateFilter = document.getElementById('filterPaidDate').value;

        const filtered = state.paidHistory.filter(p => {
          if (q && !p.clientName.toLowerCase().includes(q)) return false;
          const pKey = getLocalDateKey(p.paidAt);
          if (dateFilter) return pKey === dateFilter;
          if (paidFilter === 'today') return pKey === todayKey;
          if (paidFilter === 'week') return getCalendarDaysDiff(p.paidAt, now) <= 7;
          if (paidFilter === 'month') return pKey.startsWith(thisMonth);
          return true;
        });

        const listEl = document.getElementById('paidList');
        if (!filtered.length) {
          listEl.innerHTML = `
            <div class="card empty-state">
              <h3>Sin pagos registrados</h3>
              <p>Aquí aparecerán todas las cuentas cobradas con fecha y hora exacta.</p>
            </div>`;
          return;
        }

        listEl.innerHTML = filtered.map(p => {
          const fStart = formatDateOnly(p.firstCreditedAt);
          const fEnd = formatDateOnly(p.lastCreditedAt || p.firstCreditedAt);
          const creditedText = fStart === fEnd ? fStart : `${fStart} al ${fEnd}`;

          return `
            <article class="card">
              <div style="display:flex; justify-content:space-between; align-items:flex-start; gap:10px; margin-bottom:8px;">
                <div>
                  <h3 style="margin:0; font-size:17px; font-weight:700;">${escapeHtml(p.clientName)}</h3>
                  <span class="badge badge-hoy" style="margin-top:4px;">✓ Pagado</span>
                </div>
                <div style="font-size:20px; font-weight:800; color:var(--green);" class="tabular">${formatBs(p.total)}</div>
              </div>
              <div style="font-size:14px; color:var(--text-primary); margin-bottom:8px;">
                ${p.items.map(it => `<div>• ${it.qty}x ${escapeHtml(it.name)} <span style="color:var(--text-secondary);" class="tabular">(${formatBs(it.unitPrice * it.qty)})</span></div>`).join('')}
              </div>
              <div style="font-size:12px; color:var(--text-secondary); border-top:0.5px solid var(--separator); padding-top:8px; display:grid; gap:2px;">
                <div><strong>Fió:</strong> ${escapeHtml(creditedText)}</div>
                <div><strong>Pagó:</strong> ${formatShortDateTime(p.paidAt)}</div>
              </div>
            </article>`;
        }).join('');
      }

      /* ========================================================================
         9. AJUSTES, EDITOR DE CATÁLOGO Y COPIA DE SEGURIDAD
         ======================================================================== */
      function renderSettings() {
        document.getElementById('toggleNotif').checked = Boolean(state.settings.notificationsEnabled);
        document.getElementById('alertTimeInput').value = state.settings.dailyAlertTime || '09:00';
        document.getElementById('alertToneSelect').value = state.settings.alertTone || 'bell';
        document.getElementById('catalogCountSub').textContent = `${state.catalog.length} productos cargados`;

        const perm = ('Notification' in window) ? Notification.permission : 'unsupported';
        const permMap = {
          granted: 'Permiso concedido · Listo',
          denied: 'Bloqueado en navegador (se usa aviso en pantalla)',
          default: 'Pendiente de permiso',
          unsupported: 'Aviso flotante y sonido en pantalla'
        };
        document.getElementById('permStatusText').textContent =
          state.settings.notificationsEnabled ? `Activas · ${permMap[perm]}` : 'Desactivadas';
      }

      function openCatalogEditorSheet() {
        const rows = state.catalog.map(p => `
          <div class="ios-row" style="padding:10px 0;">
            <div style="min-width:0; flex:1;">
              <div style="font-weight:600; font-size:15px;">${escapeHtml(p.name)}</div>
              <div style="font-size:12px; color:var(--text-secondary);">
                ${p.customPrice ? 'Precio manual' : p.prices.map(x => x + ' Bs').join(' / ')}
                ${p.noteLabel ? ' · ' + escapeHtml(p.noteLabel) : ''}
              </div>
            </div>
            <div style="display:flex; gap:6px;">
              <button type="button" class="btn btn-secondary btn-sm js-edit-prod" data-id="${escapeHtml(p.id)}">Editar</button>
              <button type="button" class="btn btn-danger btn-sm js-del-prod" data-id="${escapeHtml(p.id)}" aria-label="Eliminar">✕</button>
            </div>
          </div>`).join('');

        openSheet('Catálogo de productos', `
          <div style="display:flex; gap:8px; margin-bottom:12px;">
            <button type="button" id="addNewProdBtn" class="btn btn-primary btn-sm" style="flex:1;">+ Nuevo producto</button>
            <button type="button" id="restoreCatalogBtn" class="btn btn-secondary btn-sm">Restaurar original</button>
          </div>
          <div>${rows}</div>
        `);

        document.getElementById('addNewProdBtn').onclick = () => openProductFormSheet(null);
        document.getElementById('restoreCatalogBtn').onclick = async () => {
          state.catalog = JSON.parse(JSON.stringify(DEFAULT_CATALOG));
          await saveState();
          renderAll();
          openCatalogEditorSheet();
          showToast('Catálogo original restaurado');
        };
        document.querySelectorAll('.js-edit-prod').forEach(b => {
          b.onclick = () => openProductFormSheet(b.dataset.id);
        });
        document.querySelectorAll('.js-del-prod').forEach(b => {
          b.onclick = async () => {
            state.catalog = state.catalog.filter(p => p.id !== b.dataset.id);
            await saveState();
            renderAll();
            openCatalogEditorSheet();
            showToast('Producto eliminado del catálogo');
          };
        });
      }

      function openProductFormSheet(productId) {
        const p = productId ? state.catalog.find(x => x.id === productId) : null;
        openSheet(p ? 'Editar producto' : 'Nuevo producto', `
          <div style="display:grid; gap:12px;">
            <div>
              <label style="display:block; font-size:13px; font-weight:700; margin-bottom:4px;">Nombre</label>
              <input id="pfName" class="input-field" type="text" value="${escapeHtml(p ? p.name : '')}" placeholder="Ej. Empanada de queso" />
            </div>
            <div>
              <label style="display:block; font-size:13px; font-weight:700; margin-bottom:4px;">Precios en Bs (separados por coma si hay varios)</label>
              <input id="pfPrices" class="input-field" type="text" value="${escapeHtml(p ? p.prices.join(', ') : '10')}" placeholder="Ej. 15, 7.5" />
            </div>
            <div>
              <label style="display:block; font-size:13px; font-weight:700; margin-bottom:4px;">Campo extra opcional (ej. Fruta, Sabor)</label>
              <input id="pfNote" class="input-field" type="text" value="${escapeHtml(p ? p.noteLabel : '')}" placeholder="Dejar vacío si no necesita" />
            </div>
            <label class="check-row" style="margin:0;">
              <input id="pfCustomPrice" type="checkbox" ${p && p.customPrice ? 'checked' : ''} />
              <span>Permitir precio manual al anotar</span>
            </label>
            <label class="check-row" style="margin:0;">
              <input id="pfCustomName" type="checkbox" ${p && p.customName ? 'checked' : ''} />
              <span>Permitir editar el nombre al anotar</span>
            </label>
            <button type="button" id="pfSaveBtn" class="btn btn-primary btn-block">Guardar producto</button>
          </div>
        `);

        document.getElementById('pfSaveBtn').onclick = async () => {
          const name = document.getElementById('pfName').value.trim();
          if (!name) { showToast('Escribe un nombre'); return; }
          const prices = document.getElementById('pfPrices').value
            .split(',')
            .map(s => parseFloat(s.trim()))
            .filter(n => !isNaN(n) && n > 0);
          const customPrice = document.getElementById('pfCustomPrice').checked;
          if (!customPrice && !prices.length) {
            showToast('Ingresa al menos un precio válido');
            return;
          }
          const payload = {
            id: p ? p.id : uid(),
            name,
            prices,
            noteLabel: document.getElementById('pfNote').value.trim(),
            customPrice,
            customName: document.getElementById('pfCustomName').checked,
            suggestions: p ? (p.suggestions || []) : []
          };
          if (p) {
            const idx = state.catalog.findIndex(x => x.id === p.id);
            state.catalog[idx] = payload;
          } else {
            state.catalog.push(payload);
          }
          await saveState();
          renderAll();
          openCatalogEditorSheet();
          showToast('Catálogo actualizado');
        };
      }

      async function loadSampleData() {
        const now = Date.now();
        const dayMs = 86400000;
        state.clients.push(
          {
            id: uid(),
            name: 'Carlos Mendoza',
            phone: '70011223',
            items: [
              { id: uid(), name: 'Frappé', unitPrice: 14, qty: 1, createdAt: now - 3 * dayMs },
              { id: uid(), name: 'Waffle', unitPrice: 15, qty: 1, createdAt: now - 2 * dayMs }
            ]
          },
          {
            id: uid(),
            name: 'Sofía Rojas',
            phone: '71234567',
            items: [
              { id: uid(), name: 'Jugo de fruta con leche (Papaya)', unitPrice: 10, qty: 1, createdAt: now - 1 * dayMs },
              { id: uid(), name: 'Tostada', unitPrice: 4, qty: 2, createdAt: now - 1 * dayMs }
            ]
          },
          {
            id: uid(),
            name: 'Luis Fernández',
            phone: '',
            items: [
              { id: uid(), name: 'Café con leche', unitPrice: 8, qty: 1, createdAt: now - 1800000 },
              { id: uid(), name: 'Huevo con espinaca', unitPrice: 4, qty: 1, createdAt: now - 1800000 }
            ]
          }
        );
        await saveState();
        renderAll();
        switchTab('pendientes');
        showToast('Ejemplos cargados (Hoy, Ayer y Hace 3 días)');
        checkDueNotifications();
      }

      function downloadFile(filename, content, mime) {
        const blob = new Blob([content], { type: mime });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = filename;
        document.body.appendChild(a);
        a.click();
        a.remove();
        setTimeout(() => URL.revokeObjectURL(url), 1000);
      }

      /* ========================================================================
         10. EVENTOS E INICIALIZACIÓN
         ======================================================================== */
      function bindEvents() {
        document.querySelectorAll('.tab-btn').forEach(btn => {
          btn.onclick = () => switchTab(btn.dataset.tab);
        });

        document.getElementById('searchPending').oninput = renderPending;
        document.getElementById('searchPaid').oninput = renderPaid;
        document.getElementById('filterPaidDate').onchange = renderPaid;

        document.querySelectorAll('#paidFilterChips .chip').forEach(ch => {
          ch.onclick = () => {
            document.querySelectorAll('#paidFilterChips .chip').forEach(x => x.classList.remove('active'));
            ch.classList.add('active');
            paidFilter = ch.dataset.filter;
            document.getElementById('filterPaidDate').value = '';
            renderPaid();
          };
        });

        document.getElementById('saveOrderBtn').onclick = saveOrderToClient;
        document.getElementById('sheetCloseBtn').onclick = closeSheet;
        document.getElementById('sheetBackdrop').addEventListener('click', (e) => {
          if (e.target.id === 'sheetBackdrop') closeSheet();
        });
        document.getElementById('headsUpClose').onclick = () => {
          document.getElementById('headsUpBanner').classList.remove('show');
        };
        document.getElementById('toastUndoBtn').onclick = () => {
          if (undoSnapshot) {
            const fn = undoSnapshot;
            undoSnapshot = null;
            document.getElementById('toast').classList.remove('show');
            fn();
          }
        };

        // Ajustes
        document.getElementById('toggleNotif').onchange = async (e) => {
          if (e.target.checked) {
            await activateNotifications();
          } else {
            state.settings.notificationsEnabled = false;
            await saveState();
            renderAll();
            showToast('Alertas desactivadas');
          }
        };

        document.getElementById('alertTimeInput').onchange = async (e) => {
          state.settings.dailyAlertTime = e.target.value || '09:00';
          await saveState();
          renderAll();
          showToast(`Hora diaria guardada: ${state.settings.dailyAlertTime}`);
        };

        document.getElementById('alertToneSelect').onchange = async (e) => {
          state.settings.alertTone = e.target.value;
          await saveState();
          playAlertSound();
        };

        document.getElementById('testNotifBtn').onclick = async () => {
          unlockAudio();
          await registerServiceWorker();
          if ('Notification' in window && Notification.permission === 'default') {
            try { await Notification.requestPermission(); } catch (e) {}
          }
          await fireFloatingNotification(
            'Prueba de alerta · Cafetería',
            'Sofía Rojas debe 18.00 Bs desde ayer',
            'test-alert-' + Date.now(),
            null
          );
        };

        document.getElementById('openCatalogEditorBtn').onclick = openCatalogEditorSheet;
        document.getElementById('loadSamplesBtn').onclick = loadSampleData;

        document.getElementById('exportBackupBtn').onclick = () => {
          const name = `respaldo-cafeteria-${getLocalDateKey(new Date())}.json`;
          downloadFile(name, JSON.stringify(state, null, 2), 'application/json');
          showToast('Respaldo descargado');
        };

        document.getElementById('importBackupBtn').onclick = () => {
          document.getElementById('importFileInput').click();
        };

        document.getElementById('importFileInput').onchange = (e) => {
          const file = e.target.files[0];
          if (!file) return;
          const reader = new FileReader();
          reader.onload = () => {
            try {
              const parsed = JSON.parse(reader.result);
              if (!Array.isArray(parsed.clients) || !Array.isArray(parsed.paidHistory)) {
                showToast('Archivo de respaldo no válido');
                return;
              }
              openSheet('Restaurar respaldo', `
                <p style="margin:0 0 16px; color:var(--text-secondary);">
                  Se encontraron <strong>${parsed.clients.length}</strong> clientes pendientes y <strong>${parsed.paidHistory.length}</strong> pagos en el historial. ¿Deseas reemplazar los datos actuales?
                </p>
                <div style="display:grid; gap:8px;">
                  <button type="button" id="confirmImportBtn" class="btn btn-primary btn-block">Sí, restaurar datos</button>
                  <button type="button" id="cancelImportBtn" class="btn btn-secondary btn-block">Cancelar</button>
                </div>
              `);
              document.getElementById('cancelImportBtn').onclick = closeSheet;
              document.getElementById('confirmImportBtn').onclick = async () => {
                state = Object.assign(state, parsed);
                await saveState();
                closeSheet();
                renderAll();
                showToast('Respaldo restaurado correctamente');
              };
            } catch (err) {
              showToast('No se pudo leer el archivo JSON');
            }
          };
          reader.readAsText(file);
          e.target.value = '';
        };

        document.getElementById('clearAllBtn').onclick = () => {
          openSheet('Borrar todos los datos', `
            <p style="margin:0 0 16px; color:var(--text-secondary);">
              Esta acción eliminará todas las cuentas pendientes y el historial de pagos guardados en este teléfono.
            </p>
            <div style="display:grid; gap:8px;">
              <button type="button" id="confirmClearBtn" class="btn btn-danger btn-block">Sí, borrar todo</button>
              <button type="button" id="cancelClearBtn" class="btn btn-secondary btn-block">Cancelar</button>
            </div>
          `);
          document.getElementById('cancelClearBtn').onclick = closeSheet;
          document.getElementById('confirmClearBtn').onclick = async () => {
            state.clients = [];
            state.paidHistory = [];
            state.settings.notifiedLog = {};
            await saveState();
            closeSheet();
            renderAll();
            showToast('Todos los datos fueron borrados');
          };
        };

        document.getElementById('downloadSwBtn').onclick = () => {
          downloadFile('sw.js', getServiceWorkerCode(), 'application/javascript');
          showToast('sw.js descargado');
        };
        document.getElementById('downloadManifestBtn').onclick = () => {
          downloadFile('manifest.json', getManifestJSON(), 'application/manifest+json');
          showToast('manifest.json descargado');
        };

        document.addEventListener('visibilitychange', () => {
          if (document.visibilityState === 'visible') {
            renderPending();
            checkDueNotifications();
          }
        });
      }

      async function init() {
        setupPWAMetadata();
        await loadState();
        bindEvents();
        renderAll();
        registerServiceWorker();
        checkDueNotifications();
        setInterval(checkDueNotifications, 30000);
      }

      window.addEventListener('DOMContentLoaded', init);
    })();
  </script>
</body>
</html>
