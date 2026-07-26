<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>เข้าใจโรคและทางเลือกการรักษา</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Noto+Sans+Thai:wght@400;500;600;700;800&family=Noto+Serif+Thai:wght@600;700&display=swap');

  :root{
    --paper:#F6F3EC;
    --ink:#22302B;
    --ink-soft:#54615B;
    --teal:#2F6F62;
    --teal-deep:#1E4A40;
    --clay:#C86B4A;
    --gold:#C79A3E;
    --line:#D8D0BE;
    --card:#FFFFFF;
    --good:#3E7D5A;
    --bad:#B85C4B;
    --amber:#B8873A;
  }
  *{box-sizing:border-box;}
  body{ margin:0; background:var(--paper); font-family:'Noto Sans Thai',sans-serif; color:var(--ink); -webkit-font-smoothing:antialiased; }
  .sheet{ max-width:900px; margin:0 auto; padding:32px 18px 56px; }

  header{ text-align:center; padding:6px 0 26px; border-bottom:3px solid var(--teal-deep); margin-bottom:28px; }
  .eyebrow{ font-size:12.5px; letter-spacing:.12em; color:var(--teal); font-weight:700; text-transform:uppercase; }
  h1{ font-family:'Noto Serif Thai',serif; font-size:clamp(24px,4.6vw,34px); font-weight:700; color:var(--teal-deep); margin:8px 0 8px; line-height:1.3; }
  .sub{ font-size:14px; color:var(--ink-soft); max-width:580px; margin:0 auto; line-height:1.6; }

  .section-label{ font-family:'Noto Serif Thai',serif; font-weight:700; font-size:19px; color:var(--teal-deep); margin:32px 0 14px; display:flex; align-items:center; gap:10px; }
  .section-label:first-of-type{ margin-top:0; }
  .section-label .n{ display:inline-flex; align-items:center; justify-content:center; width:26px;height:26px; border-radius:50%; background:var(--teal-deep); color:#fff; font-size:13px; font-weight:700; flex-shrink:0; }
  .section-label::after{ content:""; flex:1; height:1px; background:var(--line); }

  /* DISEASE OVERVIEW */
  .disease-card{ background:var(--card); border:1px solid var(--line); border-radius:16px; padding:18px 20px; margin-bottom:6px; }
  .disease-card p{ font-size:13.5px; line-height:1.7; margin:0; color:var(--ink); }

  .crab-grid{ display:grid; grid-template-columns:repeat(4,1fr); gap:10px; margin-top:14px; }
  .crab-item{ background:#FBFAF6; border:1px solid var(--line); border-radius:12px; padding:12px 8px; text-align:center; }
  .crab-item .letter{ font-family:'Noto Serif Thai',serif; font-weight:700; font-size:20px; color:var(--clay); }
  .crab-item .label{ font-size:11.5px; font-weight:700; margin-top:2px; }
  .crab-item .desc{ font-size:10.5px; color:var(--ink-soft); margin-top:3px; line-height:1.4; }

  .cause-list{ display:flex; flex-wrap:wrap; gap:8px; margin-top:12px; }
  .cause-chip{ background:#EFE9D8; color:var(--ink); font-size:12px; font-weight:600; padding:6px 12px; border-radius:999px; }

  /* DRUG STRIP */
  .drugstrip{ display:grid; grid-template-columns:repeat(3,1fr); gap:10px; }
  .drugchip{ background:var(--card); border:1px solid var(--line); border-radius:14px; padding:14px 10px; text-align:center; }
  .drugchip .num{ display:inline-flex; align-items:center; justify-content:center; width:24px;height:24px; border-radius:50%; background:var(--teal-deep); color:#fff; font-weight:700; font-size:12px; margin-bottom:6px; }
  .drugchip .name{ font-weight:700; font-size:14px; }
  .drugchip .meta{ font-size:11.5px; color:var(--ink-soft); margin-top:4px; line-height:1.5; }
  .drugchip .badge{ display:inline-block; margin-top:8px; font-size:10.5px; font-weight:700; padding:3px 9px; border-radius:999px; }
  .badge.covered{ background:#E3EFE7; color:var(--good); }
  .badge.notcovered{ background:#F5E6E1; color:var(--bad); }

  /* COMBO CARDS */
  .combos{ display:flex; flex-direction:column; gap:14px; }
  .combo{ background:var(--card); border:1px solid var(--line); border-radius:16px; padding:16px 18px 18px; position:relative; overflow:hidden; }
  .combo::before{ content:""; position:absolute; left:0; top:0; bottom:0; width:6px; }
  .combo.opt-a::before{ background:var(--bad); }
  .combo.opt-b::before{ background:var(--gold); }
  .combo.opt-c::before{ background:var(--good); }
  .combo-head{ display:flex; justify-content:space-between; align-items:flex-start; gap:10px; }
  .combo-title{ font-weight:800; font-size:15.5px; }
  .combo-sub{ font-size:11.5px; color:var(--ink-soft); margin-top:2px; }
  .cost-pill{ flex-shrink:0; text-align:center; padding:5px 11px; border-radius:12px; font-weight:700; font-size:11px; line-height:1.4; white-space:nowrap; }
  .cost-pill.high{ background:#F5E6E1; color:var(--bad); }
  .cost-pill.mid{ background:#FBF1DC; color:#95712A; }
  .cost-pill.low{ background:#E3EFE7; color:var(--good); }
  .combo-row{ display:grid; grid-template-columns:1fr 1fr; gap:8px 16px; margin-top:10px; font-size:12px; }
  .combo-row .item{ display:flex; gap:6px; align-items:flex-start; line-height:1.55; }
  .combo-row .item .ic{ flex-shrink:0; }
  .item.pro .ic{ color:var(--good); }
  .item.con .ic{ color:var(--bad); }

  /* FACTORS TABLE */
  .factors{ background:var(--card); border:1px solid var(--line); border-radius:16px; overflow:hidden; }
  table{ width:100%; border-collapse:collapse; font-size:12.5px; }
  th{ background:var(--teal-deep); color:#fff; font-weight:600; padding:9px 6px; text-align:center; font-size:11.5px; }
  th:first-child{ text-align:left; padding-left:14px; }
  td{ padding:9px 6px; text-align:center; border-top:1px solid var(--line); }
  td:first-child{ text-align:left; font-weight:600; padding-left:14px; }
  tr:nth-child(even) td{ background:#FBFAF6; }
  .dot{ display:inline-block; width:9px;height:9px; border-radius:50%; }
  .dot.g{ background:var(--good); } .dot.y{ background:var(--gold); } .dot.r{ background:var(--bad); }

  /* TIMELINE */
  .timeline{ display:flex; gap:10px; }
  .tl-card{ flex:1; background:var(--card); border:1px solid var(--line); border-radius:14px; padding:16px 14px; text-align:center; }
  .tl-card .icon{ font-size:22px; }
  .tl-card .title{ font-weight:700; font-size:13.5px; margin-top:6px; }
  .tl-card .dur{ font-family:'Noto Serif Thai',serif; font-weight:700; font-size:17px; color:var(--teal-deep); margin-top:4px; }
  .tl-card .note{ font-size:11px; color:var(--ink-soft); margin-top:4px; line-height:1.5; }
  .tl-arrow{ display:flex; align-items:center; color:var(--line); font-size:20px; }

  /* KEY TAKEAWAY */
  .takeaway{ background:var(--teal-deep); color:#fff; border-radius:16px; padding:20px 20px; margin-top:32px; }
  .takeaway h3{ font-family:'Noto Serif Thai',serif; font-size:16.5px; margin:0 0 8px; }
  .takeaway p{ font-size:13px; line-height:1.7; margin:0; opacity:.95; }
  .takeaway b{ color:#F3D98B; }

  footer{ text-align:center; font-size:11px; color:var(--ink-soft); margin-top:26px; line-height:1.6; }

  @media (max-width:560px){
    .drugstrip{ grid-template-columns:1fr; }
    .crab-grid{ grid-template-columns:repeat(2,1fr); }
    .combo-row{ grid-template-columns:1fr; }
    .timeline{ flex-direction:column; }
    .tl-arrow{ justify-content:center; transform:rotate(90deg); }
    table{ font-size:11px; } th, td{ padding:7px 4px; }
  }
</style>
</head>
<body>
<div class="sheet">

  <header>
    <div class="eyebrow">คู่มือทำความเข้าใจสำหรับครอบครัว</div>
    <h1>รู้จักโรค และทางเลือกการรักษา</h1>
    <p class="sub">มะเร็งไขกระดูก (Multiple Myeloma) — สรุปให้เข้าใจง่าย ไม่ใช่คำแนะนำทางการแพทย์ ใช้ประกอบการพูดคุยกับแพทย์</p>
  </header>

  <div class="section-label"><span class="n">1</span>โรคนี้คืออะไร</div>
  <div class="disease-card">
    <p>มะเร็งไขกระดูก เกิดจาก <b>"เซลล์พลาสมา"</b> ในไขกระดูก (เซลล์เม็ดเลือดขาวชนิดหนึ่งที่สร้างภูมิคุ้มกัน) กลายเป็นเซลล์มะเร็ง แบ่งตัวเพิ่มจำนวนผิดปกติ แย่งพื้นที่เซลล์เม็ดเลือดปกติ และสร้างสารที่ทำลายกระดูกและไต</p>
    <div class="crab-grid">
      <div class="crab-item"><div class="letter">C</div><div class="label">แคลเซียมสูง</div><div class="desc">เบื่ออาหาร อ่อนเพลีย</div></div>
      <div class="crab-item"><div class="letter">R</div><div class="label">ไตเสื่อม</div><div class="desc">บวม ปัสสาวะผิดปกติ</div></div>
      <div class="crab-item"><div class="letter">A</div><div class="label">โลหิตจาง</div><div class="desc">เหนื่อยง่าย ซีด</div></div>
      <div class="crab-item"><div class="letter">B</div><div class="label">กระดูกถูกทำลาย</div><div class="desc">ปวดกระดูก กระดูกหักง่าย</div></div>
    </div>
  </div>

  <div class="section-label"><span class="n">2</span>สาเหตุ / ปัจจัยเสี่ยง</div>
  <div class="disease-card">
    <p>ยังไม่ทราบสาเหตุแน่ชัด แต่มีปัจจัยที่เพิ่มความเสี่ยง:</p>
    <div class="cause-list">
      <span class="cause-chip">อายุมากขึ้น (พบมากวัย 60 ปีขึ้นไป)</span>
      <span class="cause-chip">มีประวัติครอบครัวเป็นโรคนี้</span>
      <span class="cause-chip">เคยได้รับรังสีหรือสารเคมีบางชนิด</span>
      <span class="cause-chip">มีภาวะ MGUS นำมาก่อน</span>
    </div>
  </div>

  <div class="section-label"><span class="n">3</span>ยา 3 ตัวที่ใช้รักษา</div>
  <div class="drugstrip">
    <div class="drugchip">
      <div class="num">1</div>
      <div class="name">Darzalex</div>
      <div class="meta">ฉีด/หยดเข้าเส้นเลือด<br>ราคาแพงสุด</div>
      <span class="badge notcovered">บัตรทอง: ไม่ครอบคลุม</span>
    </div>
    <div class="drugchip">
      <div class="num">2</div>
      <div class="name">Lenalidomide</div>
      <div class="meta">ยากินที่บ้าน<br>21 วัน แล้วเว้น</div>
      <span class="badge notcovered">บัตรทอง: ไม่ครอบคลุม</span>
    </div>
    <div class="drugchip">
      <div class="num">3</div>
      <div class="name">Bortezomib</div>
      <div class="meta">ฉีดใต้ผิวหนัง<br>ที่โรงพยาบาล</div>
      <span class="badge covered">บัตรทอง: มีส่วนลด</span>
    </div>
  </div>

  <div class="section-label"><span class="n">4</span>3 ทางเลือกที่กำลังพิจารณา</div>
  <div class="combos">
    <div class="combo opt-a">
      <div class="combo-head">
        <div><div class="combo-title">1&amp;2 — Darzalex + Lenalidomide</div><div class="combo-sub">ไม่มี Bortezomib</div></div>
        <div class="cost-pill high">แพงสุด</div>
      </div>
      <div class="combo-row">
        <div class="item pro"><span class="ic">✓</span>ไม่ต้องมา รพ. บ่อย</div>
        <div class="item con"><span class="ic">✗</span>จ่ายเองทั้งหมด ไม่ใช้สิทธิเลย</div>
        <div class="item pro"><span class="ic">✓</span>ไม่มีอาการชาปลายมือเท้า</div>
        <div class="item con"><span class="ic">✗</span>เสี่ยงลิ่มเลือดอุดตันสูงกว่า</div>
      </div>
    </div>
    <div class="combo opt-b">
      <div class="combo-head">
        <div><div class="combo-title">1&amp;3 — Darzalex + Bortezomib</div><div class="combo-sub">ไม่มี Lenalidomide</div></div>
        <div class="cost-pill mid">ปานกลาง</div>
      </div>
      <div class="combo-row">
        <div class="item pro"><span class="ic">✓</span>ได้ส่วนลดบัตรทองบางส่วน</div>
        <div class="item con"><span class="ic">✗</span>ต้องมาฉีดบ่อย</div>
        <div class="item pro"><span class="ic">✓</span>คุมโรคได้ดี ใช้แพร่หลาย</div>
        <div class="item con"><span class="ic">✗</span>เสี่ยงอาการชาปลายมือเท้า</div>
      </div>
    </div>
    <div class="combo opt-c">
      <div class="combo-head">
        <div><div class="combo-title">2&amp;3 — Lenalidomide + Bortezomib</div><div class="combo-sub">ไม่มี Darzalex — สูตรมาตรฐานหลัก</div></div>
        <div class="cost-pill low">ถูกสุด</div>
      </div>
      <div class="combo-row">
        <div class="item pro"><span class="ic">✓</span>ได้ส่วนลดบัตรทอง + ประหยัดสุด</div>
        <div class="item con"><span class="ic">✗</span>ไม่มี Dara อาจเสริมได้อีกระดับ</div>
        <div class="item pro"><span class="ic">✓</span>สูตรหลักที่ใช้กันมานาน ได้ผลจริง</div>
        <div class="item con"><span class="ic">✗</span>มีทั้งเสี่ยงชา + เสี่ยงลิ่มเลือด</div>
      </div>
    </div>
  </div>

  <div class="section-label"><span class="n">5</span>เทียบผลข้างเคียงเด่น</div>
  <div class="factors">
    <table>
      <tr><th>ผลข้างเคียง</th><th>1&amp;2</th><th>1&amp;3</th><th>2&amp;3</th></tr>
      <tr><td>ชาปลายมือ-เท้า</td><td><span class="dot g"></span></td><td><span class="dot r"></span></td><td><span class="dot r"></span></td></tr>
      <tr><td>เสี่ยงลิ่มเลือดอุดตัน</td><td><span class="dot r"></span></td><td><span class="dot y"></span></td><td><span class="dot y"></span></td></tr>
      <tr><td>กดไขกระดูก/ติดเชื้อง่าย</td><td><span class="dot y"></span></td><td><span class="dot y"></span></td><td><span class="dot y"></span></td></tr>
      <tr><td>ปฏิกิริยาขณะให้ยา (Dara)</td><td><span class="dot y"></span></td><td><span class="dot y"></span></td><td><span class="dot g"></span> ไม่มี</td></tr>
      <tr><td>ผมร่วง</td><td colspan="3" style="text-align:center;"><span class="dot g"></span> พบน้อยมากทั้ง 3 สูตร ไม่ใช่แบบร่วงหมดหัว</td></tr>
    </table>
  </div>

  <div class="section-label"><span class="n">6</span>ระยะเวลารักษา (ทุกสูตรใกล้เคียงกัน)</div>
  <div class="timeline">
    <div class="tl-card">
      <div class="icon">💉</div>
      <div class="title">ระยะเข้มข้น</div>
      <div class="dur">4–8 เดือน</div>
      <div class="note">ให้ยาเต็มขนาด<br>มา รพ. บ่อย</div>
    </div>
    <div class="tl-arrow">→</div>
    <div class="tl-card">
      <div class="icon">🗓️</div>
      <div class="title">ระยะคุมโรคต่อเนื่อง</div>
      <div class="dur">ไม่จำกัด</div>
      <div class="note">ยาขนาดเบาลง<br>ห่างขึ้นเรื่อยๆ จนกว่าโรคจะกำเริบ</div>
    </div>
  </div>

  <div class="takeaway">
    <h3>สรุปสั้นๆ</h3>
    <p>ทั้ง 3 ทางเลือกสามารถทำให้โรค <b>"สงบ"</b> ได้จริง ไม่มีสูตรไหนใช้ไม่ได้ผล — สูตร <b>2&3 เป็นแกนหลักมาตรฐาน</b> ที่ใช้ได้แน่นอน ส่วน Darzalex ช่วยเพิ่มโอกาสได้อีกระดับถ้างบประมาณไหว การเลือกสุดท้ายขึ้นกับ <b>ค่าใช้จ่ายที่รับได้ + สภาพร่างกายผู้ป่วย</b> ควรตัดสินใจร่วมกับแพทย์ผู้ดูแล</p>
  </div>

  <footer>จัดทำเพื่อความเข้าใจเบื้องต้นในครอบครัวเท่านั้น ไม่ใช่คำแนะนำทางการแพทย์ — การตัดสินใจสุดท้ายควรปรึกษาแพทย์ผู้ดูแลโดยตรง</footer>

</div>
</body>
</html>
