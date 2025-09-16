# Wonderful-Watches
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>HTML Playground — Paste / Upload / Preview</title>
  <style>
    :root{
      --bg:#0f1724; --card:#0b1220; --accent:#f59e0b; --muted:#9aa4b2; --text:#e6eef6;
    }
    *{box-sizing:border-box}
    body{margin:0;font-family:Inter,Segoe UI,Roboto,"Helvetica Neue",Arial;background:linear-gradient(180deg,#071126 0%, #0b1724 100%);color:var(--text);min-height:100vh;display:flex;flex-direction:column;gap:12px;padding:18px}
    header{display:flex;align-items:center;gap:12px}
    header h1{font-size:18px;margin:0}
    .wrap{display:grid;grid-template-columns:1fr 1fr;gap:12px;flex:1;min-height:60vh}
    .panel{background:var(--card);border-radius:10px;padding:12px;box-shadow:0 6px 20px rgba(2,6,23,.6)}
    label{display:block;color:var(--muted);font-size:13px;margin-bottom:6px}
    textarea#editor{width:100%;height:62vh;background:#071129;border:1px solid rgba(255,255,255,.04);color:var(--text);resize:vertical;padding:12px;border-radius:8px;font-family:ui-monospace, SFMono-Regular, Menlo, Monaco, "Roboto Mono", monospace;font-size:13px;line-height:1.45}
    .controls{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:8px}
    button, .btn{background:transparent;border:1px solid rgba(255,255,255,.06);color:var(--text);padding:8px 12px;border-radius:8px;cursor:pointer;font-size:13px}
    button.primary{background:linear-gradient(90deg,var(--accent),#fbbf24);color:#071129;border:0}
    .muted{color:var(--muted);font-size:13px}
    iframe#preview{width:100%;height:62vh;border-radius:8px;border:1px solid rgba(255,255,255,.04);background:white}
    .footer{display:flex;justify-content:space-between;align-items:center;gap:12px;margin-top:6px}
    input[type=file]{display:none}
    .row{display:flex;gap:8px;align-items:center}
    .small{font-size:12px;padding:6px 8px;border-radius:6px}
    @media (max-width:900px){.wrap{grid-template-columns:1fr;}.panel{padding:10px}.footer{flex-direction:column;align-items:stretch}}
  </style>
</head>
<body>
  <header>
    <h1>HTML Playground</h1>
    <div class="muted">Paste or upload HTML, preview, edit, download — free & local.</div>
  </header>

  <div class="wrap">
    <!-- Editor panel -->
    <section class="panel">
      <div class="controls">
        <button id="renderBtn" class="primary">Render</button>
        <button id="clearBtn" title="Clear editor">Clear</button>
        <button id="downloadBtn" title="Download as .html">Download</button>
        <button id="openBtn" title="Open preview in new tab">Open in new tab</button>
        <label class="row">
          <input id="fileInput" type="file" accept=".html,text/html" />
          <span class="btn small" id="chooseFileBtn">Load file...</span>
        </label>
        <button id="saveLocalBtn" title="Save current editor to browser storage">Save locally</button>
        <button id="loadLocalBtn" title="Load last saved from localStorage">Load saved</button>
        <label style="margin-left:auto" class="row muted">
          <input id="autoRender" type="checkbox" style="margin-right:6px"/> Auto-render
        </label>
      </div>

      <label for="editor">Editor (paste HTML here)</label>
      <textarea id="editor" placeholder="Paste the HTML code you received from previous chats..."></textarea>

      <div class="footer">
        <div class="muted">Tip: Use "Render" to update preview. "Download" saves a .html file you can host anywhere.</div>
        <div class="row">
          <button id="insertSample" class="small">Insert sample</button>
          <button id="helpBtn" class="small">Help</button>
        </div>
      </div>
    </section>

    <!-- Preview panel -->
    <section class="panel">
      <label>Live Preview</label>
      <!-- sandboxed iframe. Note: allow-scripts lets scripts run but they are isolated from parent; we do NOT set allow-same-origin -->
      <iframe id="preview" sandbox="allow-scripts allow-forms" title="HTML preview"></iframe>
      <div style="margin-top:8px;display:flex;gap:8px;align-items:center;justify-content:space-between;">
        <div class="muted">Preview runs in sandboxed iframe (isolated from this page).</div>
        <div class="row">
          <button id="refreshPreview" class="small">Refresh</button>
          <button id="resetStorage" class="small">Reset saved</button>
        </div>
      </div>
    </section>
  </div>

  <script>
    // Elements
    const editor = document.getElementById('editor');
    const renderBtn = document.getElementById('renderBtn');
    const preview = document.getElementById('preview');
    const clearBtn = document.getElementById('clearBtn');
    const fileInput = document.getElementById('fileInput');
    const chooseFileBtn = document.getElementById('chooseFileBtn');
    const downloadBtn = document.getElementById('downloadBtn');
    const openBtn = document.getElementById('openBtn');
    const saveLocalBtn = document.getElementById('saveLocalBtn');
    const loadLocalBtn = document.getElementById('loadLocalBtn');
    const autoRender = document.getElementById('autoRender');
    const refreshPreview = document.getElementById('refreshPreview');
    const insertSample = document.getElementById('insertSample');
    const resetStorage = document.getElementById('resetStorage');
    const helpBtn = document.getElementById('helpBtn');

    const STORAGE_KEY = 'html_playground_saved';

    // Render function: write to iframe via srcdoc
    function render(){
      const html = editor.value || '<!doctype html><html><head><meta charset="utf-8"><title>Empty</title></head><body><h3 style="font-family:system-ui">Empty document — paste HTML on the left and click Render.</h3></body></html>';
      try{
        // Use srcdoc for reliable rendering
        preview.srcdoc = html;
      }catch(e){
        // fallback to blob URL if srcdoc not supported
        const blob = new Blob([html], {type:'text/html'});
        preview.src = URL.createObjectURL(blob);
      }
    }

    // Auto-render when typing if enabled
    editor.addEventListener('input', () => {
      if(autoRender.checked) render();
    });

    renderBtn.addEventListener('click', render);
    refreshPreview.addEventListener('click', render);

    clearBtn.addEventListener('click', () => {
      if(!confirm('Clear editor contents?')) return;
      editor.value = '';
      render();
    });

    // File input handlers
    chooseFileBtn.addEventListener('click', () => fileInput.click());
    fileInput.addEventListener('change', async (ev) => {
      const f = ev.target.files[0];
      if(!f) return;
      if(!confirm(`Load "${f.name}" into editor? This replaces current content.`)) return;
      const text = await f.text();
      editor.value = text;
      render();
      fileInput.value = ''; // reset
    });

    // Download current editor as .html
    downloadBtn.addEventListener('click', () => {
      const blob = new Blob([editor.value], {type: 'text/html'});
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'page.html';
      document.body.appendChild(a);
      a.click();
      a.remove();
      setTimeout(()=>URL.revokeObjectURL(url), 2000);
    });

    // Open preview in new tab (as full page)
    openBtn.addEventListener('click', () => {
      const html = editor.value;
      const blob = new Blob([html], {type:'text/html'});
      const url = URL.createObjectURL(blob);
      window.open(url, '_blank');
      setTimeout(()=>URL.revokeObjectURL(url), 30000);
    });

    // Save / Load from localStorage
    saveLocalBtn.addEventListener('click', () => {
      try{
        localStorage.setItem(STORAGE_KEY, editor.value);
        alert('Saved locally to browser storage.');
      }catch(e){
        alert('Could not save: ' + e);
      }
    });
    loadLocalBtn.addEventListener('click', () => {
      const data = localStorage.getItem(STORAGE_KEY);
      if(!data){ alert('No saved content found'); return; }
      if(!confirm('Load saved content and replace current editor?')) return;
      editor.value = data;
      render();
    });
    resetStorage.addEventListener('click', () => {
      if(confirm('Remove saved content from localStorage?')) {
        localStorage.removeItem(STORAGE_KEY);
        alert('Saved content removed.');
      }
    });

    // Insert sample HTML for quick testing
    insertSample.addEventListener('click', () => {
      const sample = `<!doctype html>
<html>
<head><meta charset="utf-8"><title>Sample Page</title>
<meta name="viewport" content="width=device-width,initial-scale=1" />
<style>body{font-family:system-ui,Segoe UI,Roboto;margin:32px;background:#f7f9fc;color:#0b1220} .card{padding:18px;border-radius:8px;background:white;box-shadow:0 6px 20px rgba(11,17,32,.06)}</style>
</head>
<body>
  <div class="card">
    <h1>Hello — this is a preview!</h1>
    <p>Paste your HTML from previous chats on the left and click <strong>Render</strong>.</p>
  </div>
</body>
</html>`;
      if(!confirm('Replace editor with sample page?')) return;
      editor.value = sample;
      render();
    });

    // Small help popup
    helpBtn.addEventListener('click', () => {
      alert('How to use:\n\n1) Paste HTML into the left editor (the code I sent you in previous chats).\n2) Click "Render" to see a live preview.\n3) Use "Download" to save a .html file you can host for free (GitHub Pages / Netlify / Vercel) or share.\n4) Use "Load file" to import a .html file from your computer.\n5) "Save locally" stores the current code in your browser so you can reload it later.\n\n⚠️ Preview runs sandboxed. If your HTML needs external resources (fonts, images), hosting may be required to fetch them.');
    });

    // Initial render
    render();

    // Allow paste from clipboard via Ctrl+V into the editor as usual (browser handles it).
    // Optional: If user opens this file from file:// some browsers restrict blob URLs or sandboxing; for best results host on a simple static host (free).
  </script>
</body>
</html>
