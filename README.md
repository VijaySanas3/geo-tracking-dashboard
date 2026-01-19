<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Geo-Tracking Dashboard</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
  <style>
    body { margin: 0; font-family: 'Segoe UI', Arial, sans-serif; background:#eef2f7; }
    header { padding: 14px; background: linear-gradient(90deg,#1f2937,#111827); color: white; font-size: 20px; font-weight: 600; text-align: center; letter-spacing:0.3px; }

    .controls {
      padding:12px 16px;
      background:white;
      display:flex;
      gap:16px;
      align-items:center;
      flex-wrap:wrap;
      box-shadow:0 2px 6px rgba(0,0,0,0.1);
      z-index: 1000;
    }

    .controls label { font-size:13px; color:#374151; }
    .controls select, .controls input[type="date"] {
      padding:6px 8px;
      border-radius:6px;
      border:1px solid #d1d5db;
      background:#f9fafb;
    }

    .btn {
      padding:7px 14px;
      border-radius:6px;
      border:none;
      cursor:pointer;
      background:#2563eb;
      color:white;
      font-weight:500;
    }

    .btn:hover { background:#1d4ed8; }

    .status { padding:6px 12px; font-size:13px; color:#374151; }

    #map { height: 78vh; width: 100%; position: relative; z-index: 1; }

    .legend {
      position:absolute;
      bottom:20px;
      right:20px;
      background:white;
      padding:12px;
      border-radius:8px;
      box-shadow:0 2px 6px rgba(0,0,0,0.15);
      font-size:13px;
      line-height:1.6;
      z-index: 9999;
      pointer-events: auto;
    }

    .legend-item { display:flex; align-items:center; gap:8px; }
    .legend img { width:20px; height:20px; }
  </style>
</head>
<body>

<header>Field Operations Geo-Tracking Dashboard</header>

<div class="controls">
  <button class="btn" id="refreshBtn">🔄 Refresh</button>

  <label><b>Select Date:</b></label>
  <input type="date" id="dateFilter" />

  <label><b>Select Radius:</b></label>
  <select id="radiusFilter">
    <option value="10">10 km (very strict)</option>
    <option value="25" selected>25 km (city-level)</option>
    <option value="50">50 km (district-level)</option>
    <option value="100">100 km (regional)</option>
  </select>

  <label><b>Select Engineer:</b></label>
  <select id="engineerFilter">
    <option value="">All Engineers</option>
  </select>

  <span class="status" id="status"></span>
</div>

<div id="map"></div>

<div class="legend">
  <b>Legend</b>
  <div class="legend-item"><img src="https://cdn-icons-png.flaticon.com/512/1995/1995574.png"> Engineer Location</div>
  <div class="legend-item"><img src="https://cdn-icons-png.flaticon.com/512/942/942748.png"> Open Ticket</div>
</div>

<script>
  /******************** CONFIG ********************/
  const ENGINEERS_CSV_URL = "https://docs.google.com/spreadsheets/d/e/2PACX-1vROTOKOKArHwhmJDUH1kj2icvEcNRFnv2GBNcAHiAaEIeZfnwkOhMKcBm2DO_80CyfaGbVtd5MRLJto/pub?gid=0&single=true&output=csv";
  const TICKETS_CSV_URL   = "https://docs.google.com/spreadsheets/d/e/2PACX-1vROTOKOKArHwhmJDUH1kj2icvEcNRFnv2GBNcAHiAaEIeZfnwkOhMKcBm2DO_80CyfaGbVtd5MRLJto/pub?gid=430056381&single=true&output=csv";
  const CITYMASTER_CSV_URL = "https://docs.google.com/spreadsheets/d/e/2PACX-1vROTOKOKArHwhmJDUH1kj2icvEcNRFnv2GBNcAHiAaEIeZfnwkOhMKcBm2DO_80CyfaGbVtd5MRLJto/pub?gid=456020163&single=true&output=csv";

  /******************** MAP INIT ********************/
  const map = L.map('map').setView([22.9734, 78.6569], 5);

  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    attribution: '© OpenStreetMap'
  }).addTo(map);

  const engineerIcon = L.icon({
    iconUrl: 'https://cdn-icons-png.flaticon.com/512/1995/1995574.png',
    iconSize: [30, 30]
  });

  const ticketIcon = L.icon({
    iconUrl: 'https://cdn-icons-png.flaticon.com/512/942/942748.png',
    iconSize: [30, 30]
  });

  let engineers = [];
  let tickets = [];
  let cityMaster = {};

  let engineerMarkers = [];
  let ticketMarkers = [];
  let selectedEngineer = "";

  const statusEl = document.getElementById("status");

  /******************** CSV PARSER ********************/
  function parseCSV(text) {
    const rows = text.split("\n").map(r => r.split(",").map(v => v.replace(/\r/g, '').trim()));
    const headers = rows.shift();
    return rows.filter(r => r.length === headers.length).map(r => {
      const obj = {};
      headers.forEach((h, i) => obj[h] = r[i]);
      return obj;
    });
  }

  const CORS_PROXY = "https://api.allorigins.win/raw?url=";

  async function loadCSV(url) {
    const res = await fetch(CORS_PROXY + encodeURIComponent(url));
    const text = await res.text();
    return parseCSV(text);
  }

  /******************** LOAD DATA ********************/
  async function loadAllData() {
    try {
      statusEl.textContent = "Loading data...";

      const cityRows = await loadCSV(CITYMASTER_CSV_URL);
      cityMaster = {};
      cityRows.forEach(c => {
        if (c.City && c.Latitude && c.Longitude) {
          cityMaster[c.City] = { lat: parseFloat(c.Latitude), lng: parseFloat(c.Longitude) };
        }
      });

      const engineerRows = await loadCSV(ENGINEERS_CSV_URL);
      engineers = engineerRows.map(e => ({
        name: e.Engineer_Name,
        city: e.Current_City,
        date: e.Date,
        lat: cityMaster[e.Current_City]?.lat,
        lng: cityMaster[e.Current_City]?.lng
      })).filter(e => e.lat && e.lng);

      const ticketRows = await loadCSV(TICKETS_CSV_URL);
      tickets = ticketRows.map(t => ({
        id: t.Ticket_ID,
        city: t.City,
        status: t.Status,
        priority: t.Priority,
        lat: cityMaster[t.City]?.lat,
        lng: cityMaster[t.City]?.lng
      })).filter(t => t.lat && t.lng);

      populateEngineerDropdown();
      renderEngineers();
      renderTickets();

      statusEl.textContent = "✅ Data loaded";
    } catch (e) {
      console.error(e);
      statusEl.textContent = "⚠️ Unable to load live data";
    }
  }

  /******************** RENDER ********************/
  function renderEngineers(filterDate = null) {
    engineerMarkers.forEach(m => map.removeLayer(m));
    engineerMarkers = [];

    engineers
      .filter(e => (!filterDate || e.date === filterDate) && (!selectedEngineer || e.name === selectedEngineer))
      .forEach(e => {
        const marker = L.marker([e.lat, e.lng], { icon: engineerIcon })
          .addTo(map)
          .bindPopup(`<b>Engineer</b><br>${e.name}<br>${e.city}`);
        engineerMarkers.push(marker);
      });
  }

  function renderTickets() {
    ticketMarkers.forEach(m => map.removeLayer(m));
    ticketMarkers = [];

    tickets.forEach(t => {
      const marker = L.marker([t.lat, t.lng], { icon: ticketIcon })
        .addTo(map)
        .bindPopup(`<b>Ticket</b><br>ID: ${t.id}<br>${t.city}<br>${t.priority}`);
      ticketMarkers.push(marker);
    });
  }

  function populateEngineerDropdown() {
    const select = document.getElementById("engineerFilter");
    select.innerHTML = '<option value="">All Engineers</option>';

    [...new Set(engineers.map(e => e.name))].forEach(name => {
      const opt = document.createElement("option");
      opt.value = name;
      opt.textContent = name;
      select.appendChild(opt);
    });
  }

  /******************** EVENTS ********************/
  document.getElementById("engineerFilter").addEventListener("change", function () {
    selectedEngineer = this.value;
    const selectedDate = document.getElementById("dateFilter").value || null;
    renderEngineers(selectedDate);
  });

  document.getElementById("dateFilter").addEventListener("change", function () {
    const selectedDate = this.value;
    renderEngineers(selectedDate);
  });

  document.getElementById("radiusFilter").addEventListener("change", function () {
    statusEl.textContent = `Radius filter selected: ${this.value} km (logic coming next)`;
  });

  document.getElementById("refreshBtn").addEventListener("click", function () {
    statusEl.textContent = "Refreshing data...";
    loadAllData();
  });

  /******************** START ********************/
  document.addEventListener("DOMContentLoaded", function() {
    loadAllData();
  });
</script>

</body>
</html>
