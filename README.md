<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Cristian — Escritos: Cuentos, Poesía y Más</title>
  <style>
    :root{--bg:#f8fafc;--card:#ffffff;--accent:#0ea5b6;--muted:#475569}
    body{font-family:Inter, system-ui, -apple-system, "Segoe UI", Roboto, Arial; background:var(--bg); color:var(--muted); margin:0}
    .wrap{max-width:1000px;margin:28px auto;padding:20px}
    header{display:flex;justify-content:space-between;align-items:center;gap:12px}
    h1{margin:0;font-size:1.6rem;color:#0f172a}
    nav{display:flex;gap:8px}
    a.btn{background:var(--accent);color:white;padding:8px 12px;border-radius:8px;text-decoration:none;font-weight:600}
    .grid{display:grid;grid-template-columns:2fr 1fr;gap:18px;margin-top:18px}
    .card{background:var(--card);border-radius:12px;padding:18px;box-shadow:0 6px 18px rgba(2,6,23,0.06);border:1px solid rgba(15,23,42,0.04)}
    .post{margin-bottom:14px}
    .post h3{margin:0 0 6px 0;color:#062b2f}
    .meta{font-size:0.85rem;color:#64748b}
    textarea,input[type=text]{width:100%;padding:10px;border-radius:8px;border:1px solid #e2e8f0}
    .controls{display:flex;gap:8px;flex-wrap:wrap}
    .small{font-size:0.9rem;color:#64748b}
    .support{display:flex;gap:8px;align-items:center}
    .like-btn{background:#f1f5f9;border-radius:8px;padding:8px;border:1px solid #e6eef6;cursor:pointer}
    .subscribe-list{max-height:160px;overflow:auto;margin-top:8px;border-top:1px dashed #e2e8f0;padding-top:8px}
    .comment{border-top:1px solid #f1f5f9;padding-top:8px;margin-top:8px}
    footer{margin-top:18px;color:#94a3b8;font-size:0.9rem}
    @media(max-width:880px){.grid{grid-template-columns:1fr}}
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div>
        <h1>Cristian — Escritos</h1>
        <div class="small">Publica cuentos, poemas y más. Administra suscripciones, likes y comentarios desde esta página.</div>
      </div>
      <nav>
        <a class="btn" href="#publicar">Publicar</a>
        <a class="btn" href="#suscribir">Suscribirse</a>
      </nav>
    </header>

    <div class="grid">
      <!-- MAIN -->
      <main>
        <section id="publicar" class="card">
          <h2>Crear y publicar (sin servidor)</h2>
          <p class="small">Escribe un título y tu texto. Usa \"Publicar\" para guardar la entrada en este navegador (localStorage). Para publicar en internet sube el archivo HTML a GitHub Pages o Netlify.</p>

          <div style="margin-top:12px">
            <input id="title" type="text" placeholder="Título del cuento o poema" />
            <textarea id="content" rows="8" placeholder="Escribe aquí tu cuento, poema o texto..." style="margin-top:10px"></textarea>
            <div class="controls" style="margin-top:10px">
              <button class="btn" id="publish">Publicar</button>
              <button class="btn" id="exportHTML">Exportar HTML</button>
              <button class="btn" id="clearAll">Eliminar todo (local)</button>
            </div>
            <div id="msg" class="small" style="margin-top:8px"></div>
          </div>
        </section>

        <section class="card" style="margin-top:12px">
          <h2>Entradas publicadas</h2>
          <div id="posts"></div>
        </section>
      </main>

      <!-- SIDEBAR -->
      <aside>
        <div class="card">
          <h3 id="suscribir">Suscríbete y apóyame</h3>
          <p class="small">Deja tu correo para recibir notificaciones de nuevos escritos. También puedes apoyar económicamente (tip).</p>

          <input id="email" type="text" placeholder="Tu correo electrónico" />
          <div class="controls" style="margin-top:8px">
            <button class="btn" id="subscribe">Suscribirme</button>
            <button class="btn" id="downloadSubs">Exportar suscriptores</button>
          </div>

          <div style="margin-top:12px" class="support">
            <div>
              <div class="small">Apóyame (tip):</div>
              <!-- Cambia '#' por tu enlace real de PayPal/Ko-fi/Patreon -->
              <a class="btn" id="supportBtn" href="#" target="_blank">Dar propina</a>
            </div>
          </div>

          <div class="subscribe-list card" id="subList" style="margin-top:12px"></div>
        </div>

        <div class="card" style="margin-top:12px">
          <h3>Comentarios y sugerencias</h3>
          <div class="small">Los visitantes pueden dejar comentarios en cada entrada. También puedes recibir sugerencias generales aquí.</div>
          <textarea id="suggestion" rows="4" placeholder="Escribe una sugerencia o mensaje..." style="margin-top:8px"></textarea>
          <div class="controls" style="margin-top:8px">
            <button class="btn" id="sendSuggestion">Enviar sugerencia</button>
            <button class="btn" id="exportSugg">Exportar sugerencias</button>
          </div>
          <div id="suggList" class="small" style="margin-top:8px"></div>
        </div>
      </aside>
    </div>

    <footer>
      <div class="card">
        <div class="small">Nota: esta página guarda todo localmente en tu navegador (localStorage). Para que suscripciones, pagos y comentarios sean persistentes y reales en la web necesitarás conectar servicios externos (te apoyo con eso si quieres).</div>
      </div>
    </footer>
  </div>

  <script>
    // -- almacenamiento local de posts
    function loadPosts(){ const raw = localStorage.getItem('cr_posts'); return raw? JSON.parse(raw): []; }
    function savePosts(posts){ localStorage.setItem('cr_posts', JSON.stringify(posts)); }

    function renderPosts(){
      const container = document.getElementById('posts'); container.innerHTML='';
      const posts = loadPosts();
      if(posts.length===0) container.innerHTML='<div class="small">Aún no hay entradas publicadas.</div>';
      posts.slice().reverse().forEach(p=>{
        const div = document.createElement('div'); div.className='post card';
        div.innerHTML = `<h3>${escapeHtml(p.title)}</h3>
          <div class="meta">Publicado: ${new Date(p.date).toLocaleString()}</div>
          <div style="margin-top:8px;white-space:pre-wrap">${escapeHtml(p.content)}</div>
          <div style="margin-top:10px;display:flex;gap:8px;align-items:center">
            <button class="like-btn" data-id="${p.id}" onclick="toggleLike('${p.id}', this)">❤ <span id="like-${p.id}">${p.likes||0}</span></button>
            <button class="btn" onclick="showCommentBox('${p.id}')">Comentar</button>
            <button class="btn" onclick="deletePost('${p.id}')">Eliminar</button>
          </div>
          <div id="comments-${p.id}" class="comment-list"></div>`;
        container.appendChild(div);
        renderComments(p.id);
      });
    }

    function escapeHtml(s){ return (s||'').toString().replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;'); }

    // publicar
    document.getElementById('publish').addEventListener('click', ()=>{
      const title = document.getElementById('title').value.trim();
      const content = document.getElementById('content').value.trim();
      const msg = document.getElementById('msg');
      if(!title || !content){ msg.textContent='Por favor completa título y contenido.'; return }
      const posts = loadPosts();
      const id = 'p_'+Date.now();
      posts.push({id, title, content, date: new Date(), likes:0, comments:[]});
      savePosts(posts);
      document.getElementById('title').value=''; document.getElementById('content').value='';
      msg.textContent='Publicado correctamente.'; renderPosts();
    });

    function deletePost(id){ if(!confirm('Eliminar entrada?')) return; let posts=loadPosts(); posts=posts.filter(p=>p.id!==id); savePosts(posts); renderPosts(); }

    // likes (aumenta contador local)
    function toggleLike(id){ const posts=loadPosts(); const p = posts.find(x=>x.id===id); if(!p) return; p.likes = (p.likes||0)+1; savePosts(posts); document.getElementById('like-'+id).textContent = p.likes; }

    // comentarios por post
    function showCommentBox(id){ const el = document.getElementById('comments-'+id); if(el.innerHTML.trim()!=='') return; el.innerHTML = `<div class="comment">
        <textarea id="c_${id}" rows="3" placeholder="Escribe un comentario..."></textarea>
        <div style="margin-top:6px" class="controls"><button class="btn" onclick="addComment('${id}')">Enviar comentario</button></div>
      </div>`; renderComments(id);
    }

    function addComment(id){ const val = document.getElementById('c_'+id).value.trim(); if(!val) return; const posts=loadPosts(); const p=posts.find(x=>x.id===id); p.comments = p.comments||[]; p.comments.push({id:'c_'+Date.now(), text:val, date:new Date()}); savePosts(posts); renderComments(id); }

    function renderComments(id){ const posts=loadPosts(); const p=posts.find(x=>x.id===id); const container=document.getElementById('comments-'+id); if(!p){ if(container) container.innerHTML=''; return };
      let html=''; if(p.comments && p.comments.length>0){ p.comments.slice().reverse().forEach(c=>{ html += `<div class="comment"><div class="small">${new Date(c.date).toLocaleString()}</div><div style="white-space:pre-wrap">${escapeHtml(c.text)}</div></div>` }); }
      if(container){ container.innerHTML = html + container.innerHTML.replace(/^[\\s\\S]*?/,''); }
    }

    // suscripciones
    function loadSubs(){ const raw = localStorage.getItem('cr_subs'); return raw? JSON.parse(raw): []; }
    function saveSubs(s){ localStorage.setItem('cr_subs', JSON.stringify(s)); }
    document.getElementById('subscribe').addEventListener('click', ()=>{
      const email = document.getElementById('email').value.trim(); if(!email){ alert('Ingresa un correo válido'); return }
      const subs=loadSubs(); if(subs.includes(email)){ alert('Ya estás suscrito'); return }
      subs.push(email); saveSubs(subs); renderSubs(); document.getElementById('email').value='';
    });
    function renderSubs(){ const list=document.getElementById('subList'); const subs=loadSubs(); list.innerHTML = subs.length? '<strong>Suscriptores:</strong><br>'+subs.join('<br>') : '<div class="small">No hay suscriptores aún.</div>' }
    document.getElementById('downloadSubs').addEventListener('click', ()=>{
      const subs = loadSubs(); if(subs.length===0){ alert('No hay suscriptores.'); return }
      const csv = 'email\\n'+subs.join('\\n'); const blob = new Blob([csv], {type:'text/csv'}); const url = URL.createObjectURL(blob); const a=document.createElement('a'); a.href=url; a.download='suscriptores.csv'; a.click(); URL.revokeObjectURL(url);
    });

    // sugerencias
    function loadSugg(){ const raw = localStorage.getItem('cr_sugg'); return raw? JSON.parse(raw): []; }
    function saveSugg(s){ localStorage.setItem('cr_sugg', JSON.stringify(s)); }
    document.getElementById('sendSuggestion').addEventListener('click', ()=>{
      const t = document.getElementById('suggestion').value.trim(); if(!t){ alert('Escribe una sugerencia.'); return }
      const s = loadSugg(); s.push({id:'s_'+Date.now(), text:t, date:new Date()}); saveSugg(s); document.getElementById('suggestion').value=''; renderSugg();
    });
    function renderSugg(){ const l = document.getElementById('suggList'); const s = loadSugg(); if(s.length===0) l.innerHTML='<div class="small">No hay sugerencias aún.</div>'; else l.innerHTML = s.slice().reverse().map(x=>`<div class="comment"><div class="small">${new Date(x.date).toLocaleString()}</div><div>${escapeHtml(x.text)}</div></div>`).join(''); }
    document.getElementById('exportSugg').addEventListener('click', ()=>{ const s = loadSugg(); if(s.length===0){ alert('No hay sugerencias.'); return } const csv = 'date,text\\n'+s.map(x=>`"${new Date(x.date).toISOString()}","${x.text.replace(/"/g,'""')}"`).join('\\n'); const blob=new Blob([csv],{type:'text/csv'}); const url=URL.createObjectURL(blob); const a=document.createElement('a'); a.href=url; a.download='sugerencias.csv'; a.click(); URL.revokeObjectURL(url); });

    // exportar archivo HTML (guarda copia actual)
    document.getElementById('exportHTML').addEventListener('click', ()=>{
      const html = '<!doctype html>\\n' + document.documentElement.outerHTML;
      const blob = new Blob([html], {type:'text/html'}); const url = URL.createObjectURL(blob); const a = document.createElement('a'); a.href = url; a.download = 'mis_escritos.html'; a.click(); URL.revokeObjectURL(url);
    });

    document.getElementById('clearAll').addEventListener('click', ()=>{ if(!confirm('Eliminar todas las entradas guardadas en este navegador?')) return; localStorage.removeItem('cr_posts'); renderPosts(); });

    // inicio
    renderPosts(); renderSubs(); renderSugg();
  </script>
</body>
</html>
