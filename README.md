<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Kalkulator Penyetaraan & Elektrokimia Sel Kering</title>
  <style>
    :root {
      --bg: #fff5f8;
      --card: #ffffff;
      --text: #2b1922;
      --muted: #6e4f5d;
      --accent: #d81b60;
      --accent-dark: #ad1457;
      --border: #f3c6d8;
      --ok-bg: #e8f5e9;
      --ok-text: #1b5e20;
      --warn-bg: #fff8e1;
      --warn-text: #8d6e00;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
      padding: 24px 16px;
    }

    .container {
      max-width: 820px;
      margin: 0 auto;
    }

    header {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 20px 24px;
      margin-bottom: 18px;
    }

    h1 {
      margin: 0 0 6px;
      font-size: 1.5rem;
      color: var(--accent-dark);
    }

    .subtitle {
      margin: 0;
      color: var(--muted);
      font-size: 0.95rem;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 20px 24px;
      margin-bottom: 18px;
    }

    .card h2 {
      margin: 0 0 12px;
      font-size: 1.15rem;
      color: var(--accent-dark);
    }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 12px;
    }

    .grid-coef {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(115px, 1fr));
      gap: 10px;
    }

    label {
      display: block;
      font-size: 0.85rem;
      font-weight: 600;
      margin-bottom: 4px;
    }

    input, select {
      width: 100%;
      padding: 8px 10px;
      border: 1px solid #dca8be;
      border-radius: 8px;
      font-size: 0.95rem;
      background: #fff;
      color: var(--text);
    }

    .btn-row {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 14px;
    }

    button {
      background: var(--accent);
      color: #fff;
      border: none;
      border-radius: 8px;
      padding: 10px 16px;
      font-size: 0.92rem;
      font-weight: 600;
      cursor: pointer;
    }

    button:hover {
      background: var(--accent-dark);
    }

    button.secondary {
      background: #fce4ec;
      color: var(--accent-dark);
    }

    .result {
      margin-top: 14px;
      padding: 12px 14px;
      border-radius: 10px;
      background: #fff0f5;
      border: 1px solid var(--border);
      font-size: 0.92rem;
    }

    .ok {
      background: var(--ok-bg);
      color: var(--ok-text);
      border-color: #a5d6a7;
    }

    .warn {
      background: var(--warn-bg);
      color: var(--warn-text);
      border-color: #ffe082;
    }

    .eq-box {
      font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
      background: #fdf2f6;
      padding: 10px 12px;
      border-radius: 8px;
      font-size: 0.9rem;
      overflow-x: auto;
      margin-bottom: 12px;
    }

    ul.steps {
      margin: 8px 0 10px 18px;
      padding: 0;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 10px;
      font-size: 0.88rem;
    }

    th, td {
      border: 1px solid #f0cde0;
      padding: 6px 8px;
      text-align: center;
    }

    th {
      background: #fce4ec;
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>Kalkulator Penyetaraan &amp; Elektrokimia Sel Kering</h1>
      <p class="subtitle">Penyetaraan otomatis koefisien reaksi sel kering, verifikasi atom &amp; muatan, potensial sel (E°), dan Hukum Faraday.</p>
    </header>

    <!-- 1. Penyetaraan Otomatis & Verifikator Reaksi Sel Kering -->
    <section class="card">
      <h2>1. Penyetaraan Otomatis &amp; Verifikator Reaksi Sel Kering</h2>

      <div class="grid-2" style="margin-bottom: 12px;">
        <div>
          <label for="model_sel">Jenis Model Reaksi Sel Kering</label>
          <select id="model_sel" onchange="gantiModelSel()">
            <option value="leclanche" selected>Sel Seng-Karbon / Leclanché (NH₄⁺)</option>
            <option value="alkali">Sel Alkali Sederhana (Zn + MnO₂ + H₂O → ZnO + Mn₂O₃ + OH⁻)</option>
          </select>
        </div>
        <div>
          <label for="pengali_mol">Faktor Pengali Stoikiometri (mol Zn)</label>
          <input id="pengali_mol" type="number" min="0.25" step="0.25" value="1" />
        </div>
      </div>

      <div id="eq_display" class="eq-box"></div>
      <div id="coef_inputs" class="grid-coef"></div>

      <div class="btn-row">
        <button onclick="setarakanOtomatis()">Setarakan Otomatis</button>
        <button class="secondary" onclick="cekSetara()">Cek Keseimbangan Manual</button>
      </div>

      <div id="out_setara" class="result">Klik "Setarakan Otomatis" untuk menghitung koefisien reaksi dan memeriksa kesetaraan.</div>
    </section>

    <!-- 2. Kalkulator Potensial Sel Standar -->
    <section class="card">
      <h2>2. Kalkulator Potensial Sel Standar (E°sel)</h2>
      <div class="grid-2">
        <div>
          <label for="e_katode">E° Reduksi Katode (Volt)</label>
          <input id="e_katode" type="number" step="0.001" value="0.74" />
        </div>
        <div>
          <label for="e_anode">E° Reduksi Anode (Volt)</label>
          <input id="e_anode" type="number" step="0.001" value="-0.76" />
        </div>
      </div>
      <div class="btn-row">
        <button onclick="hitungEsel()">Hitung E°sel</button>
      </div>
      <div id="out_esel" class="result">Rumus: E°sel = E°katode − E°anode</div>
    </section>

    <!-- 3. Kalkulator Hukum Faraday -->
    <section class="card">
      <h2>3. Kalkulator Hukum Faraday (Arus, Waktu &amp; Massa Zn)</h2>
      <div class="grid-2">
        <div>
          <label for="arus">Kuat Arus, I (Ampere)</label>
          <input id="arus" type="number" min="0" step="any" value="0.5" />
        </div>
        <div>
          <label for="waktu">Waktu (detik)</label>
          <input id="waktu" type="number" min="0" step="any" value="3600" />
        </div>
        <div>
          <label for="n_elektron">Jumlah Elektron per Mol Zn (n)</label>
          <select id="n_elektron">
            <option value="2" selected>2 (Zn → Zn²⁺ + 2e⁻)</option>
            <option value="1">1</option>
          </select>
        </div>
        <div>
          <label for="ar_zn">Massa Atom Relatif Ar Zn (g/mol)</label>
          <input id="ar_zn" type="number" min="1" step="any" value="65.38" />
        </div>
      </div>
      <div class="btn-row">
        <button onclick="hitungFaraday()">Hitung Muatan &amp; Massa Zn</button>
      </div>
      <div id="out_faraday" class="result">Tetapan Faraday (F) = 96.500 C/mol e⁻</div>
    </section>
  </div>

  <script>
    const MODELS = {
      leclanche: {
        eqText: "Reaksi acuan: <strong>a</strong> Zn + <strong>b</strong> MnO₂ + <strong>c</strong> NH₄⁺ → <strong>d</strong> Zn²⁺ + <strong>e</strong> Mn₂O₃ + <strong>f</strong> NH₃ + <strong>g</strong> H₂O",
        baseCoef: { a: 1, b: 2, c: 2, d: 1, e: 1, f: 2, g: 1 },
        species: [
          { key: "a", label: "a: Zn" },
          { key: "b", label: "b: MnO₂" },
          { key: "c", label: "c: NH₄⁺" },
          { key: "d", label: "d: Zn²⁺" },
          { key: "e", label: "e: Mn₂O₃" },
          { key: "f", label: "f: NH₃" },
          { key: "g", label: "g: H₂O" }
        ],
        ringkasan: (k) => [
          `Oksidasi (anode): ${fmt(k.a)} Zn → ${fmt(k.a)} Zn²⁺ + ${fmt(2 * k.a)} e⁻`,
          `Reduksi (katode): ${fmt(k.b)} MnO₂ + ${fmt(k.c)} NH₄⁺ + ${fmt(2 * k.a)} e⁻ → ${fmt(k.e)} Mn₂O₃ + ${fmt(k.f)} NH₃ + ${fmt(k.g)} H₂O`,
          `Total elektron dipertukarkan: ${fmt(2 * k.a)} mol e⁻`
        ],
        reaksiJadi: (k) =>
          `${fmtKoef(k.a)}Zn + ${fmtKoef(k.b)}MnO₂ + ${fmtKoef(k.c)}NH₄⁺ → ${fmtKoef(k.d)}Zn²⁺ + ${fmtKoef(k.e)}Mn₂O₃ + ${fmtKoef(k.f)}NH₃ + ${fmtKoef(k.g)}H₂O`,
        hitungKiriKanan: (k) => ({
          kiri: {
            Zn: k.a,
            Mn: k.b,
            N: k.c,
            H: 4 * k.c,
            O: 2 * k.b,
            muatan: 1 * k.c
          },
          kanan: {
            Zn: k.d,
            Mn: 2 * k.e,
            N: k.f,
            H: 3 * k.f + 2 * k.g,
            O: 3 * k.e + 1 * k.g,
            muatan: 2 * k.d
          }
        })
      },
      alkali: {
        // 1 Zn + 2 MnO2 + 1 H2O -> 1 ZnO + 1 Mn2O3 + 2 OH- (setara atom & muatan: O kiri=1+4=5, kanan=1+3+2=6? Koreksi: 1 Zn + 2 MnO2 + 2 H2O -> 1 Zn(OH)2 + 1 Mn2O3? Atau 1 Zn + 2 MnO2 -> 1 ZnO + 1 Mn2O3)
        eqText: "Reaksi acuan: <strong>a</strong> Zn + <strong>b</strong> MnO₂ → <strong>c</strong> ZnO + <strong>d</strong> Mn₂O₃",
        baseCoef: { a: 1, b: 2, c: 1, d: 1 },
        species: [
          { key: "a", label: "a: Zn" },
          { key: "b", label: "b: MnO₂" },
          { key: "c", label: "c: ZnO" },
          { key: "d", label: "d: Mn₂O₃" }
        ],
        ringkasan: (k) => [
          `Oksidasi (anode): ${fmt(k.a)} Zn → ${fmt(k.a)} Zn²⁺ + ${fmt(2 * k.a)} e⁻`,
          `Reduksi (katode): ${fmt(k.b)} MnO₂ + ${fmt(2 * k.a)} e⁻ → ${fmt(k.d)} Mn₂O₃ + ${fmt(k.c)} O²⁻`,
          `Total elektron dipertukarkan: ${fmt(2 * k.a)} mol e⁻`
        ],
        reaksiJadi: (k) =>
          `${fmtKoef(k.a)}Zn + ${fmtKoef(k.b)}MnO₂ → ${fmtKoef(k.c)}ZnO + ${fmtKoef(k.d)}Mn₂O₃`,
        hitungKiriKanan: (k) => ({
          kiri: {
            Zn: k.a,
            Mn: k.b,
            O: 2 * k.b,
            muatan: 0
          },
          kanan: {
            Zn: k.c,
            Mn: 2 * k.d,
            O: k.c + 3 * k.d,
            muatan: 0
          }
        })
      }
    };

    function fmt(n) {
      return Number.isInteger(n) ? String(n) : Number(n.toFixed(4)).toString();
    }

    function fmtKoef(n) {
      return Math.abs(n - 1) < 1e-9 ? "" : fmt(n) + " ";
    }

    function valNum(id) {
      const n = parseFloat(document.getElementById(id).value);
      return Number.isFinite(n) ? n : 0;
    }

    function gantiModelSel() {
      const modelKey = document.getElementById("model_sel").value;
      const model = MODELS[modelKey];
      document.getElementById("eq_display").innerHTML = model.eqText;

      const wrap = document.getElementById("coef_inputs");
      wrap.innerHTML = model.species
        .map(
          (sp) => `
            <div>
              <label for="coef_${sp.key}">${sp.label}</label>
              <input id="coef_${sp.key}" type="number" min="0" step="any" value="${model.baseCoef[sp.key]}" />
            </div>
          `
        )
        .join("");

      setarakanOtomatis();
    }

    function ambilKoefisien(model) {
      const k = {};
      for (const sp of model.species) {
        k[sp.key] = valNum("coef_" + sp.key);
      }
      return k;
    }

    function setarakanOtomatis() {
      const modelKey = document.getElementById("model_sel").value;
      const model = MODELS[modelKey];
      let faktor = valNum("pengali_mol");
      if (faktor <= 0) faktor = 1;

      const hasilKoef = {};
      for (const [key, baseVal] of Object.entries(model.baseCoef)) {
        const nilai = baseVal * faktor;
        hasilKoef[key] = nilai;
        const el = document.getElementById("coef_" + key);
        if (el) el.value = fmt(nilai);
      }

      const langkah = model.ringkasan(hasilKoef);
      const persamaan = model.reaksiJadi(hasilKoef);
      const tabelHtml = buatTabelVerifikasi(model, hasilKoef);

      const out = document.getElementById("out_setara");
      out.className = "result ok";
      out.innerHTML = `
        <strong>Koefisien Setara Otomatis (faktor ×${fmt(faktor)}):</strong>
        <div class="eq-box" style="margin-top:8px; margin-bottom:8px;">${persamaan}</div>
        <ul class="steps">
          ${langkah.map((item) => `<li>${item}</li>`).join("")}
        </ul>
        ${tabelHtml}
      `;
    }

    function buatTabelVerifikasi(model, k) {
      const { kiri, kanan } = model.hitungKiriKanan(k);
      const keys = Object.keys(kiri);
      const labelMap = {
        Zn: "Atom Zn",
        Mn: "Atom Mn",
        N: "Atom N",
        H: "Atom H",
        O: "Atom O",
        muatan: "Muatan total"
      };

      let rows = "";
      for (const key of keys) {
        const sama = Math.abs(kiri[key] - kanan[key]) < 1e-9;
        rows += `
          <tr>
            <td><strong>${labelMap[key] || key}</strong></td>
            <td>${fmt(kiri[key])}</td>
            <td>${fmt(kanan[key])}</td>
            <td>${sama ? "Setara" : "Belum setara"}</td>
          </tr>
        `;
      }

      return `
        <table>
          <thead>
            <tr><th>Komponen</th><th>Ruas Kiri</th><th>Ruas Kanan</th><th>Keterangan</th></tr>
          </thead>
          <tbody>${rows}</tbody>
        </table>
      `;
    }

    function cekSetara() {
      const modelKey = document.getElementById("model_sel").value;
      const model = MODELS[modelKey];
      const k = ambilKoefisien(model);
      const { kiri, kanan } = model.hitungKiriKanan(k);

      let semuaSama = true;
      for (const key of Object.keys(kiri)) {
        if (Math.abs(kiri[key] - kanan[key]) >= 1e-9) {
          semuaSama = false;
          break;
        }
      }

      const out = document.getElementById("out_setara");
      out.className = "result " + (semuaSama ? "ok" : "warn");
      out.innerHTML = `
        <strong>Status Verifikasi: ${semuaSama ? "Persamaan reaksi sudah SETARA!" : "Persamaan reaksi BELUM setara."}</strong>
        ${buatTabelVerifikasi(model, k)}
      `;
    }

    function hitungEsel() {
      const eKat = valNum("e_katode");
      const eAno = valNum("e_anode");
      const eSel = eKat - eAno;
      const spontan = eSel > 0;

      const out = document.getElementById("out_esel");
      out.className = "result " + (spontan ? "ok" : "warn");
      out.innerHTML = `
        <strong>E°sel = ${eSel.toFixed(3)} V</strong><br />
        Sifat reaksi: <strong>${spontan ? "Spontan (E°sel > 0)" : "Tidak spontan (E°sel ≤ 0)"}</strong>
      `;
    }

    function hitungFaraday() {
      const I = valNum("arus");
      const t = valNum("waktu");
      const n = valNum("n_elektron");
      const Ar = valNum("ar_zn");
      const F = 96500;

      const Q = I * t;
      const molElektron = Q / F;
      const molZn = n > 0 ? molElektron / n : 0;
      const massaZn = molZn * Ar;

      const out = document.getElementById("out_faraday");
      out.className = "result ok";
      out.innerHTML = `
        Muatan listrik (Q) = <strong>${Q.toFixed(2)} C</strong><br />
        Mol elektron = <strong>${molElektron.toFixed(6)} mol</strong><br />
        Perkiraan massa Zn bereaksi = <strong>${massaZn.toFixed(4)} gram</strong>
      `;
    }

    gantiModelSel();
  </script>
</body>
</html>
# Sel-Kering
