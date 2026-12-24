<!doctype html>
<html lang="th">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>คำนวณวันที่ 10 และ 12 ของรอบเดือน</title>
  <style>
    :root {
      --bg: #faf8f9;
      --surface: #ffffff;
      --surface-soft: #fdf2f6;
      --border: #e6dfe4;
      --ink: #1e222b;
      --muted: #646a78;
      --brand: #be185d;
      --brand-hover: #9d174d;
      --brand-soft: #fce7f3;
      --brand-ink: #ffffff;
      --alert-bg: #fff7ed;
      --alert-border: #fb923c;
      --alert-ink: #9a3412;
      --alert-badge: #ffedd5;
      --ok-bg: #f0fdf4;
      --ok-border: #86efac;
      --ok-ink: #166534;
      --ok-badge: #dcfce7;
      --radius: 14px;
      --radius-sm: 10px;
      --shadow: 0 1px 3px rgba(30, 34, 43, 0.06), 0 4px 14px rgba(30, 34, 43, 0.04);
      --font: "Noto Sans Thai", "Sarabun", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: var(--font);
      color: var(--ink);
      background: var(--bg);
      line-height: 1.6;
      -webkit-font-smoothing: antialiased;
    }

    .container {
      max-width: 880px;
      margin: 0 auto;
      padding: 24px 16px 48px;
    }

    .header {
      margin-bottom: 24px;
    }

    .header h1 {
      margin: 0 0 6px;
      font-size: clamp(22px, 4vw, 28px);
      font-weight: 700;
      letter-spacing: -0.01em;
      color: var(--ink);
    }

    .header p {
      margin: 0;
      font-size: 15px;
      color: var(--muted);
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      padding: 24px;
    }

    .input-card {
      margin-bottom: 20px;
    }

    .input-row {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    @media (min-width: 640px) {
      .input-row {
        flex-direction: row;
        align-items: flex-end;
        justify-content: space-between;
        gap: 20px;
      }
    }

    .field {
      flex: 1;
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .field label {
      font-size: 15px;
      font-weight: 600;
      color: var(--ink);
    }

    .date-input {
      font-family: inherit;
      font-size: 16px;
      color: var(--ink);
      background: var(--surface);
      border: 1.5px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 11px 14px;
      width: 100%;
      min-height: 46px;
      transition: border-color 0.15s ease, box-shadow 0.15s ease;
    }

    .date-input:hover {
      border-color: #cbd5e1;
    }

    .date-input:focus {
      outline: none;
      border-color: var(--brand);
      box-shadow: 0 0 0 3px rgba(190, 24, 93, 0.14);
    }

    .rule-note {
      font-size: 13px;
      color: var(--muted);
      background: var(--surface-soft);
      border: 1px solid #f5d0e2;
      border-radius: var(--radius-sm);
      padding: 10px 14px;
      margin: 0;
    }

    .rule-note strong {
      color: var(--brand);
    }

    .btn-clear {
      font-family: inherit;
      font-size: 14px;
      font-weight: 500;
      color: var(--muted);
      background: transparent;
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 10px 16px;
      min-height: 46px;
      cursor: pointer;
      transition: background-color 0.15s ease, color 0.15s ease, border-color 0.15s ease;
      white-space: nowrap;
    }

    .btn-clear:hover {
      background: #f3f4f6;
      color: var(--ink);
    }

    .btn-clear:focus-visible {
      outline: 2px solid var(--brand);
      outline-offset: 2px;
    }

    .empty-state {
      text-align: center;
      padding: 40px 24px;
      color: var(--muted);
    }

    .empty-icon {
      width: 48px;
      height: 48px;
      margin: 0 auto 12px;
      border-radius: 50%;
      background: var(--brand-soft);
      color: var(--brand);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 22px;
    }

    .empty-state h2 {
      margin: 0 0 6px;
      font-size: 17px;
      font-weight: 600;
      color: var(--ink);
    }

    .empty-state p {
      margin: 0;
      font-size: 14px;
    }

    .alert-banner {
      display: flex;
      align-items: flex-start;
      gap: 12px;
      background: var(--alert-bg);
      border: 1.5px solid var(--alert-border);
      border-radius: var(--radius);
      padding: 16px 20px;
      margin-bottom: 20px;
      color: var(--alert-ink);
    }

    .alert-banner-icon {
      font-size: 22px;
      line-height: 1.2;
      flex-shrink: 0;
    }

    .alert-banner-title {
      font-size: 16px;
      font-weight: 700;
      margin: 0 0 4px;
    }

    .alert-banner-list {
      margin: 0;
      padding-left: 18px;
      font-size: 14px;
    }

    .results-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 16px;
      margin-bottom: 20px;
    }

    @media (min-width: 640px) {
      .results-grid {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    .result-card {
      position: relative;
      display: flex;
      flex-direction: column;
      gap: 12px;
      transition: border-color 0.15s ease;
    }

    .result-card.is-holiday {
      background: linear-gradient(180deg, #fffaf5 0%, #ffffff 42%);
      border-color: var(--alert-border);
    }

    .result-card.is-workday {
      border-color: var(--border);
    }

    .result-label {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }

    .day-tag {
      font-size: 13px;
      font-weight: 700;
      color: var(--brand);
      background: var(--brand-soft);
      padding: 4px 10px;
      border-radius: 999px;
    }

    .offset-tag {
      font-size: 12px;
      color: var(--muted);
    }

    .result-date {
      font-size: 21px;
      font-weight: 700;
      color: var(--ink);
      margin: 0;
      line-height: 1.35;
    }

    .status-box {
      border-radius: var(--radius-sm);
      padding: 12px 14px;
      font-size: 14px;
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .status-box.holiday {
      background: var(--alert-badge);
      color: var(--alert-ink);
      border: 1px solid #fdba74;
    }

    .status-box.workday {
      background: var(--ok-bg);
      color: var(--ok-ink);
      border: 1px solid var(--ok-border);
    }

    .status-title {
      font-weight: 700;
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .status-detail {
      font-size: 13px;
      margin: 0;
    }

    .timeline-card {
      padding: 20px 24px;
    }

    .timeline-header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      margin-bottom: 14px;
    }

    .timeline-title {
      font-size: 15px;
      font-weight: 600;
      margin: 0;
    }

    .timeline-start {
      font-size: 13px;
      color: var(--muted);
    }

    .cycle-strip {
      display: grid;
      grid-template-columns: repeat(6, 1fr);
      gap: 8px;
    }

    @media (min-width: 640px) {
      .cycle-strip {
        grid-template-columns: repeat(12, 1fr);
      }
    }

    .cycle-cell {
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 8px 4px;
      text-align: center;
      background: #fafafa;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 2px;
    }

    .cycle-cell .c-num {
      font-size: 11px;
      font-weight: 600;
      color: var(--muted);
    }

    .cycle-cell .c-date {
      font-size: 12px;
      font-weight: 600;
      color: var(--ink);
    }

    .cycle-cell.day-1 {
      background: var(--brand-soft);
      border-color: #f472b6;
    }

    .cycle-cell.day-1 .c-num {
      color: var(--brand);
    }

    .cycle-cell.target {
      background: #eff6ff;
      border-color: #60a5fa;
    }

    .cycle-cell.target .c-num {
      color: #1d4ed8;
    }

    .cycle-cell.target.is-holiday {
      background: var(--alert-badge);
      border-color: var(--alert-border);
    }

    .cycle-cell.target.is-holiday .c-num {
      color: var(--alert-ink);
    }

    .footnote {
      margin-top: 16px;
      font-size: 12.5px;
      color: var(--muted);
      line-height: 1.5;
    }

    .hidden {
      display: none !important;
    }
  </style>
</head>
<body>
  <main class="container">
    <header class="header">
      <h1>คำนวณวันที่ 10 และ 12 ของรอบเดือน</h1>
      <p>ระบุวันแรกที่ประจำเดือนมา เพื่อดูวันที่ 10 และวันที่ 12 ของรอบเดือน พร้อมแจ้งเตือนเมื่อตรงกับวันหยุด</p>
    </header>

    <section class="card input-card" aria-label="กรอกวันที่ประจำเดือนมา">
      <div class="input-row">
        <div class="field">
          <label for="period-date">วันที่ประจำเดือนมา (วันแรกของรอบเดือน)</label>
          <input id="period-date" class="date-input" type="date">
        </div>
        <button id="clear-btn" class="btn-clear hidden" type="button">ล้างวันที่</button>
      </div>
      <p class="rule-note" style="margin-top: 14px;">
        <strong>เกณฑ์การนับ:</strong> นับวันที่ประจำเดือนมาเป็น <strong>วันที่ 1 ของรอบเดือน</strong> (วันที่ 10 = +9 วัน, วันที่ 12 = +11 วัน)
      </p>
    </section>

    <section id="empty-state" class="card empty-state" aria-live="polite">
      <div class="empty-icon" aria-hidden="true">📅</div>
      <h2>ยังไม่ได้เลือกวันที่ประจำเดือนมา</h2>
      <p>กรุณาเลือกวันที่ในช่องด้านบน ระบบจะคำนวณวันที่ 10 และวันที่ 12 พร้อมตรวจสอบวันหยุดให้อัตโนมัติ</p>
    </section>

    <section id="results-area" class="hidden" aria-live="polite">
      <div id="holiday-alert-banner" class="alert-banner hidden" role="alert">
        <div class="alert-banner-icon" aria-hidden="true">⚠️</div>
        <div>
          <p class="alert-banner-title">แจ้งเตือน: มีวันที่ตรงกับวันหยุด</p>
          <ul id="holiday-alert-list" class="alert-banner-list"></ul>
        </div>
      </div>

      <div class="results-grid">
        <article id="card-day10" class="card result-card">
          <div class="result-label">
            <span class="day-tag">วันที่ 10 ของรอบเดือน</span>
            <span class="offset-tag">นับจากวันแรก +9 วัน</span>
          </div>
          <p id="date-day10" class="result-date">—</p>
          <div id="status-day10" class="status-box"></div>
        </article>

        <article id="card-day12" class="card result-card">
          <div class="result-label">
            <span class="day-tag">วันที่ 12 ของรอบเดือน</span>
            <span class="offset-tag">นับจากวันแรก +11 วัน</span>
          </div>
          <p id="date-day12" class="result-date">—</p>
          <div id="status-day12" class="status-box"></div>
        </article>
      </div>

      <section class="card timeline-card" aria-label="ภาพรวม 12 วันแรกของรอบเดือน">
        <div class="timeline-header">
          <h2 class="timeline-title">ภาพรวมรอบเดือน (วันที่ 1 – 12)</h2>
          <span id="start-date-display" class="timeline-start"></span>
        </div>
        <div id="cycle-strip" class="cycle-strip"></div>
        <p id="holiday-footnote" class="footnote"></p>
      </section>
    </section>
  </main>

  <script>
    (function () {
      // วันหยุดราชการ/วันหยุดนักขัตฤกษ์ไทย พ.ศ. 2568–2570 (2025–2027)
      const PUBLIC_HOLIDAYS = {
        // 2568 (2025)
        "2025-01-01": "วันขึ้นปีใหม่",
        "2025-02-12": "วันมาฆบูชา",
        "2025-04-06": "วันจักรี",
        "2025-04-07": "วันหยุดชดเชยวันจักรี",
        "2025-04-13": "วันสงกรานต์",
        "2025-04-14": "วันสงกรานต์",
        "2025-04-15": "วันสงกรานต์",
        "2025-04-16": "วันหยุดชดเชยวันสงกรานต์",
        "2025-05-01": "วันแรงงานแห่งชาติ",
        "2025-05-04": "วันฉัตรมงคล",
        "2025-05-05": "วันหยุดชดเชยวันฉัตรมงคล",
        "2025-05-09": "วันพืชมงคล (วันหยุดราชการ)",
        "2025-05-11": "วันวิสาขบูชา",
        "2025-05-12": "วันหยุดชดเชยวันวิสาขบูชา",
        "2025-06-02": "วันหยุดราชการกรณีพิเศษ",
        "2025-06-03": "วันเฉลิมพระชนมพรรษาสมเด็จพระนางเจ้าฯ พระบรมราชินี",
        "2025-08-11": "วันหยุดราชการกรณีพิเศษ",
        "2025-08-12": "วันแม่แห่งชาติ",
        "2025-10-13": "วันนวมินทรมหาราช",
        "2025-10-23": "วันปิยมหาราช",
        "2025-12-05": "วันพ่อแห่งชาติ",
        "2025-12-10": "วันรัฐธรรมนูญ",
        "2025-12-31": "วันสิ้นปี",

        // 2569 (2026) - ครบถ้วน
        "2026-01-01": "วันขึ้นปีใหม่",
        "2026-01-02": "วันหยุดทำการเพิ่มเป็นกรณีพิเศษ",
        "2026-03-03": "วันมาฆบูชา",
        "2026-04-06": "วันจักรี",
        "2026-04-13": "วันสงกรานต์",
        "2026-04-14": "วันสงกรานต์",
        "2026-04-15": "วันสงกรานต์",
        "2026-05-01": "วันแรงงานแห่งชาติ (ภาคเอกชน/ธนาคาร)",
        "2026-05-04": "วันฉัตรมงคล",
        "2026-05-13": "วันพืชมงคล (วันหยุดราชการ)",
        "2026-05-31": "วันวิสาขบูชา",
        "2026-06-01": "วันหยุดชดเชยวันวิสาขบูชา",
        "2026-06-03": "วันเฉลิมพระชนมพรรษาสมเด็จพระนางเจ้าฯ พระบรมราชินี",
        "2026-07-28": "วันเฉลิมพระชนมพรรษาพระบาทสมเด็จพระเจ้าอยู่หัว",
        "2026-07-29": "วันอาสาฬหบูชา",
        "2026-07-30": "วันเข้าพรรษา (วันหยุดราชการ)",
        "2026-08-12": "วันแม่แห่งชาติ",
        "2026-10-13": "วันนวมินทรมหาราช",
        "2026-10-23": "วันปิยมหาราช",
        "2026-12-05": "วันพ่อแห่งชาติ",
        "2026-12-07": "วันหยุดชดเชยวันพ่อแห่งชาติ",
        "2026-12-10": "วันรัฐธรรมนูญ",
        "2026-12-16": "วันหยุดราชการกรณีพิเศษ",
        "2026-12-31": "วันสิ้นปี",

        // 2570 (2027) - ตามปฏิทินวันหยุดไทยและประกาศ ธปท.
        "2027-01-01": "วันขึ้นปีใหม่",
        "2027-02-21": "วันมาฆบูชา",
        "2027-02-22": "วันหยุดชดเชยวันมาฆบูชา",
        "2027-04-06": "วันจักรี",
        "2027-04-13": "วันสงกรานต์",
        "2027-04-14": "วันสงกรานต์",
        "2027-04-15": "วันสงกรานต์",
        "2027-05-01": "วันแรงงานแห่งชาติ",
        "2027-05-03": "วันหยุดชดเชยวันแรงงานแห่งชาติ (ภาคเอกชน/ธนาคาร)",
        "2027-05-04": "วันฉัตรมงคล",
        "2027-05-20": "วันวิสาขบูชา",
        "2027-06-03": "วันเฉลิมพระชนมพรรษาสมเด็จพระนางเจ้าฯ พระบรมราชินี",
        "2027-07-18": "วันอาสาฬหบูชา",
        "2027-07-19": "วันหยุดชดเชยวันอาสาฬหบูชา / วันเข้าพรรษา",
        "2027-07-28": "วันเฉลิมพระชนมพรรษาพระบาทสมเด็จพระเจ้าอยู่หัว",
        "2027-08-12": "วันแม่แห่งชาติ",
        "2027-10-13": "วันนวมินทรมหาราช",
        "2027-10-23": "วันปิยมหาราช",
        "2027-10-25": "วันหยุดชดเชยวันปิยมหาราช",
        "2027-12-05": "วันพ่อแห่งชาติ",
        "2027-12-06": "วันหยุดชดเชยวันพ่อแห่งชาติ",
        "2027-12-10": "วันรัฐธรรมนูญ",
        "2027-12-31": "วันสิ้นปี"
      };

      // วันหยุดประจำปีที่ตรงกับวันที่เดิมทุกปี (ใช้เสริมกรณีเลือกปีอื่นนอกจาก 2569)
      const FIXED_ANNUAL_HOLIDAYS = {
        "01-01": "วันขึ้นปีใหม่",
        "04-06": "วันจักรี",
        "04-13": "วันสงกรานต์",
        "04-14": "วันสงกรานต์",
        "04-15": "วันสงกรานต์",
        "05-01": "วันแรงงานแห่งชาติ",
        "05-04": "วันฉัตรมงคล",
        "06-03": "วันเฉลิมพระชนมพรรษาสมเด็จพระนางเจ้าฯ พระบรมราชินี",
        "07-28": "วันเฉลิมพระชนมพรรษาพระบาทสมเด็จพระเจ้าอยู่หัว",
        "08-12": "วันแม่แห่งชาติ",
        "10-13": "วันนวมินทรมหาราช",
        "10-23": "วันปิยมหาราช",
        "12-05": "วันพ่อแห่งชาติ",
        "12-10": "วันรัฐธรรมนูญ",
        "12-31": "วันสิ้นปี"
      };

      const THAI_DAYS = ["อาทิตย์", "จันทร์", "อังคาร", "พุธ", "พฤหัสบดี", "ศุกร์", "เสาร์"];
      const THAI_MONTHS = [
        "มกราคม", "กุมภาพันธ์", "มีนาคม", "เมษายน", "พฤษภาคม", "มิถุนายน",
        "กรกฎาคม", "สิงหาคม", "กันยายน", "ตุลาคม", "พฤศจิกายน", "ธันวาคม"
      ];
      const THAI_MONTHS_SHORT = [
        "ม.ค.", "ก.พ.", "มี.ค.", "เม.ย.", "พ.ค.", "มิ.ย.",
        "ก.ค.", "ส.ค.", "ก.ย.", "ต.ค.", "พ.ย.", "ธ.ค."
      ];

      const periodInput = document.getElementById("period-date");
      const clearBtn = document.getElementById("clear-btn");
      const emptyState = document.getElementById("empty-state");
      const resultsArea = document.getElementById("results-area");
      const alertBanner = document.getElementById("holiday-alert-banner");
      const alertList = document.getElementById("holiday-alert-list");

      const cardDay10 = document.getElementById("card-day10");
      const dateDay10El = document.getElementById("date-day10");
      const statusDay10El = document.getElementById("status-day10");

      const cardDay12 = document.getElementById("card-day12");
      const dateDay12El = document.getElementById("date-day12");
      const statusDay12El = document.getElementById("status-day12");

      const startDateDisplay = document.getElementById("start-date-display");
      const cycleStrip = document.getElementById("cycle-strip");
      const holidayFootnote = document.getElementById("holiday-footnote");

      function parseLocalDate(isoStr) {
        if (!isoStr) return null;
        const parts = isoStr.split("-");
        if (parts.length !== 3) return null;
        const y = Number(parts[0]);
        const m = Number(parts[1]);
        const d = Number(parts[2]);
        if (!y || !m || !d) return null;
        return new Date(y, m - 1, d);
      }

      function addDays(date, days) {
        return new Date(date.getFullYear(), date.getMonth(), date.getDate() + days);
      }

      function toIsoKey(date) {
        const y = date.getFullYear();
        const m = String(date.getMonth() + 1).padStart(2, "0");
        const d = String(date.getDate()).padStart(2, "0");
        return y + "-" + m + "-" + d;
      }

      function formatThaiDate(date) {
        const dayName = THAI_DAYS[date.getDay()];
        const day = date.getDate();
        const month = THAI_MONTHS[date.getMonth()];
        const beYear = date.getFullYear() + 543;
        return "วัน" + dayName + "ที่ " + day + " " + month + " พ.ศ. " + beYear;
      }

      function formatShortDate(date) {
        return date.getDate() + " " + THAI_MONTHS_SHORT[date.getMonth()];
      }

      function checkHoliday(date) {
        const reasons = [];
        let isWeekend = false;
        let publicHolidayName = null;

        const dow = date.getDay();
        if (dow === 0) {
          isWeekend = true;
          reasons.push("วันหยุดสุดสัปดาห์ (วันอาทิตย์)");
        } else if (dow === 6) {
          isWeekend = true;
          reasons.push("วันหยุดสุดสัปดาห์ (วันเสาร์)");
        }

        const iso = toIsoKey(date);
        const year = date.getFullYear();
        if (PUBLIC_HOLIDAYS[iso]) {
          publicHolidayName = PUBLIC_HOLIDAYS[iso];
          reasons.push("วันหยุดนักขัตฤกษ์: " + publicHolidayName);
        } else if (year !== 2025 && year !== 2026 && year !== 2027) {
          const mmdd = iso.slice(5);
          if (FIXED_ANNUAL_HOLIDAYS[mmdd]) {
            publicHolidayName = FIXED_ANNUAL_HOLIDAYS[mmdd];
            reasons.push("วันหยุดนักขัตฤกษ์: " + publicHolidayName);
          }
        }

        return {
          isHoliday: reasons.length > 0,
          isWeekend: isWeekend,
          publicHolidayName: publicHolidayName,
          reasons: reasons
        };
      }

      function renderStatusBox(el, cardEl, holidayInfo) {
        el.innerHTML = "";
        cardEl.classList.remove("is-holiday", "is-workday");
        el.classList.remove("holiday", "workday");

        const title = document.createElement("div");
        title.className = "status-title";

        const detail = document.createElement("p");
        detail.className = "status-detail";

        if (holidayInfo.isHoliday) {
          cardEl.classList.add("is-holiday");
          el.classList.add("holiday");
          if (holidayInfo.publicHolidayName) {
            title.textContent = "⚠️ วันนี้ตรงกับวันหยุดนักขัตฤกษ์";
          } else {
            title.textContent = "⚠️ วันนี้เป็นวันหยุด";
          }
          detail.textContent = holidayInfo.reasons.join(" และ ");
        } else {
          cardEl.classList.add("is-workday");
          el.classList.add("workday");
          title.textContent = "✓ ไม่ตรงกับวันหยุด";
          detail.textContent = "เป็นวันทำการปกติ (วันจันทร์–ศุกร์ และไม่ตรงกับวันหยุดนักขัตฤกษ์)";
        }

        el.appendChild(title);
        el.appendChild(detail);
      }

      function renderCycleStrip(startDate) {
        cycleStrip.innerHTML = "";
        for (let cycleDay = 1; cycleDay <= 12; cycleDay++) {
          const d = addDays(startDate, cycleDay - 1);
          const h = checkHoliday(d);
          const cell = document.createElement("div");
          cell.className = "cycle-cell";

          if (cycleDay === 1) {
            cell.classList.add("day-1");
          } else if (cycleDay === 10 || cycleDay === 12) {
            cell.classList.add("target");
            if (h.isHoliday) {
              cell.classList.add("is-holiday");
            }
          }

          const numEl = document.createElement("span");
          numEl.className = "c-num";
          numEl.textContent = "วันที่ " + cycleDay;

          const dateEl = document.createElement("span");
          dateEl.className = "c-date";
          dateEl.textContent = formatShortDate(d);

          cell.appendChild(numEl);
          cell.appendChild(dateEl);
          cycleStrip.appendChild(cell);
        }
      }

      function update() {
        const startDate = parseLocalDate(periodInput.value);
        if (!startDate) {
          emptyState.classList.remove("hidden");
          resultsArea.classList.add("hidden");
          clearBtn.classList.add("hidden");
          return;
        }

        emptyState.classList.add("hidden");
        resultsArea.classList.remove("hidden");
        clearBtn.classList.remove("hidden");

        const day10 = addDays(startDate, 9);
        const day12 = addDays(startDate, 11);

        const h10 = checkHoliday(day10);
        const h12 = checkHoliday(day12);

        dateDay10El.textContent = formatThaiDate(day10);
        dateDay12El.textContent = formatThaiDate(day12);

        renderStatusBox(statusDay10El, cardDay10, h10);
        renderStatusBox(statusDay12El, cardDay12, h12);

        alertList.innerHTML = "";
        const alerts = [];
        if (h10.isHoliday) {
          alerts.push("วันที่ 10 ของรอบเดือน (" + formatThaiDate(day10) + ") — วันนี้เป็นวันหยุด: " + h10.reasons.join(" และ "));
        }
        if (h12.isHoliday) {
          alerts.push("วันที่ 12 ของรอบเดือน (" + formatThaiDate(day12) + ") — วันนี้เป็นวันหยุด: " + h12.reasons.join(" และ "));
        }

        if (alerts.length > 0) {
          alerts.forEach(function (msg) {
            const li = document.createElement("li");
            li.textContent = msg;
            alertList.appendChild(li);
          });
          alertBanner.classList.remove("hidden");
        } else {
          alertBanner.classList.add("hidden");
        }

        startDateDisplay.textContent = "วันแรก: " + formatThaiDate(startDate);
        renderCycleStrip(startDate);

        const y10 = day10.getFullYear();
        const y12 = day12.getFullYear();
        const has2027 = y10 === 2027 || y12 === 2027;
        const hasOtherYear = (y10 !== 2026 && y10 !== 2027) || (y12 !== 2026 && y12 !== 2027);
        if (hasOtherYear) {
          holidayFootnote.textContent =
            "หมายเหตุ: ตรวจสอบวันหยุดเสาร์-อาทิตย์ และวันหยุดนักขัตฤกษ์ประจำปีแล้ว สำหรับปีอื่นที่ไม่ใช่ พ.ศ. 2569–2570 กรุณาตรวจสอบวันหยุดทางจันทรคติ วันหยุดชดเชย หรือวันหยุดพิเศษเพิ่มเติม";
        } else if (has2027) {
          holidayFootnote.textContent =
            "หมายเหตุ: ตรวจสอบวันหยุดเสาร์-อาทิตย์ และวันหยุดนักขัตฤกษ์ พ.ศ. 2570 (2027) ตามปฏิทินวันหยุดไทยและประกาศ ธปท. แล้ว (วันพืชมงคลหรือวันหยุดพิเศษเพิ่มเติมรอประกาศ ครม. อย่างเป็นทางการ)";
        } else {
          holidayFootnote.textContent =
            "หมายเหตุ: ตรวจสอบวันหยุดเสาร์-อาทิตย์ และวันหยุดนักขัตฤกษ์ไทยประจำปี พ.ศ. 2569 (2026) ครบถ้วนแล้ว";
        }
      }

      periodInput.addEventListener("input", update);
      periodInput.addEventListener("change", update);

      clearBtn.addEventListener("click", function () {
        periodInput.value = "";
        update();
        periodInput.focus();
      });

      update();
    })();
  </script>
</body>
</html>
