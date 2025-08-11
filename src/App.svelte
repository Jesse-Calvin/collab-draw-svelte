<script>
  import { onMount, onDestroy } from "svelte";

  const ASPECT_RATIO = 4 / 3;

  let canvas;
  let ctx;
  let container;

  let lines = [];
  let undoStack = [];
  let isDrawing = false;
  let currentColor = "#ff5722";

  let socket;

  // devicePixelRatio (kept updated on resize)
  let dpr = window.devicePixelRatio || 1;

  function resizeCanvas() {
    if (!canvas || !container) return;

    dpr = window.devicePixelRatio || 1;
    const width = container.clientWidth;
    const height = width / ASPECT_RATIO;

    // CSS size (what user sees)
    canvas.style.width = width + "px";
    canvas.style.height = height + "px";

    // Actual drawing buffer size (pixels)
    canvas.width = Math.round(width * dpr);
    canvas.height = Math.round(height * dpr);

    // Reset transform and scale context so subsequent draw calls use CSS px
    ctx = canvas.getContext("2d");
    ctx.setTransform(1, 0, 0, 1, 0, 0);
    ctx.scale(dpr, dpr);

    redraw();
  }

  function redraw() {
    if (!ctx) return;

    // Clear using CSS coordinates since ctx scaled to CSS pixels
    const cssW = canvas.width / dpr;
    const cssH = canvas.height / dpr;
    ctx.clearRect(0, 0, cssW, cssH);

    ctx.lineCap = "round";
    ctx.lineJoin = "round";
    ctx.lineWidth = 4;

    for (const line of lines) {
      ctx.strokeStyle = line.color;
      ctx.beginPath();
      for (let i = 0; i < line.points.length; i++) {
        const p = line.points[i];
        if (i === 0) ctx.moveTo(p.x, p.y);
        else ctx.lineTo(p.x, p.y);
      }
      ctx.stroke();
    }
  }

  // Return coordinates in CSS pixels (NOT multiplied by dpr).
  // Because ctx is scaled by dpr, drawing uses the same CSS pixel coordinates.
  function getCoordsFromEvent(ev) {
    const rect = canvas.getBoundingClientRect();

    // pointer events have clientX/clientY; touches fallback included
    const clientX =
      ev.clientX ?? (ev.touches && ev.touches[0] && ev.touches[0].clientX);
    const clientY =
      ev.clientY ?? (ev.touches && ev.touches[0] && ev.touches[0].clientY);

    return {
      x: clientX - rect.left,
      y: clientY - rect.top,
    };
  }

  function handlePointerDown(ev) {
    // Capture the pointer (keeps receiving moves outside canvas)
    if (ev.pointerId && canvas.setPointerCapture) {
      try { canvas.setPointerCapture(ev.pointerId); } catch (e) {}
    }

    isDrawing = true;
    const point = getCoordsFromEvent(ev);
    lines = [...lines, { color: currentColor, points: [point] }];
    sendLines();
  }

  function handlePointerMove(ev) {
    if (!isDrawing) return;
    const point = getCoordsFromEvent(ev);

    // Immutable update to trigger reactivity
    lines = lines.map((line, i) =>
      i === lines.length - 1 ? { ...line, points: [...line.points, point] } : line
    );

    // incremental redraw
    redraw();
    sendLines();
  }

  function handlePointerUp(ev) {
    if (ev.pointerId && canvas.releasePointerCapture) {
      try { canvas.releasePointerCapture(ev.pointerId); } catch (e) {}
    }
    isDrawing = false;
    sendLines();
  }

  function undo() {
    if (lines.length === 0) return;
    undoStack = [...undoStack, lines[lines.length - 1]];
    lines = lines.slice(0, -1);
    redraw();
    sendLines();
  }

  function clearCanvas() {
    undoStack = [];
    lines = [];
    redraw();
    sendLines();
  }

  function sendLines() {
    if (socket && socket.readyState === WebSocket.OPEN) {
      socket.send(JSON.stringify({ type: "lines_update", lines }));
    }
  }

  onMount(() => {
    // Ensure meta viewport is present in index.html:
    // <meta name="viewport" content="width=device-width, initial-scale=1" />

    ctx = canvas.getContext("2d");
    resizeCanvas();
    window.addEventListener("resize", resizeCanvas);

    // WebSocket -> Railway backend you used earlier
    try {
      socket = new WebSocket("wss://web-production-0f84.up.railway.app/ws");
    } catch (err) {
      console.warn("WebSocket connection failed:", err);
      socket = null;
    }

    if (socket) {
      socket.addEventListener("open", () => {
        console.log("WebSocket connected");
        sendLines(); // sync on connect
      });

      socket.addEventListener("message", (event) => {
        try {
          const data = JSON.parse(event.data);
          if (data.type === "lines_update") {
            // Replace lines with remote lines (simple sync strategy)
            lines = data.lines || [];
            redraw();
          }
        } catch (err) {
          console.error("WS message error:", err);
        }
      });

      socket.addEventListener("close", () => {
        console.log("WebSocket disconnected");
      });
    }
  });

  onDestroy(() => {
    window.removeEventListener("resize", resizeCanvas);
    if (socket) socket.close();
  });
</script>

<style>
  :global(body) {
    margin: 0;
    background: #121212;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    color: #eee;
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
  }

  #app {
    max-width: 900px;
    margin: 2rem auto;
    user-select: none;
    -webkit-user-select: none;
    touch-action: none;
    padding: 1rem;
    background: #1e1e1e;
    border-radius: 12px;
    box-shadow: 0 8px 24px rgba(0,0,0,0.8);
  }

  h2 {
    text-align: center;
    margin-bottom: 1rem;
    font-weight: 700;
    color: #ff5722;
    text-shadow: 0 0 6px #ff5722aa;
  }

  #controls {
    display: flex;
    justify-content: center;
    gap: 20px;
    margin-bottom: 1rem;
    align-items: center;
  }

  input[type="color"] {
    width: 50px;
    height: 50px;
    border: none;
    border-radius: 50%;
    cursor: pointer;
    padding: 0;
    box-shadow: 0 0 8px #ff5722aa;
  }

  button {
    background: #ff5722;
    border: none;
    border-radius: 30px;
    color: #fff;
    font-weight: 600;
    padding: 0.6rem 1.6rem;
    cursor: pointer;
    font-size: 1.1rem;
  }
  button:disabled { opacity: 0.4; cursor: not-allowed; }

  canvas {
    border: 3px solid #ff5722;
    border-radius: 12px;
    display: block;
    width: 100%;
    height: auto;
    touch-action: none;
    box-shadow: 0 4px 14px rgba(255, 87, 34, 0.6);
    background: #222;
  }
</style>

<div id="app" bind:this={container}>
  <h2>Let's Collab Draw App (Svelte)</h2>

  <div id="controls">
    <input type="color" bind:value={currentColor} aria-label="Choose drawing color" title="Pick a drawing color" />
    <button on:click={undo} disabled={lines.length === 0}>Undo</button>
    <button on:click={clearCanvas} disabled={lines.length === 0}>Clear</button>
  </div>

  <!-- Pointer events unify mouse + touch. `|preventDefault` prevents scrolling -->
  <canvas
    bind:this={canvas}
    on:pointerdown|preventDefault={handlePointerDown}
    on:pointermove|preventDefault={handlePointerMove}
    on:pointerup|preventDefault={handlePointerUp}
    on:pointercancel|preventDefault={handlePointerUp}
  />
</div>
