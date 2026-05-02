import { useState, useEffect, useCallback, useRef } from "react";

// ─── Storage helpers ───────────────────────────────────────────────
const MANGA_LIST_KEY   = "manga-list-v2";
const CHAPTER_PFX      = "manga-chap-v2:";

async function loadList() {
  try { const r = await window.storage.get(MANGA_LIST_KEY, true); return r ? JSON.parse(r.value) : []; }
  catch { return []; }
}
async function saveList(l) { await window.storage.set(MANGA_LIST_KEY, JSON.stringify(l), true); }

async function loadChapter(id) {
  try { const r = await window.storage.get(CHAPTER_PFX + id, true); return r ? JSON.parse(r.value) : null; }
  catch { return null; }
}
async function saveChapter(id, data) { await window.storage.set(CHAPTER_PFX + id, JSON.stringify(data), true); }

// ─── Helpers ────────────────────────────────────────────────────────
function toBase64(file) {
  return new Promise((res, rej) => {
    const r = new FileReader();
    r.onload = () => res(r.result);
    r.onerror = rej;
    r.readAsDataURL(file);
  });
}

function timeAgo(ts) {
  const d = (Date.now() - ts) / 1000;
  if (d < 60) return "vừa xong";
  if (d < 3600) return `${Math.floor(d/60)} phút trước`;
  if (d < 86400) return `${Math.floor(d/3600)} giờ trước`;
  return `${Math.floor(d/86400)} ngày trước`;
}

// ─── Floating orbs (CSS only, no RAF) ──────────────────────────────
function Orbs() {
  const orbs = [
    { w:320, h:320, l:"10%",  t:"5%",  c:"#ff6eb4", dur:14, delay:0 },
    { w:260, h:260, l:"65%",  t:"15%", c:"#7dd3fc", dur:18, delay:2 },
    { w:200, h:200, l:"30%",  t:"55%", c:"#f9a8d4", dur:12, delay:1 },
    { w:180, h:180, l:"75%",  t:"60%", c:"#38bdf8", dur:20, delay:3 },
    { w:140, h:140, l:"50%",  t:"80%", c:"#fb7185", dur:16, delay:5 },
  ];
  return (
    <div style={{position:"fixed",inset:0,pointerEvents:"none",zIndex:0,overflow:"hidden"}}>
      {orbs.map((o,i)=>(
        <div key={i} style={{
          position:"absolute", borderRadius:"50%",
          width:o.w, height:o.h, left:o.l, top:o.t,
          background:`radial-gradient(circle at 40% 40%, ${o.c}55, transparent 70%)`,
          filter:"blur(48px)",
          animation:`orbFloat ${o.dur}s ease-in-out ${o.delay}s infinite alternate`,
        }}/>
      ))}
      <style>{`@keyframes orbFloat{from{transform:translateY(0) scale(1);}to{transform:translateY(-40px) scale(1.08);}}`}</style>
    </div>
  );
}

// ─── Genre badge ───────────────────────────────────────────────────
const GENRE_COLORS = {
  "Tình cảm":"#ff6eb4","Hành động":"#f97316","Kinh dị":"#a855f7",
  "Hài hước":"#22d3ee","Phiêu lưu":"#34d399","Khác":"#94a3b8",
};
function Badge({g}){ const c=GENRE_COLORS[g]||"#94a3b8"; return (
  <span style={{fontSize:".65rem",fontWeight:600,letterSpacing:".1em",textTransform:"uppercase",
    border:`1px solid ${c}88`,color:c,padding:"2px 8px",borderRadius:999,background:`${c}15`}}>{g}</span>
);}

// ─── Manga card ────────────────────────────────────────────────────
function MangaCard({manga, onClick}){
  const cover = manga.coverThumb || manga.cover;
  return (
    <div onClick={()=>onClick(manga)} style={{
      cursor:"pointer", borderRadius:16,
      background:"rgba(255,255,255,0.04)",
      border:"1px solid rgba(255,182,213,0.15)",
      backdropFilter:"blur(12px)",
      overflow:"hidden",
      transition:"transform .25s, box-shadow .25s",
      boxShadow:"0 4px 24px rgba(255,110,180,.06)",
    }}
    onMouseEnter={e=>{e.currentTarget.style.transform="translateY(-6px)";e.currentTarget.style.boxShadow="0 16px 40px rgba(255,110,180,.2)";}}
    onMouseLeave={e=>{e.currentTarget.style.transform="";e.currentTarget.style.boxShadow="0 4px 24px rgba(255,110,180,.06)";}}>
      <div style={{height:200,background:"#1a1025",overflow:"hidden",position:"relative"}}>
        {cover
          ? <img src={cover} alt="" style={{width:"100%",height:"100%",objectFit:"cover"}} loading="lazy"/>
          : <div style={{width:"100%",height:"100%",display:"flex",alignItems:"center",justifyContent:"center",
              background:"linear-gradient(135deg,#2d1b3d,#1a2744)",fontSize:"2.5rem"}}>📖</div>}
        <div style={{position:"absolute",inset:0,background:"linear-gradient(to top,rgba(10,6,20,.7) 0%,transparent 60%)"}}/>
        <div style={{position:"absolute",bottom:8,left:10,right:10,display:"flex",justifyContent:"space-between",alignItems:"center"}}>
          <Badge g={manga.genre}/>
          <span style={{fontSize:".68rem",color:"#cbd5e1",background:"rgba(0,0,0,.45)",padding:"2px 6px",borderRadius:6}}>
            {manga.chapCount} chap
          </span>
        </div>
      </div>
      <div style={{padding:"12px 14px 14px"}}>
        <p style={{fontFamily:"'Nunito',sans-serif",fontWeight:800,fontSize:"1rem",
          color:"#fff",marginBottom:4,lineHeight:1.3,
          display:"-webkit-box",WebkitLineClamp:2,WebkitBoxOrient:"vertical",overflow:"hidden"}}>{manga.title}</p>
        <p style={{fontSize:".72rem",color:"#f9a8d4",marginBottom:6}}>✦ {manga.author}</p>
        <p style={{fontSize:".7rem",color:"#64748b"}}>{timeAgo(manga.updatedAt)}</p>
      </div>
    </div>
  );
}

// ─── Chapter reader ────────────────────────────────────────────────
function Reader({chapter, onBack}){
  return (
    <div style={{minHeight:"100vh",background:"#0a0612",paddingBottom:60}}>
      <div style={{
        position:"sticky",top:0,zIndex:50,
        background:"rgba(10,6,18,.9)",backdropFilter:"blur(16px)",
        borderBottom:"1px solid rgba(255,182,213,.1)",
        padding:"12px 20px",display:"flex",alignItems:"center",gap:12
      }}>
        <button onClick={onBack} style={{
          background:"rgba(255,110,180,.12)",border:"1px solid rgba(255,110,180,.3)",
          color:"#f9a8d4",borderRadius:10,padding:"6px 14px",cursor:"pointer",
          fontFamily:"'Nunito',sans-serif",fontSize:".85rem",fontWeight:700,
          transition:"background .2s"
        }}>← Quay lại</button>
        <span style={{color:"#e2e8f0",fontFamily:"'Nunito',sans-serif",fontWeight:700,fontSize:"1rem"}}>
          {chapter.title}
        </span>
        <span style={{marginLeft:"auto",fontSize:".72rem",color:"#64748b"}}>{chapter.pages.length} trang</span>
      </div>
      <div style={{maxWidth:800,margin:"0 auto",padding:"20px 12px 0",display:"flex",flexDirection:"column",gap:2}}>
        {chapter.pages.map((src,i)=>(
          <img key={i} src={src} alt={`Trang ${i+1}`} loading="lazy"
            style={{width:"100%",display:"block",borderRadius:i===0?12:i===chapter.pages.length-1?"0 0 12px 12px":0}}/>
        ))}
      </div>
    </div>
  );
}

// ─── Manga detail ──────────────────────────────────────────────────
function MangaDetail({manga, onBack, onReadChap}){
  const [chapters,setChapters]=useState([]);
  const [loading,setLoading]=useState(true);

  useEffect(()=>{
    (async()=>{
      const caps=[];
      for(const cid of (manga.chapterIds||[])){
        const c=await loadChapter(cid);
        if(c) caps.push(c);
      }
      setChapters(caps.sort((a,b)=>a.num-b.num));
      setLoading(false);
    })();
  },[manga]);

  return (
    <div style={{minHeight:"100vh",paddingBottom:60}}>
      {/* back */}
      <div style={{padding:"16px 24px"}}>
        <button onClick={onBack} style={{
          background:"rgba(255,110,180,.1)",border:"1px solid rgba(255,110,180,.25)",
          color:"#f9a8d4",borderRadius:10,padding:"7px 16px",cursor:"pointer",
          fontFamily:"'Nunito',sans-serif",fontSize:".85rem",fontWeight:700
        }}>← Danh sách</button>
      </div>
      {/* hero */}
      <div style={{display:"flex",gap:24,padding:"0 24px 32px",flexWrap:"wrap"}}>
        <div style={{width:160,height:220,borderRadius:14,overflow:"hidden",flexShrink:0,
          boxShadow:"0 8px 32px rgba(255,110,180,.25)"}}>
          {manga.cover
            ? <img src={manga.cover} style={{width:"100%",height:"100%",objectFit:"cover"}} alt=""/>
            : <div style={{width:"100%",height:"100%",background:"linear-gradient(135deg,#2d1b3d,#1a2744)",display:"flex",alignItems:"center",justifyContent:"center",fontSize:"3rem"}}>📖</div>}
        </div>
        <div style={{flex:1,minWidth:200}}>
          <Badge g={manga.genre}/>
          <h2 style={{fontFamily:"'Nunito',sans-serif",fontWeight:900,fontSize:"1.6rem",
            color:"#fff",margin:"10px 0 6px",lineHeight:1.2}}>{manga.title}</h2>
          <p style={{fontSize:".85rem",color:"#f9a8d4",marginBottom:8}}>✦ {manga.author}</p>
          {manga.desc && <p style={{fontSize:".85rem",color:"#94a3b8",lineHeight:1.7}}>{manga.desc}</p>}
        </div>
      </div>
      {/* chapters */}
      <div style={{padding:"0 24px"}}>
        <h3 style={{fontFamily:"'Nunito',sans-serif",fontWeight:800,color:"#f9a8d4",
          fontSize:"1rem",marginBottom:14,letterSpacing:".05em"}}>
          DANH SÁCH CHƯƠNG ({chapters.length})
        </h3>
        {loading && <p style={{color:"#64748b",fontSize:".85rem"}}>Đang tải…</p>}
        {!loading && chapters.length===0 && <p style={{color:"#64748b",fontSize:".85rem"}}>Chưa có chương nào.</p>}
        <div style={{display:"flex",flexDirection:"column",gap:8}}>
          {chapters.map(c=>(
            <button key={c.id} onClick={()=>onReadChap(c)} style={{
              textAlign:"left",background:"rgba(255,255,255,.04)",
              border:"1px solid rgba(125,211,252,.12)",
              borderRadius:12,padding:"12px 16px",cursor:"pointer",
              display:"flex",justifyContent:"space-between",alignItems:"center",
              transition:"background .2s,border-color .2s",
              fontFamily:"'Nunito',sans-serif",
            }}
            onMouseEnter={e=>{e.currentTarget.style.background="rgba(125,211,252,.08)";e.currentTarget.style.borderColor="rgba(125,211,252,.3)";}}
            onMouseLeave={e=>{e.currentTarget.style.background="rgba(255,255,255,.04)";e.currentTarget.style.borderColor="rgba(125,211,252,.12)";}}>
              <span style={{fontWeight:700,color:"#e2e8f0",fontSize:".9rem"}}>Chương {c.num}: {c.title}</span>
              <span style={{fontSize:".72rem",color:"#7dd3fc"}}>{c.pages.length} trang →</span>
            </button>
          ))}
        </div>
      </div>
    </div>
  );
}

// ─── Upload form ───────────────────────────────────────────────────
function UploadForm({onDone, onBack}){
  const [step,setStep]=useState(1); // 1=manga info, 2=chapter
  const [manga,setManga]=useState({title:"",author:"",genre:"Tình cảm",desc:""});
  const [cover,setCover]=useState(null);
  const [coverThumb,setCoverThumb]=useState(null);
  const [chapTitle,setChapTitle]=useState("Chương 1");
  const [chapNum,setChapNum]=useState(1);
  const [pages,setPages]=useState([]);
  const [uploading,setUploading]=useState(false);
  const [progress,setProgress]=useState(0);
  const [dragOver,setDragOver]=useState(false);
  const fileRef=useRef();

  async function handleCover(f){
    const b64=await toBase64(f);
    setCover(b64);
    // thumb: just use same base64 (small enough for cover)
    setCoverThumb(b64);
  }

  async function handlePages(files){
    const arr=Array.from(files).filter(f=>f.type.startsWith("image/"));
    setPages(p=>[...p,...arr.map(f=>({file:f,preview:URL.createObjectURL(f)}))]);
  }

  function removePage(i){ setPages(p=>p.filter((_,j)=>j!==i)); }
  function movePage(i,dir){
    setPages(p=>{
      const a=[...p]; const j=i+dir;
      if(j<0||j>=a.length) return a;
      [a[i],a[j]]=[a[j],a[i]]; return a;
    });
  }

  async function submit(){
    if(!manga.title.trim()||!manga.author.trim()) return;
    if(pages.length===0) return;
    setUploading(true);

    // convert pages
    const b64pages=[];
    for(let i=0;i<pages.length;i++){
      setProgress(Math.round((i/pages.length)*100));
      const b=await toBase64(pages[i].file);
      b64pages.push(b);
    }
    setProgress(100);

    const mangaId="manga-"+Date.now();
    const chapId="chap-"+Date.now();

    const chapData={id:chapId,mangaId,num:chapNum,title:chapTitle,pages:b64pages,createdAt:Date.now()};
    await saveChapter(chapId,chapData);

    const list=await loadList();
    const newManga={
      id:mangaId, title:manga.title, author:manga.author, genre:manga.genre, desc:manga.desc,
      cover:coverThumb||null, coverThumb:coverThumb||null,
      chapterIds:[chapId], chapCount:1, createdAt:Date.now(), updatedAt:Date.now(),
    };
    await saveList([newManga,...list]);
    setUploading(false);
    onDone();
  }

  const genres=["Tình cảm","Hành động","Kinh dị","Hài hước","Phiêu lưu","Khác"];

  const inp={
    background:"rgba(255,255,255,.05)",border:"1px solid rgba(255,182,213,.2)",
    color:"#f1f5f9",fontFamily:"'Nunito',sans-serif",fontSize:".9rem",
    padding:"10px 14px",borderRadius:10,outline:"none",width:"100%",
    transition:"border-color .2s",
  };

  return (
    <div style={{maxWidth:640,margin:"0 auto",padding:"24px 20px 80px"}}>
      {/* steps */}
      <div style={{display:"flex",gap:8,marginBottom:28,alignItems:"center"}}>
        {[["1","Thông tin manga"],["2","Upload chương"]].map(([n,label],i)=>(
          <div key={n} style={{display:"flex",alignItems:"center",gap:8}}>
            {i>0 && <div style={{width:32,height:1,background:"rgba(255,182,213,.2)"}}/>}
            <div style={{display:"flex",alignItems:"center",gap:6}}>
              <div style={{width:26,height:26,borderRadius:"50%",display:"flex",alignItems:"center",justifyContent:"center",
                fontSize:".75rem",fontWeight:800,fontFamily:"'Nunito',sans-serif",
                background:step===i+1?"linear-gradient(135deg,#ff6eb4,#7dd3fc)":"rgba(255,255,255,.08)",
                color:step===i+1?"#0a0612":"#64748b"}}>
                {n}
              </div>
              <span style={{fontSize:".78rem",fontFamily:"'Nunito',sans-serif",
                color:step===i+1?"#f9a8d4":"#64748b",fontWeight:step===i+1?700:400}}>{label}</span>
            </div>
          </div>
        ))}
      </div>

      {step===1 && (
        <div style={{display:"flex",flexDirection:"column",gap:16}}>
          <h2 style={{fontFamily:"'Nunito',sans-serif",fontWeight:900,fontSize:"1.5rem",
            background:"linear-gradient(135deg,#ff6eb4,#7dd3fc)",WebkitBackgroundClip:"text",
            WebkitTextFillColor:"transparent",marginBottom:4}}>
            Thông tin manga
          </h2>

          {/* cover */}
          <div>
            <label style={{fontSize:".78rem",color:"#f9a8d4",letterSpacing:".08em",textTransform:"uppercase",
              fontFamily:"'Nunito',sans-serif",fontWeight:700,display:"block",marginBottom:8}}>Ảnh bìa</label>
            <div onClick={()=>document.getElementById("coverInp").click()} style={{
              width:120,height:160,borderRadius:12,overflow:"hidden",cursor:"pointer",
              border:"2px dashed rgba(255,182,213,.3)",display:"flex",alignItems:"center",
              justifyContent:"center",background:"rgba(255,255,255,.03)",transition:"border-color .2s"
            }}>
              {coverThumb
                ? <img src={coverThumb} style={{width:"100%",height:"100%",objectFit:"cover"}} alt=""/>
                : <span style={{fontSize:"2rem"}}>🖼️</span>}
            </div>
            <input id="coverInp" type="file" accept="image/*" style={{display:"none"}} onChange={e=>e.target.files[0]&&handleCover(e.target.files[0])}/>
          </div>

          {[["Tên manga *","title","Nhập tên manga…"],["Tên tác giả *","author","Tên tác giả…"]].map(([label,key,ph])=>(
            <div key={key}>
              <label style={{fontSize:".78rem",color:"#f9a8d4",letterSpacing:".08em",
                textTransform:"uppercase",fontFamily:"'Nunito',sans-serif",fontWeight:700,
                display:"block",marginBottom:6}}>{label}</label>
              <input style={inp} placeholder={ph} value={manga[key]}
                onChange={e=>setManga(m=>({...m,[key]:e.target.value}))}
                onFocus={e=>e.target.style.borderColor="rgba(255,110,180,.5)"}
                onBlur={e=>e.target.style.borderColor="rgba(255,182,213,.2)"}/>
            </div>
          ))}

          <div>
            <label style={{fontSize:".78rem",color:"#f9a8d4",letterSpacing:".08em",
              textTransform:"uppercase",fontFamily:"'Nunito',sans-serif",fontWeight:700,
              display:"block",marginBottom:6}}>Thể loại</label>
            <select style={{...inp}} value={manga.genre} onChange={e=>setManga(m=>({...m,genre:e.target.value}))}>
              {genres.map(g=><option key={g} style={{background:"#0f0a1a"}}>{g}</option>)}
            </select>
          </div>

          <div>
            <label style={{fontSize:".78rem",color:"#f9a8d4",letterSpacing:".08em",
              textTransform:"uppercase",fontFamily:"'Nunito',sans-serif",fontWeight:700,
              display:"block",marginBottom:6}}>Mô tả</label>
            <textarea style={{...inp,minHeight:90,resize:"vertical",lineHeight:1.65}}
              placeholder="Giới thiệu ngắn về manga…"
              value={manga.desc} onChange={e=>setManga(m=>({...m,desc:e.target.value}))}
              onFocus={e=>e.target.style.borderColor="rgba(255,110,180,.5)"}
              onBlur={e=>e.target.style.borderColor="rgba(255,182,213,.2)"}/>
          </div>

          <button disabled={!manga.title.trim()||!manga.author.trim()} onClick={()=>setStep(2)} style={{
            padding:"13px",borderRadius:12,border:"none",cursor:"pointer",
            background:(!manga.title.trim()||!manga.author.trim())?"rgba(255,255,255,.08)":"linear-gradient(135deg,#ff6eb4,#7dd3fc)",
            color:(!manga.title.trim()||!manga.author.trim())?"#475569":"#0a0612",
            fontFamily:"'Nunito',sans-serif",fontWeight:900,fontSize:"1rem",
            transition:"opacity .2s",marginTop:4,
          }}>Tiếp theo → Upload chương</button>
        </div>
      )}

      {step===2 && (
        <div style={{display:"flex",flexDirection:"column",gap:16}}>
          <h2 style={{fontFamily:"'Nunito',sans-serif",fontWeight:900,fontSize:"1.5rem",
            background:"linear-gradient(135deg,#7dd3fc,#ff6eb4)",WebkitBackgroundClip:"text",
            WebkitTextFillColor:"transparent",marginBottom:4}}>
            Upload chương đầu
          </h2>

          <div style={{display:"flex",gap:12}}>
            <div style={{flex:1}}>
              <label style={{fontSize:".78rem",color:"#7dd3fc",letterSpacing:".08em",textTransform:"uppercase",
                fontFamily:"'Nunito',sans-serif",fontWeight:700,display:"block",marginBottom:6}}>Số chương</label>
              <input type="number" min={1} style={{...inp,borderColor:"rgba(125,211,252,.2)"}}
                value={chapNum} onChange={e=>setChapNum(Number(e.target.value))}
                onFocus={e=>e.target.style.borderColor="rgba(125,211,252,.5)"}
                onBlur={e=>e.target.style.borderColor="rgba(125,211,252,.2)"}/>
            </div>
            <div style={{flex:2}}>
              <label style={{fontSize:".78rem",color:"#7dd3fc",letterSpacing:".08em",textTransform:"uppercase",
                fontFamily:"'Nunito',sans-serif",fontWeight:700,display:"block",marginBottom:6}}>Tên chương</label>
              <input style={{...inp,borderColor:"rgba(125,211,252,.2)"}}
                placeholder="VD: Khởi đầu mới"
                value={chapTitle} onChange={e=>setChapTitle(e.target.value)}
                onFocus={e=>e.target.style.borderColor="rgba(125,211,252,.5)"}
                onBlur={e=>e.target.style.borderColor="rgba(125,211,252,.2)"}/>
            </div>
          </div>

          {/* drop zone */}
          <div
            onDragOver={e=>{e.preventDefault();setDragOver(true);}}
            onDragLeave={()=>setDragOver(false)}
            onDrop={e=>{e.preventDefault();setDragOver(false);handlePages(e.dataTransfer.files);}}
            onClick={()=>fileRef.current.click()}
            style={{
              border:`2px dashed ${dragOver?"#7dd3fc":"rgba(125,211,252,.3)"}`,
              borderRadius:14,padding:"32px 20px",textAlign:"center",cursor:"pointer",
              background:dragOver?"rgba(125,211,252,.06)":"rgba(255,255,255,.02)",
              transition:"all .2s",
            }}>
            <div style={{fontSize:"2.5rem",marginBottom:8}}>🖼️</div>
            <p style={{fontFamily:"'Nunito',sans-serif",fontWeight:700,color:"#7dd3fc",fontSize:".95rem"}}>
              Kéo thả ảnh vào đây
            </p>
            <p style={{fontSize:".78rem",color:"#475569",marginTop:4}}>hoặc click để chọn nhiều ảnh (PNG, JPG, WebP)</p>
            <input ref={fileRef} type="file" accept="image/*" multiple style={{display:"none"}}
              onChange={e=>e.target.files.length&&handlePages(e.target.files)}/>
          </div>

          {/* pages preview */}
          {pages.length>0 && (
            <div>
              <div style={{display:"flex",justifyContent:"space-between",alignItems:"center",marginBottom:10}}>
                <span style={{fontFamily:"'Nunito',sans-serif",fontWeight:700,color:"#f9a8d4",fontSize:".85rem"}}>
                  {pages.length} trang đã chọn
                </span>
                <button onClick={()=>setPages([])} style={{
                  background:"rgba(239,68,68,.12)",border:"1px solid rgba(239,68,68,.3)",
                  color:"#f87171",borderRadius:8,padding:"4px 10px",cursor:"pointer",
                  fontFamily:"'Nunito',sans-serif",fontSize:".75rem",fontWeight:700
                }}>Xóa tất cả</button>
              </div>
              <div style={{display:"grid",gridTemplateColumns:"repeat(auto-fill,minmax(90px,1fr))",gap:8,maxHeight:280,overflowY:"auto",
                padding:4,scrollbarWidth:"thin",scrollbarColor:"#ff6eb455 transparent"}}>
                {pages.map((p,i)=>(
                  <div key={i} style={{position:"relative",borderRadius:8,overflow:"hidden",
                    border:"1px solid rgba(255,182,213,.15)",aspectRatio:"2/3"}}>
                    <img src={p.preview} alt="" style={{width:"100%",height:"100%",objectFit:"cover"}} loading="lazy"/>
                    <div style={{position:"absolute",inset:0,background:"rgba(0,0,0,0)",transition:"background .2s",display:"flex",
                      flexDirection:"column",alignItems:"center",justifyContent:"center",gap:2,opacity:0}}
                      className="page-overlay"
                      onMouseEnter={e=>{e.currentTarget.style.background="rgba(0,0,0,.6)";e.currentTarget.style.opacity=1;}}
                      onMouseLeave={e=>{e.currentTarget.style.background="rgba(0,0,0,0)";e.currentTarget.style.opacity=0;}}>
                      <div style={{display:"flex",gap:4}}>
                        {i>0&&<button onClick={e=>{e.stopPropagation();movePage(i,-1);}} style={{background:"rgba(125,211,252,.2)",border:"none",color:"#7dd3fc",borderRadius:6,padding:"3px 6px",cursor:"pointer",fontSize:".7rem"}}>↑</button>}
                        {i<pages.length-1&&<button onClick={e=>{e.stopPropagation();movePage(i,1);}} style={{background:"rgba(125,211,252,.2)",border:"none",color:"#7dd3fc",borderRadius:6,padding:"3px 6px",cursor:"pointer",fontSize:".7rem"}}>↓</button>}
                      </div>
                      <button onClick={e=>{e.stopPropagation();removePage(i);}} style={{background:"rgba(239,68,68,.2)",border:"none",color:"#f87171",borderRadius:6,padding:"3px 8px",cursor:"pointer",fontSize:".7rem",fontWeight:700}}>✕</button>
                    </div>
                    <div style={{position:"absolute",bottom:2,left:2,background:"rgba(0,0,0,.7)",
                      color:"#e2e8f0",fontSize:".6rem",padding:"1px 5px",borderRadius:4,fontFamily:"'Nunito',sans-serif"}}>{i+1}</div>
                  </div>
                ))}
              </div>
            </div>
          )}

          {uploading && (
            <div>
              <div style={{height:6,background:"rgba(255,255,255,.08)",borderRadius:999,overflow:"hidden"}}>
                <div style={{height:"100%",width:`${progress}%`,borderRadius:999,
                  background:"linear-gradient(90deg,#ff6eb4,#7dd3fc)",transition:"width .3s"}}/>
              </div>
              <p style={{textAlign:"center",fontSize:".8rem",color:"#94a3b8",marginTop:8,fontFamily:"'Nunito',sans-serif"}}>
                Đang xử lý… {progress}%
              </p>
            </div>
          )}

          <div style={{display:"flex",gap:10,marginTop:4}}>
            <button onClick={()=>setStep(1)} style={{
              flex:1,padding:"12px",borderRadius:12,border:"1px solid rgba(255,182,213,.2)",
              background:"transparent",color:"#f9a8d4",fontFamily:"'Nunito',sans-serif",
              fontWeight:700,fontSize:".9rem",cursor:"pointer"
            }}>← Quay lại</button>
            <button disabled={pages.length===0||uploading} onClick={submit} style={{
              flex:2,padding:"12px",borderRadius:12,border:"none",cursor:"pointer",
              background:(pages.length===0||uploading)?"rgba(255,255,255,.08)":"linear-gradient(135deg,#ff6eb4,#7dd3fc)",
              color:(pages.length===0||uploading)?"#475569":"#0a0612",
              fontFamily:"'Nunito',sans-serif",fontWeight:900,fontSize:"1rem",
            }}>
              {uploading?"Đang đăng…":"✦ Đăng manga"}
            </button>
          </div>
        </div>
      )}
    </div>
  );
}

// ─── Add chapter form ──────────────────────────────────────────────
function AddChapterForm({manga, onDone, onBack}){
  const [chapTitle,setChapTitle]=useState("");
  const [chapNum,setChapNum]=useState((manga.chapCount||0)+1);
  const [pages,setPages]=useState([]);
  const [uploading,setUploading]=useState(false);
  const [progress,setProgress]=useState(0);
  const [dragOver,setDragOver]=useState(false);
  const fileRef=useRef();

  async function handlePages(files){
    const arr=Array.from(files).filter(f=>f.type.startsWith("image/"));
    setPages(p=>[...p,...arr.map(f=>({file:f,preview:URL.createObjectURL(f)}))]);
  }
  function removePage(i){ setPages(p=>p.filter((_,j)=>j!==i)); }

  async function submit(){
    if(pages.length===0||!chapTitle.trim()) return;
    setUploading(true);
    const b64pages=[];
    for(let i=0;i<pages.length;i++){
      setProgress(Math.round((i/pages.length)*100));
      b64pages.push(await toBase64(pages[i].file));
    }
    setProgress(100);
    const chapId="chap-"+Date.now();
    await saveChapter(chapId,{id:chapId,mangaId:manga.id,num:chapNum,title:chapTitle,pages:b64pages,createdAt:Date.now()});
    const list=await loadList();
    const updated=list.map(m=>m.id===manga.id?{...m,chapterIds:[...(m.chapterIds||[]),chapId],chapCount:(m.chapCount||0)+1,updatedAt:Date.now()}:m);
    await saveList(updated);
    setUploading(false);
    onDone();
  }

  const inp={background:"rgba(255,255,255,.05)",border:"1px solid rgba(255,182,213,.2)",color:"#f1f5f9",
    fontFamily:"'Nunito',sans-serif",fontSize:".9rem",padding:"10px 14px",borderRadius:10,outline:"none",width:"100%"};

  return (
    <div style={{maxWidth:640,margin:"0 auto",padding:"24px 20px 80px"}}>
      <button onClick={onBack} style={{background:"rgba(255,110,180,.1)",border:"1px solid rgba(255,110,180,.25)",
        color:"#f9a8d4",borderRadius:10,padding:"7px 16px",cursor:"pointer",
        fontFamily:"'Nunito',sans-serif",fontSize:".85rem",fontWeight:700,marginBottom:20}}>← Quay lại</button>

      <h2 style={{fontFamily:"'Nunito',sans-serif",fontWeight:900,fontSize:"1.5rem",
        background:"linear-gradient(135deg,#7dd3fc,#ff6eb4)",WebkitBackgroundClip:"text",
        WebkitTextFillColor:"transparent",marginBottom:4}}>
        Thêm chương mới
      </h2>
      <p style={{fontSize:".82rem",color:"#64748b",marginBottom:24,fontFamily:"'Nunito',sans-serif"}}>
        Manga: <span style={{color:"#f9a8d4"}}>{manga.title}</span>
      </p>

      <div style={{display:"flex",gap:12,marginBottom:16}}>
        <div style={{flex:1}}>
          <label style={{fontSize:".75rem",color:"#7dd3fc",letterSpacing:".08em",textTransform:"uppercase",
            fontFamily:"'Nunito',sans-serif",fontWeight:700,display:"block",marginBottom:6}}>Số chương</label>
          <input type="number" min={1} style={{...inp,borderColor:"rgba(125,211,252,.2)"}}
            value={chapNum} onChange={e=>setChapNum(Number(e.target.value))}/>
        </div>
        <div style={{flex:2}}>
          <label style={{fontSize:".75rem",color:"#7dd3fc",letterSpacing:".08em",textTransform:"uppercase",
            fontFamily:"'Nunito',sans-serif",fontWeight:700,display:"block",marginBottom:6}}>Tên chương *</label>
          <input style={{...inp,borderColor:"rgba(125,211,252,.2)"}} placeholder="VD: Gặp gỡ định mệnh"
            value={chapTitle} onChange={e=>setChapTitle(e.target.value)}/>
        </div>
      </div>

      <div onDragOver={e=>{e.preventDefault();setDragOver(true);}} onDragLeave={()=>setDragOver(false)}
        onDrop={e=>{e.preventDefault();setDragOver(false);handlePages(e.dataTransfer.files);}}
        onClick={()=>fileRef.current.click()} style={{
          border:`2px dashed ${dragOver?"#7dd3fc":"rgba(125,211,252,.3)"}`,
          borderRadius:14,padding:"28px 20px",textAlign:"center",cursor:"pointer",
          background:dragOver?"rgba(125,211,252,.06)":"rgba(255,255,255,.02)",transition:"all .2s",marginBottom:16
        }}>
        <div style={{fontSize:"2rem",marginBottom:6}}>📸</div>
        <p style={{fontFamily:"'Nunito',sans-serif",fontWeight:700,color:"#7dd3fc",fontSize:".9rem"}}>Kéo thả ảnh trang vào đây</p>
        <p style={{fontSize:".75rem",color:"#475569",marginTop:3}}>Chọn nhiều ảnh cùng lúc</p>
        <input ref={fileRef} type="file" accept="image/*" multiple style={{display:"none"}}
          onChange={e=>e.target.files.length&&handlePages(e.target.files)}/>
      </div>

      {pages.length>0 && (
        <div style={{marginBottom:16}}>
          <p style={{fontFamily:"'Nunito',sans-serif",fontWeight:700,color:"#f9a8d4",fontSize:".82rem",marginBottom:8}}>
            {pages.length} trang
          </p>
          <div style={{display:"grid",gridTemplateColumns:"repeat(auto-fill,minmax(80px,1fr))",gap:6,maxHeight:200,overflowY:"auto"}}>
            {pages.map((p,i)=>(
              <div key={i} style={{position:"relative",borderRadius:6,overflow:"hidden",aspectRatio:"2/3",
                border:"1px solid rgba(255,182,213,.12)"}}>
                <img src={p.preview} alt="" style={{width:"100%",height:"100%",objectFit:"cover"}} loading="lazy"/>
                <button onClick={e=>{e.stopPropagation();removePage(i);}} style={{
                  position:"absolute",top:2,right:2,background:"rgba(0,0,0,.7)",border:"none",
                  color:"#f87171",borderRadius:4,width:18,height:18,cursor:"pointer",
                  display:"flex",alignItems:"center",justifyContent:"center",fontSize:".65rem"
                }}>✕</button>
                <div style={{position:"absolute",bottom:2,left:2,background:"rgba(0,0,0,.7)",
                  color:"#e2e8f0",fontSize:".58rem",padding:"1px 4px",borderRadius:3,fontFamily:"'Nunito',sans-serif"}}>{i+1}</div>
              </div>
            ))}
          </div>
        </div>
      )}

      {uploading && (
        <div style={{marginBottom:16}}>
          <div style={{height:5,background:"rgba(255,255,255,.08)",borderRadius:999,overflow:"hidden"}}>
            <div style={{height:"100%",width:`${progress}%`,background:"linear-gradient(90deg,#ff6eb4,#7dd3fc)",transition:"width .3s",borderRadius:999}}/>
          </div>
          <p style={{textAlign:"center",fontSize:".78rem",color:"#94a3b8",marginTop:6,fontFamily:"'Nunito',sans-serif"}}>
            Đang xử lý… {progress}%
          </p>
        </div>
      )}

      <button disabled={pages.length===0||!chapTitle.trim()||uploading} onClick={submit} style={{
        width:"100%",padding:"13px",borderRadius:12,border:"none",cursor:"pointer",
        background:(pages.length===0||!chapTitle.trim()||uploading)?"rgba(255,255,255,.08)":"linear-gradient(135deg,#7dd3fc,#ff6eb4)",
        color:(pages.length===0||!chapTitle.trim()||uploading)?"#475569":"#0a0612",
        fontFamily:"'Nunito',sans-serif",fontWeight:900,fontSize:"1rem",
      }}>
        {uploading?"Đang đăng…":"✦ Đăng chương"}
      </button>
    </div>
  );
}

// ─── App ───────────────────────────────────────────────────────────
export default function App() {
  const [mangas,setMangas]=useState(null);
  const [page,setPage]=useState("home"); // home|upload|detail|reader|addchap
  const [selManga,setSelManga]=useState(null);
  const [selChap,setSelChap]=useState(null);
  const [search,setSearch]=useState("");
  const [filterGenre,setFilterGenre]=useState("Tất cả");
  const [toast,setToast]=useState("");

  const loadAll=useCallback(async()=>{ setMangas(await loadList()); },[]);
  useEffect(()=>{ loadAll(); },[loadAll]);

  function showToast(msg){ setToast(msg); setTimeout(()=>setToast(""),2500); }

  const genres=["Tất cả","Tình cảm","Hành động","Kinh dị","Hài hước","Phiêu lưu","Khác"];
  const filtered=(mangas||[]).filter(m=>{
    const mG=filterGenre==="Tất cả"||m.genre===filterGenre;
    const q=search.toLowerCase();
    return mG&&(!q||m.title.toLowerCase().includes(q)||m.author.toLowerCase().includes(q));
  });

  // ── reader ──
  if(page==="reader"&&selChap) return <Reader chapter={selChap} onBack={()=>setPage("detail")}/>;

  // ── upload new manga ──
  if(page==="upload") return (
    <div style={{minHeight:"100vh",background:"linear-gradient(135deg,#0a0612 0%,#0d1a2d 100%)",color:"#f1f5f9",position:"relative"}}>
      <Orbs/>
      <div style={{position:"relative",zIndex:5}}>
        <div style={{padding:"16px 20px",borderBottom:"1px solid rgba(255,182,213,.08)",
          display:"flex",alignItems:"center",gap:14,background:"rgba(10,6,18,.8)",backdropFilter:"blur(12px)"}}>
          <div style={{fontFamily:"'Nunito',sans-serif",fontWeight:900,fontSize:"1.3rem",
            background:"linear-gradient(135deg,#ff6eb4,#7dd3fc)",WebkitBackgroundClip:"text",WebkitTextFillColor:"transparent"}}>
            🌸 MangaVerse
          </div>
        </div>
        <UploadForm onBack={()=>setPage("home")} onDone={async()=>{await loadAll();showToast("✦ Đăng manga thành công!");setPage("home");}}/>
      </div>
    </div>
  );

  // ── add chapter ──
  if(page==="addchap"&&selManga) return (
    <div style={{minHeight:"100vh",background:"linear-gradient(135deg,#0a0612 0%,#0d1a2d 100%)",color:"#f1f5f9",position:"relative"}}>
      <Orbs/>
      <div style={{position:"relative",zIndex:5}}>
        <div style={{padding:"16px 20px",borderBottom:"1px solid rgba(255,182,213,.08)",
          background:"rgba(10,6,18,.8)",backdropFilter:"blur(12px)"}}>
          <div style={{fontFamily:"'Nunito',sans-serif",fontWeight:900,fontSize:"1.3rem",
            background:"linear-gradient(135deg,#ff6eb4,#7dd3fc)",WebkitBackgroundClip:"text",WebkitTextFillColor:"transparent"}}>
            🌸 MangaVerse
          </div>
        </div>
        <AddChapterForm manga={selManga} onBack={()=>setPage("detail")}
          onDone={async()=>{await loadAll();showToast("✦ Đăng chương thành công!");setPage("detail");}}/>
      </div>
    </div>
  );

  // ── detail ──
  if(page==="detail"&&selManga){
    // refresh manga from loaded list
    const fresh=(mangas||[]).find(m=>m.id===selManga.id)||selManga;
    return (
      <div style={{minHeight:"100vh",background:"linear-gradient(135deg,#0a0612 0%,#0d1a2d 100%)",color:"#f1f5f9",position:"relative"}}>
        <Orbs/>
        <div style={{position:"relative",zIndex:5}}>
          <div style={{padding:"16px 20px",borderBottom:"1px solid rgba(255,182,213,.08)",
            background:"rgba(10,6,18,.8)",backdropFilter:"blur(12px)",
            display:"flex",alignItems:"center",justifyContent:"space-between"}}>
            <div style={{fontFamily:"'Nunito',sans-serif",fontWeight:900,fontSize:"1.3rem",
              background:"linear-gradient(135deg,#ff6eb4,#7dd3fc)",WebkitBackgroundClip:"text",WebkitTextFillColor:"transparent"}}>
              🌸 MangaVerse
            </div>
            <button onClick={()=>{setSelManga(fresh);setPage("addchap");}} style={{
              background:"linear-gradient(135deg,#ff6eb4,#7dd3fc)",border:"none",
              color:"#0a0612",fontFamily:"'Nunito',sans-serif",fontWeight:800,fontSize:".82rem",
              padding:"8px 16px",borderRadius:10,cursor:"pointer"
            }}>+ Thêm chương</button>
          </div>
          <MangaDetail manga={fresh} onBack={()=>setPage("home")}
            onReadChap={c=>{setSelChap(c);setPage("reader");}}/>
        </div>
      </div>
    );
  }

  // ── home ──
  return (
    <div style={{minHeight:"100vh",background:"linear-gradient(135deg,#0a0612 0%,#0d1a2d 100%)",color:"#f1f5f9",position:"relative",overflowX:"hidden"}}>
      <Orbs/>

      {/* toast */}
      {toast && (
        <div style={{position:"fixed",top:20,left:"50%",transform:"translateX(-50%)",zIndex:999,
          background:"linear-gradient(135deg,#ff6eb4,#7dd3fc)",color:"#0a0612",
          padding:"10px 22px",borderRadius:100,fontFamily:"'Nunito',sans-serif",
          fontWeight:800,fontSize:".88rem",boxShadow:"0 8px 32px rgba(255,110,180,.4)",
          animation:"slideDown .3s ease"}}>
          {toast}
        </div>
      )}

      <style>{`
        @import url('https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800;900&display=swap');
        @keyframes slideDown{from{opacity:0;transform:translateX(-50%) translateY(-12px)}to{opacity:1;transform:translateX(-50%) translateY(0)}}
        ::-webkit-scrollbar{width:4px;height:4px}
        ::-webkit-scrollbar-track{background:transparent}
        ::-webkit-scrollbar-thumb{background:rgba(255,110,180,.3);border-radius:999px}
        *{box-sizing:border-box;margin:0;padding:0;}
      `}</style>

      {/* header */}
      <header style={{position:"sticky",top:0,zIndex:50,
        background:"rgba(10,6,18,.85)",backdropFilter:"blur(20px)",
        borderBottom:"1px solid rgba(255,182,213,.1)",
        padding:"14px 24px",display:"flex",alignItems:"center",justifyContent:"space-between"}}>
        <div style={{display:"flex",alignItems:"center",gap:10}}>
          <span style={{fontSize:"1.5rem"}}>🌸</span>
          <div>
            <div style={{fontFamily:"'Nunito',sans-serif",fontWeight:900,fontSize:"1.3rem",lineHeight:1,
              background:"linear-gradient(135deg,#ff6eb4,#7dd3fc)",WebkitBackgroundClip:"text",WebkitTextFillColor:"transparent"}}>
              MangaVerse
            </div>
            <div style={{fontSize:".6rem",color:"#64748b",letterSpacing:".12em",textTransform:"uppercase",
              fontFamily:"'Nunito',sans-serif"}}>Cộng đồng manga</div>
          </div>
        </div>
        <button onClick={()=>setPage("upload")} style={{
          background:"linear-gradient(135deg,#ff6eb4,#7dd3fc)",
          border:"none",color:"#0a0612",borderRadius:12,
          padding:"9px 18px",cursor:"pointer",fontFamily:"'Nunito',sans-serif",
          fontWeight:900,fontSize:".85rem",letterSpacing:".03em",
          boxShadow:"0 4px 20px rgba(255,110,180,.35)",
          transition:"box-shadow .2s,transform .15s",
        }}
        onMouseEnter={e=>{e.currentTarget.style.boxShadow="0 6px 28px rgba(255,110,180,.55)";e.currentTarget.style.transform="translateY(-1px)";}}
        onMouseLeave={e=>{e.currentTarget.style.boxShadow="0 4px 20px rgba(255,110,180,.35)";e.currentTarget.style.transform="";}}>
          + Đăng manga
        </button>
      </header>

      <div style={{position:"relative",zIndex:5}}>
        {/* hero */}
        <div style={{textAlign:"center",padding:"48px 20px 36px"}}>
          <div style={{display:"inline-block",fontSize:".68rem",letterSpacing:".18em",textTransform:"uppercase",
            color:"#ff6eb4",marginBottom:14,fontFamily:"'Nunito',sans-serif",fontWeight:700,
            padding:"4px 14px",border:"1px solid rgba(255,110,180,.25)",borderRadius:999,
            background:"rgba(255,110,180,.06)"}}>
            ✦ Chia sẻ & Khám phá
          </div>
          <h1 style={{fontFamily:"'Nunito',sans-serif",fontWeight:900,
            fontSize:"clamp(2rem,5vw,3.2rem)",lineHeight:1.15,marginBottom:12}}>
            <span style={{background:"linear-gradient(135deg,#ff6eb4 30%,#7dd3fc 70%)",
              WebkitBackgroundClip:"text",WebkitTextFillColor:"transparent"}}>
              Thế giới manga
            </span>
            <br/>
            <span style={{color:"rgba(241,245,249,.7)",fontSize:"70%"}}>do cộng đồng tạo ra</span>
          </h1>
          <p style={{color:"#64748b",fontSize:".9rem",fontFamily:"'Nunito',sans-serif",maxWidth:400,margin:"0 auto",lineHeight:1.7}}>
            Upload manga của bạn, đọc tác phẩm của mọi người — miễn phí & mở cho tất cả.
          </p>
        </div>

        {/* search + filter */}
        <div style={{padding:"0 24px 28px",display:"flex",flexDirection:"column",gap:14}}>
          <div style={{position:"relative",maxWidth:400,margin:"0 auto",width:"100%"}}>
            <span style={{position:"absolute",left:12,top:"50%",transform:"translateY(-50%)",color:"#475569",fontSize:".9rem"}}>🔍</span>
            <input placeholder="Tìm tên manga, tác giả…"
              value={search} onChange={e=>setSearch(e.target.value)}
              style={{width:"100%",background:"rgba(255,255,255,.05)",
                border:"1px solid rgba(255,182,213,.15)",color:"#f1f5f9",
                fontFamily:"'Nunito',sans-serif",fontSize:".88rem",
                padding:"10px 14px 10px 36px",borderRadius:100,outline:"none",
                transition:"border-color .2s"}}
              onFocus={e=>e.target.style.borderColor="rgba(255,110,180,.4)"}
              onBlur={e=>e.target.style.borderColor="rgba(255,182,213,.15)"}/>
          </div>
          <div style={{display:"flex",gap:8,flexWrap:"wrap",justifyContent:"center"}}>
            {genres.map(g=>(
              <button key={g} onClick={()=>setFilterGenre(g)} style={{
                padding:"5px 14px",borderRadius:999,border:"1px solid",
                borderColor:filterGenre===g?"transparent":"rgba(255,182,213,.15)",
                background:filterGenre===g?"linear-gradient(135deg,#ff6eb4,#7dd3fc)":"rgba(255,255,255,.04)",
                color:filterGenre===g?"#0a0612":"#94a3b8",
                fontFamily:"'Nunito',sans-serif",fontWeight:filterGenre===g?800:600,
                fontSize:".78rem",cursor:"pointer",transition:"all .2s",
              }}>
                {g}
              </button>
            ))}
          </div>
        </div>

        {/* grid */}
        {mangas===null ? (
          <div style={{textAlign:"center",padding:80,color:"#475569",fontFamily:"'Nunito',sans-serif"}}>
            <div style={{fontSize:"2rem",marginBottom:12,animation:"orbFloat 2s ease-in-out infinite alternate"}}>🌸</div>
            Đang tải…
          </div>
        ) : filtered.length===0 ? (
          <div style={{textAlign:"center",padding:"60px 20px",color:"#475569",fontFamily:"'Nunito',sans-serif"}}>
            <div style={{fontSize:"3rem",marginBottom:16}}>📭</div>
            <p style={{fontSize:".95rem"}}>
              {mangas.length===0 ? "Chưa có manga nào. Hãy là người đầu tiên đăng!" : "Không tìm thấy kết quả."}
            </p>
          </div>
        ) : (
          <div style={{display:"grid",gridTemplateColumns:"repeat(auto-fill,minmax(180px,1fr))",
            gap:16,padding:"0 24px 60px"}}>
            {filtered.map(m=>(
              <MangaCard key={m.id} manga={m} onClick={m=>{setSelManga(m);setPage("detail");}}/>
            ))}
          </div>
        )}
      </div>
    </div>
  );
}
