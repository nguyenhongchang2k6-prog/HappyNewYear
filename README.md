# HappyNewYear
<!doctype html>
<html lang="vi">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Hoa đào Tết + Pháo hoa</title>
  <style>
    :root{
      --bg1:#070814;
      --bg2:#120a2a;
      --pink:#ff4da6;
      --pink2:#ff9bd1;
      --gold:#ffd166;
      --text:#fff;
    }
    html,body{height:100%; margin:0; background: radial-gradient(1200px 900px at 50% 30%, #1b1142 0%, var(--bg2) 35%, var(--bg1) 100%); overflow:hidden; font-family: system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif;}
    canvas{display:block; width:100vw; height:100vh;}
    .hud{
      position: fixed; inset: 0; pointer-events:none;
      display:flex; align-items:center; justify-content:center;
      padding: 24px;
    }
    .card{
      pointer-events:none;
      text-align:center;
      padding: 18px 22px;
      border-radius: 18px;
      background: rgba(255,255,255,.07);
      backdrop-filter: blur(8px);
      box-shadow: 0 10px 30px rgba(0,0,0,.35);
      border: 1px solid rgba(255,255,255,.12);
      transform: translateY(10px) scale(.98);
      opacity:0;
      transition: opacity .35s ease, transform .35s ease;
      max-width: min(560px, 92vw);
    }
    .card.show{opacity:1; transform: translateY(0) scale(1);}
    .title{
      font-size: clamp(22px, 3.2vw, 34px);
      font-weight: 800;
      letter-spacing:.3px;
      color: var(--text);
      text-shadow: 0 6px 18px rgba(0,0,0,.35);
      margin: 0 0 6px 0;
    }
    .subtitle{
      margin:0;
      font-size: clamp(14px, 2vw, 18px);
      color: rgba(255,255,255,.9);
    }
    .hint{
      position:fixed; left:50%; bottom:14px; transform:translateX(-50%);
      color: rgba(255,255,255,.75);
      font-size: 13px;
      background: rgba(0,0,0,.25);
      border: 1px solid rgba(255,255,255,.10);
      padding: 8px 12px; border-radius: 999px;
      pointer-events:none;
    }
    .badge{
      display:inline-flex; gap:8px; align-items:center; justify-content:center;
      margin-top:10px;
      color: rgba(255,255,255,.85);
      font-size: 12px;
    }
    .dot{width:8px;height:8px;border-radius:50%; background: var(--gold); box-shadow: 0 0 18px rgba(255,209,102,.65);}
  </style>
</head>
<body>
  <canvas id="c"></canvas>

  <div class="hud">
    <div id="card" class="card">
      <h1 id="msgTitle" class="title">Chúc Mừng Năm Mới!</h1>
      <p id="msgSub" class="subtitle">An khang thịnh vượng • Vạn sự như ý • Tết an vui</p>
      <div class="badge"><span class="dot"></span><span>Bấm / chạm quanh màn hình để bắn pháo hoa</span></div>
    </div>
  </div>

  <div class="hint">✨ Click bất kỳ vị trí nào để nổ pháo hoa</div>

<script>
(() => {
  const canvas = document.getElementById('c');
  const ctx = canvas.getContext('2d');
  const card = document.getElementById('card');
  const msgTitle = document.getElementById('msgTitle');
  const msgSub = document.getElementById('msgSub');

  // --- Resize (handle DPR) ---
  function resize(){
    const dpr = Math.max(1, Math.min(2, window.devicePixelRatio || 1));
    canvas.width = Math.floor(innerWidth * dpr);
    canvas.height = Math.floor(innerHeight * dpr);
    canvas.style.width = innerWidth + 'px';
    canvas.style.height = innerHeight + 'px';
    ctx.setTransform(dpr,0,0,dpr,0,0); // draw in CSS pixels
  }
  addEventListener('resize', resize, {passive:true});
  resize();

  // --- Utilities ---
  const rand = (a,b) => a + Math.random()*(b-a);
  const clamp = (x,a,b) => Math.max(a, Math.min(b, x));
  const lerp = (a,b,t) => a + (b-a)*t;

  // --- Simple Audio pop (no external file) ---
  let audioCtx = null;
  function popSound(){
    try{
      if(!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
      const t0 = audioCtx.currentTime;
      const o = audioCtx.createOscillator();
      const g = audioCtx.createGain();
      o.type = 'sine';
      o.frequency.setValueAtTime(rand(220, 520), t0);
      o.frequency.exponentialRampToValueAtTime(rand(80, 140), t0 + 0.08);
      g.gain.setValueAtTime(0.0001, t0);
      g.gain.exponentialRampToValueAtTime(0.25, t0 + 0.01);
      g.gain.exponentialRampToValueAtTime(0.0001, t0 + 0.12);
      o.connect(g).connect(audioCtx.destination);
      o.start(t0);
      o.stop(t0 + 0.13);
    }catch(e){}
  }

  // --- Background stars ---
  const stars = Array.from({length: 120}, () => ({
    x: Math.random()*innerWidth,
    y: Math.random()*innerHeight,
    r: rand(0.6, 1.8),
    tw: rand(0, Math.PI*2),
    s: rand(0.4, 1.2)
  }));

  // --- Peach blossom tree (procedural) ---
  const blossoms = [];
  function seedBlossoms(){
    blossoms.length = 0;
    const centerX = innerWidth * 0.52;
    const baseY = innerHeight * 0.92;

    // Put blossoms around canopy (elliptical cloud)
    const count = Math.floor(clamp(innerWidth * innerHeight / 6500, 140, 320));
    for(let i=0;i<count;i++){
      const angle = Math.random()*Math.PI*2;
      const rx = innerWidth * 0.20;
      const ry = innerHeight * 0.22;
      const r = Math.sqrt(Math.random()); // denser center
      const x = centerX + Math.cos(angle) * rx * r + rand(-18, 18);
      const y = baseY - innerHeight*0.42 + Math.sin(angle) * ry * r + rand(-12, 12);

      blossoms.push({
        x, y,
        size: rand(3.5, 8.5),
        rot: rand(0, Math.PI*2),
        hue: rand(322, 340),
        sat: rand(70, 92),
        lit: rand(55, 72),
        sway: rand(0.7, 1.5),
        phase: rand(0, Math.PI*2)
      });
    }
  }
  seedBlossoms();
  addEventListener('resize', seedBlossoms, {passive:true});

  function drawPetal(x,y,sz,rot, color1, color2){
    ctx.save();
    ctx.translate(x,y);
    ctx.rotate(rot);
    const g = ctx.createRadialGradient(0,0,0, 0,0,sz*1.6);
    g.addColorStop(0, color2);
    g.addColorStop(1, color1);
    ctx.fillStyle = g;

    // 5 petals
    for(let i=0;i<5;i++){
      ctx.rotate((Math.PI*2)/5);
      ctx.beginPath();
      ctx.moveTo(0,0);
      ctx.quadraticCurveTo(sz*0.7, -sz*0.2, sz*1.15, 0);
      ctx.quadraticCurveTo(sz*0.7, sz*0.2, 0,0);
      ctx.closePath();
      ctx.fill();
    }

    // center
    ctx.fillStyle = 'rgba(255, 209, 102, .95)';
    ctx.beginPath();
    ctx.arc(0,0, sz*0.22, 0, Math.PI*2);
    ctx.fill();
    ctx.restore();
  }

  function drawTree(t){
    const cx = innerWidth * 0.52;
    const baseY = innerHeight * 0.92;

    // Ground glow
    const gg = ctx.createRadialGradient(cx, baseY, 0, cx, baseY, innerWidth*0.35);
    gg.addColorStop(0, 'rgba(255, 77, 166, .12)');
    gg.addColorStop(1, 'rgba(0,0,0,0)');
    ctx.fillStyle = gg;
    ctx.fillRect(0,0,innerWidth,innerHeight);

    // Trunk & branches (stylized bezier strokes)
    ctx.save();
    ctx.lineCap = 'round';
    ctx.lineJoin = 'round';

    // trunk
    const trunkW = clamp(innerWidth*0.02, 14, 26);
    ctx.strokeStyle = 'rgba(92, 52, 32, 0.95)';
    ctx.lineWidth = trunkW;
    ctx.beginPath();
    ctx.moveTo(cx, baseY);
    ctx.bezierCurveTo(cx-20, baseY-90, cx+25, baseY-170, cx-5, baseY-280);
    ctx.stroke();

    // branch helper
    function branch(x0,y0, x1,y1, x2,y2, w, alpha){
      ctx.strokeStyle = `rgba(110, 62, 38, ${alpha})`;
      ctx.lineWidth = w;
      ctx.beginPath();
      ctx.moveTo(x0,y0);
      ctx.quadraticCurveTo(x1,y1, x2,y2);
      ctx.stroke();
    }

    const sway = Math.sin(t*0.0012)*8;
    const topX = cx-5 + sway*0.25;
    const topY = baseY-280;

    // main branches
    branch(topX, topY+40, topX-110+sway, topY-30, topX-170+sway*1.2, topY-120, trunkW*0.55, 0.9);
    branch(topX, topY+30, topX+90+sway*0.6, topY-40, topX+160+sway*0.8, topY-130, trunkW*0.50, 0.9);
    branch(topX-25, topY+70, topX-40+sway*0.6, topY-10, topX-70+sway*0.7, topY-90, trunkW*0.42, 0.85);
    branch(topX+15, topY+70, topX+25+sway*0.5, topY-10, topX+60+sway*0.65, topY-95, trunkW*0.40, 0.85);

    // twigs
    for(let i=0;i<9;i++){
      const side = i%2===0 ? -1 : 1;
      const bx = topX + side*rand(40, 160) + sway*rand(0.3, 0.9);
      const by = topY + rand(-130, -10);
      const ex = bx + side*rand(20, 70);
      const ey = by + rand(-35, 20);
      branch(bx, by, lerp(bx, ex, 0.45), lerp(by, ey, 0.35), ex, ey, rand(4,7), 0.6);
    }
    ctx.restore();

    // blossoms
    for(const b of blossoms){
      const drift = Math.sin(t*0.001 + b.phase) * b.sway;
      const c1 = `hsla(${b.hue}, ${b.sat}%, ${b.lit}%, .90)`;
      const c2 = `hsla(${b.hue}, ${b.sat}%, ${clamp(b.lit+18, 0, 90)}%, .95)`;
      drawPetal(b.x + drift, b.y, b.size, b.rot + drift*0.01, c1, c2);
    }

    // subtle lantern-ish glow in canopy
    const lg = ctx.createRadialGradient(cx, baseY-innerHeight*0.42, 0, cx, baseY-innerHeight*0.42, innerWidth*0.28);
    lg.addColorStop(0, 'rgba(255, 209, 102, .06)');
    lg.addColorStop(1, 'rgba(0,0,0,0)');
    ctx.fillStyle = lg;
    ctx.fillRect(0,0,innerWidth,innerHeight);
  }

  // --- Fireworks ---
  const sparks = [];
  function burst(x,y){
    const n = Math.floor(rand(50, 90));
    const baseHue = rand(0, 360);
    for(let i=0;i<n;i++){
      const a = (i/n)*Math.PI*2 + rand(-0.08, 0.08);
      const sp = rand(2.2, 6.8);
      sparks.push({
        x, y,
        vx: Math.cos(a)*sp,
        vy: Math.sin(a)*sp,
        life: rand(40, 70),
        age: 0,
        r: rand(1.2, 2.4),
        hue: (baseHue + rand(-30, 30) + 360) % 360,
        trail: []
      });
    }
  }

  // message variants
  const wishes = [
    ["Chúc Mừng Năm Mới!", "An khang thịnh vượng • Vạn sự như ý • Tết an vui"],
    ["Tết đến rồi!", "Sức khỏe dồi dào • Tiền vô như nước • May mắn ngập tràn"],
    ["Xuân an khang!", "Gia đình sum vầy • Công việc hanh thông • Bình an cả năm"],
    ["Năm mới phát tài!", "Học giỏi - Làm tốt • Nụ cười rạng rỡ • Niềm vui đầy nhà"],
  ];
  let msgTimer = 0;

  function showWish(){
    const [t,s] = wishes[Math.floor(Math.random()*wishes.length)];
    msgTitle.textContent = t;
    msgSub.textContent = s;
    card.classList.add('show');
    msgTimer = 180; // ~3s at 60fps
  }

  // input handlers
  function pointerXY(e){
    const rect = canvas.getBoundingClientRect();
    if(e.touches && e.touches[0]){
      return { x: e.touches[0].clientX - rect.left, y: e.touches[0].clientY - rect.top };
    }
    return { x: e.clientX - rect.left, y: e.clientY - rect.top };
  }

  function onBoom(e){
    e.preventDefault?.();
    const {x,y} = pointerXY(e);
    // avoid bursting right on trunk center for nicer look
    const cx = innerWidth*0.52, baseY = innerHeight*0.92;
    const d = Math.hypot(x-cx, y-(baseY-innerHeight*0.28));
    const px = d < 80 ? x + rand(-120,120) : x;
    const py = d < 80 ? y + rand(-90,90) : y;

    burst(px,py);
    // extra small burst
    if(Math.random() < 0.65) burst(px + rand(-50,50), py + rand(-40,40));

    popSound();
    showWish();
  }

  canvas.addEventListener('mousedown', onBoom);
  canvas.addEventListener('touchstart', onBoom, {passive:false});

  // --- Animation loop ---
  function drawStars(t){
    for(const s of stars){
      const tw = (Math.sin(t*0.001*s.s + s.tw)+1)/2; // 0..1
      ctx.globalAlpha = 0.25 + tw*0.55;
      ctx.fillStyle = 'white';
      ctx.beginPath();
      ctx.arc(s.x, s.y, s.r*(0.6+tw*0.9), 0, Math.PI*2);
      ctx.fill();
    }
    ctx.globalAlpha = 1;
  }

  function updateFireworks(){
    // glow blend
    ctx.save();
    ctx.globalCompositeOperation = 'lighter';

    for(let i=sparks.length-1;i>=0;i--){
      const p = sparks[i];
      p.age++;
      // gravity + drag
      p.vx *= 0.985;
      p.vy = p.vy*0.985 + 0.045;
      p.x += p.vx;
      p.y += p.vy;

      // trail
      p.trail.push([p.x,p.y]);
      if(p.trail.length > 10) p.trail.shift();

      const a = 1 - p.age/p.life;
      const alpha = clamp(a, 0, 1);

      // draw trail
      ctx.lineWidth = p.r*2.2;
      ctx.strokeStyle = `hsla(${p.hue}, 95%, 70%, ${alpha*0.55})`;
      ctx.beginPath();
      for(let k=0;k<p.trail.length;k++){
        const [tx,ty] = p.trail[k];
        if(k===0) ctx.moveTo(tx,ty);
        else ctx.lineTo(tx,ty);
      }
      ctx.stroke();

      // spark head
      ctx.fillStyle = `hsla(${p.hue}, 95%, 70%, ${alpha})`;
      ctx.beginPath();
      ctx.arc(p.x, p.y, p.r*1.8, 0, Math.PI*2);
      ctx.fill();

      if(p.age >= p.life || p.y > innerHeight+40 || p.x < -60 || p.x > innerWidth+60){
        sparks.splice(i,1);
      }
    }

    ctx.restore();
  }

  let lastT = 0;
  function frame(t){
    lastT = t;

    // clear with slight fade for trails
    ctx.fillStyle = 'rgba(0,0,0,0.22)';
    ctx.fillRect(0,0,innerWidth,innerHeight);

    // stars + tree
    drawStars(t);
    drawTree(t);

    // fireworks on top
    updateFireworks();

    // message hide
    if(msgTimer > 0){
      msgTimer--;
      if(msgTimer === 0) card.classList.remove('show');
    }

    requestAnimationFrame(frame);
  }

  // initial paint
  ctx.fillStyle = 'black';
  ctx.fillRect(0,0,innerWidth,innerHeight);
  card.classList.add('show');
  msgTimer = 220;

  requestAnimationFrame(frame);

})();
</script>
</body>
</html>
