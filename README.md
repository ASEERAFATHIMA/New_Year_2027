@ -0,0 +1,414 @@
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Happy New Year 2027</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    html, body {
      height: 100%;
      overflow: hidden;
      background: #0b0f2a;
      color: #fff6e6;
      font-family: "Segoe UI", system-ui, sans-serif;
    }

    canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
    }

    .box {
      position: fixed;
      left: 0;
      right: 0;
      top: 8vh;
      text-align: center;
      padding: 0 16px;
      pointer-events: none;
      transition: opacity 1s;
    }

    h1 {
      font-size: clamp(20px, 3.4vw, 34px);
      font-weight: 300;
    }

    #clock {
      display: flex;
      justify-content: center;
      gap: clamp(10px, 3vw, 30px);
      margin-top: 18px;
    }

    #clock b {
      display: block;
      font-size: clamp(46px, 10vw, 108px);
      font-weight: 200;
      line-height: 1;
      font-variant-numeric: tabular-nums;
      text-shadow: 0 0 30px rgba(255, 170, 80, 0.6);
    }

    #clock span {
      font-size: 13px;
      opacity: 0.7;
      text-transform: uppercase;
      letter-spacing: 1px;
    }

    #wish {
      top: auto;
      bottom: 34vh;
      opacity: 0;
    }

    #wish h2 {
      font-size: clamp(24px, 4.6vw, 52px);
      font-weight: 600;
      color: #ffd27a;
      text-shadow: 0 2px 14px #000;
    }

    #wish p {
      margin-top: 8px;
      font-size: clamp(14px, 2vw, 20px);
      text-shadow: 0 2px 8px #000;
    }

    .on #wish {
      opacity: 1;
    }

    .on #count {
      opacity: 0;
    }

    #go {
      position: fixed;
      left: 50%;
      transform: translateX(-50%);
      bottom: 40px;
      padding: 12px 28px;
      border: 0;
      border-radius: 40px;
      background: #ffb454;
      color: #2a1400;
      font: 600 15px inherit;
      font-family: inherit;
      cursor: pointer;
      white-space: nowrap;
      box-shadow: 0 4px 15px rgba(255, 180, 84, 0.4);
    }

    #pv {
      position: fixed;
      left: 12px;
      top: 12px;
      background: rgba(0, 0, 0, 0.4);
      color: #fff;
      border: 1px solid rgba(255, 255, 255, 0.4);
      border-radius: 20px;
      padding: 6px 14px;
      cursor: pointer;
    }

    small {
      position: fixed;
      right: 14px;
      bottom: 10px;
      opacity: 0.6;
    }
  </style>
</head>
<body>

  <canvas id="c"></canvas>

  <div class="box" id="count">
    <h1>Countdown to 2027…</h1>
    <div id="clock">
      <div><b id="h">00</b><span>Hours</span></div>
      <div><b id="m">00</b><span>Minutes</span></div>
      <div><b id="s">00</b><span>Seconds</span></div>
    </div>
  </div>

  <div class="box" id="wish">
    <h2>Happy New Year 2027!</h2>
    <p>May all your dreams rise high into the sky like glowing lanterns.</p>
  </div>

  <button id="go">🏮 Release Lantern</button>
  <button id="pv" onclick="start(); this.hidden = true">▶ Preview</button>
  <small>Created by Aseera</small>

  <script>
    const c = document.getElementById('c');
    const x = c.getContext('2d');
    const R = (a, b) => a + Math.random() * (b - a);

    let W, H, Y, stars, hills;
    let lan = [], parts = [], rockets = [], digits = [];
    let party = false, t0 = 0, next = 0;

    function size() {
      const d = Math.min(devicePixelRatio, 2);
      W = innerWidth;
      H = innerHeight;
      c.width = W * d;
      c.height = H * d;
      x.setTransform(d, 0, 0, d, 0, 0);
      Y = H * 0.74;

      stars = Array.from({ length: 110 }, () => [R(0, W), R(0, Y * 0.8), R(0.3, 1.3), R(0, 6)]);

      hills = [];
      for (let i = 0; i <= W + 20; i += 20) {
        hills.push(Y - 26 - Math.sin(i / 190) * 22 - Math.sin(i / 67) * 9);
      }

      // Generate "2027" particle targets
      const o = document.createElement('canvas');
      o.width = W;
      o.height = H;
      const g = o.getContext('2d');
      const f = Math.min(W * 0.3, H * 0.27);
      g.font = `800 ${f}px Arial`;
      g.textAlign = 'center';
      g.textBaseline = 'middle';
      g.fillText('2027', W / 2, H * 0.24);

      const px = g.getImageData(0, 0, W, H).data;
      const step = Math.max(4, Math.round(f / 34));
      digits = [];

      for (let y = 0; y < H; y += step) {
        for (let i = 0; i < W; i += step) {
          if (px[(y * W + i) * 4 + 3] > 128) {
            digits.push({
              tx: i,
              ty: y,
              x: W / 2,
              y: H * 0.24,
              p: R(0, 6),
              k: R(0.02, 0.06)
            });
          }
        }
      }
    }

    addEventListener('resize', size);
    size();

    const lantern = (px, py) => {
      lan.push({
        x: px ?? R(0, W),
        y: py ?? Y - 10,
        s: R(0.45, 1.2),
        v: R(0.25, 0.75),
        p: R(0, 6)
      });
    };

    for (let i = 0; i < 14; i++) {
      lantern(R(0, W), R(H * 0.1, Y));
    }

    function drawLan(l, refl) {
      const s = l.s * 13;
      const y = refl ? 2 * Y - l.y : l.y;
      if (refl && (y > H || y < Y)) return;

      const px = l.x + (refl ? Math.sin(l.p * 3 + y / 9) * 3 : 0);
      x.globalAlpha = refl ? 0.28 : 1;

      const g = x.createRadialGradient(px, y, 0, px, y, s * 3.4);
      g.addColorStop(0, 'rgba(255, 170, 70, 0.55)');
      g.addColorStop(1, 'rgba(255, 120, 40, 0)');
      x.fillStyle = g;
      x.fillRect(px - s * 4, y - s * 4, s * 8, s * 8);

      const b = x.createLinearGradient(0, y - s, 0, y + s);
      b.addColorStop(0, '#e8622c');
      b.addColorStop(1, '#ffd98a');
      x.fillStyle = b;

      x.beginPath();
      x.moveTo(px - s * 0.55, y + s);
      x.quadraticCurveTo(px - s, y - s, px, y - s * 1.1);
      x.quadraticCurveTo(px + s, y - s, px + s * 0.55, y + s);
      x.fill();

      x.globalAlpha = 1;
    }

    function boom(px, py) {
      const h = R(0, 360);
      for (let i = 0; i < 80; i++) {
        const a = R(0, 6.283);
        const v = Math.sqrt(Math.random()) * 4.2;
        parts.push({
          x: px,
          y: py,
          vx: Math.cos(a) * v,
          vy: Math.sin(a) * v,
          l: 1,
          h: h + R(-20, 20)
        });
      }
    }

    function start() {
      if (party) return;
      party = true;
      t0 = performance.now();
      document.body.classList.add('on');
      for (let i = 0; i < 30; i++) {
        setTimeout(lantern, i * 120);
      }
    }

    document.getElementById('go').onclick = () => {
      for (let i = 0; i < 6; i++) {
        setTimeout(lantern, i * 140);
      }
    };

    c.onclick = (e) => {
      party ? boom(e.clientX, e.clientY) : lantern(e.clientX, Math.min(e.clientY, Y - 10));
    };

    const end = new Date('2027-01-01T00:00:00+05:30').getTime();

    function tick() {
      const left = Math.max(0, Math.ceil((end - Date.now()) / 1000));
      [
        ['h', (left / 3600) | 0],
        ['m', ((left / 60) | 0) % 60],
        ['s', left % 60]
      ].forEach(([id, v]) => {
        document.getElementById(id).textContent = String(v).padStart(2, '0');
      });

      if (!left) start();
    }

    tick();
    setInterval(tick, 250);

    function frame(t) {
      // Sky gradient
      let g = x.createLinearGradient(0, 0, 0, Y);
      g.addColorStop(0, '#0b0f2a');
      g.addColorStop(0.65, '#2b2158');
      g.addColorStop(1, '#a4506a');
      x.fillStyle = g;
      x.fillRect(0, 0, W, Y);

      // Stars
      for (const s of stars) {
        x.fillStyle = `rgba(255, 245, 220, ${0.3 + 0.5 * Math.abs(Math.sin(t / 900 + s[3]))})`;
        x.fillRect(s[0], s[1], s[2], s[2]);
      }

      // Water reflection background
      g = x.createLinearGradient(0, Y, 0, H);
      g.addColorStop(0, '#5a2f55');
      g.addColorStop(0.5, '#161235');
      g.addColorStop(1, '#070817');
      x.fillStyle = g;
      x.fillRect(0, Y, W, H - Y);

      // Hills silhouette
      x.fillStyle = '#100d24';
      x.beginPath();
      x.moveTo(0, Y);
      hills.forEach((h, i) => x.lineTo(i * 20, h));
      x.lineTo(W + 20, Y);
      x.fill();

      // Lanterns & reflections
      if (Math.random() < (party ? 0.03 : 0.012)) lantern();
      for (const l of lan) {
        l.y -= l.v;
        l.p += 0.012;
        l.x += Math.sin(l.p) * 0.25;
        drawLan(l, false);
        drawLan(l, true);
      }
      lan = lan.filter((l) => l.y > -60);

      // Water ripples
      for (let i = 0; i < 9; i++) {
        x.fillStyle = 'rgba(255, 210, 180, 0.07)';
        x.fillRect(((t / 40) * (i % 2 ? 1 : -1) + (i * W) / 7) % W, Y + 8 + (i * (H - Y)) / 10, W * 0.12, 1);
      }

      // Celebration mode (Fireworks & 2027 text)
      if (party) {
        if (t > next) {
          rockets.push({ x: R(W * 0.08, W * 0.92), y: Y, ty: R(H * 0.08, H * 0.48) });
          next = t + R(250, 800);
        }

        for (const r of rockets) {
          r.y -= 9;
          x.fillStyle = '#ffe9b0';
          x.fillRect(r.x, r.y, 2, 12);
          if (r.y <= r.ty) {
            boom(r.x, r.y);
            r.done = 1;
          }
        }
        rockets = rockets.filter((r) => !r.done);

        if (performance.now() - t0 > 1200) {
          for (const d of digits) {
            d.x += (d.tx - d.x) * d.k;
            d.y += (d.ty - d.y) * d.k;
            x.fillStyle = `hsl(42, 100%, ${68 + 22 * Math.sin(t / 300 + d.p)}%)`;
            x.beginPath();
            x.arc(d.x, d.y, 2, 0, 7);
            x.fill();
          }
        }
      }

      // Firework particles
      x.globalCompositeOperation = 'lighter';
      for (const p of parts) {
        p.x += p.vx;
        p.y += p.vy;
        p.vy += 0.035;
        p.vx *= 0.98;
        p.vy *= 0.98;
        p.l -= 0.012;

        x.strokeStyle = `hsla(${p.h}, 100%, 65%, ${Math.max(0, p.l)})`;
        x.lineWidth = 2;
        x.beginPath();
        x.moveTo(p.x, p.y);
        x.lineTo(p.x - p.vx * 3, p.y - p.vy * 3);
        x.stroke();
      }
      parts = parts.filter((p) => p.l > 0);
      x.globalCompositeOperation = 'source-over';

      requestAnimationFrame(frame);
    }

    requestAnimationFrame(frame);
    if (location.hash === '#test') start();
  </script>
</body>
</html>
