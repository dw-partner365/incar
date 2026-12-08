<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>인카다이렉트 실손보험 유지 vs 5세대 전환 시뮬레이터</title>
  <style>
    /* =========================================
       1. 기본 리셋 및 디자인 토큰 (순수 CSS)
    ========================================= */
    :root {
      --brand: #143389;
      --brand-dark: #0D2466;
      --brand-soft: #EEF2FF;
      --brand-border: #C7D4F7;
      --bg: #F4F6FA;
      --card: #FFFFFF;
      --ink: #191F28;
      --muted: #6B7684;
      --line: #E5E8EB;
      --green: #0E8A5F;
      --green-bg: #ECFDF5;
      --red: #D93848;
      --red-bg: #FFF1F2;
      --amber: #B45309;
      --amber-bg: #FFFBEB;
      --radius-lg: 18px;
      --radius-md: 12px;
      --radius-sm: 8px;
      --shadow: 0 2px 10px rgba(20, 51, 137, 0.05);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      background-color: #E8ECF3;
      color: var(--ink);
      font-family: -apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", "Malgun Gothic", "Segoe UI", Roboto, sans-serif;
      font-size: 14px;
      line-height: 1.5;
      -webkit-font-smoothing: antialiased;
    }

    /* 모바일 앱 컨테이너 (최대 430px 중앙 정렬) */
    .app-shell {
      width: 100%;
      max-width: 430px;
      min-height: 100vh;
      margin: 0 auto;
      background-color: var(--bg);
      box-shadow: 0 0 28px rgba(0, 0, 0, 0.08);
      display: flex;
      flex-direction: column;
      position: relative;
    }

    /* =========================================
       2. 헤더 & 스티키 탭
    ========================================= */
    .app-header {
      background: var(--card);
      padding: 14px 16px 12px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 1px solid var(--line);
    }

    .logo-wrap {
      display: flex;
      align-items: center;
    }

    .btn-print {
      display: inline-flex;
      align-items: center;
      gap: 5px;
      background: var(--brand-soft);
      color: var(--brand);
      border: 1px solid var(--brand-border);
      border-radius: 999px;
      padding: 7px 12px;
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
      transition: background 0.15s ease;
    }

    .btn-print:active {
      background: #DCE5FF;
    }

    .sticky-tabs {
      position: sticky;
      top: 0;
      z-index: 30;
      background: rgba(255, 255, 255, 0.96);
      backdrop-filter: blur(8px);
      padding: 10px 16px;
      border-bottom: 1px solid var(--line);
    }

    .tab-track {
      display: grid;
      grid-template-columns: 1fr 1fr;
      background: #EFF2F7;
      padding: 4px;
      border-radius: 12px;
      gap: 4px;
    }

    .tab-btn {
      border: none;
      background: transparent;
      color: var(--muted);
      font-size: 13px;
      font-weight: 700;
      padding: 10px 8px;
      border-radius: 9px;
      cursor: pointer;
      transition: all 0.18s ease;
    }

    .tab-btn.active {
      background: var(--brand);
      color: #FFFFFF;
      box-shadow: 0 2px 6px rgba(20, 51, 137, 0.25);
    }

    /* =========================================
       3. 공통 레이아웃 & 카드 스타일
    ========================================= */
    .main-content {
      padding: 16px;
      display: flex;
      flex-direction: column;
      gap: 14px;
      flex: 1;
    }

    .tab-panel {
      display: none;
      flex-direction: column;
      gap: 14px;
    }

    .tab-panel.active {
      display: flex;
    }

    .card {
      background: var(--card);
      border-radius: var(--radius-lg);
      padding: 18px 16px;
      box-shadow: var(--shadow);
      border: 1px solid rgba(229, 232, 235, 0.8);
    }

    .hero-card {
      background: linear-gradient(135deg, #143389 0%, #1E46B3 100%);
      color: #FFFFFF;
      border: none;
    }

    .hero-badge {
      display: inline-block;
      background: rgba(255, 255, 255, 0.18);
      color: #FFFFFF;
      font-size: 11px;
      font-weight: 700;
      padding: 4px 10px;
      border-radius: 999px;
      margin-bottom: 10px;
    }

    .hero-title {
      font-size: 18px;
      font-weight: 800;
      line-height: 1.35;
      margin-bottom: 8px;
      letter-spacing: -0.3px;
    }

    .hero-desc {
      font-size: 13px;
      color: rgba(255, 255, 255, 0.88);
      line-height: 1.5;
    }

    .sec-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 12px;
      gap: 8px;
    }

    .sec-title {
      font-size: 15px;
      font-weight: 800;
      color: var(--ink);
      letter-spacing: -0.2px;
    }

    .sec-sub {
      font-size: 11px;
      font-weight: 700;
      color: var(--brand);
      background: var(--brand-soft);
      padding: 3px 8px;
      border-radius: 999px;
      white-space: nowrap;
    }

    /* 선택지 카드 */
    .choice-card {
      border: 1px solid var(--line);
      border-radius: var(--radius-md);
      padding: 14px;
      margin-bottom: 10px;
      background: #FAFBFD;
    }

    .choice-card:last-child {
      margin-bottom: 0;
    }

    .choice-card.highlight {
      border: 1.5px solid var(--brand);
      background: #F8FAFF;
    }

    .choice-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 6px;
      gap: 6px;
    }

    .choice-pill {
      font-size: 11px;
      font-weight: 800;
      padding: 3px 8px;
      border-radius: 6px;
      background: #E8ECF3;
      color: var(--ink);
    }

    .choice-pill.brand {
      background: var(--brand);
      color: #FFFFFF;
    }

    .choice-pill.soft {
      background: var(--brand-soft);
      color: var(--brand);
    }

    .choice-meta {
      font-size: 11px;
      font-weight: 700;
      color: var(--muted);
    }

    .choice-title {
      font-size: 15px;
      font-weight: 800;
      color: var(--ink);
      margin-bottom: 8px;
    }

    .opt-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      margin-bottom: 10px;
    }

    .opt-box {
      background: #FFFFFF;
      border: 1px solid var(--line);
      border-radius: 10px;
      padding: 9px 10px;
    }

    .opt-box.all {
      background: var(--brand-soft);
      border-color: var(--brand-border);
    }

    .opt-name {
      font-size: 12px;
      font-weight: 800;
      color: var(--brand);
      margin-bottom: 3px;
    }

    .opt-desc {
      font-size: 11px;
      color: var(--muted);
      line-height: 1.35;
    }

    .pro-con {
      display: flex;
      flex-direction: column;
      gap: 6px;
      margin-top: 8px;
    }

    .pc-row {
      display: flex;
      align-items: flex-start;
      gap: 8px;
      padding: 9px 10px;
      border-radius: 9px;
      font-size: 12.5px;
      line-height: 1.45;
    }

    .pc-row.pro {
      background: var(--green-bg);
      color: #1F2937;
    }

    .pc-row.con {
      background: var(--red-bg);
      color: #1F2937;
    }

    .pc-tag {
      font-size: 11px;
      font-weight: 800;
      flex-shrink: 0;
      margin-top: 1px;
    }

    .pc-row.pro .pc-tag { color: var(--green); }
    .pc-row.con .pc-tag { color: var(--red); }

    .info-bullets {
      list-style: none;
      margin: 8px 0;
      padding: 10px 12px;
      background: #FFFFFF;
      border: 1px solid var(--line);
      border-radius: 10px;
      font-size: 12px;
      color: #333D4B;
      display: flex;
      flex-direction: column;
      gap: 5px;
    }

    .info-bullets li::before {
      content: "• ";
      color: var(--brand);
      font-weight: 800;
    }

    /* =========================================
       4. 1~5세대 핵심 차이 필 탭
    ========================================= */
    .gen-pills {
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      gap: 5px;
      margin-bottom: 12px;
    }

    .gen-pill-btn {
      border: 1px solid var(--line);
      background: #F8FAFC;
      color: var(--muted);
      font-size: 12px;
      font-weight: 700;
      padding: 9px 4px;
      border-radius: 10px;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .gen-pill-btn.active {
      background: var(--brand);
      border-color: var(--brand);
      color: #FFFFFF;
    }

    .gen-detail-box {
      background: #F8FAFC;
      border: 1px solid var(--line);
      border-radius: 12px;
      overflow: hidden;
    }

    .gen-detail-row {
      display: flex;
      flex-direction: column;
      padding: 10px 12px;
      border-bottom: 1px solid var(--line);
      background: #FFFFFF;
    }

    .gen-detail-row:last-child {
      border-bottom: none;
      background: var(--brand-soft);
    }

    .gen-detail-label {
      font-size: 11px;
      font-weight: 700;
      color: var(--muted);
      margin-bottom: 2px;
    }

    .gen-detail-row:last-child .gen-detail-label {
      color: var(--brand);
    }

    .gen-detail-val {
      font-size: 13px;
      font-weight: 700;
      color: var(--ink);
      line-height: 1.4;
    }

    /* =========================================
       5. 아코디언 (안전장치 & 주의사항)
    ========================================= */
    .acc-list {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .acc-item {
      border: 1px solid var(--line);
      border-radius: 12px;
      overflow: hidden;
      background: #FFFFFF;
    }

    .acc-trigger {
      width: 100%;
      background: #FFFFFF;
      border: none;
      padding: 13px 14px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      text-align: left;
      font-size: 13px;
      font-weight: 700;
      color: var(--ink);
      cursor: pointer;
    }

    .acc-arrow {
      font-size: 11px;
      color: var(--muted);
      transition: transform 0.2s ease;
      flex-shrink: 0;
    }

    .acc-item.open .acc-arrow {
      transform: rotate(180deg);
      color: var(--brand);
    }

    .acc-content {
      display: none;
      padding: 0 14px 13px;
      font-size: 12.5px;
      color: #4E5968;
      line-height: 1.55;
      border-top: 1px dashed var(--line);
      padding-top: 10px;
    }

    .acc-item.open .acc-content {
      display: block;
    }

    /* =========================================
       6. 시뮬레이터 입력 폼 & 컨트롤
    ========================================= */
    .step-label {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-size: 13px;
      font-weight: 800;
      color: var(--ink);
      margin-bottom: 10px;
    }

    .step-num {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 20px;
      height: 20px;
      border-radius: 50%;
      background: var(--brand);
      color: #FFFFFF;
      font-size: 11px;
      font-weight: 800;
    }

    .seg-grid-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 7px;
    }

    .seg-grid-3 {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 7px;
    }

    .select-btn {
      border: 1px solid var(--line);
      background: #F8FAFC;
      color: #333D4B;
      border-radius: 11px;
      padding: 10px 8px;
      text-align: center;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .select-btn .sb-title {
      display: block;
      font-size: 12.5px;
      font-weight: 800;
    }

    .select-btn .sb-sub {
      display: block;
      font-size: 10.5px;
      color: var(--muted);
      margin-top: 2px;
    }

    .select-btn.active {
      background: var(--brand-soft);
      border-color: var(--brand);
      color: var(--brand-dark);
      box-shadow: inset 0 0 0 1px var(--brand);
    }

    .select-btn.active .sb-sub {
      color: var(--brand);
      font-weight: 600;
    }

    .form-group {
      margin-bottom: 12px;
    }

    .form-group:last-child {
      margin-bottom: 0;
    }

    .field-label {
      display: block;
      font-size: 12px;
      font-weight: 700;
      color: #4E5968;
      margin-bottom: 5px;
    }

    .form-select, .form-input {
      width: 100%;
      height: 44px;
      border: 1px solid #D1D6DB;
      border-radius: 10px;
      padding: 0 12px;
      font-size: 14px;
      font-weight: 700;
      color: var(--ink);
      background: #FFFFFF;
      outline: none;
    }

    .form-select:focus, .form-input:focus {
      border-color: var(--brand);
      box-shadow: 0 0 0 3px rgba(20, 51, 137, 0.12);
    }

    .input-row-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    .input-unit-wrap {
      position: relative;
    }

    .input-unit-wrap .form-input {
      padding-right: 32px;
      text-align: right;
    }

    .input-unit {
      position: absolute;
      right: 11px;
      top: 50%;
      transform: translateY(-50%);
      font-size: 12px;
      font-weight: 700;
      color: var(--muted);
      pointer-events: none;
    }

    .helper-note {
      font-size: 11.5px;
      color: var(--muted);
      margin-top: 6px;
      line-height: 1.4;
    }

    /* 슬라이더 */
    .slider-block {
      margin-top: 12px;
      padding-top: 12px;
      border-top: 1px solid var(--line);
    }

    .slider-block:first-of-type {
      margin-top: 0;
      padding-top: 0;
      border-top: none;
    }

    .slider-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 6px;
    }

    .slider-title {
      font-size: 12.5px;
      font-weight: 700;
      color: var(--ink);
    }

    .slider-val {
      font-size: 13.5px;
      font-weight: 800;
      color: var(--brand);
    }

    input[type="range"] {
      -webkit-appearance: none;
      appearance: none;
      width: 100%;
      height: 7px;
      background: #DFE4EC;
      border-radius: 999px;
      outline: none;
    }

    input[type="range"]::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 22px;
      height: 22px;
      border-radius: 50%;
      background: var(--brand);
      border: 3px solid #FFFFFF;
      box-shadow: 0 2px 6px rgba(20, 51, 137, 0.35);
      cursor: pointer;
    }

    input[type="range"]::-moz-range-thumb {
      width: 22px;
      height: 22px;
      border-radius: 50%;
      background: var(--brand);
      border: 3px solid #FFFFFF;
      box-shadow: 0 2px 6px rgba(20, 51, 137, 0.35);
      cursor: pointer;
    }

    .preset-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 7px;
      margin-bottom: 14px;
    }

    .preset-btn {
      border: 1px solid var(--line);
      background: #F8FAFC;
      border-radius: 10px;
      padding: 9px 10px;
      text-align: left;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .preset-btn.active {
      background: var(--brand-soft);
      border-color: var(--brand);
    }

    .preset-btn strong {
      display: block;
      font-size: 12px;
      color: var(--ink);
    }

    .preset-btn.active strong {
      color: var(--brand-dark);
    }

    .preset-btn span {
      display: block;
      font-size: 10.5px;
      color: var(--muted);
      margin-top: 2px;
    }

    .hidden-box {
      display: none !important;
    }

    /* =========================================
       7. 시뮬레이션 결과 대시보드 & 순수 CSS 차트
    ========================================= */
    .verdict-banner {
      background: linear-gradient(135deg, #143389 0%, #234BB8 100%);
      color: #FFFFFF;
      border-radius: var(--radius-lg);
      padding: 18px 16px;
      box-shadow: 0 6px 18px rgba(20, 51, 137, 0.22);
    }

    .verdict-kicker {
      font-size: 11.5px;
      font-weight: 700;
      opacity: 0.85;
      margin-bottom: 4px;
    }

    .verdict-title {
      font-size: 18px;
      font-weight: 800;
      line-height: 1.35;
      margin-bottom: 6px;
    }

    .verdict-sub {
      font-size: 13px;
      opacity: 0.92;
      line-height: 1.45;
    }

    .chart-list {
      display: flex;
      flex-direction: column;
      gap: 14px;
      margin-top: 4px;
    }

    .chart-row-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 5px;
      gap: 8px;
    }

    .chart-name {
      font-size: 13px;
      font-weight: 800;
      color: var(--ink);
      display: flex;
      align-items: center;
      gap: 5px;
    }

    .best-tag {
      background: var(--green);
      color: #FFFFFF;
      font-size: 10px;
      font-weight: 800;
      padding: 2px 6px;
      border-radius: 999px;
    }

    .chart-total {
      font-size: 13.5px;
      font-weight: 800;
      color: var(--brand);
    }

    .bar-track {
      width: 100%;
      height: 16px;
      background: #EDF1F7;
      border-radius: 999px;
      overflow: hidden;
      display: flex;
    }

    .bar-seg-prem {
      background: var(--brand);
      height: 100%;
      transition: width 0.3s ease;
    }

    .bar-seg-oop {
      background: #F59E0B;
      height: 100%;
      transition: width 0.3s ease;
    }

    .chart-legend {
      display: flex;
      align-items: center;
      gap: 14px;
      margin-top: 12px;
      padding-top: 10px;
      border-top: 1px solid var(--line);
      font-size: 11.5px;
      color: var(--muted);
    }

    .legend-dot {
      display: inline-block;
      width: 10px;
      height: 10px;
      border-radius: 3px;
      margin-right: 4px;
      vertical-align: middle;
    }

    /* 상세 비교 카드 */
    .result-cards {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .res-card {
      border: 1px solid var(--line);
      border-radius: 14px;
      padding: 14px;
      background: #FFFFFF;
    }

    .res-card.best {
      border: 2px solid var(--brand);
      background: #F9FBFF;
    }

    .res-card-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 10px;
      padding-bottom: 8px;
      border-bottom: 1px solid var(--line);
    }

    .res-card-title {
      font-size: 14px;
      font-weight: 800;
      color: var(--ink);
    }

    .res-card-monthly {
      font-size: 13px;
      font-weight: 800;
      color: var(--brand);
    }

    .res-metrics {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
    }

    .res-metric {
      background: #F6F8FB;
      border-radius: 9px;
      padding: 8px 10px;
    }

    .res-metric.full {
      grid-column: 1 / -1;
      background: var(--brand-soft);
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .rm-label {
      font-size: 11px;
      color: var(--muted);
      font-weight: 600;
    }

    .rm-val {
      font-size: 13.5px;
      font-weight: 800;
      color: var(--ink);
      margin-top: 2px;
    }

    .res-metric.full .rm-label {
      color: var(--brand-dark);
      font-weight: 700;
    }

    .res-metric.full .rm-val {
      color: var(--brand);
      font-size: 15px;
      margin-top: 0;
    }

    .callout-box {
      border-radius: 12px;
      padding: 12px 13px;
      font-size: 12.5px;
      line-height: 1.5;
      margin-top: 10px;
    }

    .callout-box.bep {
      background: var(--amber-bg);
      border: 1px solid #FDE68A;
      color: #78350F;
    }

    .callout-box.cap {
      background: var(--green-bg);
      border: 1px solid #A7F3D0;
      color: #065F46;
    }

    /* =========================================
       8. 하단 공유 카드 & 푸터 & 토스트 & 모달
    ========================================= */
    .share-card {
      margin: 0 16px 14px;
      background: #FFFFFF;
      border: 1px solid var(--brand-border);
      border-radius: var(--radius-lg);
      padding: 16px;
      box-shadow: var(--shadow);
    }

    .share-title {
      font-size: 14.5px;
      font-weight: 800;
      color: var(--ink);
      margin-bottom: 4px;
    }

    .share-desc {
      font-size: 12px;
      color: var(--muted);
      margin-bottom: 12px;
    }

    .share-btns {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
    }

    .btn-share-primary {
      background: var(--brand);
      color: #FFFFFF;
      border: none;
      border-radius: 11px;
      padding: 12px 10px;
      font-size: 13px;
      font-weight: 800;
      cursor: pointer;
    }

    .btn-share-secondary {
      background: var(--brand-soft);
      color: var(--brand);
      border: 1px solid var(--brand-border);
      border-radius: 11px;
      padding: 12px 10px;
      font-size: 13px;
      font-weight: 800;
      cursor: pointer;
    }

    .app-footer {
      padding: 14px 16px 28px;
      text-align: center;
      font-size: 11px;
      color: var(--muted);
      line-height: 1.55;
    }

    /* 토스트 알림 */
    .toast {
      position: fixed;
      left: 50%;
      bottom: 24px;
      transform: translateX(-50%) translateY(20px);
      background: rgba(25, 31, 40, 0.94);
      color: #FFFFFF;
      padding: 11px 18px;
      border-radius: 999px;
      font-size: 12.5px;
      font-weight: 700;
      opacity: 0;
      pointer-events: none;
      transition: all 0.25s ease;
      z-index: 100;
      white-space: nowrap;
      box-shadow: 0 6px 18px rgba(0, 0, 0, 0.2);
    }

    .toast.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }

    /* 수동 복사 바텀 시트 모달 */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.45);
      display: none;
      align-items: flex-end;
      justify-content: center;
      z-index: 120;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal-sheet {
      width: 100%;
      max-width: 430px;
      background: #FFFFFF;
      border-radius: 20px 20px 0 0;
      padding: 20px 18px 26px;
      box-shadow: 0 -6px 24px rgba(0, 0, 0, 0.15);
    }

    .modal-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 10px;
    }

    .modal-title {
      font-size: 15px;
      font-weight: 800;
      color: var(--ink);
    }

    .modal-close {
      background: #F2F4F6;
      border: none;
      border-radius: 50%;
      width: 30px;
      height: 30px;
      font-size: 16px;
      font-weight: 700;
      color: var(--muted);
      cursor: pointer;
    }

    .modal-textarea {
      width: 100%;
      height: 86px;
      border: 1px solid var(--line);
      border-radius: 10px;
      padding: 10px;
      font-size: 12.5px;
      color: var(--ink);
      background: #F8FAFC;
      resize: none;
      margin-bottom: 12px;
      font-family: inherit;
    }

    /* =========================================
       9. 인쇄 / PDF 전용 스타일
    ========================================= */
    @media print {
      html, body {
        background: #FFFFFF !important;
      }
      .app-shell {
        max-width: 100% !important;
        box-shadow: none !important;
        background: #FFFFFF !important;
      }
      .no-print {
        display: none !important;
      }
      .tab-panel {
        display: flex !important;
      }
      .card, .verdict-banner, .res-card {
        break-inside: avoid;
        box-shadow: none !important;
      }
    }
  </style>
</head>
<body>
  <div class="app-shell">
    <!-- 상단 헤더: INCAR 공식 CI 로고 (인라인 SVG) + 인쇄/PDF 버튼 -->
    <header class="app-header">
      <div class="logo-wrap" aria-label="인카다이렉트 공식 로고">
        <svg width="168" height="48" viewBox="0 0 260 76" fill="none" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="INCAR 인생의 카운슬러 대한민국 No.1 금융보험판매전문회사">
          <!-- 상단 슬로건 -->
          <text x="140" y="13" fill="#143389" font-size="11.5" font-weight="800" font-family="-apple-system, BlinkMacSystemFont, 'Apple SD Gothic Neo', 'Malgun Gothic', sans-serif" letter-spacing="-0.3">인생의 카운슬러</text>
          <!-- 좌측 딥 로열 블루 원형 iN 심볼 -->
          <circle cx="34" cy="34" r="27" fill="#143389"/>
          <!-- 원형 안 이탤릭 iN -->
          <circle cx="24.5" cy="18.5" r="3.8" fill="#FFFFFF"/>
          <path d="M20.2 26.5H27.2L22.5 50H15.5L20.2 26.5Z" fill="#FFFFFF"/>
          <path d="M32.2 26.5H39.1L42.5 40.2L45.4 26.5H52.1L47.3 50H40.5L36.9 35.8L34.0 50H27.3L32.2 26.5Z" fill="#FFFFFF"/>
          <!-- 우측 스타일리시 볼드 CAR -->
          <path d="M98 28.5C94.8 26.2 90.8 25 86.2 25C75.5 25 68 31.8 68 41.2C68 50.6 75.5 57.2 86.2 57.2C91.2 57.2 95.3 55.8 98.4 53.3V45.3C95.6 48.0 91.9 49.5 87.3 49.5C81.0 49.5 76.7 46.1 76.7 41.2C76.7 36.2 81.0 32.8 87.3 32.8C91.7 32.8 95.3 34.2 98 36.7V28.5Z" fill="#143389"/>
          <path d="M119.5 25.5H129.2L143.5 56.5H133.9L131.0 49.8H116.8L113.9 56.5H104.5L119.5 25.5ZM123.9 34.4L119.8 43.3H128.1L123.9 34.4Z" fill="#143389"/>
          <path d="M148 25.5H167.2C175.0 25.5 180.0 29.5 180.0 35.8C180.0 40.4 177.2 43.8 172.5 45.2L181.2 56.5H170.8L163.3 46.2H156.8V56.5H148V25.5ZM156.8 32.7V39.3H166.1C169.3 39.3 171.2 38.0 171.2 36.0C171.2 34.0 169.3 32.7 166.1 32.7H156.8Z" fill="#143389"/>
          <!-- 하단 블루 배너 -->
          <rect x="6" y="61" width="212" height="14" rx="3" fill="#143389"/>
          <text x="112" y="71.2" text-anchor="middle" fill="#FFFFFF" font-size="9.5" font-weight="700" font-family="-apple-system, BlinkMacSystemFont, 'Apple SD Gothic Neo', 'Malgun Gothic', sans-serif" letter-spacing="-0.2">대한민국 No.1 금융보험판매전문회사</text>
        </svg>
      </div>
      <button type="button" id="btnPrint" class="btn-print no-print">
        <span>인쇄/PDF</span>
      </button>
    </header>

    <!-- 상단 스티키 2단 탭 -->
    <nav class="sticky-tabs no-print" aria-label="메인 메뉴">
      <div class="tab-track">
        <button type="button" class="tab-btn active" data-tab="guide">장단점 &amp; 핵심 가이드</button>
        <button type="button" class="tab-btn" data-tab="sim">내 상황 맞춤 시뮬레이터</button>
      </div>
    </nav>

    <main class="main-content">
      <!-- =========================================
           TAB 1: 장단점 & 핵심 가이드
      ========================================= -->
      <section id="panel-guide" class="tab-panel active">
        <!-- 히어로 요약 카드 -->
        <div class="card hero-card">
          <span class="hero-badge">2026.11.23 시행 · 최신 공식 기준</span>
          <h1 class="hero-title">내 실손보험, 유지가 유리할까?<br />5세대 전환이 유리할까?</h1>
          <p class="hero-desc">
            초기 1·2세대(2013.03 이전) 가입자를 위한 <strong>선택형 할인특약</strong>과 <strong>5세대 계약전환 3년 50% 할인</strong> 제도를 한눈에 비교하고 내 상황에 맞게 계산해 보세요.
          </p>
        </div>

        <!-- Section A: 초기 1·2세대 가입자의 3가지 선택지 -->
        <div class="card">
          <div class="sec-header">
            <h2 class="sec-title">초기 1·2세대(2013.03 이전) 3가지 선택지</h2>
            <span class="sec-sub">핵심 비교</span>
          </div>

          <!-- ① 그대로 유지 -->
          <div class="choice-card">
            <div class="choice-top">
              <span class="choice-pill">선택지 ①</span>
              <span class="choice-meta">기존 계약 그대로</span>
            </div>
            <div class="choice-title">기존 1·2세대 실손 그대로 유지</div>
            <div class="pro-con">
              <div class="pc-row pro">
                <span class="pc-tag">장점</span>
                <span>가장 넓은 보장 범위와 낮은 자기부담금(0~20%)을 그대로 유지하며 도수치료·비급여 주사·MRI 이용에 유리합니다.</span>
              </div>
              <div class="pc-row con">
                <span class="pc-tag">단점</span>
                <span>갱신 시마다 높은 보험료 인상 부담이 누적되어 병원 이용이 적다면 고정 지출이 커집니다.</span>
              </div>
            </div>
          </div>

          <!-- ② 선택형 할인특약 -->
          <div class="choice-card">
            <div class="choice-top">
              <span class="choice-pill soft">선택지 ②</span>
              <span class="choice-meta">기존 계약 유지 + 일부 제외</span>
            </div>
            <div class="choice-title">선택형 할인특약 (4가지 공식 옵션)</div>
            <div class="opt-grid">
              <div class="opt-box">
                <div class="opt-name">옵션 1</div>
                <div class="opt-desc">도수치료·체외충격파·비급여 주사제 제외</div>
              </div>
              <div class="opt-box">
                <div class="opt-name">옵션 2</div>
                <div class="opt-desc">비급여 MRI·MRA 보장 제외</div>
              </div>
              <div class="opt-box">
                <div class="opt-name">옵션 3</div>
                <div class="opt-desc">급여·비급여 자기부담률 20%로 상향</div>
              </div>
              <div class="opt-box all">
                <div class="opt-name">옵션 4 (전체)</div>
                <div class="opt-desc">옵션 1~3 전체 가입 (최대 할인 적용)</div>
              </div>
            </div>
            <div class="pro-con">
              <div class="pc-row pro">
                <span class="pc-tag">장점</span>
                <span>기존 1·2세대 계약의 큰 틀은 유지하면서 보험료를 절감할 수 있고, <strong>철회기간 포함 언제든지 피보험자별 최초 1회 특약 해지</strong>로 기존 계약 원상 복귀가 가능합니다.</span>
              </div>
              <div class="pc-row con">
                <span class="pc-tag">주의</span>
                <span>청약철회 또는 <strong>특약 해지(최초 1회) 후에는 선택형 할인특약 재가입이 불가</strong>하며, 할인율은 매년 변동될 수 있습니다.</span>
              </div>
            </div>
          </div>

          <!-- ③ 5세대 계약전환 할인 -->
          <div class="choice-card highlight">
            <div class="choice-top">
              <span class="choice-pill brand">선택지 ③ · 3년간 50% 할인</span>
              <span class="choice-meta">~2027.05.22 한시</span>
            </div>
            <div class="choice-title">5세대 실손 계약전환 할인</div>
            <ul class="info-bullets">
              <li><strong>적용 대상:</strong> 2013년 3월 이전 가입한 재가입 주기 없는 1·2세대 실손 계약자</li>
              <li><strong>신청 기간:</strong> 2026.11.23 ~ 2027.05.22 (6개월 한시, 추후 연장 검토)</li>
              <li><strong>할인 혜택:</strong> 전환 후 보상개시일부터 <strong>3년간 5세대 보장보험료 50% 할인</strong> (3년 후 정상가 납입)</li>
              <li><strong>5세대 특징:</strong> 중증 비급여 연간 500만 원 자기부담 상한제, 임신·출산 급여 보장, 비중증 비급여 자기부담 50%(연 1,000만 원 한도), 급여 통원 의료기관별 본인부담 연동(의원 30% / 병원 40% / 종합병원 50% / 상급종합병원 60%)</li>
            </ul>
            <div class="pro-con">
              <div class="pc-row pro">
                <span class="pc-tag">장점</span>
                <span>무심사 전환으로 보험료를 대폭 절감(3년간 반값)하면서 중증 비급여 500만 원 상한제 등 중증 중심 보장을 챙길 수 있습니다.</span>
              </div>
              <div class="pc-row con">
                <span class="pc-tag">단점</span>
                <span>비중증 비급여 자기부담률이 50%로 높아지고 연 1,000만 원으로 한도가 축소되어 도수·주사 등 잦은 이용 시 불리합니다.</span>
              </div>
            </div>
          </div>
        </div>

        <!-- Section B: 1~5세대 핵심 차이 한눈에 보기 -->
        <div class="card">
          <div class="sec-header">
            <h2 class="sec-title">1~5세대 핵심 차이 한눈에 보기</h2>
            <span class="sec-sub">동일 기준 비교</span>
          </div>
          <div class="gen-pills" id="guideGenPills">
            <button type="button" class="gen-pill-btn active" data-ggen="1">1세대</button>
            <button type="button" class="gen-pill-btn" data-ggen="2">2세대</button>
            <button type="button" class="gen-pill-btn" data-ggen="3">3세대</button>
            <button type="button" class="gen-pill-btn" data-ggen="4">4세대</button>
            <button type="button" class="gen-pill-btn" data-ggen="5">5세대</button>
          </div>
          <div class="gen-detail-box" id="guideGenDetail"></div>
        </div>

        <!-- Section C: 꼭 확인해야 할 안전장치 & 주의사항 -->
        <div class="card">
          <div class="sec-header">
            <h2 class="sec-title">꼭 확인해야 할 안전장치 &amp; 주의사항</h2>
          </div>
          <div class="acc-list" id="accList">
            <div class="acc-item open">
              <button type="button" class="acc-trigger">
                <span>1. 강제 전환 오해 해소 (1·2세대 초기)</span>
                <span class="acc-arrow">▼</span>
              </button>
              <div class="acc-content">
                재가입 주기가 없는 1세대 및 2세대 초기(2013.03 이전) 실손보험 가입자에게 5세대로 <strong>강제 전환되는 제도는 없습니다.</strong> 고객 본인의 건강 상태와 보험료 부담을 따져 자율적으로 선택하시면 됩니다.
              </div>
            </div>

            <div class="acc-item">
              <button type="button" class="acc-trigger">
                <span>2. 5세대 전환 소비자보호제도 (숙려·철회권)</span>
                <span class="acc-arrow">▼</span>
              </button>
              <div class="acc-content">
                전환 계약 보상개시일부터 <strong>2영업일간 숙려기간</strong>이 보장되며, 숙려기간 종료 후 <strong>6개월 이내 청약철회</strong>(계약자별 최초 1회)가 가능합니다. 3개월 이내에는 보험사고 여부와 무관하게 철회할 수 있고, 3~6개월 사이는 보험사고가 없는 경우 기존 계약으로 복귀할 수 있습니다.
              </div>
            </div>

            <div class="acc-item">
              <button type="button" class="acc-trigger">
                <span>3. 부당승환 방지 및 할인 제외·종료 조건</span>
                <span class="acc-arrow">▼</span>
              </button>
              <div class="acc-content">
                청약일 직전 6개월부터 청약일 이후 3년 이내에 기존 계약(실손 외 기본계약 및 특약 전부 또는 일부)을 해지하거나 감액할 경우, <strong>5세대 계약전환 50% 할인 대상에서 제외되거나 할인이 즉시 종료</strong>될 수 있으니 주의해야 합니다.
              </div>
            </div>

            <div class="acc-item">
              <button type="button" class="acc-trigger">
                <span>4. 4세대 5년 재가입 도래 고객 안내</span>
                <span class="acc-arrow">▼</span>
              </button>
              <div class="acc-content">
                2021년 7월 이후 가입한 4세대 실손은 <strong>2026년 7월부터 5년 재가입 주기가 순차 도래</strong>합니다. 안내된 유예기간 내에 재가입 절차를 진행해야 별도 심사 없이 무심사로 보장을 이어갈 수 있습니다.
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- =========================================
           TAB 2: 내 상황 맞춤 시뮬레이터
      ========================================= -->
      <section id="panel-sim" class="tab-panel">
        <!-- Step 1: 현재 가입 세대 -->
        <div class="card">
          <div class="step-label"><span class="step-num">1</span>현재 가입 중인 실손 세대</div>
          <div class="seg-grid-2" id="simGenGrid">
            <button type="button" class="select-btn active" data-gen="gen1">
              <span class="sb-title">1세대 (구실손)</span>
              <span class="sb-sub">~2009.09 · 할인 대상</span>
            </button>
            <button type="button" class="select-btn" data-gen="gen2_early">
              <span class="sb-title">2세대 초기</span>
              <span class="sb-sub">~2013.03 · 할인 대상</span>
            </button>
            <button type="button" class="select-btn" data-gen="gen2_late">
              <span class="sb-title">2세대 후기</span>
              <span class="sb-sub">2013.04~ · 15년 주기</span>
            </button>
            <button type="button" class="select-btn" data-gen="gen3">
              <span class="sb-title">3세대 (착한실손)</span>
              <span class="sb-sub">2017.04~ · 15년 주기</span>
            </button>
            <button type="button" class="select-btn" data-gen="gen4" style="grid-column: 1 / -1;">
              <span class="sb-title">4세대 실손 (2021.07~2026.05)</span>
              <span class="sb-sub">2026.07~ 순차 5년 재가입 도래</span>
            </button>
          </div>
        </div>

        <!-- Step 2: KLIA 공식 보험료 불러오기 및 직접 입력 -->
        <div class="card">
          <div class="step-label"><span class="step-num">2</span>월 보험료 입력 (KLIA 공식 예시 지원)</div>
          <div class="form-group">
            <label for="kliaPreset" class="field-label">대표연령·성별 보험료 불러오기 (생명보험협회 공식)</label>
            <select id="kliaPreset" class="form-select">
              <option value="10M">10대 남성</option>
              <option value="10F">10대 여성</option>
              <option value="20M">20대 남성</option>
              <option value="20F">20대 여성</option>
              <option value="30M">30대 남성</option>
              <option value="30F">30대 여성</option>
              <option value="40M">40대 남성</option>
              <option value="40F" selected>40대 여성</option>
              <option value="50M">50대 남성</option>
              <option value="50F">50대 여성</option>
              <option value="60M">60대 남성</option>
              <option value="60F">60대 여성</option>
            </select>
          </div>
          <div class="input-row-2">
            <div class="form-group">
              <label for="inputCurrentPrem" class="field-label">현재 월 보험료</label>
              <div class="input-unit-wrap">
                <input id="inputCurrentPrem" type="number" class="form-input" min="0" step="100" value="98393" />
                <span class="input-unit">원</span>
              </div>
            </div>
            <div class="form-group">
              <label for="inputGen5Prem" class="field-label">5세대 정상 월 보험료</label>
              <div class="input-unit-wrap">
                <input id="inputGen5Prem" type="number" class="form-input" min="0" step="100" value="22800" />
                <span class="input-unit">원</span>
              </div>
            </div>
          </div>
          <p class="helper-note" id="gen5DiscountNote">
            ※ 초기 1·2세대 전환 시 3년간 50% 할인이 적용되어 월 <strong id="gen5HalfDisplay">11,400원</strong>으로 계산됩니다.
          </p>
        </div>

        <!-- Step 3: 선택형 할인특약 (1세대·2세대 초기 전용) -->
        <div class="card" id="step3Card">
          <div class="step-label"><span class="step-num">3</span>선택형 할인특약 옵션 (초기 1·2세대 전용)</div>
          <div class="seg-grid-2" id="discOptGrid">
            <button type="button" class="select-btn" data-opt="opt1">
              <span class="sb-title">옵션 1</span>
              <span class="sb-sub">도수·충격파·주사 제외</span>
            </button>
            <button type="button" class="select-btn" data-opt="opt2">
              <span class="sb-title">옵션 2</span>
              <span class="sb-sub">비급여 MRI·MRA 제외</span>
            </button>
            <button type="button" class="select-btn" data-opt="opt3">
              <span class="sb-title">옵션 3</span>
              <span class="sb-sub">급여·비급여 자기부담 20%</span>
            </button>
            <button type="button" class="select-btn active" data-opt="opt4">
              <span class="sb-title">옵션 4 (전체)</span>
              <span class="sb-sub">옵션 1~3 전체 가입</span>
            </button>
          </div>
          <div class="slider-block" style="margin-top: 14px;">
            <div class="slider-head">
              <span class="slider-title">할인율 직접 조정 (보험사별 상이)</span>
              <span class="slider-val" id="valDiscountRate">35%</span>
            </div>
            <input type="range" id="sliderDiscountRate" min="5" max="45" step="1" value="35" />
          </div>
        </div>

        <!-- Step 4: 연간 예상 병원비 입력 -->
        <div class="card">
          <div class="step-label"><span class="step-num" id="step4Num">4</span>연간 예상 병원비 입력</div>
          <div class="preset-grid" id="medPresetGrid">
            <button type="button" class="preset-btn" data-preset="healthy">
              <strong>건강형</strong>
              <span>병원 거의 안 감</span>
            </button>
            <button type="button" class="preset-btn active" data-preset="normal">
              <strong>일반형</strong>
              <span>가끔 통원·소액 검사</span>
            </button>
            <button type="button" class="preset-btn" data-preset="frequent">
              <strong>잦은 이용형</strong>
              <span>도수·주사·MRI 자주 이용</span>
            </button>
            <button type="button" class="preset-btn" data-preset="severe">
              <strong>중증 대비형</strong>
              <span>암·수술 등 고액 비급여</span>
            </button>
          </div>

          <div class="slider-block">
            <div class="slider-head">
              <span class="slider-title">연간 급여 의료비</span>
              <span class="slider-val" id="valCovered">50만 원</span>
            </div>
            <input type="range" id="sliderCovered" min="0" max="1000" step="10" value="50" />
          </div>

          <div class="slider-block">
            <div class="slider-head">
              <span class="slider-title">연간 중증 비급여 (암·뇌·심장 등)</span>
              <span class="slider-val" id="valSevere">0원</span>
            </div>
            <input type="range" id="sliderSevere" min="0" max="3000" step="50" value="0" />
          </div>

          <div class="slider-block">
            <div class="slider-head">
              <span class="slider-title">연간 비중증 비급여 (도수·주사·MRI 등)</span>
              <span class="slider-val" id="valNonSevere">50만 원</span>
            </div>
            <input type="range" id="sliderNonSevere" min="0" max="1500" step="10" value="50" />
          </div>
        </div>

        <!-- 실시간 결과 대시보드 -->
        <div class="verdict-banner" id="verdictBanner">
          <div class="verdict-kicker">3년 누적 총 지출 기준 맞춤 분석</div>
          <div class="verdict-title" id="verdictTitle">계산 중...</div>
          <div class="verdict-sub" id="verdictSub"></div>
        </div>

        <!-- 순수 CSS 가로 막대 비교 차트 -->
        <div class="card">
          <div class="sec-header">
            <h2 class="sec-title">3년 총 예상 지출 비교 (보험료 + 자기부담금)</h2>
          </div>
          <div class="chart-list" id="chartContainer"></div>
          <div class="chart-legend">
            <span><i class="legend-dot" style="background: var(--brand);"></i>3년 납입 보험료</span>
            <span><i class="legend-dot" style="background: #F59E0B;"></i>3년 예상 자기부담금</span>
          </div>
        </div>

        <!-- 상세 비교 카드 + BEP + 500만 원 상한제 -->
        <div class="card">
          <div class="sec-header">
            <h2 class="sec-title">선택지별 상세 내역</h2>
          </div>
          <div class="result-cards" id="resultCards"></div>
          <div class="callout-box bep" id="bepBox"></div>
          <div class="callout-box cap hidden-box" id="capBox"></div>
        </div>
      </section>
    </main>

    <!-- 하단 공유 카드 (모든 탭에서 노출, 인쇄 시 숨김) -->
    <section class="share-card no-print" aria-label="정보 공유하기">
      <div class="share-title">소중한 분과 정보 나누기</div>
      <p class="share-desc">가족이나 지인에게 5세대 실손보험 비교 시뮬레이터를 공유해 보세요.</p>
      <div class="share-btns">
        <button type="button" id="btnShareNative" class="btn-share-primary">공유하기</button>
        <button type="button" id="btnCopyLink" class="btn-share-secondary">링크 복사</button>
      </div>
    </section>

    <!-- 푸터 -->
    <footer class="app-footer">
      <p><strong>인카다이렉트</strong> · 실손의료보험 비교 안내 시뮬레이터</p>
      <p>본 시뮬레이션은 생명보험협회(KLIA) 및 금융당국 2026.11.23 공시 자료를 바탕으로 한 참고용 예시이며, 실제 보험료와 보장 내용은 가입 보험사 약관 및 상품설명서에 따릅니다.</p>
    </footer>
  </div>

  <!-- 토스트 알림 -->
  <div id="toast" class="toast" role="status" aria-live="polite"></div>

  <!-- 수동 복사 바텀 시트 모달 -->
  <div id="copyModal" class="modal-backdrop no-print" aria-hidden="true">
    <div class="modal-sheet">
      <div class="modal-head">
        <div class="modal-title">공유 링크 수동 복사</div>
        <button type="button" id="btnCloseModal" class="modal-close" aria-label="닫기">×</button>
      </div>
      <p style="font-size:12px; color:var(--muted); margin-bottom:10px;">
        브라우저 보안 정책으로 자동 복사가 제한되었습니다. 아래 내용을 길게 눌러 복사해 주세요.
      </p>
      <textarea id="manualCopyText" class="modal-textarea" readonly></textarea>
      <button type="button" id="btnSelectAllText" class="btn-share-primary" style="width:100%;">전체 선택하기</button>
    </div>
  </div>

  <script>
    (function () {
      'use strict';

      /* =========================================
         1. 데이터 정의 (2026.11.23 KLIA 공식 기준)
      ========================================= */
      var GUIDE_GENS = {
        '1': {
          period: '~2009.09',
          covered: '0% (일부 통원 공제)',
          nonCovered: '0% (일부 통원 공제)',
          cycle: '없음',
          feature: '갱신 폭 큼, 2026.11 선택형 할인특약 및 5세대 전환할인 대상'
        },
        '2': {
          period: '2009.10~2017.03',
          covered: '10~20%',
          nonCovered: '10~20%',
          cycle: '없음(~2013.03), 15년(2013.04~)',
          feature: '2013.03 이전 가입자만 선택형 할인특약 및 5세대 전환할인 대상'
        },
        '3': {
          period: '2017.04~2021.06',
          covered: '10~20%',
          nonCovered: '20~30%',
          cycle: '15년',
          feature: '비급여 3종 특약(도수·주사·MRI) 분리'
        },
        '4': {
          period: '2021.07~2026.05',
          covered: '20%',
          nonCovered: '30%',
          cycle: '5년',
          feature: '2026.07~ 순차 5년 재가입 도래, 비급여 이용량별 차등제 적용'
        },
        '5': {
          period: '2026.05.06~',
          covered: '20% (통원 의원30·병원40·종합50·상급60% 연동)',
          nonCovered: '중증 30% (연 500만 원 상한), 비중증 50% (연 1,000만 원 한도)',
          cycle: '5년',
          feature: '보험료 최저 수준, 중증 중심 보장, 임신·출산 급여 보장'
        }
      };

      // KLIA 공식 대표연령·성별 보험료 (1세대, 2세대, 5세대 정상가, 5세대 전환할인가)
      var KLIA_DATA = {
        '10M': { g1: 25518, g2: 20025, g5: 7026, g5h: 3513 },
        '10F': { g1: 21191, g2: 16340, g5: 5336, g5h: 2668 },
        '20M': { g1: 32683, g2: 25299, g5: 9467, g5h: 4734 },
        '20F': { g1: 40795, g2: 29506, g5: 9549, g5h: 4775 },
        '30M': { g1: 50684, g2: 37912, g5: 12768, g5h: 6384 },
        '30F': { g1: 66129, g2: 48624, g5: 14170, g5h: 7085 },
        '40M': { g1: 66092, g2: 48897, g5: 17299, g5h: 8649 },
        '40F': { g1: 98393, g2: 71966, g5: 22800, g5h: 11400 },
        '50M': { g1: 90817, g2: 67085, g5: 27998, g5h: 13999 },
        '50F': { g1: 138381, g2: 100533, g5: 33463, g5h: 16731 },
        '60M': { g1: 136139, g2: 101235, g5: 44993, g5h: 22497 },
        '60F': { g1: 176982, g2: 126773, g5: 46277, g5h: 23138 }
      };

      // 세대별 기본 자기부담률 및 할인 대상 여부
      var GEN_CONFIG = {
        gen1:       { label: '1세대 유지',      eligible: true,  copayCov: 0.00, copaySev: 0.00, copayNon: 0.00 },
        gen2_early: { label: '2세대 초기 유지', eligible: true,  copayCov: 0.10, copaySev: 0.10, copayNon: 0.10 },
        gen2_late:  { label: '2세대 후기 유지', eligible: false, copayCov: 0.10, copaySev: 0.20, copayNon: 0.20 },
        gen3:       { label: '3세대 유지',      eligible: false, copayCov: 0.10, copaySev: 0.20, copayNon: 0.30 },
        gen4:       { label: '4세대 유지',      eligible: false, copayCov: 0.20, copaySev: 0.30, copayNon: 0.30 }
      };

      // 선택형 할인특약 4가지 공식 옵션
      var DISC_OPTIONS = {
        opt1: { name: '옵션 1 (도수·주사 제외)', defRate: 15, nonExcl: 0.70, minCopay: 0.00 },
        opt2: { name: '옵션 2 (MRI·MRA 제외)',   defRate: 10, nonExcl: 0.30, minCopay: 0.00 },
        opt3: { name: '옵션 3 (자기부담 20%)',   defRate: 20, nonExcl: 0.00, minCopay: 0.20 },
        opt4: { name: '옵션 4 (1~3 전체 가입)',  defRate: 35, nonExcl: 1.00, minCopay: 0.20 }
      };

      // 의료비 프리셋 (단위: 만 원)
      var MED_PRESETS = {
        healthy:  { cov: 10,  sev: 0,    non: 0   },
        normal:   { cov: 50,  sev: 0,    non: 50  },
        frequent: { cov: 100, sev: 0,    non: 350 },
        severe:   { cov: 200, sev: 2200, non: 50  }
      };

      /* =========================================
         2. 상태 객체
      ========================================= */
      var state = {
        gen: 'gen1',
        kliaKey: '40F',
        currentPrem: 98393,
        gen5Prem: 22800,
        discOpt: 'opt4',
        discRate: 35,
        covMan: 50,
        sevMan: 0,
        nonMan: 50
      };

      /* =========================================
         3. 유틸리티 함수
      ========================================= */
      function byId(id) {
        return document.getElementById(id);
      }

      function fmtWon(num) {
        var n = Math.round(Number(num) || 0);
        return n.toLocaleString('ko-KR') + '원';
      }

      function fmtMan(man) {
        var m = Number(man) || 0;
        if (m === 0) return '0원';
        return m.toLocaleString('ko-KR') + '만 원';
      }

      function showToast(msg) {
        var toast = byId('toast');
        if (!toast) return;
        toast.textContent = msg;
        toast.classList.add('show');
        clearTimeout(showToast._timer);
        showToast._timer = setTimeout(function () {
          toast.classList.remove('show');
        }, 2400);
      }

      /* =========================================
         4. Tab 1: 1~5세대 핵심 차이 렌더링
      ========================================= */
      function renderGuideGen(genKey) {
        var d = GUIDE_GENS[genKey];
        var box = byId('guideGenDetail');
        if (!d || !box) return;

        var btns = document.querySelectorAll('#guideGenPills .gen-pill-btn');
        for (var i = 0; i < btns.length; i++) {
          if (btns[i].getAttribute('data-ggen') === genKey) {
            btns[i].classList.add('active');
          } else {
            btns[i].classList.remove('active');
          }
        }

        box.innerHTML =
          '<div class="gen-detail-row">' +
            '<span class="gen-detail-label">판매 시기</span>' +
            '<span class="gen-detail-val">' + d.period + '</span>' +
          '</div>' +
          '<div class="gen-detail-row">' +
            '<span class="gen-detail-label">급여 자기부담률</span>' +
            '<span class="gen-detail-val">' + d.covered + '</span>' +
          '</div>' +
          '<div class="gen-detail-row">' +
            '<span class="gen-detail-label">비급여 자기부담률</span>' +
            '<span class="gen-detail-val">' + d.nonCovered + '</span>' +
          '</div>' +
          '<div class="gen-detail-row">' +
            '<span class="gen-detail-label">재가입 주기</span>' +
            '<span class="gen-detail-val">' + d.cycle + '</span>' +
          '</div>' +
          '<div class="gen-detail-row">' +
            '<span class="gen-detail-label">핵심 특징</span>' +
            '<span class="gen-detail-val">' + d.feature + '</span>' +
          '</div>';
      }

      /* =========================================
         5. Tab 2: KLIA 프리셋 적용 & 시뮬레이션 계산
      ========================================= */
      function applyKliaPreset() {
        var row = KLIA_DATA[state.kliaKey];
        if (!row) return;

        if (state.gen === 'gen1') {
          state.currentPrem = row.g1;
        } else if (state.gen === 'gen2_early' || state.gen === 'gen2_late') {
          state.currentPrem = row.g2;
        } else if (state.gen === 'gen3') {
          state.currentPrem = Math.round(row.g2 * 0.72);
        } else {
          state.currentPrem = Math.round(row.g5 * 1.35);
        }
        state.gen5Prem = row.g5;

        var inCur = byId('inputCurrentPrem');
        var inG5 = byId('inputGen5Prem');
        if (inCur) inCur.value = state.currentPrem;
        if (inG5) inG5.value = state.gen5Prem;
      }

      function renderSimulation() {
        var cfg = GEN_CONFIG[state.gen] || GEN_CONFIG.gen1;
        var opt = DISC_OPTIONS[state.discOpt] || DISC_OPTIONS.opt4;

        // Step 3 표시 여부 (초기 1·2세대 전용)
        var step3Card = byId('step3Card');
        var step4Num = byId('step4Num');
        if (step3Card) {
          if (cfg.eligible) {
            step3Card.classList.remove('hidden-box');
            if (step4Num) step4Num.textContent = '4';
          } else {
            step3Card.classList.add('hidden-box');
            if (step4Num) step4Num.textContent = '3';
          }
        }

        // 5세대 3년 반값 안내
        var g5Monthly3Yr = cfg.eligible ? Math.round(state.gen5Prem * 0.5) : state.gen5Prem;
        var g5Note = byId('gen5DiscountNote');
        if (g5Note) {
          if (cfg.eligible) {
            g5Note.innerHTML = '※ 초기 1·2세대 전환 시 3년간 50% 할인이 적용되어 월 <strong>' + fmtWon(g5Monthly3Yr) + '</strong>으로 계산됩니다.';
          } else {
            g5Note.innerHTML = '※ 2세대 후기·3·4세대는 3년 50% 전환할인 대상이 아니므로 5세대 정상가(월 <strong>' + fmtWon(g5Monthly3Yr) + '</strong>)로 계산됩니다.';
          }
        }

        // 슬라이더 라벨 갱신
        var elRate = byId('valDiscountRate');
        var elCov = byId('valCovered');
        var elSev = byId('valSevere');
        var elNon = byId('valNonSevere');
        if (elRate) elRate.textContent = state.discRate + '%';
        if (elCov) elCov.textContent = fmtMan(state.covMan);
        if (elSev) elSev.textContent = fmtMan(state.sevMan);
        if (elNon) elNon.textContent = fmtMan(state.nonMan);

        var covWon = state.covMan * 10000;
        var sevWon = state.sevMan * 10000;
        var nonWon = state.nonMan * 10000;

        // ① 기존 유지 계산
        var keepPrem3Yr = state.currentPrem * 36;
        var keepAnnualOop = covWon * cfg.copayCov + sevWon * cfg.copaySev + nonWon * cfg.copayNon;
        var keepOop3Yr = keepAnnualOop * 3;
        var keepTotal = keepPrem3Yr + keepOop3Yr;

        // ② 선택형 할인특약 계산 (초기 1·2세대 전용)
        var discMonthly = Math.round(state.currentPrem * (1 - state.discRate / 100));
        var discPrem3Yr = discMonthly * 36;
        var dCovRate = Math.max(cfg.copayCov, opt.minCopay);
        var dSevRate = Math.max(cfg.copaySev, opt.minCopay);
        var dNonBase = Math.max(cfg.copayNon, opt.minCopay);
        var dNonOop = nonWon * opt.nonExcl * 1.0 + nonWon * (1 - opt.nonExcl) * dNonBase;
        var discAnnualOop = covWon * dCovRate + sevWon * dSevRate + dNonOop;
        var discOop3Yr = discAnnualOop * 3;
        var discTotal = discPrem3Yr + discOop3Yr;

        // ③ 5세대 전환 계산
        var g5Prem3Yr = g5Monthly3Yr * 36;
        var g5CovOop = covWon * 0.20;
        var g5SevRawOop = sevWon * 0.30;
        var g5SevOop = Math.min(g5SevRawOop, 5000000); // 중증 비급여 연 500만 원 상한제
        var g5SevCapSavedAnnual = Math.max(0, g5SevRawOop - 5000000);
        // 비중증 비급여: 자기부담 50%, 연 1,000만 원 보장 한도
        var g5NonBenefit = Math.min(nonWon * 0.50, 10000000);
        var g5NonOop = nonWon - g5NonBenefit;
        var g5AnnualOop = g5CovOop + g5SevOop + g5NonOop;
        var g5Oop3Yr = g5AnnualOop * 3;
        var g5Total = g5Prem3Yr + g5Oop3Yr;

        // 비교 목록 구성
        var items = [
          {
            id: 'keep',
            title: '① ' + cfg.label,
            monthly: state.currentPrem,
            prem3Yr: keepPrem3Yr,
            annualOop: keepAnnualOop,
            oop3Yr: keepOop3Yr,
            total: keepTotal
          }
        ];

        if (cfg.eligible) {
          items.push({
            id: 'discount',
            title: '② 선택형 할인특약 (' + opt.name.split(' ')[0] + ' ' + opt.name.split(' ')[1] + ')',
            monthly: discMonthly,
            prem3Yr: discPrem3Yr,
            annualOop: discAnnualOop,
            oop3Yr: discOop3Yr,
            total: discTotal
          });
        }

        items.push({
          id: 'gen5',
          title: cfg.eligible ? '③ 5세대 전환 (3년 50% 할인)' : '② 5세대 전환 (정상가)',
          monthly: g5Monthly3Yr,
          prem3Yr: g5Prem3Yr,
          annualOop: g5AnnualOop,
          oop3Yr: g5Oop3Yr,
          total: g5Total
        });

        // 최적안 & 최댓값 찾기
        var best = items[0];
        var maxTotal = items[0].total;
        for (var i = 1; i < items.length; i++) {
          if (items[i].total < best.total) best = items[i];
          if (items[i].total > maxTotal) maxTotal = items[i].total;
        }
        if (maxTotal <= 0) maxTotal = 1;

        // 1) Verdict 배너 업데이트
        var vTitle = byId('verdictTitle');
        var vSub = byId('verdictSub');
        var diffFromKeep = keepTotal - best.total;
        if (vTitle && vSub) {
          vTitle.textContent = best.title + ' 가장 유리';
          if (best.id === 'keep') {
            vSub.textContent = '예상 의료비 이용량이 높아 기존 계약을 유지하는 것이 3년간 가장 경제적입니다.';
          } else {
            vSub.textContent = '기존 유지 대비 3년간 약 ' + fmtWon(diffFromKeep) + ' 절감 효과가 예상됩니다.';
          }
        }

        // 2) 순수 CSS 가로 막대 차트 렌더링
        var chartEl = byId('chartContainer');
        if (chartEl) {
          var chartHtml = '';
          for (var j = 0; j < items.length; j++) {
            var it = items[j];
            var isBest = it.id === best.id;
            var premPct = Math.round((it.prem3Yr / maxTotal) * 100);
            var oopPct = Math.round((it.oop3Yr / maxTotal) * 100);
            if (premPct + oopPct > 100) oopPct = Math.max(0, 100 - premPct);

            chartHtml +=
              '<div class="chart-row">' +
                '<div class="chart-row-top">' +
                  '<span class="chart-name">' + it.title + (isBest ? ' <span class="best-tag">최저 지출</span>' : '') + '</span>' +
                  '<span class="chart-total">' + fmtWon(it.total) + '</span>' +
                '</div>' +
                '<div class="bar-track">' +
                  '<div class="bar-seg-prem" style="width:' + premPct + '%"></div>' +
                  '<div class="bar-seg-oop" style="width:' + oopPct + '%"></div>' +
                '</div>' +
              '</div>';
          }
          chartEl.innerHTML = chartHtml;
        }

        // 3) 상세 내역 카드 렌더링
        var cardsEl = byId('resultCards');
        if (cardsEl) {
          var cardsHtml = '';
          for (var k = 0; k < items.length; k++) {
            var c = items[k];
            var cBest = c.id === best.id;
            cardsHtml +=
              '<div class="res-card' + (cBest ? ' best' : '') + '">' +
                '<div class="res-card-head">' +
                  '<span class="res-card-title">' + c.title + '</span>' +
                  '<span class="res-card-monthly">월 ' + fmtWon(c.monthly) + '</span>' +
                '</div>' +
                '<div class="res-metrics">' +
                  '<div class="res-metric">' +
                    '<div class="rm-label">3년 납입 보험료</div>' +
                    '<div class="rm-val">' + fmtWon(c.prem3Yr) + '</div>' +
                  '</div>' +
                  '<div class="res-metric">' +
                    '<div class="rm-label">연 예상 자기부담금</div>' +
                    '<div class="rm-val">' + fmtWon(c.annualOop) + '</div>' +
                  '</div>' +
                  '<div class="res-metric full">' +
                    '<span class="rm-label">3년 총 예상 지출</span>' +
                    '<span class="rm-val">' + fmtWon(c.total) + '</span>' +
                  '</div>' +
                '</div>' +
              '</div>';
          }
          cardsEl.innerHTML = cardsHtml;
        }

        // 4) 손익분기점(BEP) 안내
        var bepBox = byId('bepBox');
        if (bepBox) {
          var annualPremSaved = (state.currentPrem - g5Monthly3Yr) * 12;
          if (annualPremSaved > 0) {
            var copayDiffNon = Math.max(0.1, 0.50 - cfg.copayNon);
            var bepNonWon = Math.round(annualPremSaved / copayDiffNon);
            bepBox.innerHTML =
              '<strong>손익분기점(BEP) 참고:</strong> 5세대 전환으로 아끼는 연간 보험료는 약 <strong>' + fmtWon(annualPremSaved) + '</strong>입니다. ' +
              '연간 비중증 비급여 병원비가 약 <strong>' + fmtWon(bepNonWon) + '</strong> 이하라면 5세대 전환이 보험료 절감 측면에서 유리합니다.';
          } else {
            bepBox.innerHTML =
              '<strong>손익분기점(BEP) 참고:</strong> 현재 입력된 보험료 기준으로는 5세대 전환 시 보험료 절감 폭이 없거나 적으므로 기존 계약 유지를 우선 검토하세요.';
          }
        }

        // 5) 5세대 중증 비급여 연 500만 원 상한제 효과
        var capBox = byId('capBox');
        if (capBox) {
          if (g5SevCapSavedAnnual > 0) {
            capBox.classList.remove('hidden-box');
            capBox.innerHTML =
              '<strong>5세대 중증 비급여 500만 원 상한제 효과:</strong> 연간 중증 비급여 의료비(' + fmtMan(state.sevMan) + ')의 30%(' + fmtWon(g5SevRawOop) + ') 중 상한액 500만 원을 초과하는 <strong>연 ' + fmtWon(g5SevCapSavedAnnual) + '</strong>(3년 ' + fmtWon(g5SevCapSavedAnnual * 3) + ')의 본인부담이 절감되었습니다.';
          } else {
            capBox.classList.add('hidden-box');
          }
        }
      }

      /* =========================================
         6. 공유하기 & 링크 복사 (안전 폴백)
      ========================================= */
      function getShareText() {
        var url = '';
        try {
          url = window.location.href;
        } catch (e) {
          url = '';
        }
        var base = '[인카다이렉트] 내 실손보험 유지 vs 5세대 전환 비교 시뮬레이터 (2026.11 최신 기준)';
        if (url && url.indexOf('http') === 0) {
          return base + '\n' + url;
        }
        return base;
      }

      function openManualModal(text) {
        var modal = byId('copyModal');
        var area = byId('manualCopyText');
        if (!modal || !area) return;
        area.value = text;
        modal.classList.add('open');
        modal.setAttribute('aria-hidden', 'false');
      }

      function closeManualModal() {
        var modal = byId('copyModal');
        if (!modal) return;
        modal.classList.remove('open');
        modal.setAttribute('aria-hidden', 'true');
      }

      function fallbackCopy(text) {
        try {
          var ta = document.createElement('textarea');
          ta.value = text;
          ta.setAttribute('readonly', '');
          ta.style.position = 'fixed';
          ta.style.opacity = '0';
          document.body.appendChild(ta);
          ta.select();
          var ok = document.execCommand('copy');
          document.body.removeChild(ta);
          if (ok) {
            showToast('공유 링크가 복사되었습니다.');
            return;
          }
        } catch (e) {
          // 폴백 실패 시 수동 모달 오픈
        }
        openManualModal(text);
      }

      function copyLinkAction() {
        var text = getShareText();
        if (navigator.clipboard && typeof navigator.clipboard.writeText === 'function') {
          navigator.clipboard.writeText(text).then(function () {
            showToast('공유 링크가 복사되었습니다.');
          }).catch(function () {
            fallbackCopy(text);
          });
        } else {
          fallbackCopy(text);
        }
      }

      function nativeShareAction() {
        var text = getShareText();
        if (navigator.share && typeof navigator.share === 'function') {
          var shareData = {
            title: '인카다이렉트 실손보험 5세대 비교 시뮬레이터',
            text: text
          };
          try {
            if (window.location.href && window.location.href.indexOf('http') === 0) {
              shareData.url = window.location.href;
            }
          } catch (e) {}

          navigator.share(shareData).catch(function (err) {
            if (err && err.name === 'AbortError') return;
            copyLinkAction();
          });
        } else {
          copyLinkAction();
        }
      }

      /* =========================================
         7. 이벤트 바인딩 및 초기화
      ========================================= */
      function init() {
        // 인쇄/PDF 버튼
        var btnPrint = byId('btnPrint');
        if (btnPrint) {
          btnPrint.addEventListener('click', function () {
            window.print();
          });
        }

        // 메인 2단 탭 전환
        var tabBtns = document.querySelectorAll('.tab-btn');
        for (var i = 0; i < tabBtns.length; i++) {
          tabBtns[i].addEventListener('click', function () {
            var target = this.getAttribute('data-tab');
            for (var j = 0; j < tabBtns.length; j++) {
              tabBtns[j].classList.toggle('active', tabBtns[j] === this);
            }
            var pGuide = byId('panel-guide');
            var pSim = byId('panel-sim');
            if (pGuide) pGuide.classList.toggle('active', target === 'guide');
            if (pSim) pSim.classList.toggle('active', target === 'sim');
            window.scrollTo(0, 0);
          });
        }

        // Tab 1: 1~5세대 필 탭
        var gBtns = document.querySelectorAll('#guideGenPills .gen-pill-btn');
        for (var g = 0; g < gBtns.length; g++) {
          gBtns[g].addEventListener('click', function () {
            renderGuideGen(this.getAttribute('data-ggen'));
          });
        }

        // Tab 1: 아코디언
        var accTriggers = document.querySelectorAll('#accList .acc-trigger');
        for (var a = 0; a < accTriggers.length; a++) {
          accTriggers[a].addEventListener('click', function () {
            var item = this.parentElement;
            if (item) item.classList.toggle('open');
          });
        }

        // Tab 2: Step 1 세대 선택
        var simGenBtns = document.querySelectorAll('#simGenGrid .select-btn');
        for (var s = 0; s < simGenBtns.length; s++) {
          simGenBtns[s].addEventListener('click', function () {
            state.gen = this.getAttribute('data-gen');
            for (var x = 0; x < simGenBtns.length; x++) {
              simGenBtns[x].classList.toggle('active', simGenBtns[x] === this);
            }
            applyKliaPreset();
            renderSimulation();
          });
        }

        // Tab 2: Step 2 KLIA 선택 및 직접 입력
        var kliaSelect = byId('kliaPreset');
        if (kliaSelect) {
          kliaSelect.addEventListener('change', function () {
            state.kliaKey = this.value;
            applyKliaPreset();
            renderSimulation();
          });
        }

        var inCur = byId('inputCurrentPrem');
        if (inCur) {
          inCur.addEventListener('input', function () {
            state.currentPrem = Math.max(0, Number(this.value) || 0);
            renderSimulation();
          });
        }

        var inG5 = byId('inputGen5Prem');
        if (inG5) {
          inG5.addEventListener('input', function () {
            state.gen5Prem = Math.max(0, Number(this.value) || 0);
            renderSimulation();
          });
        }

        // Tab 2: Step 3 선택형 할인특약 옵션 & 슬라이더
        var discBtns = document.querySelectorAll('#discOptGrid .select-btn');
        var sliderDisc = byId('sliderDiscountRate');
        for (var d = 0; d < discBtns.length; d++) {
          discBtns[d].addEventListener('click', function () {
            state.discOpt = this.getAttribute('data-opt');
            for (var x = 0; x < discBtns.length; x++) {
              discBtns[x].classList.toggle('active', discBtns[x] === this);
            }
            var optObj = DISC_OPTIONS[state.discOpt];
            if (optObj) {
              state.discRate = optObj.defRate;
              if (sliderDisc) sliderDisc.value = state.discRate;
            }
            renderSimulation();
          });
        }

        if (sliderDisc) {
          sliderDisc.addEventListener('input', function () {
            state.discRate = Number(this.value) || 5;
            renderSimulation();
          });
        }

        // Tab 2: Step 4 의료비 프리셋 & 슬라이더
        var presetBtns = document.querySelectorAll('#medPresetGrid .preset-btn');
        var sCov = byId('sliderCovered');
        var sSev = byId('sliderSevere');
        var sNon = byId('sliderNonSevere');

        for (var p = 0; p < presetBtns.length; p++) {
          presetBtns[p].addEventListener('click', function () {
            var key = this.getAttribute('data-preset');
            var preset = MED_PRESETS[key];
            if (!preset) return;
            for (var x = 0; x < presetBtns.length; x++) {
              presetBtns[x].classList.toggle('active', presetBtns[x] === this);
            }
            state.covMan = preset.cov;
            state.sevMan = preset.sev;
            state.nonMan = preset.non;
            if (sCov) sCov.value = state.covMan;
            if (sSev) sSev.value = state.sevMan;
            if (sNon) sNon.value = state.nonMan;
            renderSimulation();
          });
        }

        function clearPresetActive() {
          for (var x = 0; x < presetBtns.length; x++) {
            presetBtns[x].classList.remove('active');
          }
        }

        if (sCov) {
          sCov.addEventListener('input', function () {
            state.covMan = Number(this.value) || 0;
            clearPresetActive();
            renderSimulation();
          });
        }
        if (sSev) {
          sSev.addEventListener('input', function () {
            state.sevMan = Number(this.value) || 0;
            clearPresetActive();
            renderSimulation();
          });
        }
        if (sNon) {
          sNon.addEventListener('input', function () {
            state.nonMan = Number(this.value) || 0;
            clearPresetActive();
            renderSimulation();
          });
        }

        // 공유하기 & 링크 복사 & 모달
        var btnShare = byId('btnShareNative');
        var btnCopy = byId('btnCopyLink');
        var btnCloseModal = byId('btnCloseModal');
        var btnSelectAll = byId('btnSelectAllText');
        var copyModal = byId('copyModal');

        if (btnShare) btnShare.addEventListener('click', nativeShareAction);
        if (btnCopy) btnCopy.addEventListener('click', copyLinkAction);
        if (btnCloseModal) btnCloseModal.addEventListener('click', closeManualModal);
        if (copyModal) {
          copyModal.addEventListener('click', function (e) {
            if (e.target === copyModal) closeManualModal();
          });
        }
        if (btnSelectAll) {
          btnSelectAll.addEventListener('click', function () {
            var area = byId('manualCopyText');
            if (area) {
              area.focus();
              area.select();
              showToast('텍스트가 선택되었습니다. 복사해 주세요.');
            }
          });
        }

        // 초기 렌더링 실행
        renderGuideGen('1');
        applyKliaPreset();
        renderSimulation();
      }

      if (document.readyState === 'loading') {
        document.addEventListener('DOMContentLoaded', init);
      } else {
        init();
      }
    })();
  </script>
</body>
</html>