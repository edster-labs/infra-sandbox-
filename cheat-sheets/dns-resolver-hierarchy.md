# DNS Resolver Hierarchy

<section style="max-width: 720px !important; margin: 0 0 2rem 0; padding: 1.25rem 1.5rem; background: #181825; border-left: 4px solid #89b4fa; border-radius: 6px; font-family: system-ui, -apple-system, sans-serif;">
<p style="margin: 0; color: #cdd6f4; font-size: 1rem; line-height: 1.6;">
My visual sequence breakdown of a recursive DNS resolution flow—tracing how a client query traverses the local resolver, Root (<code>.</code>), TLD (<code>.com</code>), and Authoritative nameservers on a cold cache.
</p>
</section>

<style>
.mermaid-wrapper {
  position: relative !important;
  width: 96vw !important;
  max-width: none !important;
  left: 50% !important;
  transform: translateX(-50%) !important;
  margin-top: 16px !important;
  margin-bottom: 32px !important;
  padding: 28px 16px 20px 16px !important;
  background: #181825 !important;
  border: 1px solid #313244 !important;
  border-radius: 10px !important;
  overflow: auto !important;
  display: flex !important;
  justify-content: center !important;
  align-items: center !important;
  box-sizing: border-box !important;
}
.mermaid-wrapper:fullscreen {
  width: 100vw !important;
  height: 100vh !important;
  left: 0 !important;
  transform: none !important;
  margin: 0 !important;
  border: none !important;
  border-radius: 0 !important;
}
#mermaid-target {
  width: 100% !important;
  display: flex !important;
  justify-content: center !important;
}
#mermaid-target svg {
  max-width: 1200px !important;
  width: 100% !important;
  height: auto !important;
}
.mm-fs-btn {
  position: absolute !important;
  top: 12px !important;
  right: 12px !important;
  z-index: 20 !important;
  background: #313244 !important;
  color: #cdd6f4 !important;
  border: 1px solid #45475a !important;
  border-radius: 6px !important;
  padding: 6px 12px !important;
  font-size: 13px !important;
  font-family: system-ui, -apple-system, sans-serif !important;
  cursor: pointer !important;
  transition: background 0.15s ease, border-color 0.15s ease !important;
}
.mm-fs-btn:hover {
  background: #45475a !important;
  border-color: #89b4fa !important;
  color: #ffffff !important;
}
</style>

<div class="mermaid-wrapper" id="mermaid-container">
<button type="button" class="mm-fs-btn" id="mermaid-fs-toggle" onclick="toggleMermaidFullscreen()">⛶ Fullscreen</button>
<div id="mermaid-target"></div>
</div>

<script type="text/template" id="mermaid-source">
<script>
const s = document.createElement('script');
s.src = 'https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.min.js';
s.onload = async () => {
  mermaid.initialize({ startOnLoad: false, securityLevel: 'loose' });
  const source = document.getElementById('mermaid-source').textContent.trim();
  const { svg } = await mermaid.render('dns-sequence-svg', source);
  document.getElementById('mermaid-target').innerHTML = svg;
};
document.head.appendChild(s);

function toggleMermaidFullscreen() {
  const el = document.getElementById('mermaid-container');
  if (!document.fullscreenElement) {
    el.requestFullscreen().catch(() => {});
  } else {
    document.exitFullscreen();
  }
}
document.addEventListener('fullscreenchange', () => {
  const btn = document.getElementById('mermaid-fs-toggle');
  if (btn) {
    btn.textContent = document.fullscreenElement ? '✕ Exit Fullscreen' : '⛶ Fullscreen';
  }
});
</script>
