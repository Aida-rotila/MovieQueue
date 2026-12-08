<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="utf-8">
<title>MovieQueue – antrean film pribadimu</title>
<meta name="claude:search" content="MovieQueue adalah aplikasi web untuk mengelola daftar film: tambah film dengan rating, tulis review, buat rekomendasi antar film, dan atur antrean tonton nanti serta riwayat per pengguna. Tampilan gelap bergaya bioskop dengan poster berwarna. Mirip aplikasi watchlist seperti Letterboxd.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@500;700;800&family=DM+Sans:wght@400;500;700&display=swap">
<style>
:root{--bg:#12111f;--surf:#1c1a30;--surf2:#25223f;--line:#38335a;--tx:#efeaff;--mut:#a69fca;--acc:#ff5c8a;--acc-tx:#1a0a12;--gold:#ffd166;
--d:'Bricolage Grotesque','Segoe UI',system-ui,sans-serif;--b:'DM Sans','Segoe UI',system-ui,sans-serif;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);color-scheme:dark}
@media (prefers-color-scheme:light){:root:not([data-theme="dark"]){--bg:#f5f2fb;--surf:#fff;--surf2:#ece7f8;--line:#d9d1ee;--tx:#1d1a33;--mut:#625b84;--acc:#d6246a;--acc-tx:#fff;--gold:#b87900;color-scheme:light}}
:root[data-theme="light"]{--bg:#f5f2fb;--surf:#fff;--surf2:#ece7f8;--line:#d9d1ee;--tx:#1d1a33;--mut:#625b84;--acc:#d6246a;--acc-tx:#fff;--gold:#b87900;color-scheme:light}
:root[data-theme="dark"]{color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--tx);font:16px/1.55 var(--b)}
button,input,select,textarea{font:inherit;color:inherit}
:focus-visible{outline:2px solid var(--acc);outline-offset:2px}
.wrap{max-width:1080px;margin:0 auto;padding:0 20px}
header.top{display:flex;gap:12px;align-items:center;justify-content:space-between;padding:18px 0;flex-wrap:wrap}
.logo{font:800 1.25rem var(--d);letter-spacing:-.02em}
.logo i{font-style:normal;color:var(--acc)}
.who{display:flex;align-items:center;gap:6px;background:var(--surf);border:1px solid var(--line);border-radius:99px;padding:4px}
.who span{padding:0 10px;font-weight:500;min-width:70px;text-align:center}
.ic{border:0;background:var(--surf2);width:32px;height:32px;border-radius:50%;cursor:pointer}
.ic:hover{background:var(--acc);color:var(--acc-tx)}
.hero{padding:34px 0 26px}
h1{font:800 clamp(2.4rem,7vw,4.6rem)/.98 var(--d);letter-spacing:-.035em;margin:0 0 14px;max-width:13ch}
.hero p{color:var(--mut);max-width:48ch;margin:0 0 18px}
.stats{display:flex;gap:22px;flex-wrap:wrap;font-weight:500}
.stats b{font:800 1.5rem var(--d);color:var(--gold);margin-right:6px}
.strip{height:22px;margin:6px 0 0;background:radial-gradient(circle,var(--bg) 0 4px,transparent 5px) 0 50%/26px 22px repeat-x,var(--surf2);border-radius:6px 6px 0 0}
.strip.b{border-radius:0 0 6px 6px;margin:0}
nav.tabs{display:flex;gap:6px;margin:0 0 18px;flex-wrap:wrap}
.tab{border:1px solid var(--line);background:transparent;border-radius:99px;padding:7px 16px;cursor:pointer;font-weight:500}
.tab[aria-current="true"]{background:var(--tx);color:var(--bg);border-color:var(--tx)}
.bar{display:flex;gap:10px;flex-wrap:wrap;margin-bottom:16px}
input,select,textarea{background:var(--surf);border:1px solid var(--line);border-radius:10px;padding:9px 12px;width:100%}
.bar input{flex:1;min-width:180px;width:auto}.bar select{width:auto}
.btn{border:0;background:var(--acc);color:var(--acc-tx);font-weight:700;border-radius:10px;padding:9px 16px;cursor:pointer;white-space:nowrap}
.btn.g{background:var(--surf2);color:var(--tx)}
.btn.s{padding:5px 10px;font-size:.85rem}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(168px,1fr));gap:16px;background:var(--surf);padding:18px;border-radius:0 0 6px 6px}
.card{display:flex;flex-direction:column;gap:8px}
.poster{aspect-ratio:2/3;border-radius:10px;border:0;cursor:pointer;position:relative;display:flex;align-items:flex-end;padding:12px;text-align:left;color:#fff;overflow:hidden}
.poster b{font:800 1.5rem/1 var(--d);letter-spacing:-.02em;text-shadow:0 2px 12px rgba(0,0,0,.4);word-break:break-word}
.poster:hover{transform:translateY(-3px)}
.poster{transition:transform .15s}
.rate{position:absolute;top:10px;right:10px;background:rgba(10,8,25,.72);color:var(--gold);font-weight:700;font-size:.82rem;padding:2px 8px;border-radius:99px}
.meta{font-size:.85rem;color:var(--mut)}
.card .row{display:flex;gap:6px}
.card .row .btn{flex:1}
.panel{background:var(--surf);border:1px solid var(--line);border-radius:14px;padding:18px;margin-bottom:16px}
h2{font:700 1.3rem var(--d);margin:0 0 10px;letter-spacing:-.01em}
h3{font:700 1rem var(--d);margin:16px 0 8px}
.two{display:grid;grid-template-columns:1fr 1fr;gap:16px}
@media(max-width:720px){.two{grid-template-columns:1fr}}
ul.l{list-style:none;margin:0;padding:0;display:grid;gap:6px}
ul.l li{display:flex;justify-content:space-between;gap:10px;align-items:center;background:var(--surf2);border-radius:10px;padding:8px 12px}
.empty{color:var(--mut);padding:10px 0}
.chips{display:flex;gap:6px;flex-wrap:wrap}
.chip{border:1px solid var(--line);background:var(--surf2);border-radius:99px;padding:3px 12px;cursor:pointer;font-size:.9rem}
.chip:hover{border-color:var(--acc)}
.inline{display:flex;gap:8px;margin-top:10px}
.rev{border-left:3px solid var(--acc);padding:2px 12px;margin:8px 0}
.rev small{color:var(--mut)}
.ov{position:fixed;inset:0;background:rgba(5,4,15,.7);display:flex;align-items:flex-start;justify-content:center;padding:calc(20px + env(safe-area-inset-top,0px)) 14px 20px;overflow:auto;z-index:20}
.ov[hidden]{display:none}
.modal{background:var(--surf);border:1px solid var(--line);border-radius:16px;padding:22px;width:100%;max-width:560px;position:relative}
.x{position:absolute;top:12px;right:12px}
.mh{display:flex;gap:16px;margin-bottom:6px;padding-right:34px}
.mh .poster{width:110px;flex:none;cursor:default;padding:8px}.mh .poster b{font-size:1.1rem}
.mh .poster:hover{transform:none}
label{display:block;font-weight:500;margin:10px 0 4px}
.toast{position:fixed;left:50%;bottom:calc(20px + env(safe-area-inset-bottom,0px));transform:translateX(-50%);background:var(--tx);color:var(--bg);padding:9px 18px;border-radius:99px;font-weight:500;opacity:0;pointer-events:none;transition:opacity .2s;z-index:30}
.toast.on{opacity:1}
footer{color:var(--mut);font-size:.88rem;padding:30px 0 40px;display:flex;gap:14px;justify-content:space-between;flex-wrap:wrap}
footer button{background:none;border:0;color:var(--mut);text-decoration:underline;cursor:pointer;padding:0}
.ds{font-size:.82rem;color:var(--mut);margin:0 0 12px}
@media(prefers-reduced-motion:reduce){*{transition:none!important}}
</style>
</head>
<body>
<div class="wrap">
<header class="top">
  <div class="logo">Movie<i>Queue</i></div>
  <div class="who" role="group" aria-label="Pengguna aktif"><button class="ic" data-act="prevu" aria-label="Pengguna sebelumnya">‹</button><span id="who"></span><button class="ic" data-act="nextu" aria-label="Pengguna berikutnya">›</button></div>
</header>
<section class="hero">
  <h1>Film apa yang kamu tonton malam ini?</h1>
  <p>Simpan film favorit, tulis review, dan susun antrean tontonan untuk setiap pengguna. Semua data tersimpan di browsermu.</p>
  <div class="stats" id="stats"></div>
</section>
<nav class="tabs" aria-label="Menu utama">
  <button class="tab" data-act="tab" data-t="film">Film</button>
  <button class="tab" data-act="tab" data-t="queue">Antrean saya</button>
  <button class="tab" data-act="tab" data-t="user">Pengguna</button>
  <button class="tab" data-act="tab" data-t="genre">Genre</button>
</nav>
<main id="app"></main>
<footer><span>Dibuat dari proyek C++ struktur data: BST, circular doubly linked list, hash table, graph, queue, stack.</span><button data-act="reset">Kembalikan data contoh</button></footer>
</div>
<div class="ov" id="ov" hidden><div class="modal" id="modal" role="dialog" aria-modal="true"></div></div>
<div class="toast" id="toast" role="status" aria-live="polite"></div>

<script>
const KEY='movieq.v1';
const seed=()=>({
 films:[{t:'Interstellar',r:8.7,g:'Sci-Fi'},{t:'Spirited Away',r:8.6,g:'Fantasi'},{t:'Parasite',r:8.5,g:'Thriller'},{t:'Your Name',r:8.4,g:'Romantis'},{t:'Laskar Pelangi',r:7.8,g:'Drama'},{t:'The Raid',r:7.6,g:'Aksi'}],
 genres:['Aksi','Drama','Fantasi','Romantis','Sci-Fi','Thriller'],
 users:[{n:'Aida',later:['Parasite'],hist:['Laskar Pelangi']},{n:'Anros',later:[],hist:[]}],
 reviews:{'Parasite':[{u:'Aida',x:'Ceritanya rapi dan twist-nya terasa masuk akal.'}]},
 recs:{'Parasite':['The Raid'],'Interstellar':['Your Name']},active:0});
let S;
try{S=JSON.parse(localStorage.getItem(KEY))}catch(e){S=null}
if(!S||!S.films)S=seed();
const save=()=>{try{localStorage.setItem(KEY,JSON.stringify(S))}catch(e){}};
const ui={tab:'film',q:'',g:'',modal:null};
const $=s=>document.querySelector(s);
const e=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));

/* ---- struktur data ---- */
class BST{constructor(){this.root=null}
 cmp(a,b){return a.localeCompare(b,undefined,{sensitivity:'base'})}
 ins(k,v){const n={k,v,l:null,r:null};if(!this.root){this.root=n;return}let c=this.root;for(;;){const d=this.cmp(k,c.k);if(!d){c.v=v;return}const s=d<0?'l':'r';if(!c[s]){c[s]=n;return}c=c[s]}}
 find(k){let c=this.root;while(c){const d=this.cmp(k,c.k);if(!d)return c.v;c=d<0?c.l:c.r}return null}
 walk(n=this.root,o=[]){if(n){this.walk(n.l,o);o.push(n.v);this.walk(n.r,o)}return o}}
function ring(us){const ns=us.map(u=>({u}));ns.forEach((n,i)=>{n.next=ns[(i+1)%ns.length];n.prev=ns[(i+ns.length-1)%ns.length]});return ns}
const filmTree=()=>{const b=new BST();S.films.forEach(f=>b.ins(f.t,f));return b};
const genreTree=()=>{const b=new BST();S.genres.forEach(g=>b.ins(g,g));return b};
const me=()=>S.users[S.active]||S.users[0];

/* ---- tampilan ---- */
const hue=t=>{let h=0;for(const c of t)h=(h*31+c.charCodeAt(0))%360;return h};
const bg=t=>{const h=hue(t);return `linear-gradient(160deg,hsl(${h} 62% 42%),hsl(${(h+55)%360} 70% 17%))`};
const poster=(f,tag='button',extra='')=>`<${tag} class="poster" style="background:${bg(f.t)}" ${extra}><span class="rate">★ ${(+f.r).toFixed(1)}</span><b>${e(f.t)}</b></${tag}>`;
const toast=m=>{const t=$('#toast');t.textContent=m;t.classList.add('on');clearTimeout(toast.h);toast.h=setTimeout(()=>t.classList.remove('on'),2000)};

function filmsView(){
 const sorted=filmTree().walk().sort((a,b)=>b.r-a.r);
 const q=ui.q.trim().toLowerCase();
 const list=sorted.filter(f=>(!q||f.t.toLowerCase().includes(q))&&(!ui.g||f.g===ui.g));
 const gs=genreTree().walk();
 return `<div class="bar"><input id="q" type="search" placeholder="Cari judul film" value="${e(ui.q)}" aria-label="Cari judul film">
 <select id="gf" aria-label="Filter genre"><option value="">Semua genre</option>${gs.map(g=>`<option ${g===ui.g?'selected':''}>${e(g)}</option>`).join('')}</select>
 <button class="btn" data-act="addfilm">Tambah film</button></div>
 <div class="strip"></div>
 <div class="grid">${list.length?list.map(f=>`<div class="card">${poster(f,'button',`data-act="open" data-t="${e(f.t)}" aria-label="Buka ${e(f.t)}"`)}
  <div class="meta">${e(f.g||'Tanpa genre')}</div>
  <div class="row"><button class="btn g s" data-act="later" data-t="${e(f.t)}">Tonton nanti</button></div></div>`).join(''):'<div class="empty">Tidak ada film yang cocok. Coba kata kunci lain atau tambah film baru.</div>'}</div><div class="strip b"></div>`;
}
function queueView(){
 const u=me();
 return `<div class="two"><div class="panel"><h2>Tonton nanti</h2><p class="ds">Antrean (queue): film pertama yang masuk, pertama ditonton.</p>
 ${u.later.length?`<ul class="l">${u.later.map((t,i)=>`<li><span>${i+1}. <a href="#" data-act="open" data-t="${e(t)}" style="color:inherit">${e(t)}</a></span></li>`).join('')}</ul><div class="inline"><button class="btn" data-act="watchnext">Tonton yang berikutnya</button></div>`:'<div class="empty">Antreanmu kosong. Buka tab Film dan tekan Tonton nanti.</div>'}</div>
 <div class="panel"><h2>Riwayat tonton</h2><p class="ds">Tumpukan (stack): yang terakhir ditonton ada di atas.</p>
 ${u.hist.length?`<ul class="l">${[...u.hist].reverse().map(t=>`<li>${e(t)}</li>`).join('')}</ul>`:'<div class="empty">Belum ada film yang ditonton.</div>'}</div></div>`;
}
function userView(){
 const r=ring(S.users);
 return `<div class="panel"><h2>Pengguna</h2><p class="ds">Disimpan sebagai circular doubly linked list. Tombol ‹ › di pojok atas berputar tanpa ujung.</p>
 <ul class="l">${r.map((n,i)=>`<li><span>${e(n.u.n)} <small class="meta">(setelah ${e(n.prev.u.n)}, sebelum ${e(n.next.u.n)})</small></span>${i===S.active?'<span class="meta">aktif</span>':`<button class="btn g s" data-act="setu" data-i="${i}">Pakai</button>`}</li>`).join('')}</ul>
 <form data-form="user" class="inline"><input name="n" required maxlength="30" placeholder="Nama pengguna baru" aria-label="Nama pengguna baru"><button class="btn">Tambah pengguna</button></form></div>`;
}
function genreView(){
 const gs=genreTree().walk();
 return `<div class="panel"><h2>Genre</h2><p class="ds">Disimpan sebagai binary search tree, jadi selalu tampil urut abjad.</p>
 <div class="chips">${gs.map(g=>`<span class="chip">${e(g)} · ${S.films.filter(f=>f.g===g).length}</span>`).join('')||'<span class="empty">Belum ada genre.</span>'}</div>
 <form data-form="genre" class="inline"><input name="g" required maxlength="24" placeholder="Genre baru, misalnya Horor" aria-label="Genre baru"><button class="btn">Tambah genre</button></form></div>`;
}
function filmModal(t){
 const f=filmTree().find(t);if(!f)return '';
 const rv=S.reviews[f.t]||[],rc=S.recs[f.t]||[];
 const others=S.films.filter(x=>x.t!==f.t&&!rc.includes(x.t));
 return `<button class="ic x" data-act="close" aria-label="Tutup">✕</button>
 <div class="mh">${poster(f,'div')}<div><h2 style="margin-top:4px">${e(f.t)}</h2><div class="meta">${e(f.g||'Tanpa genre')} · rating ${(+f.r).toFixed(1)}</div>
 <div style="display:flex;gap:6px;margin-top:10px;flex-wrap:wrap"><button class="btn s" data-act="later" data-t="${e(f.t)}">Tonton nanti</button><button class="btn g s" data-act="del" data-t="${e(f.t)}">Hapus</button></div></div></div>
 <h3>Review</h3>${rv.length?rv.map(x=>`<div class="rev"><small>${e(x.u)}</small><div>${e(x.x)}</div></div>`).join(''):'<div class="empty">Belum ada review untuk film ini.</div>'}
 <form data-form="review" data-t="${e(f.t)}"><label for="rx">Tulis review sebagai ${e(me().n)}</label><textarea id="rx" name="x" rows="2" required maxlength="400"></textarea><div class="inline"><button class="btn s">Kirim review</button></div></form>
 <h3>Rekomendasi setelah film ini</h3>${rc.length?`<div class="chips">${rc.map(x=>`<button class="chip" data-act="open" data-t="${e(x)}">${e(x)}</button>`).join('')}</div>`:'<div class="empty">Belum ada rekomendasi.</div>'}
 ${others.length?`<form data-form="rec" data-t="${e(f.t)}" class="inline"><select name="to" aria-label="Pilih film rekomendasi">${others.map(x=>`<option>${e(x.t)}</option>`).join('')}</select><button class="btn s">Rekomendasikan</button></form>`:''}`;
}
function addFilmModal(){
 const gs=genreTree().walk();
 return `<button class="ic x" data-act="close" aria-label="Tutup">✕</button><h2>Tambah film</h2>
 <form data-form="film"><label for="ft">Judul</label><input id="ft" name="t" required maxlength="60">
 <label for="fr">Rating (0 sampai 10)</label><input id="fr" name="r" type="number" min="0" max="10" step="0.1" required value="7.5">
 <label for="fg">Genre</label><select id="fg" name="g"><option value="">Tanpa genre</option>${gs.map(g=>`<option>${e(g)}</option>`).join('')}</select>
 <div class="inline"><button class="btn">Simpan film</button></div></form>`;
}
function render(){
 const u=me();
 $('#who').textContent=u.n;
 $('#stats').innerHTML=`<span><b>${S.films.length}</b>film</span><span><b>${S.users.length}</b>pengguna</span><span><b>${Object.values(S.reviews).reduce((a,x)=>a+x.length,0)}</b>review</span>`;
 document.querySelectorAll('.tab').forEach(b=>b.setAttribute('aria-current',b.dataset.t===ui.tab));
 $('#app').innerHTML={film:filmsView,queue:queueView,user:userView,genre:genreView}[ui.tab]();
 const ov=$('#ov');
 if(ui.modal){$('#modal').innerHTML=ui.modal==='add'?addFilmModal():filmModal(ui.modal);ov.hidden=false}else ov.hidden=true;
}

/* ---- aksi ---- */
const addLater=t=>{const u=me();if(u.later.includes(t))return toast('Sudah ada di antreanmu');u.later.push(t);save();toast(`“${t}” masuk antrean ${u.n}`);render()};
document.addEventListener('click',ev=>{
 if(ev.target.id==='ov'){ui.modal=null;return render()}
 const b=ev.target.closest('[data-act]');if(!b)return;
 ev.preventDefault();
 const a=b.dataset.act,t=b.dataset.t,n=S.users.length;
 if(a==='tab'){ui.tab=t;ui.modal=null}
 else if(a==='open')ui.modal=t;
 else if(a==='close')ui.modal=null;
 else if(a==='addfilm')ui.modal='add';
 else if(a==='later')return addLater(t);
 else if(a==='nextu'||a==='prevu'){const r=ring(S.users);const c=r[S.active];S.active=r.indexOf(a==='nextu'?c.next:c.prev)}
 else if(a==='setu')S.active=+b.dataset.i;
 else if(a==='watchnext'){const u=me();const x=u.later.shift();if(x){u.hist.push(x);toast(`Selamat menonton “${x}”`)}}
 else if(a==='del'){S.films=S.films.filter(f=>f.t!==t);delete S.reviews[t];delete S.recs[t];Object.keys(S.recs).forEach(k=>S.recs[k]=S.recs[k].filter(x=>x!==t));S.users.forEach(u=>{u.later=u.later.filter(x=>x!==t);u.hist=u.hist.filter(x=>x!==t)});ui.modal=null;toast('Film dihapus')}
 else if(a==='reset'){S=seed();ui.modal=null;toast('Data contoh dikembalikan')}
 save();render();
});
document.addEventListener('input',ev=>{
 if(ev.target.id==='q'){ui.q=ev.target.value;const p=ev.target.selectionStart;render();const q=$('#q');q.focus();q.setSelectionRange(p,p)}
});
document.addEventListener('change',ev=>{if(ev.target.id==='gf'){ui.g=ev.target.value;render()}});
document.addEventListener('keydown',ev=>{if(ev.key==='Escape'&&ui.modal){ui.modal=null;render()}});
document.addEventListener('submit',ev=>{
 const f=ev.target.dataset.form;if(!f)return;ev.preventDefault();
 const d=Object.fromEntries(new FormData(ev.target));const t=ev.target.dataset.t;
 if(f==='film'){const title=d.t.trim();if(!title)return;const old=filmTree().find(title);
  if(old){old.r=+d.r;old.g=d.g;toast('Film sudah ada, rating diperbarui')}else{S.films.push({t:title,r:+d.r,g:d.g});toast(`“${title}” ditambahkan`)}ui.modal=null}
 else if(f==='review'){(S.reviews[t]=S.reviews[t]||[]).push({u:me().n,x:d.x.trim()});toast('Review terkirim')}
 else if(f==='rec'){(S.recs[t]=S.recs[t]||[]).push(d.to);toast('Rekomendasi ditambahkan')}
 else if(f==='user'){const n=d.n.trim();if(S.users.some(u=>u.n.toLowerCase()===n.toLowerCase()))return toast('Nama sudah dipakai');S.users.push({n,later:[],hist:[]});toast(`Pengguna “${n}” ditambahkan`)}
 else if(f==='genre'){const g=d.g.trim();if(genreTree().find(g))return toast('Genre sudah ada');S.genres.push(g);toast('Genre ditambahkan')}
 save();render();
});
render();
</script>
</body>
</html>
