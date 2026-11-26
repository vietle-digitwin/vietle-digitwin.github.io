# vietle-digitwin.github.io
<!doctype html><html><head><meta charset=utf8><meta name=viewport content="width=device-width,initial-scale=1,viewport-fit=cover"><style>:root{color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}html{scroll-padding-top:env(safe-area-inset-top,0px)}body{margin:0;padding:0;font:14px -apple-system,BlinkMacSystemFont,sans-serif;background:#fff;color:#000}img{max-width:100%}[hidden]:not([hidden=until-found i]){display:none!important}</style></head><body>
<title>Học Computer Vision</title>
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Crimson+Pro:ital,wght@0,500;0,700;0,800;1,500&family=Atkinson+Hyperlegible:ital,wght@0,400;0,700;1,400&family=JetBrains+Mono:wght@400;600&display=swap">
<script>
window.MathJax={tex:{inlineMath:[['\\(','\\)']],displayMath:[['\\[','\\]']]},svg:{fontCache:'global'},startup:{typeset:false}};
</script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/mathjax/3.2.2/es5/tex-svg.js" defer></script>
<style>
/* Layout: study app — sticky chapter sidebar (drawer on phones) + one lesson at a time, with prev/next and progress.
   Design system from UI UX Pro Max: Claymorphism, indigo primary + orange accent, light-only (skill: avoid dark mode);
   typography from the skill's "Academic/Research" pairing. */
:root{
  --primary:#4F46E5; --primary-d:#3730A3; --on-primary:#FFFFFF; --secondary:#818CF8;
  --accent:#EA580C; --teal:#0F766E;
  --indigo-soft:#E0E7FF; --orange-soft:#FFEDD5; --teal-soft:#CCFBF1; --green-soft:#DCFCE7; --green:#15803D;
  --bg:#EEF2FF; --fg:#1E1B4B; --card:#FFFFFF; --muted:#EBEEF8; --muted-fg:#475569; --border:#C7D2FE; --ring:#4F46E5;
  --code-bg:#1E1B4B; --code-fg:#E0E7FF; --code-cm:#A5B4FC;
  --shadow:0 10px 24px rgba(79,70,229,.13),0 2px 0 rgba(30,27,75,.05);
  --f-display:"Crimson Pro",Georgia,"Times New Roman",serif;
  --f-body:"Atkinson Hyperlegible",system-ui,-apple-system,"Segoe UI",sans-serif;
  --f-mono:"JetBrains Mono",ui-monospace,Consolas,monospace;
  --side:300px;
  color-scheme:light;
}
*{box-sizing:border-box}
@media (prefers-reduced-motion:reduce){*{transition:none!important;animation:none!important;scroll-behavior:auto!important}}
body{background:var(--bg);color:var(--fg);font-family:var(--f-body);font-size:17px;line-height:1.7;margin:0}
body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);z-index:30;background:var(--card)}
h1,h2,h3,h4{font-family:var(--f-display);line-height:1.15;text-wrap:balance;margin:0}
a{color:var(--primary)}
:focus-visible{outline:3px solid var(--ring);outline-offset:3px;border-radius:8px}
button{font:inherit;color:inherit}
.mono{font-family:var(--f-mono)}
.eyebrow{font-family:var(--f-mono);font-size:12px;letter-spacing:.12em;text-transform:uppercase;color:var(--muted-fg)}
.clay{background:var(--card);border:3px solid var(--border);border-radius:24px;box-shadow:var(--shadow)}

/* top bar */
.topbar{position:sticky;top:env(safe-area-inset-top,0px);z-index:20;background:var(--card);border-bottom:3px solid var(--border);
  display:flex;align-items:center;gap:12px;min-height:60px;padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px))}
.brand{font-family:var(--f-display);font-weight:800;font-size:22px;text-decoration:none;color:var(--fg);white-space:nowrap}
.brand em{color:var(--primary);font-style:italic;font-weight:500}
.prog{margin-left:auto;display:flex;align-items:center;gap:10px;font-family:var(--f-mono);font-size:13px;color:var(--muted-fg);font-variant-numeric:tabular-nums}
.bar{width:120px;height:10px;border-radius:99px;background:var(--muted);border:2px solid var(--border);overflow:hidden}
.bar i{display:block;height:100%;background:var(--green);width:0;transition:width .3s ease-out}
.iconbtn{display:none;min-width:44px;min-height:44px;border-radius:12px;border:2px solid var(--border);background:var(--card);cursor:pointer;place-items:center}
.iconbtn svg{width:22px;height:22px}

.shell{display:grid;grid-template-columns:var(--side) minmax(0,1fr);gap:28px;max-width:1320px;margin:0 auto;
  padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px));padding-block:24px 64px}

/* sidebar */
.side{position:sticky;top:calc(env(safe-area-inset-top,0px) + 76px);align-self:start;max-height:calc(100vh - 96px);overflow:auto;padding:14px;border-radius:20px}
.side h2{font-size:15px;font-family:var(--f-body);font-weight:700;margin:14px 6px 6px;display:flex;justify-content:space-between;gap:8px}
.side h2 span{font-family:var(--f-mono);font-weight:400;font-size:12px;color:var(--muted-fg)}
.side h2:first-of-type{margin-top:4px}
.navlist{list-style:none;margin:0;padding:0;display:grid;gap:2px}
.navlist a{display:flex;gap:10px;align-items:flex-start;padding:7px 8px;border-radius:12px;text-decoration:none;color:var(--fg);font-size:14.5px;line-height:1.35;min-height:40px}
.navlist a:hover{background:var(--muted)}
.navlist a[aria-current="page"]{background:var(--indigo-soft);outline:2px solid var(--primary)}
.navlist .n{flex:none;width:28px;height:28px;border-radius:9px;display:grid;place-items:center;font-family:var(--f-mono);font-size:12px;font-weight:600;background:var(--ps);border:2px solid var(--pc)}
.navlist a.done .n{background:var(--green);border-color:var(--green);color:#fff}
.homelink{display:flex;align-items:center;gap:8px;padding:8px;border-radius:12px;text-decoration:none;color:var(--fg);font-weight:700;min-height:44px}
.homelink:hover{background:var(--muted)}
.homelink svg{width:20px;height:20px}
.p1{--pc:var(--primary);--ps:var(--indigo-soft)} .p2{--pc:var(--accent);--ps:var(--orange-soft)} .p3{--pc:var(--teal);--ps:var(--teal-soft)}

/* main */
main{min-width:0}
.view{max-width:820px}
.lesson-head{padding:28px 30px;margin-bottom:22px}
.lesson-head .tags{display:flex;flex-wrap:wrap;gap:8px;margin-top:14px}
.pill{font-family:var(--f-mono);font-size:12.5px;padding:4px 10px;border-radius:99px;border:2px solid var(--pc,var(--border));background:var(--ps,var(--card))}
.lesson-head h1{font-size:clamp(32px,5vw,50px);font-weight:800;margin-top:8px}
.lesson-head .why{margin:12px 0 0;color:var(--muted-fg);font-size:18px;max-width:62ch}
.prose{background:var(--card);border:3px solid var(--border);border-radius:24px;padding:28px 30px;box-shadow:var(--shadow)}
.prose > *{max-width:68ch}
.prose > figure,.prose > .demo,.prose > pre,.prose > .eqb,.prose > .cols,.prose > .tbl{max-width:none}
.prose h2{font-size:30px;margin:38px 0 10px;padding-top:6px;border-top:2px dashed var(--border)}
.prose h2:first-child{margin-top:0;border-top:0;padding-top:0}
.prose h3{font-size:23px;margin:26px 0 6px}
.prose p{margin:10px 0}
.prose ul,.prose ol{padding-left:22px}
.prose li{margin:4px 0}
.prose code{font-family:var(--f-mono);font-size:.86em;background:var(--muted);padding:1px 6px;border-radius:6px}
.prose pre{background:var(--code-bg);color:var(--code-fg);border-radius:16px;padding:16px 18px;overflow-x:auto;font-size:14px;line-height:1.55;margin:14px 0;border:3px solid #312E81}
.prose pre code{background:none;padding:0;font-size:inherit;color:inherit}
.prose pre .c{color:var(--code-cm)}
.eqb{overflow-x:auto;padding:6px 0;margin:8px 0}
.box{border-radius:18px;padding:14px 18px;margin:16px 0;border:2px solid;display:grid;grid-template-columns:28px 1fr;gap:12px;max-width:68ch}
.box svg{width:24px;height:24px;margin-top:3px}
.box > div > :first-child{margin-top:0}.box > div > :last-child{margin-bottom:0}
.box b.t{display:block;font-size:14px;letter-spacing:.04em;text-transform:uppercase;font-family:var(--f-mono)}
.idea{background:var(--indigo-soft);border-color:var(--secondary)}
.idea svg{color:var(--primary)}
.warn{background:var(--orange-soft);border-color:var(--accent)}
.warn svg{color:var(--accent)}
.tip{background:var(--teal-soft);border-color:var(--teal)}
.tip svg{color:var(--teal)}
.big{font-size:20px;line-height:1.55;font-family:var(--f-display);font-weight:500}
.prose figure{margin:20px 0;padding:14px;border-radius:18px;background:var(--muted);border:2px solid var(--border)}
.prose figure img{display:block;margin:0 auto;max-width:100%;height:auto;border-radius:10px;background:#fff;cursor:zoom-in}
.prose figcaption{font-size:15px;margin-top:10px;line-height:1.5}
.prose figcaption .src{display:block;font-size:12.5px;color:var(--muted-fg);margin-top:4px;font-family:var(--f-mono)}
.prose figcaption .fn{font-family:var(--f-mono);font-size:12.5px;font-weight:600;color:var(--primary);margin-right:6px}
.cols{display:grid;grid-template-columns:1fr 1fr;gap:14px;margin:14px 0}
.cols > div{background:var(--muted);border-radius:16px;padding:12px 16px;border:2px solid var(--border);min-width:0}
.cols h4{font-family:var(--f-body);font-size:16px;margin-bottom:4px}
.tbl{overflow-x:auto;margin:14px 0}
.tbl table{border-collapse:collapse;width:100%;font-size:15px}
.tbl th,.tbl td{border-bottom:2px solid var(--border);padding:8px 10px;text-align:left;vertical-align:top}
.tbl th{font-family:var(--f-mono);font-size:12.5px;text-transform:uppercase;letter-spacing:.06em;color:var(--muted-fg)}
.recap{margin-top:34px;background:var(--green-soft);border:3px solid var(--green);border-radius:20px;padding:18px 22px;max-width:none}
.recap h2{border:0!important;margin:0 0 6px!important;padding:0!important;font-size:26px}
.recap ul{margin:0}
.quiz{margin-top:18px}
.quiz h2{border:0!important;margin:0 0 8px!important;padding:0!important;font-size:26px}
.quiz details{background:var(--muted);border:2px solid var(--border);border-radius:16px;padding:10px 16px;margin:8px 0}
.quiz summary{cursor:pointer;font-weight:700;min-height:32px}
.quiz details p{margin:8px 0 2px}
.pager{display:flex;justify-content:space-between;gap:12px;margin-top:22px;flex-wrap:wrap}
.btn{display:inline-flex;align-items:center;gap:8px;min-height:48px;padding:10px 18px;border-radius:14px;font-weight:700;text-decoration:none;cursor:pointer;
  border:3px solid var(--primary);background:var(--primary);color:var(--on-primary);box-shadow:0 5px 0 var(--primary-d);transition:transform .16s ease-out,box-shadow .16s ease-out}
.btn:hover{transform:translateY(2px);box-shadow:0 3px 0 var(--primary-d)}
.btn:active{transform:translateY(5px);box-shadow:none}
.btn.ghost{background:var(--card);color:var(--fg);border-color:var(--border);box-shadow:0 5px 0 var(--border)}
.btn.done{background:var(--green);border-color:var(--green);box-shadow:0 5px 0 #166534}
.btn svg{width:18px;height:18px}
.btn small{display:block;font-weight:400;font-size:12.5px;opacity:.85}
.donebar{display:flex;justify-content:center;margin-top:26px}

/* demos */
.demo{margin:20px 0;padding:16px;border-radius:18px;border:3px dashed var(--primary);background:var(--card)}
.demo .dh{display:flex;align-items:center;gap:8px;font-weight:700;margin-bottom:10px}
.demo .dh svg{width:20px;height:20px;color:var(--primary)}
.demo .row{display:flex;flex-wrap:wrap;gap:16px;align-items:center}
.demo canvas{max-width:100%;height:auto;border-radius:10px;border:2px solid var(--border);image-rendering:pixelated;background:#fff}
.demo label{display:flex;align-items:center;gap:10px;font-size:15px;flex-wrap:wrap}
.demo input[type=range]{width:200px;max-width:100%;accent-color:var(--primary)}
.demo output{font-family:var(--f-mono);font-variant-numeric:tabular-nums;min-width:3ch;font-weight:600}
.demo .note{font-size:14.5px;color:var(--muted-fg);margin-top:8px}
.demo .grid{display:grid;gap:3px}
.demo .grid span{display:grid;place-items:center;font-family:var(--f-mono);font-size:12px;border-radius:5px;aspect-ratio:1;min-width:26px;font-variant-numeric:tabular-nums}
.demo button.sm{min-height:40px;padding:6px 14px;border-radius:12px;border:2px solid var(--border);background:var(--card);cursor:pointer;font-weight:700}
.demo button.sm:hover{border-color:var(--primary)}

/* home */
.hero{padding:30px;margin-bottom:22px}
.hero h1{font-size:clamp(36px,6vw,64px);font-weight:800}
.hero h1 em{color:var(--primary);font-style:italic;font-weight:500}
.hero p{max-width:62ch;color:var(--muted-fg);font-size:18px}
.steps{display:grid;grid-template-columns:repeat(3,1fr);gap:14px;margin:18px 0}
.steps > div{padding:16px 18px;border-radius:18px;background:var(--muted);border:2px solid var(--border)}
.steps b{display:block;font-family:var(--f-display);font-size:21px}
.steps p{margin:4px 0 0;font-size:15px;color:var(--muted-fg)}
.parts{display:grid;gap:16px}
.part{padding:22px 24px;border-color:var(--pc)}
.part h2{font-size:28px}
.part .yrs{font-family:var(--f-mono);font-size:13px;color:var(--pc)}
.part p{color:var(--muted-fg);margin:6px 0 12px}
.chips{display:flex;flex-wrap:wrap;gap:8px}
.chips a{display:inline-flex;align-items:center;gap:6px;min-height:40px;padding:6px 12px;border-radius:12px;border:2px solid var(--pc);background:var(--ps);text-decoration:none;color:var(--fg);font-size:14px;font-weight:700}
.chips a.done{background:var(--green-soft);border-color:var(--green)}
.chips a:hover{transform:translateY(-2px)}
.chips a{transition:transform .15s ease-out}
.license{font-size:14px;color:var(--muted-fg);margin-top:22px;padding:16px 20px;border-radius:18px;border:2px solid var(--border);background:var(--card)}
.loading{padding:40px;text-align:center;color:var(--muted-fg)}

/* lightbox */
.lb{position:fixed;inset:0;z-index:50;background:rgba(30,27,75,.88);display:grid;place-items:center;padding:max(16px,env(safe-area-inset-top,0px)) max(16px,env(safe-area-inset-right,0px)) max(16px,env(safe-area-inset-bottom,0px)) max(16px,env(safe-area-inset-left,0px));cursor:zoom-out}
.lb img{max-width:100%;max-height:100%;background:#fff;border-radius:12px}

/* drawer for phones */
.scrim{display:none}
@media (max-width:960px){
  .shell{grid-template-columns:minmax(0,1fr)}
  .iconbtn{display:grid}
  .side{position:fixed;top:0;left:0;bottom:0;width:min(330px,86vw);max-height:none;z-index:40;border-radius:0 20px 20px 0;transform:translateX(-105%);transition:transform .25s ease-out;
    padding-top:calc(14px + env(safe-area-inset-top,0px));padding-left:max(14px,env(safe-area-inset-left,0px));padding-bottom:calc(14px + env(safe-area-inset-bottom,0px))}
  body.nav-open .side{transform:none}
  body.nav-open .scrim{display:block;position:fixed;inset:0;z-index:35;background:rgba(30,27,75,.45)}
  .bar{width:70px}
}
@media (max-width:640px){
  body{font-size:16.5px}
  .prose,.lesson-head,.hero{padding:20px 18px;border-radius:20px}
  .steps,.cols{grid-template-columns:1fr}
  .prose h2{font-size:26px}
  .brand{font-size:19px}
  .prog .txt{display:none}
}
</style>

<header class="topbar">
  <button class="iconbtn" id="menuBtn" aria-label="Mở mục lục" aria-expanded="false" aria-controls="side">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" aria-hidden="true"><path d="M4 6h16M4 12h16M4 18h16"/></svg></button>
  <a class="brand" href="#home">Học <em>Computer Vision</em></a>
  <div class="prog" title="Số chương đã đánh dấu học xong"><span class="txt">Tiến độ</span><div class="bar" aria-hidden="true"><i id="progBar"></i></div><span id="progTxt">0/44</span></div>
</header>
<div class="scrim" id="scrim"></div>
<div class="shell">
  <nav class="clay side" id="side" aria-label="Mục lục"></nav>
  <main id="main" tabindex="-1"><div class="loading">Đang tải…</div></main>
</div>

<script>
const PARTS={1:{name:"Xử lý ảnh 2D cổ điển",en:"Classical 2D Image Processing",yrs:"1960–1990",cls:"p1",desc:"Ảnh chỉ là một bảng số. Ta học cách cộng trừ, lọc, đo hình dạng, biến đổi, nén và phân nhóm những con số đó."},
2:{name:"Thị giác 3D cổ điển",en:"Classical 3D Computer Vision",yrs:"1980–2010",cls:"p2",desc:"Nhiều ảnh của cùng một cảnh: tìm điểm giống nhau, đo chuyển động, đo độ sâu, hiểu camera và dựng lại thế giới 3D."},
3:{name:"Deep learning cho thị giác",en:"Deep Learning for Computer Vision",yrs:"2012–2022",cls:"p3",desc:"Để máy tự học bộ lọc từ dữ liệu: từ một neuron đến CNN, rồi phân loại, phát hiện vật thể và phân vùng từng pixel."}};
const CH=[[1,1,"Ảnh là mảng số","Images as Arrays"],[2,1,"Số học trên ảnh","Image Arithmetic"],[3,1,"Ngưỡng, co và giãn","Thresholding, Erosion, and Dilation"],[4,1,"Loang màu và đếm vùng","Flood Fill and Connected Components"],[5,1,"Moment của ảnh","Image Moments"],[6,1,"Trị riêng và hình dạng","Eigenvectors and Eigenvalues of the Moment Covariance Matrix"],[7,1,"Đo khoảng cách trên lưới pixel","Distance Measures"],[8,1,"Biến đổi hình học","Geometric Transformations"],[9,1,"Warp ảnh và nội suy","Image Warping, Inverse Mapping, and Bilinear Interpolation"],[10,1,"Tích chập","Convolution"],[11,1,"Làm mờ và Gaussian pyramid","Smoothing and Gaussian Pyramids"],[12,1,"Đạo hàm và dò biên","Differentiation and Edge Detection"],[13,1,"Đạo hàm bậc hai và Laplacian","Second Derivatives and the Laplacian"],[14,1,"Bộ lọc phi tuyến","Nonlinear Filters"],[15,1,"Biến đổi Fourier","The Fourier Transform and Frequency-Domain Filtering"],[16,1,"Wavelet và Gabor","Wavelets and Gabor Filters"],[17,1,"Nén ảnh","Image Compression — Lossless and Lossy"],[18,1,"Không gian màu","Color Spaces"],[19,1,"Phân cụm","Clustering — k-Means, GMMs, and DBSCAN"],
[20,2,"Phát hiện và khớp đặc trưng","Feature Detection and Matching"],[21,2,"Optical flow","Optical Flow and Motion Estimation"],[22,2,"Stereo","Stereo Matching"],[23,2,"Khớp mô hình và RANSAC","Model Fitting, Robust Estimation, and RANSAC"],[24,2,"Hình học xạ ảnh","Projective Geometry"],[25,2,"Ghép ảnh panorama","Image Stitching and Mosaicking"],[26,2,"Ảnh được tạo ra thế nào","Image Formation"],[27,2,"Hiệu chuẩn camera","Camera Calibration"],[28,2,"Hình học epipolar","Epipolar Geometry"],[29,2,"Structure from Motion","Structure from Motion"],
[30,3,"Phép chiếu: ý tưởng trung tâm","Projection — The Central Idea"],[31,3,"Nền tảng mạng neuron","Neural Network Fundamentals"],[32,3,"Mạng nhiều lớp (MLP)","Multi-Layer Perceptrons"],[33,3,"Tối ưu hoá","Optimization"],[34,3,"Mạng tích chập (CNN)","Convolutional Neural Networks (CNNs)"],[35,3,"Huấn luyện CNN","Training a CNN"],[36,3,"Phân loại ảnh trong thực tế","Image Classification in Practice"],[37,3,"Các kiến trúc kinh điển","Classic Architectures"],[38,3,"Transfer learning","Transfer Learning"],[39,3,"Nhìn vào bên trong CNN","Visualizing and Understanding CNNs"],[40,3,"Phát hiện vật thể bằng cửa sổ trượt","Object Detection from Sliding Windows"],[41,3,"Phát hiện vật thể bằng hồi quy","Object Detection as Regression"],[42,3,"Phân vùng ngữ nghĩa","Semantic Segmentation"],[43,3,"Phân vùng thể hiện","Instance Segmentation"],[44,3,"Độ chính xác số và huấn luyện song song","Precision and Parallel Training"]];
const pad=n=>String(n).padStart(2,'0');
const esc=s=>String(s).replace(/[&<>"]/g,m=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[m]));
let FIGATTR={}; const cache={};
const KEY='cvintro-done-v1';
function getDone(){try{return new Set(JSON.parse(localStorage.getItem(KEY)||'[]'))}catch(e){return new Set()}}
function setDone(s){try{localStorage.setItem(KEY,JSON.stringify([...s]))}catch(e){}}
let done=getDone();

const IC={
 idea:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M9 18h6M10 22h4M12 2a7 7 0 0 0-4 12.7c.6.5 1 1.3 1 2.3h6c0-1 .4-1.8 1-2.3A7 7 0 0 0 12 2z"/></svg>',
 warn:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M10.3 3.9 1.8 18a2 2 0 0 0 1.7 3h17a2 2 0 0 0 1.7-3L13.7 3.9a2 2 0 0 0-3.4 0z"/><path d="M12 9v4M12 17h.01"/></svg>',
 tip:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M20 6 9 17l-5-5"/></svg>',
 play:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 20h9M16.5 3.5a2.1 2.1 0 0 1 3 3L7 19l-4 1 1-4z"/></svg>',
 home:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="m3 10 9-7 9 7v10a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"/><path d="M9 22V12h6v10"/></svg>',
 left:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="m15 18-6-6 6-6"/></svg>',
 right:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="m9 18 6-6-6-6"/></svg>',
 check:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M20 6 9 17l-5-5"/></svg>'
};

function renderSide(cur){
  let h=`<a class="homelink" href="#home">${IC.home}Trang đầu</a>`;
  [1,2,3].forEach(p=>{
    const list=CH.filter(c=>c[1]===p);
    const d=list.filter(c=>done.has(c[0])).length;
    h+=`<h2>Phần ${["I","II","III"][p-1]} · ${PARTS[p].name}<span>${d}/${list.length}</span></h2><ul class="navlist ${PARTS[p].cls}">`;
    list.forEach(c=>{h+=`<li><a href="#ch${pad(c[0])}" class="${done.has(c[0])?'done':''}" ${cur===c[0]?'aria-current="page"':''}><span class="n">${done.has(c[0])?'✓':c[0]}</span><span>${esc(c[2])}</span></a></li>`;});
    h+='</ul>';
  });
  document.getElementById('side').innerHTML=h;
  document.getElementById('progBar').style.width=(done.size/44*100)+'%';
  document.getElementById('progTxt').textContent=done.size+'/44';
}

function homeView(){
  const next=CH.find(c=>!done.has(c[0]))||CH[0];
  let h=`<div class="view"><section class="clay hero"><div class="eyebrow">Dựa trên sách của Stan Birchfield · arXiv:2609.39627 · CC BY 4.0</div>
  <h1>Học <em>Computer Vision</em> từ con số 0</h1>
  <p>44 bài học bằng tiếng Việt, viết cho người mới bắt đầu. Mỗi bài đi từ trực giác đến công thức rồi tới code, kèm 173 hình minh hoạ gốc của sách và vài thí nghiệm nhỏ bạn tự kéo thả được.</p>
  <div class="steps"><div><b>1. Đọc trực giác</b><p>Mỗi bài mở đầu bằng một hình dung đời thường, chưa cần công thức.</p></div><div><b>2. Xem hình, thử demo</b><p>Bấm vào hình để phóng to. Ô viền nét đứt là thí nghiệm tương tác.</p></div><div><b>3. Tự kiểm tra</b><p>Cuối bài có phần "Nhớ gì" và câu hỏi tự kiểm tra có đáp án ẩn.</p></div></div>
  <a class="btn" href="#ch${pad(next[0])}">${done.size?'Học tiếp':'Bắt đầu'}: Chương ${next[0]} · ${esc(next[2])} ${IC.right}</a></section><div class="parts">`;
  [1,2,3].forEach(p=>{
    const P=PARTS[p];
    h+=`<section class="clay part ${P.cls}"><div class="yrs">Phần ${["I","II","III"][p-1]} · ${P.yrs}</div><h2>${P.name}</h2><p>${P.desc}</p><div class="chips">`+
      CH.filter(c=>c[1]===p).map(c=>`<a href="#ch${pad(c[0])}" class="${done.has(c[0])?'done':''}">${done.has(c[0])?'✓ ':''}${c[0]}. ${esc(c[2])}</a>`).join('')+`</div></section>`;
  });
  h+=`</div><div class="license"><b>Nguồn và giấy phép.</b> Nội dung tiếng Việt do Claude viết lại cho người mới, dựa trên <i>Introduction to Computer Vision</i> của Stan Birchfield (<a href="https://arxiv.org/abs/2609.39627" target="_blank" rel="noopener">arXiv:2609.39627</a>, 2026). Toàn bộ hình minh hoạ lấy từ sách, phát hành theo giấy phép <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="noopener">CC BY 4.0</a>; hình đã được chuyển sang WebP, chú thích được viết lại bằng tiếng Việt. Một số ảnh chụp trong sách có nguồn riêng, ghi ngay dưới từng hình. Code đầy đủ của tác giả: <a href="https://sbirchfield.github.io/cvintro" target="_blank" rel="noopener">sbirchfield.github.io/cvintro</a>.</div></div>`;
  return h;
}

async function loadLesson(n){
  if(cache[n])return cache[n];
  const r=await fetch(`lessons/ch${pad(n)}.html`);
  if(!r.ok)throw new Error(r.status);
  return cache[n]=await r.text();
}

function decorate(root,n){
  let fi=0;
  root.querySelectorAll('figure[data-f]').forEach(f=>{
    fi++;
    const name=f.dataset.f, cap=f.querySelector('figcaption');
    const img=document.createElement('img');
    img.src=`fig/${name}.webp`; img.loading='lazy'; img.decoding='async';
    img.alt=cap?cap.textContent.trim():'Hình minh hoạ';
    f.prepend(img);
    if(cap){
      cap.insertAdjacentHTML('afterbegin',`<span class="fn">Hình ${n}.${fi}</span>`);
      const a=FIGATTR[name];
      cap.insertAdjacentHTML('beforeend',`<span class="src">Hình gốc: Birchfield (2026), CC BY 4.0${a?' · '+a:''}</span>`);
    }
  });
  root.querySelectorAll('.box').forEach(b=>{
    const k=['idea','warn','tip'].find(c=>b.classList.contains(c));
    const t=b.dataset.t||{idea:'Hình dung',warn:'Cạm bẫy',tip:'Mẹo'}[k];
    b.innerHTML=`${IC[k]}<div><b class="t">${t}</b>${b.innerHTML}</div>`;
  });
  root.querySelectorAll('pre code').forEach(c=>{c.innerHTML=c.innerHTML.replace(/(^|\n)(\s*#[^\n]*)/g,'$1<span class="c">$2</span>').replace(/(\s)(# [^\n]*)/g,'$1<span class="c">$2</span>');});
  root.querySelectorAll('.demo[data-demo]').forEach(d=>{const fn=DEMOS[d.dataset.demo]; if(fn){d.insertAdjacentHTML('afterbegin',`<div class="dh">${IC.play}${d.dataset.title||'Thử nghiệm'}</div>`);try{fn(d)}catch(e){console.error(e)}}});
}

async function lessonView(n){
  const c=CH[n-1], P=PARTS[c[1]], main=document.getElementById('main');
  main.innerHTML=`<div class="view"><div class="loading">Đang tải chương ${n}…</div></div>`;
  let body;
  try{body=await loadLesson(n)}catch(e){main.innerHTML=`<div class="view"><div class="clay loading">Không tải được chương ${n}. Kiểm tra kết nối rồi tải lại trang.</div></div>`;return}
  const prev=CH[n-2], next=CH[n];
  const isDone=done.has(n);
  main.innerHTML=`<div class="view"><header class="clay lesson-head ${P.cls}"><div class="eyebrow">Phần ${["I","II","III"][c[1]-1]} · ${P.name} · Chương ${n}/44</div>
    <h1>${esc(c[2])}</h1><div class="tags"><span class="pill">${esc(c[3])}</span></div></header>
    <article class="prose" id="prose">${body}</article>
    <div class="donebar"><button class="btn ${isDone?'done':'ghost'}" id="doneBtn" aria-pressed="${isDone}">${IC.check}${isDone?'Đã học xong chương này':'Đánh dấu đã học xong'}</button></div>
    <nav class="pager" aria-label="Chuyển chương">${prev?`<a class="btn ghost" href="#ch${pad(prev[0])}">${IC.left}<span><small>Chương ${prev[0]}</small>${esc(prev[2])}</span></a>`:'<span></span>'}
    ${next?`<a class="btn" href="#ch${pad(next[0])}"><span><small>Chương ${next[0]}</small>${esc(next[2])}</span>${IC.right}</a>`:`<a class="btn" href="#home">Về trang đầu ${IC.home}</a>`}</nav></div>`;
  const prose=document.getElementById('prose');
  decorate(prose,n);
  document.getElementById('doneBtn').onclick=e=>{
    if(done.has(n))done.delete(n);else done.add(n);
    setDone(done); const b=e.currentTarget, d=done.has(n);
    b.className='btn '+(d?'done':'ghost'); b.setAttribute('aria-pressed',d);
    b.innerHTML=IC.check+(d?'Đã học xong chương này':'Đánh dấu đã học xong'); renderSide(n);
  };
  typeset(prose);
}
function typeset(el){
  const go=()=>MathJax.typesetPromise([el]).catch(()=>{});
  if(window.MathJax&&MathJax.typesetPromise)go();
  else{const t=setInterval(()=>{if(window.MathJax&&MathJax.typesetPromise){clearInterval(t);go()}},200);setTimeout(()=>clearInterval(t),15000)}
}

async function route(){
  const h=location.hash.slice(1); const m=h.match(/^ch(\d{1,2})$/);
  const n=m?Math.min(44,Math.max(1,+m[1])):0;
  renderSide(n);
  document.body.classList.remove('nav-open'); document.getElementById('menuBtn').setAttribute('aria-expanded','false');
  if(n){await lessonView(n)}else{document.getElementById('main').innerHTML=homeView()}
  window.scrollTo(0,0);
  if(n){const a=document.querySelector('.navlist a[aria-current]');a&&a.scrollIntoView({block:'nearest'})}
}
document.getElementById('menuBtn').onclick=()=>{const o=document.body.classList.toggle('nav-open');document.getElementById('menuBtn').setAttribute('aria-expanded',o)};
document.getElementById('scrim').onclick=()=>{document.body.classList.remove('nav-open');document.getElementById('menuBtn').setAttribute('aria-expanded','false')};
document.addEventListener('keydown',e=>{if(e.key==='Escape'){const lb=document.querySelector('.lb');if(lb)lb.remove();document.body.classList.remove('nav-open')}});
document.addEventListener('click',e=>{
  const img=e.target.closest('.prose figure img');
  if(img){const lb=document.createElement('div');lb.className='lb';lb.setAttribute('role','dialog');lb.setAttribute('aria-label','Hình phóng to');lb.innerHTML=`<img src="${img.src}" alt="${esc(img.alt)}">`;lb.onclick=()=>lb.remove();document.body.appendChild(lb);return}
  const lb=e.target.closest('.lb'); if(lb)lb.remove();
});
window.addEventListener('hashchange',route);

/* ---------- interactive demos ---------- */
function rng(seed){return()=>{seed=(seed*1664525+1013904223)>>>0;return seed/4294967296}}
const DEMOS={
 pixels(d){ // ch1: hover a pixel to see its value
  const N=10,r=rng(7);let v=[];for(let y=0;y<N;y++)for(let x=0;x<N;x++){const dd=Math.hypot(x-4.5,y-4.5);v.push(Math.max(0,Math.min(255,Math.round(255-dd*48+r()*20))))}
  d.insertAdjacentHTML('beforeend',`<div class="row"><div class="grid" style="grid-template-columns:repeat(${N},1fr);width:min(420px,100%)">${v.map((p,i)=>`<span tabindex="0" data-i="${i}" style="background:rgb(${p},${p},${p});color:${p>130?'#1E1B4B':'#fff'}">${p}</span>`).join('')}</div>
   <div style="min-width:180px"><div class="mono" id="pxinfo">Rê chuột hoặc chạm vào một ô</div><p class="note">Mỗi ô là một pixel. 0 là đen, 255 là trắng. Ảnh bạn thấy chỉ là bảng số này được tô màu theo giá trị.</p></div></div>`);
  const info=d.querySelector('#pxinfo');
  d.querySelectorAll('.grid span').forEach(s=>{const show=()=>{const i=+s.dataset.i;info.innerHTML=`im[<b>${Math.floor(i/N)}</b>, <b>${i%N}</b>] = <b>${v[i]}</b><br><small>(hàng y, cột x)</small>`};s.onmouseenter=show;s.onfocus=show;s.onclick=show});
 },
 uint8(d){ // ch2: wrap vs saturate
  d.insertAdjacentHTML('beforeend',`<label>Giá trị pixel <input type="range" id="u-a" min="0" max="255" value="220"><output id="u-ao">220</output></label>
  <label>Cộng thêm <input type="range" id="u-b" min="0" max="200" value="80"><output id="u-bo">80</output></label>
  <div class="cols"><div><h4>NumPy uint8 (quay vòng)</h4><div class="row"><canvas id="u-c1" width="60" height="60"></canvas><span class="mono" id="u-r1"></span></div></div>
  <div><h4>cv2.add (bão hoà)</h4><div class="row"><canvas id="u-c2" width="60" height="60"></canvas><span class="mono" id="u-r2"></span></div></div></div>`);
  const a=d.querySelector('#u-a'),b=d.querySelector('#u-b');
  const paint=(c,v)=>{const x=c.getContext('2d');x.fillStyle=`rgb(${v},${v},${v})`;x.fillRect(0,0,60,60)};
  const up=()=>{const A=+a.value,B=+b.value,w=(A+B)%256,s=Math.min(255,A+B);d.querySelector('#u-ao').textContent=A;d.querySelector('#u-bo').textContent=B;
   d.querySelector('#u-r1').innerHTML=`${A}+${B} = ${A+B} → <b>${w}</b>${A+B>255?' (tối đi!)':''}`;d.querySelector('#u-r2').innerHTML=`${A}+${B} → <b>${s}</b>`;paint(d.querySelector('#u-c1'),w);paint(d.querySelector('#u-c2'),s)};
  a.oninput=b.oninput=up;up();
 },
 threshold(d){ // ch3
  const W=160,H=120,r=rng(3),img=new Uint8ClampedArray(W*H);
  for(let y=0;y<H;y++)for(let x=0;x<W;x++){let v=Math.hypot(x-80,y-60)<38?175:70;v+=(r()-.5)*90;if(r()<.02)v=r()<.5?0:255;img[y*W+x]=v}
  d.insertAdjacentHTML('beforeend',`<div class="row"><canvas id="t-a" width="${W}" height="${H}" style="width:240px"></canvas><canvas id="t-b" width="${W}" height="${H}" style="width:240px"></canvas></div>
   <label style="margin-top:10px">Ngưỡng t <input type="range" id="t-t" min="0" max="255" value="128"><output id="t-o">128</output></label>
   <label>Làm sạch <select id="t-m"><option value="none">Không</option><option value="erode">Co (erode)</option><option value="dilate">Giãn (dilate)</option><option value="open">Mở (co rồi giãn)</option></select></label>
   <p class="note">Trái: ảnh xám có nhiễu. Phải: pixel lớn hơn t thành trắng. Kéo t quá thấp hoặc quá cao để thấy hình tròn biến mất.</p>`);
  const put=(c,a)=>{const x=c.getContext('2d'),id=x.createImageData(W,H);for(let i=0;i<W*H;i++){id.data[i*4]=id.data[i*4+1]=id.data[i*4+2]=a[i];id.data[i*4+3]=255}x.putImageData(id,0,0)};
  const morph=(a,mode)=>{const o=new Uint8ClampedArray(W*H);for(let y=0;y<H;y++)for(let x=0;x<W;x++){let mn=255,mx=0;for(let j=-1;j<=1;j++)for(let i=-1;i<=1;i++){const yy=Math.min(H-1,Math.max(0,y+j)),xx=Math.min(W-1,Math.max(0,x+i)),v=a[yy*W+xx];mn=Math.min(mn,v);mx=Math.max(mx,v)}o[y*W+x]=mode==='erode'?mn:mx}return o};
  put(d.querySelector('#t-a'),img);
  const up=()=>{const t=+d.querySelector('#t-t').value;d.querySelector('#t-o').textContent=t;let b=img.map(v=>v>t?255:0);const m=d.querySelector('#t-m').value;
   if(m==='erode')b=morph(b,'erode');if(m==='dilate')b=morph(b,'dilate');if(m==='open')b=morph(morph(b,'erode'),'dilate');put(d.querySelector('#t-b'),b)};
  d.querySelector('#t-t').oninput=up;d.querySelector('#t-m').onchange=up;up();
 },
 conv(d){ // ch10: step through a 3x3 convolution
  const N=7,r=rng(11),I=[];for(let y=0;y<N;y++)for(let x=0;x<N;x++)I.push(x<3?20:200+Math.round(r()*10));
  const K={"Làm mờ (box)":[1,1,1,1,1,1,1,1,1].map(v=>v/9),"Sobel x (biên dọc)":[-1,0,1,-2,0,2,-1,0,1],"Làm nét":[0,-1,0,-1,5,-1,0,-1,0]};
  d.insertAdjacentHTML('beforeend',`<label>Kernel <select id="c-k">${Object.keys(K).map(k=>`<option>${k}</option>`).join('')}</select></label>
   <div class="row" style="margin-top:10px;align-items:flex-start"><div><div class="mono note">Ảnh vào I (7×7)</div><div class="grid" id="c-in" style="grid-template-columns:repeat(${N},1fr);width:min(300px,100%)"></div></div>
   <div><div class="mono note">Kết quả (5×5, bỏ viền)</div><div class="grid" id="c-out" style="grid-template-columns:repeat(5,1fr);width:min(220px,100%)"></div></div></div>
   <div class="row" style="margin-top:10px"><button class="sm" id="c-step">Bước tiếp</button><button class="sm" id="c-all">Chạy hết</button><span class="mono" id="c-eq" style="font-size:13px"></span></div>
   <p class="note">Cửa sổ 3×3 (viền cam) trượt qua ảnh. Ở mỗi vị trí: nhân từng cặp số rồi cộng lại, được một pixel kết quả. Với kernel đối xứng như thế này, tích chập và tương quan cho cùng kết quả.</p>`);
  let pos=0,out=Array(25).fill(null);
  const draw=()=>{const q=Math.min(pos,24),cy=Math.floor(q/5)+1,cx=q%5+1;
   d.querySelector('#c-in').innerHTML=I.map((v,i)=>{const y=Math.floor(i/N),x=i%N,inw=Math.abs(y-cy)<=1&&Math.abs(x-cx)<=1;return `<span style="background:rgb(${v},${v},${v});color:${v>120?'#1E1B4B':'#fff'};${inw?'outline:3px solid var(--accent);outline-offset:-2px':''}">${v}</span>`}).join('');
   d.querySelector('#c-out').innerHTML=out.map((v,i)=>{if(v===null)return `<span style="background:var(--muted)"></span>`;const g=Math.max(0,Math.min(255,Math.round(Math.abs(v))));return `<span style="background:rgb(${g},${g},${g});color:${g>120?'#1E1B4B':'#fff'};${i===pos-1?'outline:3px solid var(--primary);outline-offset:-2px':''}">${Math.round(v)}</span>`}).join('')};
  const step=()=>{if(pos>=25){pos=0;out.fill(null)}const k=K[d.querySelector('#c-k').value],cy=Math.floor(pos/5)+1,cx=pos%5+1;let s=0,terms=[];
   for(let j=-1;j<=1;j++)for(let i=-1;i<=1;i++){const kv=k[(j+1)*3+i+1],iv=I[(cy+j)*N+cx+i];s+=kv*iv;if(kv)terms.push(`${+kv.toFixed(2)}×${iv}`)}
   out[pos]=s;d.querySelector('#c-eq').textContent=(terms.length>4?terms.slice(0,4).join(' + ')+' + …':terms.join(' + '))+' = '+Math.round(s);pos++;draw()};
  d.querySelector('#c-step').onclick=step;d.querySelector('#c-all').onclick=()=>{pos=0;out.fill(null);for(let i=0;i<25;i++)step()};
  d.querySelector('#c-k').onchange=()=>{pos=0;out.fill(null);d.querySelector('#c-eq').textContent='';draw()};draw();
 },
 ransac(d){ // ch23
  const r=rng(5),pts=[];for(let i=0;i<40;i++){const x=r()*10;pts.push([x,0.6*x+1+(r()-.5)*.6])}for(let i=0;i<14;i++)pts.push([r()*10,r()*9]);
  d.insertAdjacentHTML('beforeend',`<canvas id="r-c" width="520" height="320" style="width:100%;max-width:520px"></canvas>
   <div class="row" style="margin-top:8px"><button class="sm" id="r-s">Thử 1 lần</button><button class="sm" id="r-50">Thử 50 lần</button><button class="sm" id="r-0">Làm lại</button><span class="mono" id="r-i" style="font-size:13px"></span></div>
   <p class="note">Xám: điểm dữ liệu (có 14 điểm rác). Đường đỏ nét đứt: least squares, bị điểm rác kéo lệch. Mỗi lần thử: chọn ngẫu nhiên 2 điểm, vẽ đường qua chúng, đếm số điểm nằm gần (inlier). Đường xanh: lần thử có nhiều inlier nhất.</p>`);
  const c=d.querySelector('#r-c'),x=c.getContext('2d'),S=([a,b])=>[30+a*48,300-b*30];
  const n=pts.length,mx=pts.reduce((s,p)=>s+p[0],0)/n,my=pts.reduce((s,p)=>s+p[1],0)/n;let sxy=0,sxx=0;pts.forEach(p=>{sxy+=(p[0]-mx)*(p[1]-my);sxx+=(p[0]-mx)**2});const ls=[sxy/sxx,my-sxy/sxx*mx];
  let best=null,tries=0,last=null;
  const css=v=>getComputedStyle(document.documentElement).getPropertyValue(v).trim();
  const line=(m,b,col,dash)=>{x.setLineDash(dash||[]);x.strokeStyle=col;x.lineWidth=3;x.beginPath();let p=S([0,b]);x.moveTo(p[0],p[1]);p=S([10,m*10+b]);x.lineTo(p[0],p[1]);x.stroke();x.setLineDash([])};
  const draw=()=>{x.fillStyle='#fff';x.fillRect(0,0,520,320);x.strokeStyle=css('--border');x.lineWidth=1;x.strokeRect(30,0,480,300);
   pts.forEach((p,i)=>{const q=S(p);x.fillStyle=best&&best.inl.includes(i)?css('--green'):'#94A3B8';x.beginPath();x.arc(q[0],q[1],4,0,7);x.fill()});
   line(ls[0],ls[1],css('--accent'),[8,6]);if(last)line(last.m,last.b,'rgba(79,70,229,.35)');if(best)line(best.m,best.b,css('--green'));
   if(last){last.ij.forEach(i=>{const q=S(pts[i]);x.strokeStyle=css('--primary');x.lineWidth=2.5;x.beginPath();x.arc(q[0],q[1],8,0,7);x.stroke()})}
   d.querySelector('#r-i').textContent=tries?`Đã thử ${tries} lần · tốt nhất: ${best.inl.length}/${n} inlier`:'' };
  const one=()=>{let i=Math.floor(r()*n),j=Math.floor(r()*n);if(i===j)j=(j+1)%n;const[a,b]=[pts[i],pts[j]];if(Math.abs(b[0]-a[0])<1e-6)return;const m=(b[1]-a[1])/(b[0]-a[0]),bb=a[1]-m*a[0];
   const inl=[];pts.forEach((p,k)=>{if(Math.abs(p[1]-(m*p[0]+bb))/Math.sqrt(1+m*m)<0.35)inl.push(k)});tries++;last={m,b:bb,ij:[i,j]};if(!best||inl.length>best.inl.length)best={m,b:bb,inl}};
  d.querySelector('#r-s').onclick=()=>{one();draw()};d.querySelector('#r-50').onclick=()=>{for(let k=0;k<50;k++)one();draw()};d.querySelector('#r-0').onclick=()=>{best=null;tries=0;last=null;draw()};draw();
 },
 sigmoid(d){ // ch31
  d.insertAdjacentHTML('beforeend',`<canvas id="s-c" width="520" height="220" style="width:100%;max-width:520px"></canvas>
   <label>Điểm số z <input type="range" id="s-z" min="-6" max="6" step="0.1" value="1.5"><output id="s-zo"></output></label>
   <label>Nhãn đúng y <select id="s-y"><option value="1">1 (dương)</option><option value="0">0 (âm)</option></select></label>
   <p class="mono" id="s-r" style="margin:6px 0 0"></p><p class="note">Sigmoid ép mọi z về khoảng (0,1) để đọc như xác suất. Loss nhỏ khi mô hình tự tin và đúng, rất lớn khi tự tin mà sai.</p>`);
  const c=d.querySelector('#s-c'),x=c.getContext('2d'),sg=z=>1/(1+Math.exp(-z));const css=v=>getComputedStyle(document.documentElement).getPropertyValue(v).trim();
  const X=z=>30+(z+6)/12*470,Y=p=>200-p*180;
  const up=()=>{const z=+d.querySelector('#s-z').value,y=+d.querySelector('#s-y').value,p=sg(z),L=-(y*Math.log(p)+(1-y)*Math.log(1-p));
   d.querySelector('#s-zo').textContent=z.toFixed(1);x.fillStyle='#fff';x.fillRect(0,0,520,220);x.strokeStyle=css('--border');x.lineWidth=1;x.beginPath();x.moveTo(30,Y(.5));x.lineTo(500,Y(.5));x.moveTo(X(0),10);x.lineTo(X(0),205);x.stroke();
   x.fillStyle=css('--muted-fg');x.font='12px JetBrains Mono, monospace';x.fillText('0.5',2,Y(.5)+4);x.fillText('1',14,Y(1)+4);x.fillText('0',14,Y(0)+4);x.fillText('z',505,Y(.5)+4);
   x.strokeStyle=css('--primary');x.lineWidth=3;x.beginPath();for(let k=0;k<=100;k++){const zz=-6+k*.12;k?x.lineTo(X(zz),Y(sg(zz))):x.moveTo(X(zz),Y(sg(zz)))}x.stroke();
   x.fillStyle=css('--accent');x.beginPath();x.arc(X(z),Y(p),7,0,7);x.fill();
   d.querySelector('#s-r').innerHTML=`p = σ(${z.toFixed(1)}) = <b>${p.toFixed(3)}</b> · loss BCE = <b>${L.toFixed(3)}</b>`};
  d.querySelector('#s-z').oninput=up;d.querySelector('#s-y').onchange=up;up();
 }
};

fetch('figattr.json').then(r=>r.json()).then(j=>{FIGATTR=j}).catch(()=>{}).finally(route);
</script>

</body></html>
