<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Language Garden</title>
<style>
  :root { box-sizing: border-box; --bg:#0b0820; --tx:#efedff; --mut:#a9a5d6; }
  @media (prefers-color-scheme: dark) { :root:not([data-theme="light"]) { --bg:#0b0820; } }
  :root[data-theme="dark"] { --bg:#0b0820; }
  html, body { height: 100%; margin: 0; background: var(--bg); color: var(--tx); font: 15px/1.4 system-ui, -apple-system, "Segoe UI", sans-serif; overflow: hidden; }
  canvas { position: fixed; inset: 0; width: 100%; height: 100%; display: block; }
  #top { position: fixed; left: 0; right: 0; top: 0; padding: calc(env(safe-area-inset-top, 0px) + 12px) 16px 0; text-align: center; pointer-events: none; }
  #top h1 { margin: 0; font-size: 24px; } #top p { margin: 2px 0 0; color: var(--mut); font-size: 13px; }
  #bar { position: fixed; left: 0; right: 0; bottom: 0; padding: 10px 14px calc(env(safe-area-inset-bottom, 0px) + 12px); background: linear-gradient(transparent, rgba(11,8,32,.92) 35%); }
  .row { display: flex; gap: 8px; max-width: 520px; margin: 0 auto; }
  input { flex: 1; min-width: 0; padding: 12px 14px; border-radius: 14px; border: 1px solid #3a3470; background: rgba(25,21,53,.9); color: var(--tx); font: inherit; font-size: 16px; }
  button { padding: 12px 16px; border-radius: 14px; border: 0; background: #8b7cff; color: #0e0b1f; font: inherit; font-weight: 700; cursor: pointer; }
  .chips { display: flex; flex-wrap: wrap; gap: 6px; justify-content: center; margin: 8px auto 0; max-width: 520px; }
  .chip { padding: 5px 11px; border-radius: 999px; border: 1px solid #3a3470; background: transparent; color: var(--mut); font-weight: 500; font-size: 13px; }
  #toast { position: fixed; left: 50%; top: 22%; transform: translateX(-50%); padding: 10px 16px; border-radius: 14px; background: rgba(25,21,53,.92); border: 1px solid #8b7cff; text-align: center; opacity: 0; transition: opacity .5s; pointer-events: none; max-width: 86%; }
</style>
</head>
<body>
<canvas id="c"></canvas>
<div id="top"><h1>Language Garden 🌱</h1><p>Words with the same meaning draw the same thing: quyosh · sun · matahari<br>Type a new word and AI draws it! · Gardener: ZAROBIDDIN</p></div>
<div id="toast"></div>
<div id="bar">
  <div class="row"><input id="w" placeholder="Type a word (Uzbek, English, Indonesian)" maxlength="16" autocomplete="off"><button id="go">Plant 🌱</button></div>
  <div class="chips" id="chips"></div>
</div>
<script>
  const cv = document.getElementById("c"), ctx = cv.getContext("2d");
  let W, H, dpr;
  function fit() { dpr = window.devicePixelRatio || 1; W = innerWidth; H = innerHeight; cv.width = W * dpr; cv.height = H * dpr; }
  addEventListener("resize", fit); fit();
  const R = (a, b) => a + Math.random() * (b - a), ease = (x) => 1 - Math.pow(1 - x, 3);
  const hs = (s) => { let h = 7; for (const c of s) h = (h * 31 + c.charCodeAt(0)) >>> 0; return h; };

  // Words: the same index = the same meaning in all 3 languages
  // 4th item = which drawing to use (see OBJ). Words without it grow as flowers.
  const WORDS = [["salom","hello","halo"],["rahmat","thank you","terima kasih"],["suv","water","air","drop"],["kitob","book","buku","book"],["do’st","friend","teman"],
    ["oila","family","keluarga"],["maktab","school","sekolah"],["uy","house","rumah","house"],["non","bread","roti"],["sevgi","love","cinta","heart"],["vaqt","time","waktu"],["pul","money","uang"],
    ["quyosh","sun","matahari","sun"],["oy","moon","bulan","moon"],["daraxt","tree","pohon","tree"],["mushuk","cat","kucing","cat"],["baliq","fish","ikan","fish"],
    ["qush","bird","burung","bird"],["mashina","car","mobil","car"],["tog’","mountain","gunung","mountain"],["yulduz","star","bintang","star"],["olma","apple","apel","apple"],
    ["gul","flower","bunga","flower"],["bulut","cloud","awan","cloud"],["soyabon","umbrella","payung","umbrella"],["kalit","key","kunci","key"],["soat","clock","jam","clock"],
    ["telefon","phone","telepon","phone"],["chiroq","lamp","lampu","lamp"],["stul","chair","kursi","chair"],["stakan","cup","cangkir","cup"],["velosiped","bicycle","sepeda","bicycle"],
    ["samolyot","airplane","pesawat","plane"],["raketa","rocket","roket","rocket"],["kema","ship","kapal","boat"],["avtobus","bus","bis","bus"],["kuchuk","dog","anjing","dog"],
    ["kapalak","butterfly","kupu-kupu","butterfly"],["qo’ziqorin","mushroom","jamur","mushroom"],["tort","cake","kue","cake"],["ko’z","eye","mata","eye"],["toj","crown","mahkota","crown"],
    ["olmos","diamond","berlian","diamond"],["chaqmoq","lightning","petir","lightning"],["musiqa","music","musik","music"],["qor","snow","salju","snow"],["olov","fire","api","fire"],
    ["to’p","ball","bola","ball"],["fotoapparat","camera","kamera","camera"],["archa","fir tree","pohon cemara","fir"]];
  // Drawings: SVG path strings in a 100x100 box
  const OBJ = {
    drop: ["M50 10C50 10 20 46 20 64A30 30 0 0 0 80 64C80 46 50 10 50 10Z"],
    book: ["M50 22Q30 12 10 20V80Q30 72 50 82Q70 72 90 80V20Q70 12 50 22Z", "M50 22V82"],
    house: ["M12 48L50 14L88 48", "M22 42V88H78V42", "M42 88V62H58V88"],
    heart: ["M50 86C10 56 14 22 36 22C44 22 50 28 50 34C50 28 56 22 64 22C86 22 90 56 50 86Z"],
    sun: ["M68 50a18 18 0 1 1-36 0a18 18 0 1 1 36 0", "M50 14V4M50 96V86M14 50H4M96 50H86M24 24l-7-7M76 24l7-7M24 76l-7 7M76 76l7 7"],
    moon: ["M65 15A38 38 0 1 0 85 70A30 30 0 0 1 65 15Z"],
    tree: ["M45 90V58M55 90V58", "M50 12C28 12 20 36 32 48C18 54 26 74 42 66H58C74 74 82 54 68 48C80 36 72 12 50 12Z"],
    cat: ["M22 40L28 14L44 28Q50 26 56 28L72 14L78 40Q86 52 78 68Q68 86 50 86Q32 86 22 68Q14 52 22 40Z", "M38 50h.1M62 50h.1", "M46 62L50 66L54 62M50 66V72", "M36 66L16 62M36 70L16 74M64 66L84 62M64 70L84 74"],
    fish: ["M12 50Q40 20 70 50Q40 80 12 50Z", "M70 50L92 32V68Z", "M28 46h.1"],
    bird: ["M8 58Q28 24 50 54Q72 24 92 58", "M50 54V70"],
    car: ["M8 62V48L22 46L34 30H66L78 46L92 48V62Z", "M34 66a8 8 0 1 1-16 0a8 8 0 1 1 16 0", "M82 66a8 8 0 1 1-16 0a8 8 0 1 1 16 0"],
    mountain: ["M5 88L36 28L56 60L68 44L95 88Z", "M28 42L36 28L44 42"],
    star: ["M50 8L61 38L92 38L67 57L76 88L50 69L24 88L33 57L8 38L39 38Z"],
    apple: ["M50 30C30 20 12 38 20 62C26 82 42 88 50 82C58 88 74 82 80 62C88 38 70 20 50 30Z", "M50 30Q50 16 60 10"],
    flower: ["M60 20a10 10 0 1 1-20 0a10 10 0 1 1 20 0", "M73 30a10 10 0 1 1-20 0a10 10 0 1 1 20 0", "M68 46a10 10 0 1 1-20 0a10 10 0 1 1 20 0", "M52 46a10 10 0 1 1-20 0a10 10 0 1 1 20 0", "M47 30a10 10 0 1 1-20 0a10 10 0 1 1 20 0", "M55 34a5 5 0 1 1-10 0a5 5 0 1 1 10 0", "M50 44V92", "M50 76Q70 66 78 76Q64 86 50 76"],
    cloud: ["M25 70A16 16 0 0 1 28 38A22 22 0 0 1 70 34A18 18 0 0 1 76 70Z"],
    umbrella: ["M10 50A40 40 0 0 1 90 50Z", "M50 50V82Q50 90 42 90Q36 90 36 84"],
    key: ["M42 30a14 14 0 1 1-28 0a14 14 0 1 1 28 0", "M36 40L86 90", "M66 70L76 60M76 80L86 70"],
    clock: ["M88 50a38 38 0 1 1-76 0a38 38 0 1 1 76 0", "M50 50V26M50 50L68 60"],
    phone: ["M30 8H70Q74 8 74 12V88Q74 92 70 92H30Q26 92 26 88V12Q26 8 30 8Z", "M42 82H58", "M26 20H74M26 76H74"],
    lamp: ["M50 8C30 8 22 26 30 42C36 52 38 58 38 66H62C62 58 64 52 70 42C78 26 70 8 50 8Z", "M40 74H60M42 82H58"],
    chair: ["M30 12V54H72", "M30 54V90M72 54V90"],
    cup: ["M22 30H70V62Q70 84 46 84Q22 84 22 62Z", "M70 38H80Q88 38 88 48Q88 58 70 58", "M34 14Q38 8 34 4M48 14Q52 8 48 4"],
    bicycle: ["M42 64a18 18 0 1 1-36 0a18 18 0 1 1 36 0", "M94 64a18 18 0 1 1-36 0a18 18 0 1 1 36 0", "M24 64L40 36H64L76 64M40 36L52 64H24M64 36L58 28H70"],
    plane: ["M50 8L58 40L92 60V68L58 56L56 80L68 90V94L50 88L32 94V90L44 80L42 56L8 68V60L42 40Z"],
    rocket: ["M50 8Q70 28 66 62H34Q30 28 50 8Z", "M34 52L20 70L34 68M66 52L80 70L66 68", "M44 74Q50 94 56 74", "M56 38a6 6 0 1 1-12 0a6 6 0 1 1 12 0"],
    boat: ["M10 62H90L78 82H22Z", "M50 60V14L80 54H50", "M44 60V30L24 56H44"],
    bus: ["M12 20H88V74H12Z", "M12 52H88", "M32 76a8 8 0 1 1-16 0a8 8 0 1 1 16 0", "M84 76a8 8 0 1 1-16 0a8 8 0 1 1 16 0", "M20 28H44V46H20ZM56 28H80V46H56Z"],
    dog: ["M26 34L14 20L12 52L26 56Q30 80 50 84Q70 80 74 56L88 52L86 20L74 34Q50 22 26 34Z", "M38 52h.1M62 52h.1", "M44 66Q50 74 56 66M50 62V68"],
    butterfly: ["M50 30V74", "M50 50Q18 8 12 36Q8 62 50 52", "M50 52Q18 56 28 84Q44 90 50 62", "M50 50Q82 8 88 36Q92 62 50 52", "M50 52Q82 56 72 84Q56 90 50 62", "M50 30Q44 16 38 12M50 30Q56 16 62 12"],
    mushroom: ["M12 52A38 36 0 0 1 88 52Z", "M38 52V82H62V52", "M30 40h.1M50 30h.1M68 42h.1"],
    cake: ["M16 52H84V86H16Z", "M16 64Q28 72 40 64Q52 72 64 64Q76 72 84 64", "M50 52V32", "M50 24Q46 30 50 32Q54 30 50 24Z"],
    eye: ["M6 50Q50 8 94 50Q50 92 6 50Z", "M62 50a12 12 0 1 1-24 0a12 12 0 1 1 24 0"],
    crown: ["M10 76L16 28L36 52L50 20L64 52L84 28L90 76Z"],
    diamond: ["M22 12H78L94 38L50 90L6 38Z", "M6 38H94M36 12L26 38L50 90L74 38L64 12"],
    lightning: ["M58 6L22 56H46L38 94L78 40H54Z"],
    music: ["M36 76a12 12 0 1 1-24 0a12 12 0 1 1 24 0", "M36 76V16L84 8V60", "M84 60a12 12 0 1 1-24 0a12 12 0 1 1 24 0"],
    snow: ["M50 6V94M12 28L88 72M12 72L88 28", "M42 14L50 22L58 14M42 86L50 78L58 86"],
    fire: ["M50 6C58 24 80 34 76 62C74 82 62 94 50 94C38 94 26 82 24 62C22 46 34 40 38 28C44 38 46 28 50 6Z"],
    ball: ["M88 50a38 38 0 1 1-76 0a38 38 0 1 1 76 0", "M50 12V88M12 50H88", "M24 24Q50 50 24 76M76 24Q50 50 76 76"],
    camera: ["M10 28H34L40 16H60L66 28H90V84H10Z", "M64 56a14 14 0 1 1-28 0a14 14 0 1 1 28 0"],
    fir: ["M50 12L72 40H58L80 66H62L88 90H12L38 66H20L42 40H28Z", "M44 90V98H56V90", "M50 2L52 7H57L53 10L55 15L50 12L45 15L47 10L43 7H48Z", "M34 80h.1M64 80h.1M44 54h.1M56 54h.1M50 30h.1"]
  };
  const LANGS = ["uz", "en", "id"], HUE = { uz: 205, en: 335, id: 150, "?": 45 }, MAP = {};
  WORDS.forEach((r, i) => r.slice(0, 3).forEach((w, j) => { MAP[w] = { i, lang: LANGS[j] }; }));

  let flowers = [];
  try { const s = JSON.parse(localStorage.getItem("bog") || "[]"); flowers = s.map((f) => Object.assign(f, { born: -10 })); } catch (e) {}
  let cache = {};
  try { cache = JSON.parse(localStorage.getItem("bogc") || "{}"); } catch (e) {}
  function save() { try { localStorage.setItem("bog", JSON.stringify(flowers.map((f) => ({ w: f.w, m: f.m, lang: f.lang, x: f.x, d: f.d, known: f.known, paths: f.paths, mix: f.mix })))); } catch (e) {} }

  const sparks = [], stars = Array.from({ length: 80 }, () => ({ x: Math.random(), y: Math.random() * 0.6, p: R(0, 6) }));
  const flies = Array.from({ length: 22 }, () => ({ x: Math.random(), y: R(0.4, 0.85), p: R(0, 6), s: R(0.2, 0.6) }));
  const blades = Array.from({ length: 110 }, () => ({ x: Math.random(), h: R(8, 26), p: R(0, 6) }));

  function toast(s) { const e = document.getElementById("toast"); e.textContent = s; e.style.opacity = 1; clearTimeout(toast.t); toast.t = setTimeout(() => { e.style.opacity = 0; }, 3500); }

  function plant(raw) {
    const w = raw.trim().toLowerCase().replace(/['‘ʻʼ`]/g, "\u2019"); if (!w || w.length > 16) return;
    const f = MAP[w], fl = { w, m: f ? f.i : 30 + hs(w) % 40, lang: f ? f.lang : "?", x: R(0.08, 0.92), d: Math.random(), born: performance.now() / 1000, known: !!f, paths: f && WORDS[f.i][3] ? OBJ[WORDS[f.i][3]] : (cache[w] || null) };
    flowers.push(fl); if (flowers.length > 30) flowers.shift(); save();
    if (f) {
      const same = flowers.filter((o) => o.known && o.m === fl.m), langs = new Set(same.map((o) => o.lang));
      if (langs.size === 3) { toast("✨ " + WORDS[fl.m].slice(0, 3).join(" = ") + ": three languages, one picture!"); same.forEach((o) => burst(o)); }
      else if (langs.size === 2) toast("🔗 Same meaning: " + same.map((o) => o.w).join(" = "));
    } else if (!fl.paths) aiDraw(fl);
  }
  // Unknown word: ask the AI to draw it as SVG paths
  async function aiDraw(fl) {
    try {
      const sample = window.claude ? await window.claude.use("sample") : null;
      if (!sample) { toast("🌼 A flower grew. AI drawing only works inside Claude"); return; }
      toast("🎨 AI is drawing “" + fl.w + "”…");
      const res = await sample('Draw a simple line-art icon of "' + fl.w + '" (the word may be Uzbek, English or Indonesian). Output ONLY compact JSON like {"paths":["M10 10L90 90"]} with 1 to 4 SVG path strings in a 100x100 box. Use only the commands M L Q C Z with absolute coordinates between 5 and 95. Keep each path under 400 characters.', { cache: false });
      const j = JSON.parse((res.text.match(/\{[\s\S]*\}/) || [""])[0]);
      const ok = Array.isArray(j.paths) && j.paths.length > 0 && j.paths.length <= 4 && j.paths.every((d) => typeof d === "string" && d.length < 600 && /^[MLQCZ0-9.,\s-]+$/.test(d));
      if (!ok) throw new Error("bad");
      j.paths.forEach((d) => new Path2D(d));
      fl.paths = j.paths; cache[fl.w] = j.paths; try { localStorage.setItem("bogc", JSON.stringify(cache)); } catch (e) {} fl._p = null; fl.born = performance.now() / 1000; save(); toast("✨ Drawn: " + fl.w);
    } catch (e) { toast("🌼 It stayed a flower: " + fl.w); }
  }
  // Draw an object: the lines draw themselves, then it fills with glow
  function thing(f, q, t) {
    const size = Math.min(W, H) * 0.27 * q.sc, k = size / 100, p = Math.max(0, Math.min(1, (t - f.born) / 3)), hue = HUE[f.lang], L = f.mix && f.mix[0].d ? 4000 : 420;
    const cx = q.gx, cy = q.gy - size * 0.55 + Math.sin(t * 1.2 + f.m) * 4;
    if (!f._p) f._p = f.mix ? f.mix.flatMap((o) => (o.d ? [o.d] : OBJ[o.k]).map((d) => { const p = new Path2D(); p.addPath(new Path2D(d), new DOMMatrix([o.s, 0, 0, o.s, o.x, o.y])); return p; })) : f.paths.map((d) => new Path2D(d));
    ctx.save(); ctx.translate(cx, cy); ctx.scale(k, k); ctx.translate(-50, -50);
    ctx.lineWidth = 2.6 / k; ctx.lineCap = "round"; ctx.lineJoin = "round";
    ctx.shadowColor = "hsl(" + hue + ",90%,60%)"; ctx.shadowBlur = 16;
    ctx.strokeStyle = "hsl(" + hue + ",90%,68%)"; ctx.fillStyle = "hsla(" + hue + ",90%,60%," + 0.2 * Math.max(0, (p - 0.7) / 0.3) + ")";
    ctx.setLineDash([L, L]); ctx.lineDashOffset = L * (1 - ease(p));
    for (const pp of f._p) { ctx.fill(pp); ctx.stroke(pp); }
    ctx.restore();
    ctx.fillStyle = "hsla(" + hue + ",80%,80%,.9)"; ctx.textAlign = "center"; ctx.font = "600 " + Math.round(11 + 3 * q.sc) + "px system-ui, sans-serif"; ctx.fillText(f.w, q.gx, q.gy + 14 + 6 * q.sc);
    return { hx: cx, hy: cy };
  }
  function geom(f, t) {
    const sc = 0.65 + 0.35 * f.d, g = Math.max(0, Math.min(1, (t - f.born) / 2.5)), e = ease(g);
    const gx = f.x * W, gy = H * 0.78 + f.d * H * 0.12, sh = (H * 0.14 + ((f.m * 37) % 60) * H / 700) * sc, lean = (((f.m * 13) % 21) - 10) * sc;
    const hx = gx + Math.sin(t * 1.1 + f.m) * 7 * g * sc + lean * g, hy = gy - sh * e;
    return { sc, g, gx, gy, hx, hy, lean };
  }
  function burst(f) { const q = geom(f, performance.now() / 1000); for (let i = 0; i < 24; i++) { const a = R(0, 6.283), s = R(20, 110); sparks.push({ x: q.hx, y: q.hy, vx: Math.cos(a) * s, vy: Math.sin(a) * s, life: R(0.6, 1.4) }); } }

  function head(f, q, t) {
    const s = ease(Math.max(0, (q.g - 0.55) / 0.45)); if (s <= 0) return;
    const size = (12 + Math.min(f.w.length, 10) * 1.7) * q.sc * s, n = 5 + f.m % 5, wid = size * (0.3 + ((f.m * 3) % 4) * 0.06), hue = HUE[f.lang], layers = 1 + f.m % 2;
    ctx.save(); ctx.translate(q.hx, q.hy); ctx.rotate(t * 0.15 * (f.m % 2 ? 1 : -1));
    ctx.shadowColor = "hsl(" + hue + ",90%,60%)"; ctx.shadowBlur = 16;
    for (let l = 0; l <= layers; l++) {
      const k = l ? 0.6 : 1, rot = l * Math.PI / n;
      ctx.fillStyle = "hsla(" + hue + ",85%," + (l ? 78 : 62) + "%,.88)";
      for (let i = 0; i < n; i++) { const a = rot + i * 6.283 / n; ctx.beginPath(); ctx.ellipse(Math.cos(a) * size * 0.55 * k, Math.sin(a) * size * 0.55 * k, size * 0.55 * k, wid * k, a, 0, 6.283); ctx.fill(); }
    }
    ctx.shadowBlur = 0; ctx.fillStyle = "#ffe66d"; ctx.beginPath(); ctx.arc(0, 0, size * 0.2, 0, 6.283); ctx.fill(); ctx.restore();
  }

  function frame(now) {
    const t = now / 1000; ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    const sky = ctx.createLinearGradient(0, 0, 0, H); sky.addColorStop(0, "#0b0820"); sky.addColorStop(0.7, "#241a5c"); sky.addColorStop(1, "#102a35");
    ctx.fillStyle = sky; ctx.fillRect(0, 0, W, H);
    for (const s of stars) { ctx.fillStyle = "rgba(255,255,255," + (0.35 + 0.35 * Math.sin(t * 1.5 + s.p)) + ")"; ctx.fillRect(s.x * W, s.y * H, 1.6, 1.6); }
    ctx.fillStyle = "#0d2a2a"; ctx.fillRect(0, H * 0.8, W, H * 0.2);
    ctx.strokeStyle = "#1f6f55"; ctx.lineWidth = 1.5;
    for (const b of blades) { const x = b.x * W, y = H * 0.8 + (b.p % 1) * H * 0.2; ctx.beginPath(); ctx.moveTo(x, y); ctx.lineTo(x + Math.sin(t + b.p) * 4, y - b.h); ctx.stroke(); }

    const list = flowers.slice().sort((a, b) => a.d - b.d), G = new Map();
    for (const f of list) {
      const q = geom(f, t); G.set(f, q); const hue = HUE[f.lang];
      if (f.paths) { Object.assign(q, thing(f, q, t)); continue; }
      ctx.strokeStyle = "hsl(" + (hue === 45 ? 120 : 140) + ",55%,38%)"; ctx.lineWidth = 3 * q.sc; ctx.beginPath(); ctx.moveTo(q.gx, q.gy);
      ctx.quadraticCurveTo(q.gx + q.lean * 0.2, (q.gy + q.hy) / 2, q.hx, q.hy); ctx.stroke();
      if (q.g > 0.5) { ctx.fillStyle = "#2e8f63"; ctx.beginPath(); ctx.ellipse((q.gx + q.hx) / 2 + 9 * q.sc, (q.gy + q.hy) / 2, 10 * q.sc, 4 * q.sc, -0.5, 0, 6.283); ctx.fill(); }
      head(f, q, t);
      ctx.fillStyle = "hsla(" + hue + ",80%,80%,.9)"; ctx.textAlign = "center"; ctx.font = "600 " + Math.round(11 + 3 * q.sc) + "px system-ui, sans-serif"; ctx.fillText(f.w, q.gx, q.gy + 14 + 6 * q.sc);
    }
    // Glowing links between flowers that share a meaning
    ctx.setLineDash([4, 6]); ctx.lineWidth = 1.5; ctx.strokeStyle = "rgba(255,230,109,.55)";
    for (let i = 0; i < list.length; i++) for (let j = i + 1; j < list.length; j++) {
      const a = list[i], b = list[j]; if (!a.known || !b.known || a.m !== b.m || a.lang === b.lang) continue;
      const p = G.get(a), r = G.get(b); ctx.beginPath(); ctx.moveTo(p.hx, p.hy); ctx.quadraticCurveTo((p.hx + r.hx) / 2, Math.min(p.hy, r.hy) - 40, r.hx, r.hy); ctx.stroke();
    }
    ctx.setLineDash([]);
    for (const f of flies) { const x = (f.x + Math.sin(t * f.s + f.p) * 0.05) * W, y = (f.y + Math.cos(t * f.s * 1.3 + f.p) * 0.04) * H; ctx.fillStyle = "rgba(255,240,150," + (0.5 + 0.5 * Math.sin(t * 3 + f.p)) + ")"; ctx.shadowColor = "#ffe66d"; ctx.shadowBlur = 10; ctx.beginPath(); ctx.arc(x, y, 2.2, 0, 6.283); ctx.fill(); }
    ctx.shadowBlur = 0;
    for (let i = sparks.length - 1; i >= 0; i--) { const s = sparks[i]; s.x += s.vx * 0.016; s.y += s.vy * 0.016; s.life -= 0.016; if (s.life <= 0) { sparks.splice(i, 1); continue; } ctx.fillStyle = "rgba(255,230,109," + Math.min(1, s.life) + ")"; ctx.fillRect(s.x, s.y, 3, 3); }
    requestAnimationFrame(frame);
  }
  requestAnimationFrame(frame);

  // Mash-up: combine 2 or 3 drawings into one new thing (names are joined with +)
  function mash() {
    const ids = WORDS.map((r, i) => i).filter((i) => WORDS[i][3]), n = ids.length, pick = () => ids[Math.floor(Math.random() * n)];
    const a = pick(); let b = pick(); while (b === a) b = pick();
    let c = -1; if (Math.random() < 0.5) { c = pick(); while (c === a || c === b) c = pick(); }
    const li = Math.floor(Math.random() * 3), parts = [a, b].concat(c >= 0 ? [c] : []);
    const name = parts.map((i) => WORDS[i][li]).join("+");
    const mix = [{ k: WORDS[a][3], s: 0.85, x: 8, y: 12 }, { k: WORDS[b][3], s: 0.45, x: 52, y: 0 }];
    if (c >= 0) mix.push({ k: WORDS[c][3], s: 0.4, x: 2, y: 58 });
    const fl = { w: name, m: a, lang: LANGS[li], x: R(0.08, 0.92), d: Math.random(), born: performance.now() / 1000, known: false, paths: OBJ[WORDS[a][3]], mix };
    flowers.push(fl); if (flowers.length > 30) flowers.shift(); save();
    toast("🧩 " + name + " · possible mixes: " + (n * (n - 1) * (n - 1) * 3).toLocaleString("en-US").replace(/,/g, " "));
  }

  // Gallery: 6000 different things, each made from its index number
  const IDS = WORDS.map((r, i) => i).filter((i) => WORDS[i][3]), NN = IDS.length, TOTAL = 6000, PER = 48;
  function spec(i) {
    const a = IDS[i % NN], b = IDS[(i % NN + 1 + Math.floor(i / NN) % (NN - 1)) % NN], v = Math.floor(i / (NN * (NN - 1))), li = v % 3;
    const mix = [{ k: WORDS[a][3], s: 0.85, x: 8, y: 12 }, { k: WORDS[b][3], s: 0.45, x: 52, y: 0 }];
    let name = WORDS[a][li] + "+" + WORDS[b][li];
    if (v >= 3) {
      let ci = (i * 7 + 3) % NN; while (IDS[ci] === a || IDS[ci] === b) ci = (ci + 1) % NN;
      mix.push({ k: WORDS[IDS[ci]][3], s: 0.4, x: 2, y: 58 }); name += "+" + WORDS[IDS[ci]][li];
    }
    return { a, li, mix, name };
  }
  function tile(sp) {
    const c = document.createElement("canvas"); c.width = c.height = 120; const x = c.getContext("2d"), hue = HUE[LANGS[sp.li]];
    x.translate(10, 10); x.lineWidth = 2.5; x.lineCap = "round"; x.lineJoin = "round";
    x.strokeStyle = "hsl(" + hue + ",90%,68%)"; x.fillStyle = "hsla(" + hue + ",90%,60%,.2)";
    for (const o of sp.mix) for (const d of (o.d ? [o.d] : OBJ[o.k])) { const p = new Path2D(); p.addPath(new Path2D(d), new DOMMatrix([o.s, 0, 0, o.s, o.x, o.y])); x.fill(p); x.stroke(p); }
    return c;
  }
  function plantMix(sp) {
    flowers.push({ w: sp.name, m: sp.a, lang: LANGS[sp.li], x: R(0.08, 0.92), d: Math.random(), born: performance.now() / 1000, known: false, paths: sp.gen ? [] : OBJ[WORDS[sp.a][3]], mix: sp.mix });
    if (flowers.length > 30) flowers.shift(); save(); toast("🧩 " + sp.name);
  }
  // 3000 generated drawings: 5 kinds of curves, each kind with its own numbers
  function gpath(i) {
    const t = i % 5, j = Math.floor(i / 5), p = 2 + j % 50, q = 1 + Math.floor(j / 50), pts = [];
    const add = (X, Y) => pts.push((50 + 44 * X).toFixed(1) + " " + (50 + 44 * Y).toFixed(1));
    if (t === 0) { const k = p / q, N = 60 * q + 200; for (let n = 0; n <= N; n++) { const a = n / N * 6.2832 * q, r = Math.cos(k * a); add(r * Math.cos(a), r * Math.sin(a)); } }
    else if (t === 1) { const R = p, d = 0.5 + q * 0.4, N = 400, m = R - 1 + d; for (let n = 0; n <= N; n++) { const a = n / N * 6.2832; add(((R - 1) * Math.cos(a) + d * Math.cos((R - 1) * a)) / m, ((R - 1) * Math.sin(a) - d * Math.sin((R - 1) * a)) / m); } }
    else if (t === 2) { const n = p + 2, s = q + 1; for (let k = 0; k <= n; k++) { const a = -1.5708 + 6.2832 * ((k * s) % n) / n; add(Math.cos(a), Math.sin(a)); } }
    else if (t === 3) { const a = 1 + p % 11, b = 1 + (q + 3 * p) % 11, ph = (p * q % 8) * 0.3927; for (let n = 0; n <= 600; n++) { const u = n / 600 * 6.2832; add(Math.sin(a * u + ph), Math.sin(b * u)); } }
    else { for (let n = 0; n <= 500; n++) { const a = n / 500 * 6.2832, r = 0.62 + 0.2 * Math.sin(p * a) + 0.1 * Math.sin((q + 3) * a); add(r * Math.cos(a), r * Math.sin(a)); } }
    return "M" + pts[0] + "L" + pts.slice(1).join("L");
  }
  function gspec(i) { return { a: i % 20, li: i % 3, gen: true, name: "drawing " + (i + 1), mix: [{ d: gpath(i), s: 1, x: 0, y: 0 }] }; }
  let page = 0, mode = 0;
  const TOT = () => (mode ? 3000 : TOTAL), PAGES = () => Math.ceil(TOT() / PER);
  const gal = document.createElement("div"), gh = document.createElement("div"), gg = document.createElement("div"), gt = document.createElement("span");
  gal.style.cssText = "position:fixed;inset:0;z-index:5;background:rgba(11,8,32,.97);display:none;flex-direction:column;padding:calc(env(safe-area-inset-top,0px) + 10px) 12px 12px";
  gh.style.cssText = "display:flex;gap:8px;align-items:center;justify-content:space-between;margin-bottom:8px";
  gg.style.cssText = "flex:1;overflow-y:auto;display:grid;grid-template-columns:repeat(auto-fill,minmax(84px,1fr));gap:8px;align-content:start";
  function showPage() {
    gt.textContent = (mode ? "3000 drawings" : "6000 things") + " · " + (page + 1) + " / " + PAGES(); gg.textContent = ""; gg.scrollTop = 0;
    for (let i = page * PER; i < Math.min(TOT(), (page + 1) * PER); i++) {
      const sp = mode ? gspec(i) : spec(i), b = document.createElement("button"), l = document.createElement("div"), c = tile(sp);
      b.style.cssText = "padding:4px;background:#191535;border:1px solid #3a3470;border-radius:12px;color:#a9a5d6;font-size:10px;min-width:0";
      c.style.width = "100%"; l.style.cssText = "overflow:hidden;text-overflow:ellipsis;white-space:nowrap"; l.textContent = sp.name;
      b.onclick = () => { plantMix(sp); gal.style.display = "none"; }; b.append(c, l); gg.append(b);
    }
  }
  [["◀", () => { page = (page + PAGES() - 1) % PAGES(); showPage(); }], [null], ["▶", () => { page = (page + 1) % PAGES(); showPage(); }], ["✕", () => { gal.style.display = "none"; }]].forEach(([t, fn]) => {
    if (!t) { gt.style.cssText = "color:#efedff;font-weight:600;font-size:14px"; gh.append(gt); return; }
    const b = document.createElement("button"); b.textContent = t; b.onclick = fn; gh.append(b);
  });
  gal.append(gh, gg); document.body.append(gal);

  // ---- UI ----
  const inp = document.getElementById("w");
  function go() { plant(inp.value); inp.value = ""; }
  document.getElementById("go").onclick = go;
  inp.onkeydown = (e) => { if (e.key === "Enter") go(); };
  ["archa", "quyosh", "sun", "matahari", "mushuk", "cat", "kucing"].forEach((w) => { const b = document.createElement("button"); b.className = "chip"; b.textContent = w; b.onclick = () => plant(w); document.getElementById("chips").append(b); });
  const NOUNS = "dinosaur teapot robot guitar piano violin drum trumpet candle lantern castle bridge tower lighthouse windmill tent igloo pyramid temple volcano island waterfall river desert forest jungle cactus palm pumpkin carrot tomato banana grapes cherry lemon pear strawberry watermelon pineapple coconut cheese burger donut cookie icecream coffee milk egg shark whale dolphin octopus crab turtle frog snake lizard spider ant bee ladybug owl eagle penguin parrot duck chicken rooster cow horse sheep goat pig rabbit squirrel fox wolf bear lion tiger elephant giraffe zebra monkey panda kangaroo camel deer hedgehog bat dragon unicorn ghost alien wizard knight pirate ninja clown scarecrow snowman mask sword shield bow arrow axe hammer wrench saw scissors needle button glove hat shoe sock scarf dress shirt jacket backpack suitcase wallet ring necklace watch glasses mirror comb brush toothbrush soap towel bucket broom ladder door window stairs fence gate bench table sofa pillow blanket curtain vase globe map compass telescope microscope magnet battery lightbulb plug keyboard laptop tablet television radio speaker headphones microphone balloon kite puzzle dice chess trophy medal flag anchor wheel gear rope chain bell whistle".split(" ");
  const aib = document.createElement("button"); aib.className = "chip"; aib.textContent = "🎲 AI thing"; aib.onclick = () => plant(NOUNS[Math.floor(Math.random() * NOUNS.length)]); document.getElementById("chips").append(aib);
  const rnd = document.createElement("button"); rnd.className = "chip"; rnd.textContent = "🎲 random"; rnd.onclick = () => { const r = WORDS[Math.floor(Math.random() * WORDS.length)]; plant(r[Math.floor(Math.random() * 3)]); }; document.getElementById("chips").append(rnd);
  const mix = document.createElement("button"); mix.className = "chip"; mix.textContent = "🧩 mix"; mix.onclick = mash; document.getElementById("chips").append(mix);
  const gb = document.createElement("button"); gb.className = "chip"; gb.textContent = "📚 6000 things"; gb.onclick = () => { mode = 0; page = 0; gal.style.display = "flex"; showPage(); }; document.getElementById("chips").append(gb);
  const gb2 = document.createElement("button"); gb2.className = "chip"; gb2.textContent = "🎨 3000 drawings"; gb2.onclick = () => { mode = 1; page = 0; gal.style.display = "flex"; showPage(); }; document.getElementById("chips").append(gb2);
  const clr = document.createElement("button"); clr.className = "chip"; clr.textContent = "🧹 clear"; clr.onclick = () => { flowers = []; save(); }; document.getElementById("chips").append(clr);
</script>
</body>
</html>
