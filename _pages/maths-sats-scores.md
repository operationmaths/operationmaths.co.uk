---
layout: default
title: KS2 Maths SATs Scores and Pass Marks
description: KS2 maths SATs scaled scores explained, with the marks needed out of 110 to meet the expected and higher standard from 2016 to 2026.
permalink: /maths-sats-scores/
---
<main class="sats-page">
  <section class="om-hero" aria-label="Hero" style="min-height:0; padding: 4rem 2rem 1rem;">
    <h1>Maths SATs <em>scores explained</em></h1>
    <p>The marks needed in the Year 6 maths SATs, and what a scaled score means, from 2016 to 2026.</p>
    <nav class="jump-links" aria-label="Jump to section">
      <a href="#scaled-scores" class="jump-link">What is a scaled score?</a>
      <a href="#calculator" class="jump-link">Score checker</a>
      <a href="#pass-marks" class="jump-link">Pass marks by year</a>
    </nav>
  </section>

  <div class="covid-strip">
    There were no SATs in 2020 or 2021 due to the Covid-19 pandemic.
  </div>

  <div class="om-body">

    <section id="scaled-scores">
      <h2 class="section-heading">What is a scaled score?</h2>
      <p class="ggb-full-note" style="margin-bottom:1rem;">Your child sits three maths papers with 110 marks in total: one arithmetic paper (40 marks) and two reasoning papers (35 marks each). The number of marks they get is called the <strong>raw score</strong>. Because some years' papers are harder than others, the raw score is converted into a <strong>scaled score</strong> between 80 and 120, so that results can be compared fairly from year to year. For example, in 2026 a child who got 56 marks out of 110 was given a scaled score of 100.</p>
      <div class="score-key">
        <div class="score-box below"><strong><small>Scaled score from</small> 80 to 99</strong><span>Has not yet met the expected standard</span></div>
        <div class="score-box expected"><strong><small>Scaled score from</small> 100 to 109</strong><span>Has met the expected standard</span></div>
        <div class="score-box higher"><strong><small>Scaled score from</small> 110 to 120</strong><span>Higher standard (often called greater depth)</span></div>
      </div>
    </section>

    <div class="calc-card" id="calculator">
      <h3>Score checker – did this mark meet the standard?</h3>
      <div class="calc-row">
        <div class="calc-field">
          <label for="ssc-year">Year</label>
          <select id="ssc-year"><option value="2026">2026</option><option value="2025">2025</option><option value="2024">2024</option><option value="2023">2023</option><option value="2022">2022</option><option value="2019">2019</option><option value="2018">2018</option><option value="2017">2017</option><option value="2016">2016</option></select>
        </div>
        <div class="calc-field">
          <label for="ssc-mark">Total mark (out of 110)</label>
          <input type="number" id="ssc-mark" min="0" max="110" step="1" placeholder="e.g. 62" style="width:110px;">
        </div>
        <button class="calc-btn" onclick="sscCheck()">Check score</button>
      </div>
      <div class="calc-result" id="ssc-result" aria-live="polite"></div>
      <p class="table-note">Want to try a paper first? <a href="{{ site.baseurl }}/maths-sats-papers/">View the past SATs papers and mark schemes</a>.</p>
    </div>

    <section id="pass-marks" class="ggb-section green">
      <div class="ggb-print-header">
        <img src="{{ site.baseurl }}/assets/images/logo.png" alt="Operation Maths">
      </div>
      <div class="section-heading-row">
        <h2 class="section-heading">Pass marks by year</h2>
        <button class="card-cta" onclick="sscPrint()">Print this table</button>
      </div>
      <p class="table-note" style="margin:0 0 10px;">These are the actual marks needed out of 110, not scaled scores.</p>
      <table class="boundaries-table">
        <thead>
          <tr><th>Year</th><th>Max mark</th><th class="g4-col">Marks needed for expected standard</th><th>Marks needed for higher standard</th></tr>
        </thead>
        <tbody>
          <tr class="avg-row"><td>Average (2016–2026)</td><td>110</td><td class="g4-col">58</td><td>95</td></tr>
          <tr><td>2026</td><td>110</td><td class="g4-col">56<span class="pct">51%</span></td><td>94<span class="pct">85%</span></td></tr>
          <tr><td>2025</td><td>110</td><td class="g4-col">58<span class="pct">53%</span></td><td>95<span class="pct">86%</span></td></tr>
          <tr><td>2024</td><td>110</td><td class="g4-col">54<span class="pct">49%</span></td><td>93<span class="pct">85%</span></td></tr>
          <tr><td>2023</td><td>110</td><td class="g4-col">56<span class="pct">51%</span></td><td>94<span class="pct">85%</span></td></tr>
          <tr><td>2022</td><td>110</td><td class="g4-col">58<span class="pct">53%</span></td><td>96<span class="pct">87%</span></td></tr>
          <tr><td>2019</td><td>110</td><td class="g4-col">58<span class="pct">53%</span></td><td>95<span class="pct">86%</span></td></tr>
          <tr><td>2018</td><td>110</td><td class="g4-col">61<span class="pct">55%</span></td><td>96<span class="pct">87%</span></td></tr>
          <tr><td>2017</td><td>110</td><td class="g4-col">57<span class="pct">52%</span></td><td>95<span class="pct">86%</span></td></tr>
          <tr><td>2016</td><td>110</td><td class="g4-col">60<span class="pct">55%</span></td><td>98<span class="pct">89%</span></td></tr>
        </tbody>
      </table>
      <p class="table-note">Each figure is the lowest total across all three papers that reached that standard. Averages are rounded to the nearest whole mark. Source: <a href="https://www.gov.uk/guidance/understanding-scaled-scores-at-key-stage-2" target="_blank" rel="noopener noreferrer">Standards and Testing Agency</a> conversion tables, published under the <a href="https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/" target="_blank" rel="noopener noreferrer">Open Government Licence v3.0</a>.</p>
    </section>

    <section id="questions" class="faq-block">
      <h2 class="section-heading">Common questions</h2>
      <h3>What was the pass mark for the 2026 maths SATs?</h3>
      <p>In 2026, children needed 56 marks out of 110 to meet the expected standard and 94 marks to meet the higher standard.</p>
      <h3>What is a good SATs score in maths?</h3>
      <p>A scaled score of 100 or more means a child has met the expected standard. A scaled score of 110 or more is the higher standard.</p>
      <h3>Can you fail your SATs?</h3>
      <p>There is no official pass or fail. A scaled score below 100 means a child has not yet met the expected standard.</p>
    </section>

  </div>
</main>

<style>
.jump-links { display: flex; flex-wrap: wrap; gap: 8px; justify-content: center; margin-top: 1.75rem; }
.jump-link { display: inline-block; background: transparent; border: 1.5px solid #4b5563; color: #9ca3af; font-family: 'DM Sans', sans-serif; font-size: 14px; font-weight: 700; padding: 7px 16px; border-radius: 6px; cursor: pointer; transition: background 0.15s, color 0.15s, border-color 0.15s; text-decoration: none; }
.jump-link:hover { background: #1e2235; color: #e5e7eb; border-color: #6b7280; }

.ggb-full-note {
  width: 100%;
  font-size: 14px;
  font-weight: 400;
  color: #111827;
  line-height: 1.6;
  margin: 0 0 2.5rem;
}
.ggb-full-note a { color: #374151; }

.info-box {
  display: flex;
  align-items: flex-start;
  gap: 12px;
  background: #eef6ff;
  border: 1px solid #cfe4fb;
  border-radius: 10px;
  padding: 14px 18px;
  margin-bottom: 2rem;
}
.info-icon {
  flex-shrink: 0;
  width: 22px;
  height: 22px;
  border-radius: 50%;
  background: var(--blue);
  color: #fff;
  font-size: 14px;
  font-weight: 700;
  font-style: italic;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: Georgia, serif;
}
.info-text {
  font-size: 14px;
  line-height: 1.6;
  color: #0f4c81;
}

@media print {
  .info-box { display: none !important; }
}

.calc-card {
  background: #fff;
  border: 1px solid #e5e7eb;
  border-top: 5px solid var(--blue);
  border-radius: 12px;
  padding: 20px 24px;
  margin-bottom: 2.5rem;
}
.calc-card h3 { font-size: 16px; font-weight: 700; margin-bottom: 14px; color: #111827; }
.calc-row { display: flex; flex-wrap: wrap; gap: 10px; align-items: flex-end; }
.calc-field { display: flex; flex-direction: column; gap: 4px; }
.calc-field label { font-size: 12px; font-weight: 700; color: #6b7280; }
.calc-field select, .calc-field input {
  font-family: 'DM Sans', sans-serif; font-size: 14px; padding: 8px 10px;
  border: 1.5px solid #e5e7eb; border-radius: 6px; background: #fff; color: #111827;
}
.calc-btn {
  background: var(--blue); color: #fff; border: none; padding: 9px 18px;
  border-radius: 6px; font-size: 14px; font-weight: 700; cursor: pointer;
  font-family: 'DM Sans', sans-serif;
}
.calc-result {
  margin-top: 16px; background: #eef6ff; border: 1px solid #cfe4fb;
  border-radius: 8px; padding: 14px 16px; font-size: 14px; color: #0f4c81; display: none;
}
.calc-result.show { display: block; }
.calc-result .headline strong { font-size: 18px; }
.calc-result .next-grade {
  margin-top: 8px; font-size: 13.5px; color: #374151;
  background: #fff; border: 1px dashed #b6d7f5; border-radius: 6px; padding: 8px 10px;
}
.calc-result .next-grade strong { color: var(--blue); }

@media print {
  .calc-card { display: none !important; }
}

.ggb-section { margin-top: 3rem; }
.ggb-section:first-of-type { margin-top: 0; }
.section-heading-row {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 1rem;
  border-bottom: 2px solid #e5e7eb;
  padding-bottom: 0.5rem;
  margin-bottom: 1rem;
}
.section-heading-row .section-heading { flex: 1 1 auto; border-bottom: none; margin: 0; padding-bottom: 0; }
.ggb-section.green .section-heading { color: var(--green); }
.ggb-section.purple .section-heading { color: var(--purple); }
.ggb-section.green .section-heading-row { border-bottom-color: var(--green); }
.ggb-section.purple .section-heading-row { border-bottom-color: var(--purple); }

.card-cta {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  font-size: 13px;
  font-weight: 700;
  padding: 7px 13px;
  border-radius: 6px;
  border: 1.5px solid;
  cursor: pointer;
  transition: opacity 0.12s;
  background: none;
  font-family: 'DM Sans', sans-serif;
  text-decoration: none;
}
.card-cta:hover { opacity: 0.7; }
.ggb-section.green .card-cta { color: var(--green); border-color: var(--green); background: #f0faf4; }
.ggb-section.purple .card-cta { color: var(--purple); border-color: var(--purple); background: #f9f0f9; }

table.boundaries-table {
  width: 100%;
  border-collapse: collapse;
  background: #fff;
  border: 1px solid #e5e7eb;
  border-radius: 10px;
  overflow: hidden;
  font-size: 14px;
}
table.boundaries-table th,
table.boundaries-table td {
  padding: 9px 10px;
  text-align: center;
  border-bottom: 1px solid #e5e7eb;
}
table.boundaries-table thead th { color: #fff; font-weight: 700; font-size: 13px; }
.ggb-section.green table.boundaries-table thead th { background-color: var(--green); }
.ggb-section.purple table.boundaries-table thead th { background-color: var(--purple); }
table.boundaries-table tbody tr:last-child td { border-bottom: none; }
table.boundaries-table tbody tr:nth-child(even) { background-color: #fafbfc; }
table.boundaries-table td:first-child { text-align: left; font-weight: 700; color: #111827; white-space: nowrap; }
table.boundaries-table .pct { display: block; font-size: 11px; font-weight: 400; color: #9ca3af; margin-top: 1px; }

/* Average row (per paper) */
.avg-row td { background-color: #fdecd3 !important; font-style: italic; color: #a15c07; }
.avg-row td:first-child { font-weight: 700; font-style: normal; color: #a15c07 !important; }

/* Grade 4 column highlight — grey overlay, layered on top of whatever colour is already there */
.g4-col { background-image: linear-gradient(rgba(75,85,99,0.32), rgba(75,85,99,0.32)); }
tbody .g4-col { background-image: linear-gradient(rgba(75,85,99,0.14), rgba(75,85,99,0.14)); }

.ggb-print-header {
  display: none;
}

@media print {
  .om-nav, .om-nav-drawer, .om-footer,
  .om-hero, .covid-strip, .ggb-full-note,
  .back-to-top { display: none !important; }

  .om-body { padding-top: 0 !important; }

  .ggb-section { display: none; }
  .ggb-section.ggb-printing { display: block; margin-top: 0 !important; }
  .ggb-section.ggb-printing .card-cta { display: none; }

  .ggb-print-header {
    display: flex;
    align-items: center;
    justify-content: flex-end;
    margin-bottom: 1.5rem;
  }
  .ggb-print-header img {
    height: 46px;
    width: auto;
  }
}
</style>

<style>
#scaled-scores { margin-bottom: 2.5rem; }
.score-key { display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; margin-top: 1rem; }
.score-box { background: #fff; border: 1px solid #e5e7eb; border-top: 5px solid; border-radius: 10px; padding: 14px 16px; }
.score-box strong { display: block; font-size: 20px; }
.score-box small { display: block; font-size: 13px; font-weight: 700; color: #4b5563; }
.score-box span { font-size: 14px; color: #374151; }
.score-box.below { border-top-color: var(--orange); }
.score-box.expected { border-top-color: var(--blue); }
.score-box.higher { border-top-color: var(--green); }
.table-note { font-size: 13px; color: #4b5563; line-height: 1.6; margin-top: 10px; }
.table-note a { color: #374151; }
.faq-block { margin-top: 2.5rem; }
.faq-block h3 { font-size: 16px; margin: 1rem 0 4px; }
.faq-block p { font-size: 14px; line-height: 1.6; }
@media print { .faq-block { display: none !important; } }
@media (max-width: 600px) {
  .score-key { grid-template-columns: 1fr; }
  table.boundaries-table th, table.boundaries-table td { padding: 8px 5px; }
  table.boundaries-table td:first-child { white-space: normal; }
}
@media print {
  #scaled-scores { display: none !important; }
  table.boundaries-table thead th { color: #111827 !important; }
}
</style>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    { "@type": "ListItem", "position": 1, "name": "Home", "item": "https://www.operationmaths.co.uk/" },
    { "@type": "ListItem", "position": 2, "name": "Maths SATs papers", "item": "https://www.operationmaths.co.uk/maths-sats-papers/" },
    { "@type": "ListItem", "position": 3, "name": "Maths SATs scores explained", "item": "https://www.operationmaths.co.uk/maths-sats-scores/" }
  ]
}
</script>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What was the pass mark for the 2026 maths SATs?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "In 2026, children needed 56 marks out of 110 to meet the expected standard and 94 marks to meet the higher standard."
      }
    },
    {
      "@type": "Question",
      "name": "What is a good SATs score in maths?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "A scaled score of 100 or more means a child has met the expected standard. A scaled score of 110 or more is the higher standard."
      }
    },
    {
      "@type": "Question",
      "name": "Can you fail your SATs?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "There is no official pass or fail. A scaled score below 100 means a child has not yet met the expected standard."
      }
    }
  ]
}
</script>

<script>
// year -> [marks for 100, marks for 110], out of 110
const SSC_DATA = { "2026": [56, 94], "2025": [58, 95], "2024": [54, 93], "2023": [56, 94], "2022": [58, 96], "2019": [58, 95], "2018": [61, 96], "2017": [57, 95], "2016": [60, 98] };

function sscCheck() {
  const year = document.getElementById('ssc-year').value;
  const raw = document.getElementById('ssc-mark').value;
  const box = document.getElementById('ssc-result');
  if (raw === '') { return; }
  const mark = Number(raw);
  box.classList.add('show');
  if (!Number.isInteger(mark) || mark < 0 || mark > 110) {
    box.innerHTML = '<div class="headline">Enter a whole number from 0 to 110.</div>';
    return;
  }
  const exp = SSC_DATA[year][0], high = SSC_DATA[year][1];
  const marks = function (n) { return n + ' more mark' + (n === 1 ? '' : 's'); };
  let result, next;
  if (mark >= high) {
    result = 'Higher standard';
    next = 'This is the highest of the standards.';
  } else if (mark >= exp) {
    result = 'Expected standard met';
    next = '<strong>' + marks(high - mark) + '</strong> needed to reach the higher standard.';
  } else {
    result = 'Below the expected standard';
    next = '<strong>' + marks(exp - mark) + '</strong> needed to meet the expected standard.';
  }
  box.innerHTML = '<div class="headline">' + mark + '/110 in ' + year + ' = <strong>' + result + '</strong></div><div class="next-grade">' + next + '</div>';
}

function sscPrint() {
  document.getElementById('pass-marks').classList.add('ggb-printing');
  window.print();
}
</script>
