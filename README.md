# fiber-stimul
part of microproject- created a stimulation for the in depth understanding of the students 
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Simplified Optical Fiber Simulator</title>
  <style>
    body { font-family: Arial; padding: 20px; background: #ffffff; }
    #controls { margin-bottom: 20px; }
    canvas { border: 1px solid #ccc; border-radius: 6px; }
    label { display: block; margin-top: 10px; }
  </style>
</head>
<body>

<h2>Simplified Optical Fiber Simulator</h2>
<p>This is a lightweight, browser-only simulator showing light rays entering a step-index fiber.</p>

<div id="controls">
  <label>Numerical Aperture (NA): <span id="naVal">0.22</span>
    <input type="range" id="na" min="0.05" max="0.5" step="0.01" value="0.22">
  </label>

  <label>Core Diameter (µm): <span id="coreVal">200</span>
    <input type="range" id="core" min="50" max="600" step="10" value="200">
  </label>

  <label>Number of Rays: <span id="raysVal">40</span>
    <input type="range" id="rays" min="5" max="200" value="40">
  </label>
</div>

<canvas id="fiber" width="900" height="250"></canvas>

<script>
  const canvas = document.getElementById("fiber");
  const ctx = canvas.getContext("2d");

  function draw() {
    const NA = parseFloat(document.getElementById("na").value);
    const coreDiameter = parseFloat(document.getElementById("core").value);
    const raysCount = parseInt(document.getElementById("rays").value);

    document.getElementById("naVal").textContent = NA;
    document.getElementById("coreVal").textContent = coreDiameter;
    document.getElementById("raysVal").textContent = raysCount;

    ctx.clearRect(0, 0, canvas.width, canvas.height);

    // fiber geometry
    const fiberX = 150;
    const fiberY = 50;
    const fiberLength = 700;
    const coreHeight = coreDiameter / 4;

    // draw cladding
    ctx.fillStyle = "#e3eeff";
    ctx.fillRect(fiberX, fiberY - 10, fiberLength, coreHeight + 20);

    // draw core
    ctx.fillStyle = "#cfe5ff";
    ctx.fillRect(fiberX, fiberY, fiberLength, coreHeight);

    // draw rays
    const acceptAngle = Math.asin(NA); // radians

    for (let i = 0; i < raysCount; i++) {
      const y0 = fiberY + coreHeight / 2;
      const angle = (Math.random() - 0.5) * 2 * acceptAngle;

      let x = fiberX - 40;
      let y = y0;

      ctx.beginPath();
      ctx.moveTo(x, y);
      ctx.strokeStyle = (i % 2 === 0 ? "#cc3333" : "#3366cc");

      for (let step = 0; step < 800; step++) {
        x += Math.cos(angle) * 3;
        y += Math.sin(angle) * 3;

        // reflect from top/bottom
        if (y < fiberY || y > fiberY + coreHeight) {
          angle = -angle;
        }

        ctx.lineTo(x, y);

        // stop at fiber end
        if (x > fiberX + fiberLength) break;
      }
      ctx.stroke();
    }
  }

  draw();
  document.querySelectorAll("input").forEach(el => el.addEventListener("input", draw));
</script>

</body>
</html>
