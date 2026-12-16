const express = require('express');
const cors = require('cors');
const path = require('path');

const app = express();
const PORT = process.env.PORT || 3000;

app.use(cors());
app.use(express.json());
app.use(express.static(path.join(__dirname, 'public')));

// Bellek içi veri depoları (isteğe bağlı olarak SQLite/JSON dosyasına taşınabilir)
let quakeCache = { data: [], updatedAt: 0 };
const CACHE_TTL_MS = 30 * 1000; // 30 saniye önbellek

const users = new Map(); // email -> { email, passHash, question, answer, createdAt }
const tremorReports = []; // { id, place, lat, lng, mag, note, status: 'pending'|'verified'|'rejected', createdAt }
const safeStatuses = []; // { id, name, lat, lng, message, createdAt }
const familyGroups = new Map(); // inviteCode -> [{ name, status, updatedAt }]

// Kandilli / AFAD / USGS çoklu kaynaklı canlı deprem verisi proxy'si (CORS sorununu çözer)
async function fetchLiveEarthquakes() {
  if (Date.now() - quakeCache.updatedAt < CACHE_TTL_MS && quakeCache.data.length > 0) {
    return { source: 'cache', earthquakes: quakeCache.data };
  }

  // 1. Birincil Kaynak: Kandilli / ORFEUS-EMSC veya AFAD uyumlu açık uç nokta
  try {
    const res = await fetch('https://api.orhanaydogdu.com.tr/deprem/kandilli/live', {
      signal: AbortSignal.timeout(5000)
    });
    if (res.ok) {
      const json = await res.json();
      if (json.status && Array.isArray(json.result)) {
        const mapped = json.result.slice(0, 100).map((q, idx) => ({
          id: q.earthquake_id || `kandilli-${idx}`,
          title: q.title,
          mag: Number(q.mag),
          depth: Number(q.depth),
          lat: q.geojson?.coordinates?.[1],
          lng: q.geojson?.coordinates?.[0],
          date: q.date_time || q.date,
          source: 'Kandilli'
        }));
        quakeCache = { data: mapped, updatedAt: Date.now() };
        return { source: 'Kandilli', earthquakes: mapped };
      }
    }
  } catch (_) {}

  // 2. İkincil Yedek Kaynak: USGS Türkiye Koordinat Filtresi
  try {
    const end = new Date().toISOString();
    const start = new Date(Date.now() - 24 * 60 * 60 * 1000).toISOString();
    const usgsUrl = `https://earthquake.usgs.gov/fdsnws/event/1/query?format=geojson&starttime=${start}&endtime=${end}&minlatitude=35&maxlatitude=43&minlongitude=25&maxlongitude=45&orderby=time`;
    const res = await fetch(usgsUrl, { signal: AbortSignal.timeout(5000) });
    if (res.ok) {
      const json = await res.json();
      const mapped = (json.features || []).map((f) => ({
        id: f.id,
        title: f.properties.place,
        mag: Number(f.properties.mag),
        depth: Number(f.geometry.coordinates[2]),
        lat: f.geometry.coordinates[1],
        lng: f.geometry.coordinates[0],
        date: new Date(f.properties.time).toISOString(),
        source: 'USGS'
      }));
      quakeCache = { data: mapped, updatedAt: Date.now() };
      return { source: 'USGS', earthquakes: mapped };
    }
  } catch (_) {}

  return { source: 'fallback', earthquakes: quakeCache.data };
}

// --- API UÇ NOKTALARI ---

// 1. Sunucu Sağlık Kontrolü
app.get('/api/health', (req, res) => {
  res.json({ status: 'ok', uptime: process.uptime(), timestamp: new Date().toISOString() });
});

// 2. Canlı Deprem Listesi (Doğrulanmış topluluk bildirimleriyle birleşik)
app.get('/api/earthquakes', async (req, res) => {
  const minMag = parseFloat(req.query.minMag || '0');
  const city = (req.query.city || '').toString().toLowerCase().trim();

  const { source, earthquakes } = await fetchLiveEarthquakes();
  const verifiedCommunity = tremorReports
    .filter((r) => r.status === 'verified')
    .map((r) => ({
      id: r.id,
      title: `[Topluluk Doğrulamalı] ${r.place}`,
      mag: r.mag,
      depth: 5.0,
      lat: r.lat,
      lng: r.lng,
      date: r.createdAt,
      source: 'Topluluk'
    }));

  const combined = [...verifiedCommunity, ...earthquakes].filter((q) => {
    const matchMag = (q.mag || 0) >= minMag;
    const matchCity = !city || (q.title || '').toLowerCase().includes(city);
    return matchMag && matchCity;
  });

  res.json({ ok: true, source, count: combined.length, earthquakes: combined });
});

// 3. Kullanıcı Kayıt & Giriş
app.post('/api/auth/register', (req, res) => {
  const { email, password, question, answer } = req.body || {};
  if (!email || !password) return res.status(400).json({ ok: false, error: 'E-posta ve şifre zorunlu.' });
  if (users.has(email)) return res.status(409).json({ ok: false, error: 'Bu e-posta zaten kayıtlı.' });
  users.set(email, { email, password, question, answer: (answer || '').toLowerCase().trim(), createdAt: new Date().toISOString() });
  res.json({ ok: true, user: { email } });
});

app.post('/api/auth/login', (req, res) => {
  const { email, password } = req.body || {};
  const acc = users.get(email);
  if (!acc || acc.password !== password) {
    return res.status(401).json({ ok: false, error: 'Hatalı e-posta veya şifre.', question: acc?.question });
  }
  res.json({ ok: true, user: { email } });
});

// 4. "Sarsıntı Hissettim" Raporlama & Admin Doğrulama Kuyruğu
app.post('/api/tremors', (req, res) => {
  const { place, lat, lng, mag, note } = req.body || {};
  const report = {
    id: `trm-${Date.now()}`,
    place: place || 'Bilinmeyen Konum',
    lat: Number(lat) || 39.0,
    lng: Number(lng) || 35.0,
    mag: Number(mag) || 3.0,
    note: note || '',
    status: 'pending',
    createdAt: new Date().toISOString()
  };
  tremorReports.unshift(report);
  res.status(201).json({ ok: true, report });
});

app.get('/api/tremors', (req, res) => {
  res.json({ ok: true, reports: tremorReports });
});

app.patch('/api/tremors/:id', (req, res) => {
  const item = tremorReports.find((r) => r.id === req.params.id);
  if (!item) return res.status(404).json({ ok: false, error: 'Bildirim bulunamadı.' });
  if (['verified', 'rejected'].includes(req.body?.status)) {
    item.status = req.body.status;
  }
  res.json({ ok: true, report: item });
});

// 5. "Ben İyiyim" Durum Paylaşımı & Aile Güvenlik Ağı
app.post('/api/safe-status', (req, res) => {
  const { name, lat, lng, message, inviteCode } = req.body || {};
  const entry = {
    id: `safe-${Date.now()}`,
    name: name || 'Kullanıcı',
    lat: lat ?? null,
    lng: lng ?? null,
    message: message || 'Güvendeyim, durumum iyi.',
    createdAt: new Date().toISOString()
  };
  safeStatuses.unshift(entry);
  if (inviteCode) {
    const list = familyGroups.get(inviteCode) || [];
    list.unshift(entry);
    familyGroups.set(inviteCode, list);
  }
  res.status(201).json({ ok: true, entry });
});

app.get('/api/family/:inviteCode', (req, res) => {
  res.json({ ok: true, members: familyGroups.get(req.params.inviteCode) || [] });
});

app.listen(PORT, '0.0.0.0', () => {
  console.log(`Deprem Portalı Sunucusu çalışıyor: http://localhost:${PORT}`);
});