<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Sunumlar</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html, body {
      width: 100%;
      overflow-x: hidden;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: #f1f5f9;
      color: #0f172a;
      font-size: 13px;
    }
    .app-wrap {
      width: 100%;
      max-width: 520px;
      margin: 0 auto;
      padding: 8px;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }
    header {
      background: #b91c1c;
      color: #fff;
      text-align: center;
      padding: 12px 10px;
      border-radius: 12px;
      box-shadow: 0 2px 6px rgba(185, 28, 28, 0.25);
    }
    header h1 {
      font-size: 15px;
      font-weight: 800;
      letter-spacing: 0.3px;
      line-height: 1.35;
    }
    .status-bar {
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 8px;
      margin-top: 6px;
      font-size: 11px;
      flex-wrap: wrap;
    }
    .badge-sync {
      background: rgba(255, 255, 255, 0.18);
      padding: 3px 8px;
      border-radius: 999px;
      font-weight: 600;
    }
    .card {
      background: #fff;
      border-radius: 12px;
      padding: 10px;
      box-shadow: 0 1px 4px rgba(15, 23, 42, 0.08);
      border: 1px solid #e2e8f0;
      width: 100%;
    }
    .card-title {
      font-size: 13px;
      font-weight: 800;
      color: #1e293b;
      text-align: center;
      margin-bottom: 8px;
      padding-bottom: 6px;
      border-bottom: 1px solid #f1f5f9;
    }
    .btn-row {
      display: flex;
      justify-content: center;
      gap: 6px;
      flex-wrap: wrap;
      margin-bottom: 8px;
    }
    button {
      border: none;
      border-radius: 8px;
      padding: 8px 11px;
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 4px;
      transition: opacity 0.15s;
    }
    button:active { opacity: 0.8; }
    .btn-red { background: #dc2626; color: #fff; }
    .btn-blue { background: #2563eb; color: #fff; }
    .btn-green { background: #16a34a; color: #fff; }
    .btn-dark { background: #334155; color: #fff; }
    .btn-outline { background: #f8fafc; color: #334155; border: 1px solid #cbd5e1; }
    .btn-sm { padding: 5px 8px; font-size: 11px; border-radius: 6px; }

    .form-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 7px;
    }
    .full { grid-column: 1 / -1; }
    label {
      display: block;
      font-size: 11px;
      font-weight: 700;
      color: #475569;
      margin-bottom: 3px;
    }
    input, select {
      width: 100%;
      padding: 8px;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      font-size: 13px;
      background: #fff;
      color: #0f172a;
    }
    input[readonly] { background: #f8fafc; color: #475569; font-weight: 700; }

    .record-card {
      background: #f8fafc;
      border: 1px solid #e2e8f0;
      border-radius: 9px;
      padding: 8px;
      margin-bottom: 7px;
      display: flex;
      flex-direction: column;
      gap: 4px;
    }
    .record-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 6px;
      flex-wrap: wrap;
    }
    .sira-tag {
      font-weight: 800;
      font-size: 12px;
      background: #1e293b;
      color: #fff;
      padding: 2px 7px;
      border-radius: 6px;
    }
    .date-pill {
      font-size: 10px;
      font-weight: 800;
      background: #e2e8f0;
      color: #1e293b;
      padding: 3px 8px;
      border-radius: 999px;
    }
    .record-meta {
      font-size: 11px;
      color: #334155;
      line-height: 1.48;
      word-break: break-word;
    }
    .link-text {
      color: #2563eb;
      text-decoration: none;
      font-weight: 600;
    }
    .record-actions {
      display: flex;
      justify-content: flex-end;
      gap: 5px;
      margin-top: 3px;
      flex-wrap: wrap;
    }

    .filter-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 6px;
      margin-bottom: 8px;
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.55);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 14px;
      z-index: 9999;
    }
    .modal-box {
      background: #fff;
      width: 100%;
      max-width: 340px;
      border-radius: 12px;
      padding: 14px;
      text-align: center;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
    }
    .modal-box h3 { font-size: 14px; margin-bottom: 8px; }
    .modal-box input { text-align: center; margin-bottom: 10px; letter-spacing: 3px; font-weight: 800; }

    @media print {
      body * { visibility: hidden; }
      #printArea, #printArea * { visibility: visible; }
      #printArea { position: absolute; left: 0; top: 0; width: 100%; }
      .no-print { display: none !important; }
    }
  </style>
</head>
<body>
  <div class="app-wrap">
    <header>
      <h1>SUNUMLAR</h1>
      <div class="status-bar">
        <span id="syncStatus" class="badge-sync">Bağlanıyor...</span>
        <button type="button" class="btn-sm btn-outline" onclick="loadFromSheet()">Yenile</button>
      </div>
    </header>

    <!-- YENİ SUNUM KAYDI / DÜZENLEME FORMU -->
    <div class="card">
      <div class="card-title" id="formTitle">YENİ SUNUM EKLE</div>
      <form id="sunumForm" onsubmit="handleFormSubmit(event)">
        <input type="hidden" id="editRowIndex" value="" />
        <div class="form-grid">
          <div>
            <label>SIRA NO (Otomatik)</label>
            <input type="text" id="siraNo" readonly required placeholder="SNM-1" />
          </div>
          <div>
            <label>YAYINLANMA TARİHİ</label>
            <input type="date" id="yayinlanmaTarihi" required />
          </div>
          <div class="full">
            <label>BAŞLIK</label>
            <input type="text" id="baslik" required placeholder="Sunum başlığı..." />
          </div>
          <div class="full">
            <label>SUNUM LİNKİ</label>
            <input type="url" id="sunumLinki" required placeholder="https://..." />
          </div>
          <div class="full">
            <label>EKLEYEN PERSONEL</label>
            <select id="ekleyenPersonel" required></select>
          </div>
          <div class="full btn-row" style="margin-top:4px;margin-bottom:0;">
            <button type="submit" class="btn-red" id="submitBtn">💾 Kaydet</button>
            <button type="button" class="btn-outline" id="cancelEditBtn" style="display:none;" onclick="resetForm()">Vazgeç</button>
          </div>
        </div>
      </form>
    </div>

    <!-- KAYIT LİSTESİ, FİLTRE VE ÇIKTI -->
    <div class="card" id="printArea">
      <div class="card-title">SUNUM LİSTESİ (<span id="totalCount">0</span>)</div>

      <div class="btn-row no-print">
        <button type="button" class="btn-dark btn-sm" onclick="requestProtectedAction('pdf')">📄 PDF Yazdır</button>
        <button type="button" class="btn-green btn-sm" onclick="requestProtectedAction('excel')">📊 Excel İndir</button>
      </div>

      <div class="filter-grid no-print">
        <input type="text" id="searchInput" class="full" value="" autocomplete="off" placeholder="Ara (Sıra No, Başlık, Link, Ekleyen Personel...)" oninput="renderRecords()" />
        <select id="filterPersonel" onchange="renderRecords()"><option value="">Tüm Personeller</option></select>
        <button type="button" class="btn-outline btn-sm" onclick="clearFilters()">Filtreleri Temizle</button>
      </div>

      <div id="recordsList"></div>
    </div>
  </div>

  <!-- ŞİFRE DOĞRULAMA MODALI -->
  <div id="authModal" class="modal-backdrop">
    <div class="modal-box">
      <h3 id="authModalTitle">Yetkili Şifresi Giriniz</h3>
      <input type="password" id="authPasswordInput" inputmode="numeric" autocomplete="new-password" placeholder="••••••" />
      <div class="btn-row" style="margin-bottom:0;">
        <button type="button" class="btn-red" onclick="confirmProtectedAction()">Onayla</button>
        <button type="button" class="btn-outline" onclick="closeAuthModal()">İptal</button>
      </div>
    </div>
  </div>

  <script src="https://cdn.sheetjs.com/xlsx-0.20.1/package/dist/xlsx.full.min.js"></script>
  <script>
    const SCRIPT_URL = "https://script.google.com/macros/s/AKfycbyBe0YKnwOvyjXerfHqTEGvMA0iBFWBun58rtCnpicl8DC5IMGKxUXf0ApsXiH35238/exec";
    let activePassHash = "Mzk0Mzkz";

    const DEFAULT_TANIMLAR = {
      EKLEYEN_PERSONEL: [
        "Murat ORTAÇ (Amir)",
        "Muhammet GÜL",
        "Can BUZDAĞ",
        "Oğuzhan KARAPINAR",
        "Mehmet AŞICI",
        "Berkay KESKİN",
        "Veysi GÜLSÜN",
        "Ramazan BAYTEKİN",
        "Ferhat DOĞAN"
      ]
    };

    let tanimlar = JSON.parse(JSON.stringify(DEFAULT_TANIMLAR));
    let records = [];
    let pendingAction = null;

    function trNormalize(str) {
      return String(str || "")
        .replace(/İ/g, "i")
        .replace(/I/g, "ı")
        .replace(/Ğ/g, "ğ")
        .replace(/Ü/g, "ü")
        .replace(/Ş/g, "ş")
        .replace(/Ö/g, "ö")
        .replace(/Ç/g, "ç")
        .toLocaleLowerCase("tr");
    }

    function verifyPass(val) {
      try { return btoa(String(val).trim()) === activePassHash; } catch (e) { return false; }
    }

    function setTodayAsDefaultDate() {
      const inp = document.getElementById("yayinlanmaTarihi");
      if (!inp.value) {
        const now = new Date();
        const yyyy = now.getFullYear();
        const mm = String(now.getMonth() + 1).padStart(2, "0");
        const dd = String(now.getDate()).padStart(2, "0");
        inp.value = `${yyyy}-${mm}-${dd}`;
      }
    }

    function formatDisplayDate(val) {
      if (!val) return "";
      const s = String(val).trim();
      const mIso = s.match(/^(\d{4})-(\d{2})-(\d{2})$/);
      if (mIso) return `${mIso[3]}.${mIso[2]}.${mIso[1]}`;

      const mDmy = s.match(/^(\d{1,2})\.(\d{1,2})\.(\d{4})$/);
      if (mDmy) {
        return `${String(mDmy[1]).padStart(2, "0")}.${String(mDmy[2]).padStart(2, "0")}.${mDmy[3]}`;
      }

      if (s.indexOf("GMT") !== -1) {
        const parsed = new Date(s);
        if (!isNaN(parsed.getTime())) {
          const dd = String(parsed.getDate()).padStart(2, "0");
          const mm = String(parsed.getMonth() + 1).padStart(2, "0");
          const yyyy = parsed.getFullYear();
          return `${dd}.${mm}.${yyyy}`;
        }
      }
      return s;
    }

    function toInputDate(val) {
      const clean = formatDisplayDate(val);
      const dmy = clean.match(/^(\d{2})\.(\d{2})\.(\d{4})$/);
      return dmy ? `${dmy[3]}-${dmy[2]}-${dmy[1]}` : "";
    }

    function parseRecordDate(str) {
      const clean = formatDisplayDate(str);
      if (!clean) return 0;
      const m = String(clean).match(/^(\d{1,2})\.(\d{1,2})\.(\d{4})$/);
      if (m) {
        return new Date(Number(m[3]), Number(m[2]) - 1, Number(m[1])).getTime();
      }
      const parsed = Date.parse(clean);
      return isNaN(parsed) ? 0 : parsed;
    }

    function updateAutoSiraNo() {
      if (document.getElementById("editRowIndex").value !== "") return;
      let maxNum = 0;
      records.forEach(r => {
        const s = String(r["SIRA NO"] || "").trim().toUpperCase();
        const match = s.match(/^SNM-(\d+)$/);
        if (match) {
          const n = parseInt(match[1], 10);
          if (!isNaN(n) && n > maxNum) maxNum = n;
        }
      });
      document.getElementById("siraNo").value = `SNM-${maxNum + 1}`;
    }

    function populateDropdowns() {
      fillSelect("ekleyenPersonel", tanimlar.EKLEYEN_PERSONEL, "Personel Seçin");
      fillSelect("filterPersonel", tanimlar.EKLEYEN_PERSONEL, "Tüm Personeller", true);
    }

    function fillSelect(id, items, placeholder, keepEmpty = false) {
      const sel = document.getElementById(id);
      const prev = sel.value;
      sel.innerHTML = `<option value="">${placeholder}</option>`;
      (items || []).forEach((item, idx) => {
        const opt = document.createElement("option");
        opt.value = `${item}__${idx}`;
        opt.setAttribute("data-val", item);
        opt.textContent = item;
        sel.appendChild(opt);
      });
      if (prev) {
        const matched = Array.from(sel.options).find(o => o.value === prev || o.getAttribute("data-val") === prev);
        if (matched) sel.value = matched.value;
        else if (keepEmpty) sel.value = "";
      } else if (keepEmpty) {
        sel.value = "";
      }
    }

    function getSelectValue(id) {
      const sel = document.getElementById(id);
      const opt = sel.options[sel.selectedIndex];
      if (!opt || !opt.value) return "";
      return opt.getAttribute("data-val") || opt.value;
    }

    function setSelectByText(id, val) {
      const sel = document.getElementById(id);
      const target = String(val || "").trim();
      if (!target) {
        sel.value = "";
        return;
      }
      const matched = Array.from(sel.options).find(o => o.getAttribute("data-val") === target || o.value === target);
      sel.value = matched ? matched.value : "";
    }

    function normalizeUrl(url) {
      const u = String(url || "").trim();
      if (!u) return "";
      if (/^https?:\/\//i.test(u)) return u;
      return `https://${u}`;
    }

    function escapeHtml(str) {
      return String(str || "")
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }

    async function loadFromSheet() {
      const st = document.getElementById("syncStatus");
      st.textContent = "Senkronize ediliyor...";
      try {
        const res = await fetch(`${SCRIPT_URL}?action=getAll&t=${Date.now()}`);
        const data = await res.json();
        if (data.tanimlar) {
          if (data.tanimlar.EKLEYEN_PERSONEL?.length) tanimlar.EKLEYEN_PERSONEL = data.tanimlar.EKLEYEN_PERSONEL;
          if (data.tanimlar.SIFRE_HASH) activePassHash = data.tanimlar.SIFRE_HASH;
          populateDropdowns();
        }
        records = Array.isArray(data.records) ? data.records : [];
        st.textContent = `Çevrimiçi (${records.length} kayıt)`;
        updateAutoSiraNo();
        renderRecords();
      } catch (err) {
        st.textContent = "Bağlantı Hatası";
      }
    }

    async function handleFormSubmit(e) {
      e.preventDefault();
      const editIdx = document.getElementById("editRowIndex").value;
      const payload = {
        "SIRA NO": document.getElementById("siraNo").value.trim(),
        "BAŞLIK": document.getElementById("baslik").value.trim(),
        "SUNUM LİNKİ": normalizeUrl(document.getElementById("sunumLinki").value),
        "YAYINLANMA TARİHİ": formatDisplayDate(document.getElementById("yayinlanmaTarihi").value),
        "EKLEYEN PERSONEL": getSelectValue("ekleyenPersonel")
      };

      if (editIdx !== "") {
        pendingAction = { type: "saveEdit", rowIndex: Number(editIdx), payload };
        openAuthModal("Değişikliği Kaydetmek İçin Şifre");
        return;
      }

      await sendToSheet("add", payload);
      resetForm();
    }

    async function sendToSheet(action, payload, rowIndex = null) {
      const st = document.getElementById("syncStatus");
      st.textContent = "İşleniyor...";
      try {
        await fetch(SCRIPT_URL, {
          method: "POST",
          mode: "no-cors",
          headers: { "Content-Type": "text/plain;charset=utf-8" },
          body: JSON.stringify({ action, rowIndex, data: payload })
        });
        setTimeout(() => loadFromSheet(), 900);
      } catch (err) {
        alert("Google Sheet'e gönderilirken hata oluştu.");
        st.textContent = "Hata";
      }
    }

    function startEdit(rowIndex) {
      const rec = records.find(r => r._rowIndex === rowIndex);
      if (!rec) return;

      document.getElementById("editRowIndex").value = rowIndex;
      document.getElementById("formTitle").textContent = `SUNUM DÜZENLE (${rec["SIRA NO"] || ""})`;
      document.getElementById("siraNo").value = rec["SIRA NO"] || "";
      document.getElementById("baslik").value = rec["BAŞLIK"] || "";
      document.getElementById("sunumLinki").value = rec["SUNUM LİNKİ"] || "";
      document.getElementById("yayinlanmaTarihi").value = toInputDate(rec["YAYINLANMA TARİHİ"] || "");
      setSelectByText("ekleyenPersonel", rec["EKLEYEN PERSONEL"] || "");

      document.getElementById("submitBtn").textContent = "✅ Değişikliği Kaydet";
      document.getElementById("cancelEditBtn").style.display = "inline-flex";
      document.getElementById("sunumForm").scrollIntoView({ behavior: "smooth" });
    }

    function resetForm() {
      document.getElementById("sunumForm").reset();
      document.getElementById("editRowIndex").value = "";
      document.getElementById("formTitle").textContent = "YENİ SUNUM EKLE";
      document.getElementById("submitBtn").textContent = "💾 Kaydet";
      document.getElementById("cancelEditBtn").style.display = "none";
      setTodayAsDefaultDate();
      updateAutoSiraNo();
    }

    function requestProtectedAction(type, rowIndex = null) {
      pendingAction = { type, rowIndex };
      const titles = {
        delete: "Kaydı Silmek İçin Şifre",
        pdf: "PDF Çıktısı İçin Şifre",
        excel: "Excel Çıktısı İçin Şifre"
      };
      openAuthModal(titles[type] || "Yetkili Şifresi");
    }

    function openAuthModal(title) {
      document.getElementById("authModalTitle").textContent = title;
      const inp = document.getElementById("authPasswordInput");
      inp.value = "";
      document.getElementById("authModal").style.display = "flex";
      setTimeout(() => inp.focus(), 100);
    }

    function closeAuthModal() {
      document.getElementById("authModal").style.display = "none";
      pendingAction = null;
    }

    async function confirmProtectedAction() {
      const val = document.getElementById("authPasswordInput").value;
      if (!verifyPass(val)) {
        alert("Hatalı şifre!");
        document.getElementById("authPasswordInput").value = "";
        return;
      }
      const act = pendingAction;
      closeAuthModal();
      if (!act) return;

      if (act.type === "saveEdit") {
        await sendToSheet("update", act.payload, act.rowIndex);
        resetForm();
      } else if (act.type === "delete") {
        await sendToSheet("delete", {}, act.rowIndex);
      } else if (act.type === "pdf") {
        window.print();
      } else if (act.type === "excel") {
        exportToExcel();
      }
    }

    function getFilteredRecords() {
      const q = trNormalize((document.getElementById("searchInput").value || "").trim());
      const fPersonel = getSelectValue("filterPersonel");

      return records
        .filter(r => {
          if (fPersonel && r["EKLEYEN PERSONEL"] !== fPersonel) return false;
          if (q) {
            const hay = trNormalize(Object.values(r).join(" "));
            if (!hay.includes(q)) return false;
          }
          return true;
        })
        .sort((a, b) => {
          const rowDiff = (Number(b._rowIndex) || 0) - (Number(a._rowIndex) || 0);
          if (rowDiff !== 0) return rowDiff;
          return parseRecordDate(b["YAYINLANMA TARİHİ"]) - parseRecordDate(a["YAYINLANMA TARİHİ"]);
        });
    }

    function clearFilters() {
      document.getElementById("searchInput").value = "";
      document.getElementById("filterPersonel").value = "";
      renderRecords();
    }

    function renderRecords() {
      const list = getFilteredRecords();
      document.getElementById("totalCount").textContent = list.length;
      const container = document.getElementById("recordsList");

      if (list.length === 0) {
        container.innerHTML = `<div style="text-align:center;color:#64748b;padding:12px;">Kayıt bulunamadı.</div>`;
        return;
      }

      container.innerHTML = list.map(r => {
        const cleanTarih = formatDisplayDate(r["YAYINLANMA TARİHİ"] || "") || "-";
        const safeUrl = normalizeUrl(r["SUNUM LİNKİ"] || "");
        const openBtn = safeUrl
          ? `<a href="${escapeHtml(safeUrl)}" target="_blank" rel="noopener noreferrer" style="text-decoration:none;"><button type="button" class="btn-blue btn-sm">🔗 Sunumu Aç</button></a>`
          : "";
        return `
          <div class="record-card">
            <div class="record-top">
              <div>
                <span class="sira-tag">${escapeHtml(r["SIRA NO"] || "-")}</span>
                <strong style="margin-left:4px;">${escapeHtml(r["BAŞLIK"] || "-")}</strong>
              </div>
              <span class="date-pill">${escapeHtml(cleanTarih)}</span>
            </div>
            <div class="record-meta">
              <b>Ekleyen Personel:</b> ${escapeHtml(r["EKLEYEN PERSONEL"] || "-")}<br>
              ${safeUrl ? `<b>Link:</b> <a class="link-text" href="${escapeHtml(safeUrl)}" target="_blank" rel="noopener noreferrer">${escapeHtml(safeUrl)}</a>` : ""}
            </div>
            <div class="record-actions no-print">
              ${openBtn}
              <button type="button" class="btn-outline btn-sm" onclick="startEdit(${r._rowIndex})">✏️ Düzenle</button>
              <button type="button" class="btn-red btn-sm" onclick="requestProtectedAction('delete', ${r._rowIndex})">🗑️ Sil</button>
            </div>
          </div>
        `;
      }).join("");
    }

    function exportToExcel() {
      const list = getFilteredRecords().map(r => ({
        "SIRA NO": r["SIRA NO"] || "",
        "BAŞLIK": r["BAŞLIK"] || "",
        "SUNUM LİNKİ": r["SUNUM LİNKİ"] || "",
        "YAYINLANMA TARİHİ": formatDisplayDate(r["YAYINLANMA TARİHİ"] || ""),
        "EKLEYEN PERSONEL": r["EKLEYEN PERSONEL"] || ""
      }));
      const ws = XLSX.utils.json_to_sheet(list);
      const wb = XLSX.utils.book_new();
      XLSX.utils.book_append_sheet(wb, ws, "Sunumlar");
      XLSX.writeFile(wb, `Sunumlar_${new Date().toISOString().slice(0, 10)}.xlsx`);
    }

    window.addEventListener("DOMContentLoaded", () => {
      document.getElementById("searchInput").value = "";
      setTodayAsDefaultDate();
      updateAutoSiraNo();
      populateDropdowns();
      loadFromSheet();
    });
  </script>
</body>
</html>
