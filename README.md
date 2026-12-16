<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>PixelSlicer</title>
  <style>
    :root {
      --bg-app: #0f1117;
      --bg-panel: #161922;
      --bg-card: #1d212d;
      --bg-input: #11141c;
      --border: #2a3040;
      --border-hover: #47526e;
      --text-primary: #eef1f7;
      --text-secondary: #9aa3b8;
      --text-muted: #6c758c;
      --accent: #4f8cff;
      --accent-hover: #679eff;
      --gold: #f5b942;
      --gold-hover: #ffca5c;
      --gold-text: #1a1303;
      --success: #38c172;
      --danger: #f06565;
      --radius-sm: 6px;
      --radius-md: 10px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      width: 100%;
      height: 100%;
      background: var(--bg-app);
      color: var(--text-primary);
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, sans-serif;
      font-size: 13px;
      line-height: 1.4;
      overflow: hidden;
    }

    .app-shell {
      display: grid;
      grid-template-rows: 52px 1fr;
      width: 100%;
      height: 100%;
      min-width: 960px;
      min-height: 640px;
    }

    /* Top Header */
    .top-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0 16px;
      background: var(--bg-panel);
      border-bottom: 1px solid var(--border);
      gap: 12px;
    }

    .brand-title {
      font-size: 14px;
      font-weight: 700;
      letter-spacing: 0.02em;
      color: var(--text-primary);
      white-space: nowrap;
    }

    .gold-btn {
      background: var(--gold);
      color: var(--gold-text);
      border: none;
      border-radius: var(--radius-sm);
      padding: 7px 12px;
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
      transition: background 0.15s ease, transform 0.1s ease;
      white-space: nowrap;
    }

    .gold-btn:hover {
      background: var(--gold-hover);
    }

    .gold-btn:active {
      transform: translateY(1px);
    }

    /* Main Content Layout */
    .workspace-grid {
      display: grid;
      grid-template-columns: 276px 1fr;
      height: calc(100% - 52px);
      overflow: hidden;
    }

    /* Left Sidebar */
    .sidebar {
      background: var(--bg-panel);
      border-right: 1px solid var(--border);
      padding: 14px;
      display: flex;
      flex-direction: column;
      gap: 12px;
      overflow-y: auto;
    }

    .control-group {
      display: flex;
      flex-direction: column;
      gap: 5px;
    }

    .control-label {
      font-size: 11px;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: var(--text-secondary);
    }

    .file-input {
      width: 100%;
      background: var(--bg-input);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      color: var(--text-primary);
      font-size: 12px;
      padding: 6px;
      cursor: pointer;
    }

    .file-input::file-selector-button {
      background: var(--bg-card);
      color: var(--text-primary);
      border: 1px solid var(--border);
      border-radius: 4px;
      padding: 4px 8px;
      margin-right: 8px;
      font-size: 11px;
      font-weight: 600;
      cursor: pointer;
    }

    .file-input::file-selector-button:hover {
      border-color: var(--border-hover);
    }

    .dimensions-row {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
    }

    .num-input,
    .select-input {
      width: 100%;
      background: var(--bg-input);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      color: var(--text-primary);
      font-size: 12px;
      padding: 7px 8px;
      outline: none;
    }

    .num-input:focus,
    .select-input:focus {
      border-color: var(--accent);
    }

    .primary-btn {
      width: 100%;
      background: var(--accent);
      color: #ffffff;
      border: none;
      border-radius: var(--radius-sm);
      padding: 9px 12px;
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.15s ease, transform 0.1s ease;
      margin-top: 2px;
    }

    .primary-btn:hover {
      background: var(--accent-hover);
    }

    .primary-btn:active {
      transform: translateY(1px);
    }

    .status-box {
      background: var(--bg-input);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 10px;
      font-size: 12px;
      color: var(--text-secondary);
      min-height: 62px;
      word-break: break-word;
    }

    .status-box strong {
      color: var(--text-primary);
      font-weight: 600;
    }

    .status-error {
      color: var(--danger);
      font-weight: 600;
    }

    .hint-text {
      margin-top: auto;
      font-size: 11px;
      color: var(--text-muted);
      line-height: 1.45;
    }

    /* Right Workspace */
    .main-stage {
      padding: 14px;
      display: flex;
      flex-direction: column;
      gap: 12px;
      overflow-y: auto;
      background: var(--bg-app);
    }

    .drop-zone {
      border: 2px dashed var(--border);
      border-radius: var(--radius-md);
      background: var(--bg-panel);
      padding: 14px 18px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      transition: border-color 0.15s ease, background 0.15s ease;
      flex-shrink: 0;
    }

    .drop-zone.drag-over {
      border-color: var(--accent);
      background: rgba(79, 140, 255, 0.08);
    }

    .drop-title {
      font-size: 13px;
      font-weight: 600;
      color: var(--text-primary);
    }

    .drop-sub {
      font-size: 11px;
      color: var(--text-secondary);
    }

    .drop-badge {
      font-size: 11px;
      color: var(--text-muted);
      background: var(--bg-input);
      border: 1px solid var(--border);
      border-radius: 999px;
      padding: 4px 10px;
      white-space: nowrap;
    }

    /* Sliced Frames Grid */
    .frames-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(128px, 1fr));
      gap: 10px;
      align-content: start;
    }

    .empty-state {
      grid-column: 1 / -1;
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      background: var(--bg-panel);
      padding: 36px 20px;
      text-align: center;
      color: var(--text-secondary);
    }

    .frame-card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 8px;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 7px;
    }

    /* CSS Checkerboard Transparency Background */
    .checkerboard {
      width: 100%;
      height: 96px;
      border-radius: 4px;
      border: 1px solid var(--border);
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
      background-color: #262b38;
      background-image:
        linear-gradient(45deg, #353c4f 25%, transparent 25%),
        linear-gradient(-45deg, #353c4f 25%, transparent 25%),
        linear-gradient(45deg, transparent 75%, #353c4f 75%),
        linear-gradient(-45deg, transparent 75%, #353c4f 75%);
      background-size: 16px 16px;
      background-position: 0 0, 0 8px, 8px -8px, -8px 0;
    }

    .checkerboard img {
      max-width: 100%;
      max-height: 100%;
      image-rendering: pixelated;
      image-rendering: crisp-edges;
      display: block;
    }

    .frame-meta {
      font-size: 11px;
      color: var(--text-secondary);
      font-variant-numeric: tabular-nums;
    }

    .download-link {
      width: 100%;
      text-align: center;
      text-decoration: none;
      background: var(--bg-input);
      color: var(--text-primary);
      border: 1px solid var(--border);
      border-radius: 4px;
      padding: 5px 6px;
      font-size: 11px;
      font-weight: 600;
      transition: border-color 0.15s ease, background 0.15s ease;
    }

    .download-link:hover {
      border-color: var(--accent);
      background: rgba(79, 140, 255, 0.12);
    }

    /* Dialog Modal */
    dialog.pro-dialog {
      margin: auto;
      max-width: 440px;
      width: calc(100% - 32px);
      background: var(--bg-panel);
      color: var(--text-primary);
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: 20px;
      box-shadow: 0 18px 48px rgba(0, 0, 0, 0.65);
    }

    dialog.pro-dialog::backdrop {
      background: rgba(5, 7, 12, 0.75);
      backdrop-filter: blur(2px);
    }

    .dialog-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 12px;
    }

    .dialog-title {
      font-size: 16px;
      font-weight: 700;
      color: var(--gold);
    }

    .dialog-close-x {
      background: transparent;
      border: 1px solid var(--border);
      color: var(--text-secondary);
      border-radius: 4px;
      width: 26px;
      height: 26px;
      cursor: pointer;
      font-size: 14px;
      line-height: 1;
    }

    .dialog-close-x:hover {
      color: var(--text-primary);
      border-color: var(--border-hover);
    }

    .dialog-body p {
      color: var(--text-secondary);
      font-size: 13px;
      margin-bottom: 10px;
      line-height: 1.5;
    }

    .dialog-body strong {
      color: var(--text-primary);
    }

    .dialog-features {
      list-style: none;
      background: var(--bg-input);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 10px 12px;
      margin-bottom: 12px;
      display: flex;
      flex-direction: column;
      gap: 6px;
      font-size: 12px;
      color: var(--text-primary);
    }

    .dialog-features li::before {
      content: "✦ ";
      color: var(--gold);
      font-weight: 700;
    }

    .dialog-footer {
      display: flex;
      justify-content: flex-end;
      margin-top: 14px;
    }

    .secondary-btn {
      background: var(--bg-card);
      color: var(--text-primary);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 7px 14px;
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
    }

    .secondary-btn:hover {
      border-color: var(--border-hover);
    }
  </style>
</head>
<body>
  <div class="app-shell">
    <header class="top-header">
      <div class="brand-title">PixelSlicer — 100% Offline • Zero Uploads</div>
      <button type="button" id="batchZipBtn" class="gold-btn">Batch ZIP Mode (Coming Soon)</button>
    </header>

    <div class="workspace-grid">
      <aside class="sidebar">
        <div class="control-group">
          <label for="spriteFileInput" class="control-label">Sprite Sheet (PNG / WebP)</label>
          <input
            type="file"
            id="spriteFileInput"
            class="file-input"
            accept="image/png,image/webp,.png,.webp"
          />
        </div>

        <div class="dimensions-row">
          <div class="control-group">
            <label for="frameWidthInput" class="control-label">Frame W</label>
            <input
              type="number"
              id="frameWidthInput"
              class="num-input"
              min="1"
              step="1"
              value="32"
            />
          </div>

          <div class="control-group">
            <label for="frameHeightInput" class="control-label">Frame H</label>
            <input
              type="number"
              id="frameHeightInput"
              class="num-input"
              min="1"
              step="1"
              value="32"
            />
          </div>

          <div class="control-group">
            <label for="paddingInput" class="control-label">Padding</label>
            <input
              type="number"
              id="paddingInput"
              class="num-input"
              min="0"
              step="1"
              value="0"
            />
          </div>
        </div>

        <div class="control-group">
          <label for="scaleSelect" class="control-label">Nearest-Neighbor Pixel Scale</label>
          <select id="scaleSelect" class="select-input">
            <option value="1" selected>1x</option>
            <option value="2">2x</option>
            <option value="4">4x</option>
            <option value="8">8x</option>
          </select>
        </div>

        <button type="button" id="sliceBtn" class="primary-btn">Slice Sprite Sheet</button>

        <div id="statusReadout" class="status-box" aria-live="polite">
          No sprite sheet loaded yet.
        </div>

        <p class="hint-text">
          All slicing and PNG exports happen locally in your browser. Empty cells with zero non-transparent pixels are skipped automatically.
        </p>
      </aside>

      <main class="main-stage">
        <div
          id="dropZone"
          class="drop-zone"
          role="button"
          tabindex="0"
          aria-label="Drop PNG or WebP sprite sheet here or click to choose a file"
        >
          <div>
            <div class="drop-title">Drop a PNG or WebP sprite sheet here</div>
            <div class="drop-sub">Or click to select a file from your device • Runs completely inside your browser</div>
          </div>
          <span class="drop-badge">PNG / WebP</span>
        </div>

        <div id="framesGrid" class="frames-grid">
          <div class="empty-state">
            Load a sprite sheet and click <strong>Slice Sprite Sheet</strong> to inspect and download individual PNG frames.
          </div>
        </div>
      </main>
    </div>
  </div>

  <dialog id="proModal" class="pro-dialog" aria-labelledby="proModalTitle">
    <div class="dialog-header">
      <h2 id="proModalTitle" class="dialog-title">PixelSlicer Pro — Batch ZIP Mode</h2>
      <button type="button" id="closeModalTopBtn" class="dialog-close-x" aria-label="Close modal">×</button>
    </div>
    <div class="dialog-body">
      <p>
        We're building a <strong>$10 one-time offline Pro version</strong> designed for fast indie game workflows with zero cloud uploads:
      </p>
      <ul class="dialog-features">
        <li>Multi-sheet batch processing with instant ZIP bundle export</li>
        <li>Smart auto-trimming with configurable margin &amp; pivot preservation</li>
        <li>Godot &amp; Unity ready JSON atlas / frame metadata export</li>
      </ul>
      <p>
        Want launch updates? <strong>Follow or leave a comment on the itch.io page</strong> to get notified as soon as it drops!
      </p>
    </div>
    <div class="dialog-footer">
      <button type="button" id="closeModalBtn" class="secondary-btn">Got It</button>
    </div>
  </dialog>

  <script>
    (function () {
      const fileInput = document.getElementById("spriteFileInput");
      const frameWidthInput = document.getElementById("frameWidthInput");
      const frameHeightInput = document.getElementById("frameHeightInput");
      const paddingInput = document.getElementById("paddingInput");
      const scaleSelect = document.getElementById("scaleSelect");
      const sliceBtn = document.getElementById("sliceBtn");
      const statusReadout = document.getElementById("statusReadout");
      const dropZone = document.getElementById("dropZone");
      const framesGrid = document.getElementById("framesGrid");

      const batchZipBtn = document.getElementById("batchZipBtn");
      const proModal = document.getElementById("proModal");
      const closeModalBtn = document.getElementById("closeModalBtn");
      const closeModalTopBtn = document.getElementById("closeModalTopBtn");

      let loadedImage = null;
      let loadedFileBaseName = "sprite";
      let generatedObjectUrls = [];

      // Modal controls
      batchZipBtn.addEventListener("click", () => {
        if (typeof proModal.showModal === "function") {
          proModal.showModal();
        } else {
          proModal.setAttribute("open", "");
        }
      });

      function closeProModal() {
        if (typeof proModal.close === "function") {
          proModal.close();
        } else {
          proModal.removeAttribute("open");
        }
      }

      closeModalBtn.addEventListener("click", closeProModal);
      closeModalTopBtn.addEventListener("click", closeProModal);
      proModal.addEventListener("click", (event) => {
        if (event.target === proModal) {
          closeProModal();
        }
      });

      function setStatus(html, isError = false) {
        statusReadout.className = isError ? "status-box status-error" : "status-box";
        statusReadout.innerHTML = html;
      }

      function revokeFrameUrls() {
        for (const url of generatedObjectUrls) {
          URL.revokeObjectURL(url);
        }
        generatedObjectUrls = [];
      }

      function sanitizeBaseName(filename) {
        const stripped = filename.replace(/\.[^/.]+$/, "");
        const cleaned = stripped.replace(/[^a-zA-Z0-9_-]+/g, "_").replace(/^_+|_+$/g, "");
        return cleaned || "sprite";
      }

      function isAcceptedImageFile(file) {
        if (!file) return false;
        const validTypes = ["image/png", "image/webp"];
        if (validTypes.includes(file.type)) return true;
        return /\.(png|webp)$/i.test(file.name);
      }

      function loadImageFromFile(file) {
        if (!isAcceptedImageFile(file)) {
          setStatus("Please choose a valid PNG or WebP image file.", true);
          return;
        }

        const reader = new FileReader();
        reader.onload = () => {
          const img = new Image();
          img.onload = () => {
            loadedImage = img;
            loadedFileBaseName = sanitizeBaseName(file.name);
            setStatus(
              `Loaded <strong>${escapeHtml(file.name)}</strong><br>` +
              `Dimensions: <strong>${img.naturalWidth} × ${img.naturalHeight}px</strong><br>` +
              `Sliced frames: <strong>0</strong> (ready to slice)`
            );
            sliceSpriteSheet();
          };
          img.onerror = () => {
            loadedImage = null;
            setStatus("Failed to decode image. Please try another PNG or WebP file.", true);
          };
          img.src = reader.result;
        };
        reader.onerror = () => {
          setStatus("Unable to read the selected file locally.", true);
        };
        reader.readAsDataURL(file);
      }

      function escapeHtml(str) {
        return String(str)
          .replace(/&/g, "&amp;")
          .replace(/</g, "&lt;")
          .replace(/>/g, "&gt;")
          .replace(/"/g, "&quot;");
      }

      function hasNonTransparentPixel(imageData) {
        const data = imageData.data;
        for (let i = 3; i < data.length; i += 4) {
          if (data[i] > 0) {
            return true;
          }
        }
        return false;
      }

      function sliceSpriteSheet() {
        if (!loadedImage) {
          setStatus("Load a PNG or WebP sprite sheet first.", true);
          return;
        }

        const frameW = parseInt(frameWidthInput.value, 10);
        const frameH = parseInt(frameHeightInput.value, 10);
        const padding = parseInt(paddingInput.value, 10);
        const scale = parseInt(scaleSelect.value, 10);

        if (!Number.isFinite(frameW) || frameW < 1) {
          setStatus("Frame Width must be at least 1px.", true);
          return;
        }
        if (!Number.isFinite(frameH) || frameH < 1) {
          setStatus("Frame Height must be at least 1px.", true);
          return;
        }
        if (!Number.isFinite(padding) || padding < 0) {
          setStatus("Padding must be 0 or greater.", true);
          return;
        }
        if (![1, 2, 4, 8].includes(scale)) {
          setStatus("Scale must be 1x, 2x, 4x, or 8x.", true);
          return;
        }

        const sheetW = loadedImage.naturalWidth;
        const sheetH = loadedImage.naturalHeight;
        const stepX = frameW + padding;
        const stepY = frameH + padding;

        // Source canvas holding full sprite sheet
        const sourceCanvas = document.createElement("canvas");
        sourceCanvas.width = sheetW;
        sourceCanvas.height = sheetH;
        const sourceCtx = sourceCanvas.getContext("2d", { willReadFrequently: true });
        sourceCtx.imageSmoothingEnabled = false;
        sourceCtx.drawImage(loadedImage, 0, 0);

        revokeFrameUrls();
        framesGrid.innerHTML = "";

        let frameIndex = 0;
        const pendingCards = [];

        for (let y = 0; y + frameH <= sheetH; y += stepY) {
          for (let x = 0; x + frameW <= sheetW; x += stepX) {
            const cellData = sourceCtx.getImageData(x, y, frameW, frameH);
            if (!hasNonTransparentPixel(cellData)) {
              continue;
            }

            const outCanvas = document.createElement("canvas");
            outCanvas.width = frameW * scale;
            outCanvas.height = frameH * scale;
            const outCtx = outCanvas.getContext("2d");
            outCtx.imageSmoothingEnabled = false;

            outCtx.drawImage(
              sourceCanvas,
              x,
              y,
              frameW,
              frameH,
              0,
              0,
              outCanvas.width,
              outCanvas.height
            );

            const currentNumber = ++frameIndex;
            const fileName = `${loadedFileBaseName}_frame_${String(currentNumber).padStart(3, "0")}_${scale}x.png`;

            pendingCards.push({
              canvas: outCanvas,
              currentNumber,
              fileName,
              outW: outCanvas.width,
              outH: outCanvas.height
            });
          }
        }

        if (pendingCards.length === 0) {
          framesGrid.innerHTML =
            `<div class="empty-state">No non-empty frames found with <strong>${frameW}×${frameH}px</strong> cells and <strong>${padding}px</strong> padding on a <strong>${sheetW}×${sheetH}px</strong> sheet.</div>`;
          setStatus(
            `Dimensions: <strong>${sheetW} × ${sheetH}px</strong><br>` +
            `Sliced frames: <strong>0</strong> (all cells empty or out of bounds)`
          );
          return;
        }

        const fragment = document.createDocumentFragment();

        for (const item of pendingCards) {
          const card = document.createElement("article");
          card.className = "frame-card";

          const board = document.createElement("div");
          board.className = "checkerboard";

          const previewImg = document.createElement("img");
          previewImg.alt = `Frame ${item.currentNumber}`;
          board.appendChild(previewImg);

          const meta = document.createElement("div");
          meta.className = "frame-meta";
          meta.textContent = `#${item.currentNumber} • ${item.outW}×${item.outH}`;

          const dlLink = document.createElement("a");
          dlLink.className = "download-link";
          dlLink.textContent = "Download PNG";
          dlLink.download = item.fileName;

          item.canvas.toBlob((blob) => {
            if (!blob) return;
            const url = URL.createObjectURL(blob);
            generatedObjectUrls.push(url);
            previewImg.src = url;
            dlLink.href = url;
          }, "image/png");

          card.appendChild(board);
          card.appendChild(meta);
          card.appendChild(dlLink);
          fragment.appendChild(card);
        }

        framesGrid.appendChild(fragment);

        setStatus(
          `Dimensions: <strong>${sheetW} × ${sheetH}px</strong><br>` +
          `Sliced frames: <strong>${pendingCards.length}</strong> (${scale}x nearest-neighbor)`
        );
      }

      // File input & button handlers
      fileInput.addEventListener("change", (event) => {
        const file = event.target.files && event.target.files[0];
        if (file) {
          loadImageFromFile(file);
        }
      });

      sliceBtn.addEventListener("click", sliceSpriteSheet);

      // Drag-and-drop zone handlers
      dropZone.addEventListener("click", () => {
        fileInput.click();
      });

      dropZone.addEventListener("keydown", (event) => {
        if (event.key === "Enter" || event.key === " ") {
          event.preventDefault();
          fileInput.click();
        }
      });

      ["dragenter", "dragover"].forEach((eventName) => {
        dropZone.addEventListener(eventName, (event) => {
          event.preventDefault();
          event.stopPropagation();
          dropZone.classList.add("drag-over");
        });
      });

      ["dragleave", "drop"].forEach((eventName) => {
        dropZone.addEventListener(eventName, (event) => {
          event.preventDefault();
          event.stopPropagation();
          dropZone.classList.remove("drag-over");
        });
      });

      dropZone.addEventListener("drop", (event) => {
        const files = event.dataTransfer && event.dataTransfer.files;
        if (files && files.length > 0) {
          loadImageFromFile(files[0]);
        }
      });

      window.addEventListener("beforeunload", revokeFrameUrls);
    })();
  </script>
</body>
</html>
