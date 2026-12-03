# Ex07 Smiley Drawing using HTML5 Canvas
## Date:3.12.2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
index.html
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>HTML5 Canvas Drawing App</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-height: 100vh;
      background: linear-gradient(135deg, #0f172a, #1e293b);
      color: #f8fafc;
      padding: 20px;
    }

    .app-container {
      background-color: #1e293b;
      border: 1px solid #334155;
      border-radius: 16px;
      padding: 20px;
      box-shadow: 0 20px 45px rgba(0, 0, 0, 0.5);
      max-width: 900px;
      width: 100%;
    }

    .header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 16px;
      padding-bottom: 12px;
      border-bottom: 1px solid #334155;
    }

    .header h1 {
      font-size: 1.25rem;
      font-weight: 600;
      letter-spacing: 0.5px;
      color: #f8fafc;
    }

    /* Toolbar Controls */
    .toolbar {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      align-items: center;
      background-color: #0f172a;
      padding: 12px 16px;
      border-radius: 12px;
      margin-bottom: 16px;
      border: 1px solid #334155;
    }

    .tool-group {
      display: flex;
      align-items: center;
      gap: 8px;
      padding-right: 12px;
      border-right: 1px solid #334155;
    }

    .tool-group:last-child {
      border-right: none;
      padding-right: 0;
      margin-left: auto;
    }

    .tool-label {
      font-size: 0.85rem;
      color: #94a3b8;
      font-weight: 500;
    }

    /* Tool Buttons */
    button {
      background-color: #334155;
      color: #f8fafc;
      border: 1px solid transparent;
      border-radius: 8px;
      padding: 8px 14px;
      font-size: 0.9rem;
      font-weight: 500;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    button:hover {
      background-color: #475569;
    }

    button.active {
      background-color: #3b82f6;
      border-color: #60a5fa;
      color: #ffffff;
    }

    .btn-danger {
      background-color: #ef4444;
      color: #ffffff;
    }

    .btn-danger:hover {
      background-color: #dc2626;
    }

    .btn-save {
      background-color: #10b981;
      color: #ffffff;
    }

    .btn-save:hover {
      background-color: #059669;
    }

    /* Color & Size Inputs */
    input[type="color"] {
      width: 36px;
      height: 36px;
      border: none;
      border-radius: 8px;
      background: none;
      cursor: pointer;
    }

    input[type="color"]::-webkit-color-swatch-wrapper {
      padding: 0;
    }

    input[type="color"]::-webkit-color-swatch {
      border: 2px solid #475569;
      border-radius: 8px;
    }

    input[type="range"] {
      width: 100px;
      accent-color: #3b82f6;
      cursor: pointer;
    }

    .size-value {
      font-size: 0.85rem;
      min-width: 28px;
      text-align: center;
      color: #cbd5e1;
    }

    /* Drawing Canvas */
    .canvas-wrapper {
      width: 100%;
      background-color: #ffffff;
      border-radius: 12px;
      overflow: hidden;
      border: 2px solid #334155;
    }

    canvas {
      display: block;
      width: 100%;
      height: 500px;
      cursor: crosshair;
    }

    @media (max-width: 768px) {
      .tool-group {
        border-right: none;
        padding-right: 0;
      }
      .tool-group:last-child {
        margin-left: 0;
      }
    }
  </style>
</head>
<body>

  <div class="app-container">
    <div class="header">
      <h1>Canvas Studio — Drawing App</h1>
      <button class="btn-save" onclick="downloadCanvas()">Save Image</button>
    </div>

    <div class="toolbar">
      <!-- Shape & Brush Selection -->
      <div class="tool-group">
        <span class="tool-label">Tools:</span>
        <button class="tool-btn active" data-tool="brush" onclick="selectTool('brush', this)">Freehand</button>
        <button class="tool-btn" data-tool="line" onclick="selectTool('line', this)">Line</button>
        <button class="tool-btn" data-tool="rectangle" onclick="selectTool('rectangle', this)">Rectangle</button>
        <button class="tool-btn" data-tool="circle" onclick="selectTool('circle', this)">Circle</button>
        <button class="tool-btn" data-tool="eraser" onclick="selectTool('eraser', this)">Eraser</button>
      </div>

      <!-- Color Picker -->
      <div class="tool-group">
        <span class="tool-label">Color:</span>
        <input type="color" id="color-picker" value="#0f172a">
      </div>

      <!-- Line Width Slider -->
      <div class="tool-group">
        <span class="tool-label">Width:</span>
        <input type="range" id="line-width" min="1" max="40" value="4">
        <span id="size-display" class="size-value">4px</span>
      </div>

      <!-- Clear Action -->
      <div class="tool-group">
        <button class="btn-danger" onclick="clearCanvas()">Clear Canvas</button>
      </div>
    </div>

    <div class="canvas-wrapper">
      <canvas id="drawing-canvas"></canvas>
    </div>
  </div>

  <script>
    const canvas = document.getElementById('drawing-canvas');
    const ctx = canvas.getContext('2d');
    const colorPicker = document.getElementById('color-picker');
    const lineWidthSlider = document.getElementById('line-width');
    const sizeDisplay = document.getElementById('size-display');

    let isDrawing = false;
    let currentTool = 'brush';
    let startX = 0;
    let startY = 0;
    let canvasSnapshot;

    // Set actual canvas pixel resolution to match display size
    function resizeCanvas() {
      const rect = canvas.getBoundingClientRect();
      canvas.width = rect.width;
      canvas.height = rect.height;
      ctx.fillStyle = '#ffffff';
      ctx.fillRect(0, 0, canvas.width, canvas.height);
    }

    window.addEventListener('load', resizeCanvas);

    // Update brush size label
    lineWidthSlider.addEventListener('input', (e) => {
      sizeDisplay.innerText = `${e.target.value}px`;
    });

    // Switch active tool
    function selectTool(tool, btnElement) {
      currentTool = tool;
      document.querySelectorAll('.tool-btn').forEach(btn => btn.classList.remove('active'));
      btnElement.classList.add('active');
    }

    // Get mouse or touch coordinates relative to canvas
    function getCoordinates(e) {
      const rect = canvas.getBoundingClientRect();
      const clientX = e.touches ? e.touches[0].clientX : e.clientX;
      const clientY = e.touches ? e.touches[0].clientY : e.clientY;
      return {
        x: clientX - rect.left,
        y: clientY - rect.top
      };
    }

    function startDrawing(e) {
      isDrawing = true;
      const coords = getCoordinates(e);
      startX = coords.x;
      startY = coords.y;

      ctx.beginPath();
      ctx.lineWidth = lineWidthSlider.value;
      ctx.lineCap = 'round';
      ctx.lineJoin = 'round';
      ctx.strokeStyle = currentTool === 'eraser' ? '#ffffff' : colorPicker.value;

      // Save current canvas state to allow smooth shape previews while dragging
      canvasSnapshot = ctx.getImageData(0, 0, canvas.width, canvas.height);

      if (currentTool === 'brush' || currentTool === 'eraser') {
        ctx.moveTo(startX, startY);
      }
    }

    function draw(e) {
      if (!isDrawing) return;
      if (e.cancelable) e.preventDefault();

      const coords = getCoordinates(e);

      if (currentTool === 'brush' || currentTool === 'eraser') {
        ctx.lineTo(coords.x, coords.y);
        ctx.stroke();
      } else {
        // Restore canvas snapshot before drawing live shape preview
        ctx.putImageData(canvasSnapshot, 0, 0);
        ctx.beginPath();

        if (currentTool === 'line') {
          ctx.moveTo(startX, startY);
          ctx.lineTo(coords.x, coords.y);
          ctx.stroke();
        } else if (currentTool === 'rectangle') {
          const width = coords.x - startX;
          const height = coords.y - startY;
          ctx.strokeRect(startX, startY, width, height);
        } else if (currentTool === 'circle') {
          const radius = Math.sqrt(Math.pow(coords.x - startX, 2) + Math.pow(coords.y - startY, 2));
          ctx.arc(startX, startY, radius, 0, 2 * Math.PI);
          ctx.stroke();
        }
      }
    }

    function stopDrawing() {
      if (!isDrawing) return;
      isDrawing = false;
      ctx.closePath();
    }

    function clearCanvas() {
      ctx.fillStyle = '#ffffff';
      ctx.fillRect(0, 0, canvas.width, canvas.height);
    }

    function downloadCanvas() {
      const link = document.createElement('a');
      link.download = 'drawing.png';
      link.href = canvas.toDataURL('image/png');
      link.click();
    }

    // Mouse Events
    canvas.addEventListener('mousedown', startDrawing);
    canvas.addEventListener('mousemove', draw);
    canvas.addEventListener('mouseup', stopDrawing);
    canvas.addEventListener('mouseout', stopDrawing);

    // Touch Events for mobile/trackpad support
    canvas.addEventListener('touchstart', startDrawing, { passive: false });
    canvas.addEventListener('touchmove', draw, { passive: false });
    canvas.addEventListener('touchend', stopDrawing);
  </script>

</body>
</html>
```


## OUTPUT

![alt text](<Screenshot 2026-12-03 105241.png>)

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
