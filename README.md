[index.html](https://github.com/user-attachments/files/35852758/index.html)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
<meta name="theme-color" content="#4a9ddb">
<title>雪雪</title>
<style>
  html, body {
    margin: 0;
    padding: 0;
    height: 100%;
    overflow: hidden;
    background: #4a9ddb;
  }
  body {
    /* 天蓝渐变：上浅下深，更像天空 */
    background: linear-gradient(180deg, #96d4f5 0%, #6ebdee 42%, #4795d6 100%);
  }
  #snow {
    position: fixed;
    inset: 0;
    display: block;
    width: 100%;
    height: 100%;
    touch-action: none;
  }
</style>
</head>
<body>
<canvas id="snow"></canvas>
<script>
(function () {
  var cv = document.getElementById('snow');
  var ctx = cv.getContext('2d');

  var W = 0, H = 0, dpr = 1, scale = 1;
  var flakes = [];
  var DENSITY = 2600;          // 数字越小雪花越密

  function rand(a, b) { return a + Math.random() * (b - a); }

  function makeFlake(first) {
    return {
      x: rand(-20, W + 20),
      y: first ? rand(-H, H) : rand(-80, -10),
      r: rand(9, 22) * scale,
      vy: rand(1.0, 3.4) * Math.max(0.8, scale * 0.85),
      vx: rand(-0.5, 0.5) * scale,
      angle: Math.random() * Math.PI * 2,
      spin: rand(-0.035, 0.035),
      sway: Math.random() * Math.PI * 2,
      swaySpeed: rand(0.6, 1.4),
      alpha: rand(0.55, 1)
    };
  }

  function resize() {
    dpr = Math.min(window.devicePixelRatio || 1, 2);
    W = window.innerWidth;
    H = window.innerHeight;
    cv.width = Math.floor(W * dpr);
    cv.height = Math.floor(H * dpr);
    cv.style.width = W + 'px';
    cv.style.height = H + 'px';
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

    scale = Math.max(0.62, Math.min(W, H) / 620);

    var target = Math.round(W * H / DENSITY);
    target = Math.max(70, Math.min(target, 260));
    while (flakes.length < target) flakes.push(makeFlake(true));
    while (flakes.length > target) flakes.pop();
  }

  function update(f, dt) {
    f.y += f.vy * dt;
    f.sway += f.swaySpeed * 0.035 * dt;
    f.x += (f.vx + Math.sin(f.sway) * 0.55) * dt;
    f.angle += f.spin * dt;
    if (f.y > H + 40 || f.x < -60 || f.x > W + 60) {
      var fresh = makeFlake(false);
      fresh.x = rand(-20, W + 20);
      for (var k in fresh) f[k] = fresh[k];
    }
  }

  function draw(f) {
    var detail = f.r > 13 * scale;         // 近处大雪花才画分叉
    ctx.strokeStyle = 'rgba(255,255,255,' + f.alpha + ')';
    ctx.lineWidth = Math.max(0.7, f.r / 15);
    ctx.beginPath();
    for (var i = 0; i < 6; i++) {
      var a = f.angle + i * Math.PI / 3;
      var ex = f.x + Math.cos(a) * f.r;
      var ey = f.y + Math.sin(a) * f.r;
      ctx.moveTo(f.x, f.y);
      ctx.lineTo(ex, ey);
      if (detail) {
        var bx = f.x + Math.cos(a) * f.r * 0.55;
        var by = f.y + Math.sin(a) * f.r * 0.55;
        for (var s = -1; s <= 1; s += 2) {
          var a2 = a + s * 0.66;
          ctx.moveTo(bx, by);
          ctx.lineTo(bx + Math.cos(a2) * f.r * 0.42, by + Math.sin(a2) * f.r * 0.42);
        }
      }
    }
    ctx.stroke();
  }

  var last = performance.now();
  function frame(t) {
    var dt = Math.min(50, t - last) / 16.67;
    last = t;
    ctx.clearRect(0, 0, W, H);
    for (var i = 0; i < flakes.length; i++) {
      update(flakes[i], dt);
      draw(flakes[i]);
    }
    requestAnimationFrame(frame);
  }

  window.addEventListener('resize', function () {
    var oldW = W, oldH = H;
    resize();
    if (!oldW || !oldH) return;
  });
  window.addEventListener('orientationchange', function () {
    setTimeout(resize, 120);
  });

  resize();
  requestAnimationFrame(frame);
})();
</script>
</body>
</html>
