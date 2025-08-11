<script>
  import { onMount, onDestroy } from "svelte";

  const ASPECT_RATIO = 4 / 3;
  const WS_URL = import.meta.env.VITE_WS_URL || "wss://web-production-0f84.up.railway.app/ws";

  let canvas;
  let ctx;
  let container;

  let lines = [];        // strokes stored in internal pixels (width* dpr)
  let currentStroke = []; // used for local current stroke (internal px)
  let isDrawing = false;
  let currentColor = "#ff5722";
  let undoStack = [];

  let socket = null;
  let wsStatus = "disconnected"; // "connected" | "disconnected" | "connecting"
  let reconnectTimer = null;

  // keep dpr up-to-date on resize
  let dpr = window.devicePixelRatio || 1;

  // --- Responsive canvas + DPR scaling ---
  function resizeCanvas() {
    if (!canvas || !container) return;
    dpr = window.devicePixelRatio || 1;

    const cssWidth = container.clientWidth;
    const cssHeight = cssWidth / ASPECT_RATIO;

    // CSS size the user sees
    canvas.style.width = cssWidth + "px";
    canvas.style.height = cssHeight + "px";

    // Actual internal pixel buffer
    canvas.width = Math.round(cssWidth * dpr);
    canvas.height = Math.round(cssHeight * dpr);

    // Reset transform and scale so ctx drawing uses CSS pixels
    ctx = canvas.getContext("2d");
    ctx.setTransform(1, 0, 0, 1, 0, 0);
    ctx.scale(dpr, dpr);

    redrawAll();
  }

  // --- Convert events to INTERNAL canvas pixels (what server uses) ---
  // internalX = (clientX - rect.left) * (canvas.width / rect.width)
  function getInternalCoords(evt) {
    const rect = canvas.getBoundingClientRect();
    const clientX = evt.clientX ?? (evt.touches && evt.touches[0] && evt.touches[0].clientX);
    const clientY = evt.clientY ?? (evt.touches && evt.touches[0] && evt.touches[0].clientY);

    const scaleX = canvas.width / rect.width; // ~ dpr
    const scaleY = canvas.height / rect.height;

    return {
      x: (clientX - rect.left) * scaleX,
      y: (clientY - rect.top) * scaleY
    };
  }

  // --- Convert internal coords to CSS coords for drawing on ctx ---
  function internalToCss(pt) {
    return { x: pt.x / dpr, y: pt.y / dpr };
  }

  // --- Drawing functions ---
  function redrawAll() {
    if (!ctx) return;
    const cssW = canvas.width / dpr;
    const cssH = canvas.height / dpr;
    ctx.clearRect(0, 0, cssW, cssH);

    ctx.lineCap = "round";
    ctx.lineJoin = "round";
    ctx.lineWidth = 4;

    for (const stroke of lines) {
      ctx.strokeStyle = stroke.color;
      ctx.beginPath();
      for (let i = 0; i < stroke.points.length; i++) {
        const pCss = internalToCss(stroke.points[i]);
        if (i === 0) ctx.moveTo(pCss.x, pCss.y);
        else ctx.lineTo(pCss.x, pCss.y);
      }
      ctx.stroke();
    }

    // Draw the currentStroke (in-progress)
    if (currentStroke && currentStroke.length) {
      ctx.strokeStyle = currentStroke[0].color || currentColor;
      ctx.beginPath();
      for (let i = 0; i < currentStroke.length; i++) {
        const pCss = internalToCss(currentStroke[i]);
        if (i === 0) ctx.moveTo(pCss.x, pCss.y);
        else ctx.lineTo(pCss.x, pCss.y);
      }
      ctx.stroke();
    }
  }

  // --- WebSocket helpers (match your backend protocol) ---
  function sendWS(msg) {
    if (!socket || socket.readyState !== WebSocket.OPEN) return;
    socket.send(JSON.stringify(msg));
  }

  function connectWS() {
    if (socket && (socket.readyState === WebSocket.OPEN || socket.readyState === WebSocket.CONNECTING)) return;
    wsStatus = "connecting";
    try {
      socket = new WebSocket(WS_URL);
    } catch (err) {
      console.error("WS connect error:", err);
      scheduleReconnect();
      return;
    }

    socket.onopen = () => {
      console.log("WS open");
      wsStatus = "connected";
      // ask for init/data is already handled by server sending "init" on accept
    };

    socket.onmessage = (event) => {
      try {
        const msg = JSON.parse(event.data);
        // handle server messages according to your server.py
        if (msg.type === "init") {
          lines = msg.strokes || [];
          redrawAll();
        } else if (msg.type === "start") {
          // start stroke from another client
          currentStroke = [{ x: msg.x, y: msg.y, color: msg.color }];
        } else if (msg.type === "draw") {
          // push draws into currentStroke (from others)
          currentStroke = [...(currentStroke || []), { x: msg.x, y: msg.y, color: msg.color }];
          redrawAll();
        } else if (msg.type === "endStroke") {
          if (msg.stroke) {
            lines = [...lines, msg.stroke];
            currentStroke = [];
            redrawAll();
          }
        } else if (msg.type === "clear") {
          lines = [];
          currentStroke = [];
          redrawAll();
        } else if (msg.type === "undo") {
          lines = lines.slice(0, -1);
          redrawAll();
        }
      } catch (err) {
        console.error("WS message parse error:", err);
      }
    };

    socket.onclose = (e) => {
      console.warn("WS closed", e);
      wsStatus = "disconnected";
      scheduleReconnect();
    };

    socket.onerror = (err) => {
      console.error("WS error", err);
      socket && socket.close();
    };
  }

  function scheduleReconnect() {
    if (reconnectTimer) return;
    reconnectTimer = setTimeout(() => {
      reconnectTimer = null;
      connectWS();
    }, 2000);
  }

  // --- Pointer event handlers (send start/draw/endStroke to server) ---
  function onPointerDown(ev) {
    // capture pointer
    if (ev.pointerId && canvas.setPointerCapture) {
      try { canvas.setPointerCapture(ev.pointerId); } catch (e) {}
    }

    isDrawing = true;
    const pInternal = getInternalCoords(ev);
    currentStroke = [{ x: pInternal.x, y: pInternal.y, color: currentColor }];
    redrawAll();

    // notify server of start (positions in internal pixels)
    sendWS({ type: "start", x: pInternal.x, y: pInternal.y, color: currentColor });
  }

  function onPointerMove(ev) {
    if (!isDrawing) return;
    const pInternal = getInternalCoords(ev);

    // append immutably to currentStroke
    currentStroke = [...currentStroke, { x: pInternal.x, y: pInternal.y, color: currentColor }];
    redrawAll();

    // notify server of incremental point
    sendWS({ type: "draw", x: pInternal.x, y: pInternal.y, color: currentColor });
  }

  function onPointerUp(ev) {
    if (ev.pointerId && canvas.releasePointerCapture) {
      try { canvas.releasePointerCapture(ev.pointerId); } catch (e) {}
    }
    if (!isDrawing) return;
    isDrawing = false;

    // push currentStroke into lines (persist locally)
    if (currentStroke && currentStroke.length) {
      lines = [...lines, currentStroke];
      undoStack = [...undoStack, currentStroke];
    }

    // send endStroke containing the full stroke array (internal coords)
    sendWS({ type: "endStroke", stroke: currentStroke });

    currentStroke = [];
    redrawAll();
  }

  // Undo / Clear functions map to server messages
  function handleUndo() {
    if (!lines.length) return;
    lines = lines.slice(0, -1);
    sendWS({ type: "undo" });
    redrawAll();
  }
  function handleClear() {
    lines = [];
    currentStroke = [];
    sendWS({ type: "clear" });
    redrawAll();
  }

  // --- lifecycle ---
  onMount(() => {
    // ensure dpr & ctx setup
    ctx = canvas.getContext("2d");
    resizeCanvas();
    window.addEventListener("resize", resizeCanvas);

    // start WS connection
    connectWS();
  });

  onDestroy(() => {
    window.removeEventListener("resize", resizeCanvas);
    if (reconnectTimer) clearTimeout(reconnectTimer);
    if (socket) socket.close();
  });

</script>

<style>
  :global(body) {
    margin: 0;
    background: #121212;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    color: #eee;
  }

  #app {
    max-width: 900px;
    margin: 2rem auto;
    user-select: none;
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

  .status {
    text-align: center;
    margin-bottom: 12px;
    color: #ddd;
    font-size: 0.95rem;
  }
  .status.connected { color: #9be15d; }
  .status.connecting { color: #ffd166; }
  .status.disconnected { color: #ff6b6b; }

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

  <div class="status {wsStatus}">WebSocket: {wsStatus}</div>

  <div id="controls">
    <input type="color" bind:value={currentColor} aria-label="Choose drawing color" title="Pick a drawing color" />
    <button on:click={handleUndo} disabled={lines.length === 0}>Undo</button>
    <button on:click={handleClear} disabled={lines.length === 0}>Clear</button>
  </div>

  <canvas
    bind:this={canvas}
    on:pointerdown|preventDefault={onPointerDown}
    on:pointermove|preventDefault={onPointerMove}
    on:pointerup|preventDefault={onPointerUp}
    on:pointercancel|preventDefault={onPointerUp}
  />
</div>
