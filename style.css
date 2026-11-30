/* ==========================================================
   EDUCATV CAMPINAS - ESTILOS
   1. Variáveis e tema
   2. Base e utilitários
   3. Topo, menu e busca
   4. Telas
   5. Blocos da tela inicial
   6. Carrossel
   7. Calendário
   8. Wi-Fi e QR Codes
   9. Links em blocos
   10. Rodapé
   11. Histórico
   12. Slide com cartaz
   12b. Slide com arte inteira
   13. Natal (fundo, neve, luzinhas)
   14. Natal: camadas decorativas
   15. Galeria da Duda
   16. Slide com duas fotos (homenagem)
   17. Natal reforçado (neve acumulada, detalhes)
   ========================================================== */

/* ---------- 1. Variáveis e tema ---------- */
:root {
  --navy: #021a52; --navy-2: #04246e; --royal: #0a3fbd;
  --blue: #1a7cff; --cyan: #3fb6ff; --orange: #ffa726;
  --bg: #ffffff; --ice: #eef5ff; --surface: #ffffff;
  --text: #0b1f5c; --muted: #45577f; --line: #d3e2f8;
  --shadow: 0 10px 30px rgba(10, 63, 189, .13);
  --head: "Poppins", "Segoe UI", system-ui, sans-serif;
  --body: "Nunito", "Segoe UI", system-ui, -apple-system, sans-serif;
  box-sizing: border-box;
  padding-top: env(safe-area-inset-top, 0px);
  padding-bottom: env(safe-area-inset-bottom, 0px);
}
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) { --bg:#061640; --ice:#0a1f52; --surface:#0d2760; --text:#eaf1ff; --muted:#a9bde3; --line:#22417f; --shadow: 0 10px 30px rgba(0,0,0,.35); }
}
:root[data-theme="dark"] { --bg:#061640; --ice:#0a1f52; --surface:#0d2760; --text:#eaf1ff; --muted:#a9bde3; --line:#22417f; --shadow: 0 10px 30px rgba(0,0,0,.35); }

/* ---------- 2. Base e utilitários ---------- */
*, *::before, *::after { box-sizing: border-box; }
html { background: var(--navy); scroll-padding-top: calc(env(safe-area-inset-top, 0px) + 110px); }
body { margin: 0; background: var(--bg); color: var(--text); font-family: var(--body); font-size: 1.05rem; line-height: 1.6; }
img, svg { max-width: 100%; display: block; }
a { color: inherit; }
p { margin: 0; }
h1, h2, h3 { font-family: var(--head); margin: 0; line-height: 1.12; }
[hidden] { display: none !important; }
.wrap { width: min(1100px, 100% - 2.5rem); margin-inline: auto; }
:focus-visible { outline: 3px solid var(--orange); outline-offset: 3px; border-radius: 8px; }
.skip { position: absolute; left: -999px; top: 0; background: var(--orange); color: var(--navy); padding: .6rem 1rem; z-index: 60; font-weight: 700; }
.skip:focus { left: 1rem; top: .5rem; }
.sr { position: absolute; width: 1px; height: 1px; overflow: hidden; clip: rect(0 0 0 0); white-space: nowrap; }

/* ---------- 3. Topo, menu e busca ---------- */
.top { position: sticky; top: env(safe-area-inset-top, 0px); z-index: 40; background: var(--navy); box-shadow: 0 4px 18px rgba(0,10,50,.25); }
.top .wrap { display: flex; flex-wrap: wrap; align-items: center; gap: .4rem 1.2rem; min-height: 78px; }
.brand { display: flex; align-items: center; gap: .75rem; text-decoration: none; margin-right: auto; }
.brand .owl { height: 54px; width: auto; }
.brand .word { height: 40px; width: auto; }
.nav { display: flex; align-items: center; gap: .2rem; }
.nav a { color: #dbe8ff; text-decoration: none; font-weight: 700; font-size: .98rem; padding: .5rem .85rem; position: relative; white-space: nowrap; }
.nav a:hover { color: #fff; }
.nav a[aria-current="page"] { color: #fff; }
.nav a[aria-current="page"]::after { content: ""; position: absolute; left: .85rem; right: .85rem; bottom: -6px; height: 3px; border-radius: 3px; background: var(--cyan); }
.search { position: relative; width: min(250px, 100%); }
.search svg { position: absolute; left: .85rem; top: 50%; width: 18px; height: 18px; transform: translateY(-50%); color: #9cc0ff; pointer-events: none; }
.search input { width: 100%; font: inherit; font-size: .95rem; color: #fff; border-radius: 999px; border: 2px solid #2b5bb8; background: rgba(2,26,82,.6); padding: .5rem 1rem .5rem 2.5rem; }
.search input::placeholder { color: #9cc0ff; }
.search input:focus { outline: none; border-color: var(--cyan); box-shadow: 0 0 0 4px rgba(63,182,255,.25); }
@media (max-width: 900px) {
  .top .wrap { padding: .6rem 0 0; }
  .brand { margin-right: 0; }
  .search { flex: 1; min-width: 160px; }
  .nav { order: 3; flex-basis: 100%; overflow-x: auto; padding-bottom: .5rem; scrollbar-width: none; }
  .nav::-webkit-scrollbar { display: none; }
  .nav a { padding: .55rem .8rem; }
  .nav a[aria-current="page"]::after { bottom: 0; left: .8rem; right: .8rem; }
}
@media (max-width: 480px) { .brand .owl { height: 46px; } .brand .word { height: 32px; } }
@media (max-width: 480px) { .nav { justify-content: space-between; gap: 0; } .nav a { padding: .55rem .45rem; font-size: .9rem; } .nav a[aria-current="page"]::after { left: .45rem; right: .45rem; } }

/* ---------- 4. Telas ---------- */
.view { display: none; padding: clamp(1.4rem, 3.5vw, 2.4rem) 0 clamp(2.5rem, 6vw, 4rem); }
.view.on { display: block; }
body.buscando .view.lk-view { display: block; padding-bottom: 0; }
body.buscando #v-inicio, body.buscando #v-historico, body.buscando #v-galeria { display: none; }
body.buscando main { padding-bottom: clamp(2.5rem, 6vw, 4rem); }
.res { width: min(1100px, 100% - 2.5rem); margin: 1.2rem auto 0; color: var(--muted); font-weight: 700; }

/* ---------- 5. Blocos da tela inicial ---------- */
.block { margin-top: clamp(2.4rem, 6vw, 3.8rem); }
.block.first { margin-top: 0; }
.chip { display: inline-flex; align-items: center; gap: .45rem; font-family: var(--head); font-weight: 600; font-size: .72rem; letter-spacing: .06em; text-transform: uppercase; color: var(--blue); background: rgba(26,124,255,.12); padding: .28rem .75rem; border-radius: 999px; }
.chip::before { content: ""; width: 7px; height: 7px; border-radius: 50%; background: var(--blue); }
.h2 { font-size: clamp(1.6rem, 3.2vw, 2.2rem); font-weight: 700; margin-top: .7rem; color: var(--text); }
.h2 b { color: var(--blue); font-weight: 700; }
.sub { color: var(--muted); margin-top: .6rem; max-width: 58ch; }

/* ---------- 6. Carrossel ---------- */
.car { --slide-h: clamp(340px, 48vw, 540px); position: relative; border-radius: 28px; box-shadow: var(--shadow); color: #fff; background: var(--navy); }
.car-view { overflow: hidden; border-radius: 28px; }
.car-track { display: flex; transition: transform .55s ease; }
.slide { position: relative; flex: 0 0 100%; min-height: var(--slide-h); padding: clamp(1.8rem, 4vw, 3rem) clamp(3.4rem, 8vw, 6rem) clamp(3rem, 6vw, 3.6rem); display: flex; flex-direction: column; justify-content: center; align-items: flex-start; gap: .8rem; background-size: cover; background-position: center; }
.slide.g0 { background-image: radial-gradient(60% 90% at 85% 30%, rgba(63,182,255,.45), transparent 70%), linear-gradient(115deg, var(--navy), var(--navy-2) 50%, var(--royal)); }
.slide.g1 { background-image: radial-gradient(60% 90% at 15% 80%, rgba(63,182,255,.4), transparent 70%), linear-gradient(135deg, #0a3fbd, #021a52); }
.slide.g2 { background-image: radial-gradient(60% 90% at 80% 80%, rgba(255,167,38,.35), transparent 70%), linear-gradient(135deg, #3b2a8f, #021a52); }
.slide.tem-img::before { content: ""; position: absolute; inset: 0; background: linear-gradient(90deg, rgba(2,26,82,.92) 10%, rgba(2,26,82,.45) 70%, rgba(2,26,82,.25)); }
.slide > * { position: relative; z-index: 1; }
.slide-meta { display: flex; flex-wrap: wrap; align-items: center; gap: .6rem; }
.slide .tag { font-family: var(--head); font-weight: 600; font-size: .72rem; letter-spacing: .06em; text-transform: uppercase; background: rgba(255,255,255,.2); padding: .28rem .8rem; border-radius: 999px; }
.slide .data { font-size: .86rem; font-weight: 800; color: #cfe0ff; }
.slide .novo { font-family: var(--head); font-weight: 700; font-size: .68rem; letter-spacing: .06em; text-transform: uppercase; background: #ff4d4d; color: #fff; padding: .25rem .6rem; border-radius: 999px; }
.slide .slide-det { font-size: .92rem; font-weight: 700; color: #bcd5ff; padding-left: .8rem; border-left: 3px solid var(--cyan); }
.slide h2 { font-size: clamp(1.7rem, 4.2vw, 2.8rem); font-weight: 800; max-width: 22ch; text-shadow: 0 2px 12px rgba(0,0,0,.3); }
.slide p { max-width: 56ch; color: #e8f0ff; font-size: 1.06rem; display: -webkit-box; -webkit-line-clamp: 4; -webkit-box-orient: vertical; overflow: hidden; }
.slide .btn { position: static; margin-top: .4rem; display: inline-block; text-decoration: none; font-weight: 800; font-size: .95rem; padding: .6rem 1.4rem; border-radius: 999px; background: #fff; color: var(--navy); }
.slide .btn::after { content: ""; position: absolute; inset: 0; z-index: 1; }
.slide .btn:hover { background: #e6f1ff; }
.cat-podcast { background: var(--orange) !important; color: var(--navy) !important; }
.cat-meio-ambiente { background: #2fb36b !important; color: #fff !important; }
.cat-prefeitura { background: var(--blue) !important; color: #fff !important; }
.cat-educacao { background: #8e5bd6 !important; color: #fff !important; }
.cat-educatv { background: var(--cyan) !important; color: var(--navy) !important; }
.car-btn { position: absolute; top: 50%; transform: translateY(-50%); display: grid; place-items: center; width: 44px; height: 44px; border: 0; border-radius: 50%; background: rgba(2,26,82,.55); color: #fff; cursor: pointer; backdrop-filter: blur(4px); transition: background .15s; z-index: 2; }
.car-btn:hover { background: rgba(2,26,82,.85); }
.car-btn svg { width: 22px; height: 22px; }
.car-btn.prev { left: .8rem; } .car-btn.next { right: .8rem; }
.car-bar { position: absolute; left: 0; right: 0; bottom: .9rem; display: flex; align-items: center; justify-content: center; z-index: 2; pointer-events: none; }
.car-dots { display: flex; gap: .5rem; pointer-events: auto; }
.car-dots button { width: 10px; height: 10px; padding: 0; border: 0; border-radius: 999px; background: rgba(255,255,255,.45); cursor: pointer; transition: width .2s, background .2s; }
.car-dots button[aria-current="true"] { width: 28px; background: #fff; }
.car-pause { position: absolute; right: .9rem; bottom: 0; display: grid; place-items: center; width: 34px; height: 34px; border: 0; border-radius: 50%; background: rgba(2,26,82,.55); color: #fff; cursor: pointer; pointer-events: auto; }
.car-pause svg { width: 16px; height: 16px; }
.car.unico .car-btn, .car.unico .car-bar { display: none; }
@media (max-width: 560px) { .slide { padding: 1.6rem 1.4rem 3.6rem; } .car-btn { top: auto; bottom: .6rem; transform: none; width: 38px; height: 38px; } .car-btn.prev { left: .6rem; } .car-btn.next { right: .6rem; } .car-pause { display: none; } }
@media (prefers-reduced-motion: reduce) { .car-track { transition: none; } }

/* ---------- 7. Calendário ---------- */
.agenda { margin-top: 1.6rem; background: var(--surface); border: 1px solid var(--line); border-radius: 22px; box-shadow: var(--shadow); overflow: hidden; }
.agenda iframe { display: block; width: 100%; height: clamp(480px, 75vh, 700px); border: 0; background: #fff; }
.agenda-acoes { margin-top: 1rem; }
.agenda-vazia { display: grid; place-items: center; text-align: center; gap: .5rem; min-height: 260px; padding: 2rem 1.4rem; color: var(--muted); border: 2px dashed var(--line); border-radius: 22px; margin: .8rem; }
.agenda-vazia strong { color: var(--text); font-family: var(--head); font-size: 1.1rem; }
.agenda-vazia code { background: var(--ice); border: 1px solid var(--line); border-radius: 8px; padding: .1rem .5rem; font-size: .9rem; }

/* ---------- 8. Wi-Fi e QR Codes ---------- */
.wf-grid, .qr-grid { display: grid; gap: 1.3rem; margin-top: 1.6rem; }
.wf-grid { grid-template-columns: repeat(3, 1fr); }
.qr-grid { grid-template-columns: repeat(2, 1fr); max-width: 760px; }
.wf-card { background: var(--surface); border: 1px solid var(--line); border-radius: 20px; box-shadow: var(--shadow); padding: 1.3rem 1.4rem 1.4rem; display: flex; flex-direction: column; align-items: center; text-align: center; gap: .9rem; }
.wf-card h3 { font-size: 1.1rem; font-weight: 700; }
.wf-card h3 small { font-family: var(--body); font-weight: 700; font-size: .85rem; color: var(--muted); }
.wf-qr { width: 180px; height: 180px; background: #fff; padding: 8px; border-radius: 14px; border: 1px solid var(--line); }
.wf-pass { display: flex; flex-direction: column; align-items: center; gap: .15rem; }
.wf-pass span { font-size: .75rem; font-weight: 800; letter-spacing: .06em; text-transform: uppercase; color: var(--muted); }
.wf-pass code { font-family: ui-monospace, "SFMono-Regular", Consolas, monospace; font-size: 1.1rem; font-weight: 700; color: var(--text); background: var(--ice); border: 1px solid var(--line); border-radius: 10px; padding: .25rem .7rem; overflow-wrap: anywhere; }
.wf-copy { font: inherit; font-weight: 800; font-size: .92rem; cursor: pointer; border: 0; border-radius: 999px; padding: .6rem 1.4rem; background: var(--blue); color: #fff; transition: background .15s; }
.wf-copy:hover { background: #3a92ff; }
.wf-copy.ok { background: #1f9d55; }
.wf-status { min-height: 1.4em; margin-top: 1rem; text-align: center; font-weight: 700; color: var(--blue); }
.qr-note { color: var(--muted); font-size: .92rem; }
.lk-btn { display: inline-block; text-decoration: none; font-weight: 800; font-size: .92rem; padding: .6rem 1.4rem; border-radius: 999px; background: var(--blue); color: #fff; }
.lk-btn:hover { background: #3a92ff; }
@media (max-width: 860px) { .wf-grid, .qr-grid { grid-template-columns: 1fr; max-width: 360px; margin-inline: auto; } }

/* ---------- 9. Links em blocos ---------- */
.lk-view .wrap, #v-historico .wrap { width: min(1320px, 100% - 2rem); }
.lk-group { background: var(--surface); border: 1px solid var(--line); border-radius: 24px; box-shadow: var(--shadow); padding: clamp(1.2rem, 2.5vw, 2.2rem); width: 100%; max-width: none; margin-inline: auto; }
.lk-group h2 { font-size: clamp(1.4rem, 2.4vw, 1.9rem); font-weight: 700; display: flex; align-items: center; gap: 1rem; }
.lk-ico { flex: none; display: grid; place-items: center; width: clamp(44px, 5vw, 56px); height: clamp(44px, 5vw, 56px); border-radius: 16px; background: rgba(26,124,255,.12); color: var(--blue); }
.lk-ico svg { width: 55%; height: 55%; }
.lk-desc { color: var(--muted); font-size: clamp(1rem, 1.3vw, 1.12rem); margin: .8rem 0 0; }
.lk-list { list-style: none; margin: clamp(1.2rem, 2vw, 1.8rem) 0 0; padding: 0; display: grid; gap: clamp(.9rem, 1.6vw, 1.3rem); }
.lk-list li { display: flex; align-items: stretch; min-height: clamp(110px, 12vw, 150px); background: var(--bg); border: 2px solid var(--line); border-radius: 20px; overflow: hidden; transition: border-color .15s, box-shadow .15s, transform .15s; }
.lk-list li:hover { border-color: var(--blue); box-shadow: 0 10px 26px rgba(26,124,255,.2); transform: translateY(-2px); }
.lk-list li > a { flex: 1; min-width: 0; display: grid; grid-template-columns: clamp(230px, 30%, 380px) 1fr; text-decoration: none; }
.lk-side { display: flex; flex-direction: column; justify-content: center; align-items: flex-start; gap: .8rem; padding: clamp(1.1rem, 2vw, 1.7rem); background: var(--ice); border-right: 2px solid var(--line); }
.lk-tag { font-family: var(--head); font-weight: 700; font-size: clamp(.78rem, 1vw, .92rem); letter-spacing: .07em; text-transform: uppercase; color: #fff; background: var(--blue); padding: .45rem 1rem; border-radius: 10px; }
.lk-name { font-weight: 800; font-size: clamp(1.1rem, 1.7vw, 1.4rem); line-height: 1.25; color: var(--text); overflow-wrap: anywhere; }
.lk-text { display: flex; align-items: center; padding: clamp(1.1rem, 2vw, 1.8rem); color: var(--muted); font-size: clamp(1rem, 1.35vw, 1.18rem); line-height: 1.55; }
.lk-list li > a:hover .lk-name { color: var(--blue); }
.lk-copy { flex: none; align-self: center; display: grid; place-items: center; width: 52px; height: 52px; margin: 0 clamp(.6rem, 1.5vw, 1.2rem); border: 0; border-radius: 50%; background: none; color: var(--muted); cursor: pointer; transition: background .15s, color .15s; }
.lk-copy svg { width: 24px; height: 24px; }
.lk-copy:hover { background: rgba(26,124,255,.12); color: var(--blue); }
.lk-copy.ok { background: #1f9d55; color: #fff; }
.lk-empty { display: none; width: min(1100px, 100% - 2.5rem); margin: 0 auto; text-align: center; color: var(--muted); padding: 2rem 0; font-weight: 700; }
.lk-empty.show { display: block; }
body.buscando .lk-view .lk-group { margin-bottom: 1.3rem; }
@media (max-width: 900px) { .lk-list li > a { grid-template-columns: 210px 1fr; } }
@media (max-width: 640px) {
  .lk-view .wrap, #v-historico .wrap { width: calc(100% - 1.2rem); }
  .lk-group { padding: 1rem .9rem 1.1rem; border-radius: 20px; }
  .lk-list li { min-height: 0; }
  .lk-list li > a { grid-template-columns: 1fr; }
  .lk-side { flex-direction: row; align-items: center; flex-wrap: wrap; border-right: 0; border-bottom: 2px solid var(--line); padding: .9rem 1rem; gap: .6rem .8rem; }
  .lk-text { padding: .9rem 1rem 1.1rem; }
  .lk-copy { width: 48px; height: 48px; margin: 0 .4rem; }
}

/* ---------- 10. Rodapé ---------- */
footer { background: var(--navy); color: #c9dbfb; padding: 1.8rem 0 2rem; border-top: 1px solid rgba(255,255,255,.1); }
footer .wrap { display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 1.2rem 2.5rem; }
footer .brand { margin-right: 0; }
footer .brand .owl { height: 44px; } footer .brand .word { height: 32px; }
footer p { font-size: .9rem; }

/* ---------- 11. Histórico ---------- */
.h-filtros { display: flex; flex-wrap: wrap; gap: .8rem; margin-top: 1.4rem; }
.h-filtros input, .h-filtros select { font: inherit; font-size: .97rem; color: var(--text); background: var(--surface); border: 2px solid var(--line); border-radius: 999px; padding: .55rem 1.1rem; }
.h-filtros input { flex: 1; min-width: 220px; }
.h-filtros :focus { outline: none; border-color: var(--blue); box-shadow: 0 0 0 4px rgba(26,124,255,.18); }
.h-cont { margin-top: 1rem; color: var(--muted); font-weight: 700; }
.h-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(min(340px, 100%), 1fr)); gap: clamp(1rem, 2vw, 1.6rem); margin-top: 1rem; }
.h-card { display: flex; flex-direction: column; background: var(--surface); border: 1px solid var(--line); border-radius: 18px; box-shadow: var(--shadow); overflow: hidden; text-decoration: none; color: inherit; transition: border-color .15s, transform .15s; }
a.h-card:hover { border-color: var(--blue); transform: translateY(-2px); }
.h-img { aspect-ratio: 16 / 9; background: linear-gradient(135deg, var(--navy-2), var(--royal)); overflow: hidden; }
.h-img img { width: 100%; height: 100%; object-fit: cover; }
.h-body { display: flex; flex-direction: column; gap: .6rem; padding: 1.2rem 1.3rem 1.4rem; flex: 1; }
.h-meta { display: flex; flex-wrap: wrap; align-items: center; gap: .5rem; font-size: .8rem; font-weight: 800; color: var(--muted); }
.h-tag { font-family: var(--head); font-weight: 600; font-size: .68rem; letter-spacing: .06em; text-transform: uppercase; color: var(--blue); background: rgba(26,124,255,.12); padding: .22rem .65rem; border-radius: 999px; }
.h-card h3 { font-size: clamp(1.15rem, 1.6vw, 1.35rem); font-weight: 700; }
.h-card p { color: var(--muted); font-size: clamp(.98rem, 1.2vw, 1.08rem); line-height: 1.5; }
.h-go { margin-top: auto; padding-top: .3rem; font-weight: 800; color: var(--blue); font-size: .92rem; }
.h-det { font-size: .86rem !important; font-weight: 700; color: var(--blue) !important; }

/* ---------- 12. Slide com cartaz ---------- */
.slide.com-poster { flex-direction: row; align-items: center; justify-content: space-between; gap: clamp(1rem, 4vw, 3rem); padding-top: 1.2rem; padding-bottom: 2.8rem; }
.slide .slide-txt { position: static; display: flex; flex-direction: column; align-items: flex-start; gap: .9rem; flex: 1 1 0; min-width: 0; }
.slide.com-poster .slide-meta { display: none; }
.slide.com-poster h2 { font-size: clamp(1.5rem, 3.4vw, 2.5rem); max-width: 18ch; }
.slide .slide-poster { flex: none; height: calc(var(--slide-h) - 4rem); width: auto; aspect-ratio: 2 / 3; object-fit: contain; border-radius: 14px; border: 2px solid rgba(255,255,255,.35); box-shadow: 0 12px 30px rgba(0,0,0,.4); pointer-events: none; }
@media (max-width: 760px) {
  .slide.com-poster { flex-direction: column; align-items: center; justify-content: center; text-align: center; gap: 1rem; padding: 1.2rem 1.2rem 3.8rem; }
  .slide .slide-poster { order: -1; height: min(80vw, 340px); }
  .slide .slide-txt { flex: none; align-items: center; }
}

/* ---------- 12b. Slide com arte inteira ---------- */
.slide.com-arte { padding: .8rem .8rem 2.9rem; gap: 0; justify-content: center; align-items: center; overflow: hidden; background: var(--navy); }
.slide .arte-bg { position: absolute; z-index: 0; top: -40px; left: -40px; width: calc(100% + 80px); height: calc(100% + 80px); max-width: none; object-fit: cover; filter: blur(26px) brightness(.62) saturate(1.2); }
.slide .arte-img { position: relative; z-index: 1; width: 100%; height: calc(var(--slide-h) - 3.7rem); object-fit: contain; }
.slide .arte-link { position: absolute; inset: 0; z-index: 2; cursor: zoom-in; }
@media (max-width: 760px) {
  .slide.com-arte { min-height: 0; padding: .6rem .6rem 3rem; }
  .slide .arte-img { height: auto; aspect-ratio: auto 1 / 1; border-radius: 16px; }
  .slide .arte-bg { filter: blur(18px) brightness(.62) saturate(1.2); }
}

/* ---------- 13. Natal ---------- */
body.natal {
  background:
    radial-gradient(1000px 560px at 8% -6%, rgba(255,60,70,.26), transparent 62%),
    radial-gradient(900px 560px at 96% 4%, rgba(190,25,55,.26), transparent 62%),
    radial-gradient(1000px 600px at 100% 100%, rgba(235,35,60,.24), transparent 62%),
    radial-gradient(900px 560px at 0% 100%, rgba(160,20,45,.22), transparent 62%),
    linear-gradient(180deg, #0a1440 0%, #07102f 55%, #050a22 100%);
  background-attachment: fixed;
}
body.natal::before { content: ""; position: fixed; inset: 0; z-index: 0; pointer-events: none; opacity: .55; background-image: radial-gradient(1.6px 1.6px at 40px 60px, #fff, transparent), radial-gradient(1.2px 1.2px at 130px 140px, #cfe6ff, transparent), radial-gradient(1.8px 1.8px at 220px 40px, #fff, transparent), radial-gradient(1.2px 1.2px at 300px 190px, #ffe9a8, transparent), radial-gradient(1.4px 1.4px at 90px 250px, #fff, transparent); background-size: 340px 300px; animation: estrelas 5s ease-in-out infinite alternate; }
@keyframes estrelas { from { opacity: .25; } to { opacity: .7; } }
.neve-canvas { position: fixed; inset: 0; width: 100%; height: 100%; z-index: 30; pointer-events: none; }
body.natal main { position: relative; }
body.natal footer { position: relative; z-index: 1; }
body.natal .view { padding-top: clamp(2.4rem, 4vw, 3rem); }
.luzes { position: absolute; left: 0; right: 0; top: 0; height: 30px; z-index: 2; pointer-events: none; overflow: hidden; }
.luzes::before { content: ""; position: absolute; left: 0; right: 0; top: 2px; height: 2px; background: rgba(255,255,255,.16); }
.luzes i { position: absolute; width: 9px; height: 13px; margin-left: -4px; border-radius: 50% 50% 50% 50% / 40% 40% 60% 60%; background: var(--c); box-shadow: 0 0 10px 2px var(--c); animation: luz 1.8s ease-in-out infinite; }
@keyframes luz { 0%, 100% { opacity: 1; } 50% { opacity: .35; } }
@media (prefers-reduced-motion: reduce) { .luzes i, body.natal::before { animation: none; } }

/* ---------- 14. Natal: camadas decorativas ---------- */
.natal-fundo { position: fixed; inset: 0; z-index: 0; overflow: hidden; pointer-events: none; }
.nf-glow { position: absolute; border-radius: 50%; will-change: transform; filter: blur(8px); }
.nf-glow.g1 { width: 70vmax; height: 70vmax; left: -26vmax; top: -24vmax; background: radial-gradient(circle, rgba(255,50,60,.32), transparent 64%); animation: nfDeriva1 24s ease-in-out infinite alternate; }
.nf-glow.g2 { width: 64vmax; height: 64vmax; right: -24vmax; bottom: -26vmax; background: radial-gradient(circle, rgba(230,30,60,.30), transparent 64%); animation: nfDeriva2 30s ease-in-out infinite alternate; }
.nf-glow.g3 { width: 40vmax; height: 40vmax; left: 40%; top: 26%; background: radial-gradient(circle, rgba(255,190,70,.12), transparent 66%); animation: nfDeriva1 36s ease-in-out infinite alternate-reverse; }
.nf-glow.g4 { width: 52vmax; height: 52vmax; right: -14vmax; top: -16vmax; background: radial-gradient(circle, rgba(170,20,50,.30), transparent 66%); animation: nfDeriva2 34s ease-in-out infinite alternate; }
@keyframes nfDeriva1 { from { transform: translate3d(0, 0, 0) scale(1); } to { transform: translate3d(8vw, 7vh, 0) scale(1.14); } }
@keyframes nfDeriva2 { from { transform: translate3d(0, 0, 0) scale(1.08); } to { transform: translate3d(-9vw, -6vh, 0) scale(.95); } }
.nf-bokeh { position: absolute; bottom: -18vh; border-radius: 50%; background: radial-gradient(circle, var(--c) 0%, transparent 70%); filter: blur(9px); opacity: 0; animation: nfSobe linear infinite; will-change: transform, opacity; }
@keyframes nfSobe {
  0%   { transform: translate3d(0, 0, 0) scale(.85); opacity: 0; }
  12%  { opacity: .34; }
  80%  { opacity: .22; }
  100% { transform: translate3d(var(--dx, 30px), -125vh, 0) scale(1.15); opacity: 0; }
}
.nf-brilho { position: absolute; border-radius: 50%; background: var(--c, #fff); box-shadow: 0 0 8px 2px var(--c, #fff); opacity: .15; animation: nfPisca 3.2s ease-in-out infinite; }
@keyframes nfPisca { 0%, 100% { opacity: .12; transform: scale(.8); } 50% { opacity: .8; transform: scale(1.25); } }
.nf-arvore { position: absolute; left: -1vw; bottom: 0; width: clamp(190px, 26vw, 420px); opacity: .22; filter: blur(1.4px) saturate(.9); -webkit-mask-image: linear-gradient(to right, #000 52%, transparent 100%); mask-image: linear-gradient(to right, #000 52%, transparent 100%); }
.nf-arvore svg { width: 100%; height: auto; }
.nf-bola { animation: nfPisca 2.6s ease-in-out infinite; transform-box: fill-box; transform-origin: center; }
.nf-estrela { animation: nfPulsa 3.4s ease-in-out infinite; transform-box: fill-box; transform-origin: center; }
@keyframes nfPulsa { 0%, 100% { transform: scale(1); filter: drop-shadow(0 0 4px #ffd54a); } 50% { transform: scale(1.18); filter: drop-shadow(0 0 12px #ffd54a); } }
.nf-coruja { position: absolute; right: -2vw; bottom: -1vh; width: clamp(200px, 29vw, 440px); height: auto; opacity: .16; filter: blur(1.2px); -webkit-mask-image: radial-gradient(closest-side, #000 52%, transparent 100%); mask-image: radial-gradient(closest-side, #000 52%, transparent 100%); animation: nfFlutua 8s ease-in-out infinite alternate; }
@keyframes nfFlutua { from { transform: translateY(0) rotate(-1.5deg); } to { transform: translateY(-14px) rotate(1.5deg); } }
.nf-veu { position: absolute; inset: 0; background: radial-gradient(ellipse 80% 70% at 50% 46%, rgba(3,11,36,.58) 0%, rgba(3,11,36,.30) 55%, transparent 100%); }
@media (max-width: 640px) {
  .nf-arvore { width: 44vw; opacity: .16; left: -5vw; }
  .nf-coruja { width: 54vw; opacity: .12; right: -9vw; }
  .nf-glow.g1 { width: 100vmax; height: 100vmax; }
  .nf-glow.g2 { width: 90vmax; height: 90vmax; }
  .nf-glow.g4 { width: 80vmax; height: 80vmax; }
  .nf-veu { background: radial-gradient(ellipse 110% 80% at 50% 46%, rgba(3,11,36,.62) 0%, rgba(3,11,36,.34) 60%, transparent 100%); }
}
@media (prefers-reduced-motion: reduce) {
  .nf-glow, .nf-brilho, .nf-bola, .nf-estrela, .nf-coruja { animation: none; }
  .nf-bokeh { animation: none; opacity: .16; bottom: auto; }
}

/* ---------- 15. Galeria da Duda ---------- */
.gal-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(min(260px, 100%), 1fr));
  gap: clamp(1rem, 2vw, 1.6rem);
  margin-top: 1.8rem;
}
.gal-item {
  margin: 0;
  background: var(--surface);
  border: 2px solid var(--line);
  border-radius: 20px;
  overflow: hidden;
  box-shadow: var(--shadow);
  transition: border-color .15s, transform .15s;
  display: flex;
  flex-direction: column;
}
.gal-item:hover {
  border-color: var(--blue);
  transform: translateY(-3px);
}
.gal-item img {
  width: 100%;
  aspect-ratio: 4 / 3;
  object-fit: cover;
  display: block;
  cursor: zoom-in;
  transition: opacity .15s;
  background: var(--ice);
}
.gal-item img:hover { opacity: .88; }
.gal-item figcaption {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: .8rem;
  padding: .9rem 1.1rem 1rem;
}
.gal-nome {
  font-family: var(--head);
  font-weight: 700;
  font-size: .95rem;
  color: var(--text);
}
.gal-baixar,
.gal-lightbox-baixar {
  display: inline-flex;
  align-items: center;
  gap: .45rem;
  text-decoration: none;
  font-weight: 800;
  font-size: .85rem;
  padding: .45rem 1rem;
  border-radius: 999px;
  background: var(--blue);
  color: #fff;
  transition: background .15s;
  white-space: nowrap;
}
.gal-baixar:hover,
.gal-lightbox-baixar:hover { background: #3a92ff; }
.gal-baixar svg { width: 16px; height: 16px; }
.gal-lightbox {
  position: fixed;
  inset: 0;
  z-index: 100;
  background: rgba(2, 16, 52, .94);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 1.4rem;
  padding: 2rem 1rem;
  backdrop-filter: blur(4px);
}
.gal-lightbox[hidden] { display: none !important; }
.gal-lightbox-img {
  max-width: min(92vw, 1100px);
  max-height: 78vh;
  width: auto;
  height: auto;
  object-fit: contain;
  border-radius: 14px;
  box-shadow: 0 20px 60px rgba(0,0,0,.6);
}
.gal-lightbox-baixar {
  font-size: .95rem;
  padding: .7rem 1.6rem;
}
.gal-lightbox-baixar svg { width: 18px; height: 18px; }
.gal-fechar {
  position: absolute;
  top: 1rem;
  right: 1.2rem;
  width: 48px;
  height: 48px;
  border: 0;
  border-radius: 50%;
  background: rgba(255,255,255,.12);
  color: #fff;
  font-size: 2rem;
  line-height: 1;
  cursor: pointer;
  display: grid;
  place-items: center;
  transition: background .15s;
}
.gal-fechar:hover { background: rgba(255,255,255,.25); }
@media (max-width: 560px) {
  .gal-lightbox-img { max-height: 70vh; }
  .gal-fechar { top: .6rem; right: .6rem; width: 42px; height: 42px; font-size: 1.7rem; }
}

/* ---------- 16. Slide com duas fotos (homenagem) ---------- */
.slide.com-fotos { flex-direction: row; align-items: center; justify-content: space-between; gap: clamp(1rem, 3vw, 2.4rem); padding-top: 1.2rem; padding-bottom: 3rem; }
.slide.com-fotos .slide-txt { flex: 1 1 0; }
.slide.com-fotos h2 { font-size: clamp(1.4rem, 3vw, 2.3rem); max-width: 20ch; }
.slide.com-fotos p { -webkit-line-clamp: 7; max-width: 50ch; font-size: 1rem; }
.fotos-par { flex: none; display: flex; gap: .8rem; align-items: center; position: relative; z-index: 1; }
.fotos-par img { height: calc(var(--slide-h) - 5rem); width: auto; aspect-ratio: 3 / 4; object-fit: cover; border-radius: 16px; border: 3px solid #fff; box-shadow: 0 12px 30px rgba(0,0,0,.45); }
.fotos-par .foto-1 { transform: rotate(-2.5deg); }
.fotos-par .foto-2 { transform: rotate(2deg) translateY(10px); }
@media (max-width: 760px) {
  .slide.com-fotos { flex-direction: column; text-align: center; padding: 1.2rem 1rem 3.8rem; }
  .slide.com-fotos .slide-txt { align-items: center; }
  .fotos-par { order: -1; }
  .fotos-par img { height: min(46vw, 230px); }
}

/* ---------- 17. Natal reforçado ---------- */
.neve-chao { position: fixed; left: 0; right: 0; bottom: 0; height: 34px; z-index: 31; pointer-events: none;
  background:
    radial-gradient(64px 26px at 64px 100%, #fff 96%, transparent 100%) 0 100% / 128px 34px repeat-x,
    radial-gradient(44px 18px at 20px 100%, #e8f1ff 96%, transparent 100%) 0 100% / 88px 34px repeat-x;
  filter: drop-shadow(0 -2px 6px rgba(160,200,255,.45)); }
body.natal .car, body.natal .wf-card, body.natal .lk-group, body.natal .agenda { position: relative; }
body.natal .car::before, body.natal .wf-card::before, body.natal .lk-group::before {
  content: ""; position: absolute; left: 22px; right: 22px; top: -8px; height: 15px; z-index: 3; pointer-events: none;
  background: radial-gradient(circle 9px at 13px 9px, #fff 98%, transparent) 0 0 / 26px 15px repeat-x,
              linear-gradient(#fff, #fff) 0 6px / 100% 9px no-repeat;
  border-radius: 10px; filter: drop-shadow(0 2px 3px rgba(0,20,80,.35)); }
body.natal .car::before { left: 34px; right: 34px; }
body.natal .top { border-bottom: 3px solid #d62839; }
body.natal .chip { color: #fff; background: rgba(214,40,57,.55); }
body.natal .chip::before { background: #ffd54a; }
body.natal .h2 b { color: #ff8a8a; }
body.natal .nav a[aria-current="page"]::after { background: #ff4d4d; }
body.natal .luzes i { width: 11px; height: 16px; box-shadow: 0 0 14px 4px var(--c); }
