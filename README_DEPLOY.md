<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>智绘量子｜量子力学 AI 教学仿真平台</title>
  <meta name="description" content="智绘量子——基于 Python 语言的量子力学 AI 教学仿真平台，融合量子仿真、AI 助教、PINN 求解与多端入口。" />
  <style>
    :root{
      --blue:#1f64ff; --cyan:#19d3ff; --deep:#0b1638; --ink:#172033; --muted:#64748b;
      --bg:#f6f9ff; --card:#ffffff; --line:#dbe7ff; --soft:#edf5ff; --purple:#7c3aed;
      --radius:28px; --shadow:0 24px 70px rgba(31,100,255,.14);
    }
    *{box-sizing:border-box} html{scroll-behavior:smooth} body{margin:0;font-family:-apple-system,BlinkMacSystemFont,"Segoe UI","PingFang SC","Microsoft YaHei",Arial,sans-serif;background:var(--bg);color:var(--ink);line-height:1.7;}
    a{text-decoration:none;color:inherit}.wrap{width:min(1180px,calc(100% - 40px));margin:0 auto}.nav{position:sticky;top:0;z-index:30;background:rgba(246,249,255,.86);backdrop-filter:blur(18px);border-bottom:1px solid rgba(219,231,255,.9)}
    .nav-inner{height:74px;display:flex;align-items:center;justify-content:space-between}.brand{display:flex;align-items:center;gap:12px;font-weight:900;font-size:22px}.brand img{width:42px;height:42px;border-radius:14px;box-shadow:0 10px 25px rgba(31,100,255,.16)}
    .links{display:flex;gap:26px;font-size:14px;color:#40516f;font-weight:700}.links a:hover{color:var(--blue)}.nav-btn{background:#0f172a;color:#fff;padding:10px 18px;border-radius:999px;font-size:14px;font-weight:800}
    .hero{position:relative;overflow:hidden;padding:82px 0 70px;background:radial-gradient(circle at 10% 20%,rgba(25,211,255,.20),transparent 34%),radial-gradient(circle at 85% 12%,rgba(124,58,237,.16),transparent 28%),linear-gradient(180deg,#ffffff 0%,#f5f9ff 100%)}
    .hero-grid{display:grid;grid-template-columns:1.02fr .98fr;gap:48px;align-items:center}.eyebrow{display:inline-flex;align-items:center;gap:9px;padding:8px 14px;border:1px solid var(--line);border-radius:999px;background:rgba(255,255,255,.78);color:#2451b8;font-weight:800;font-size:13px}.dot{width:8px;height:8px;background:#0fd5ff;border-radius:999px;box-shadow:0 0 0 6px rgba(15,213,255,.13)}
    h1{margin:22px 0 14px;font-size:clamp(58px,8vw,112px);line-height:.95;letter-spacing:-.08em;font-weight:950;color:#071a45}.subtitle{font-size:clamp(22px,3vw,38px);line-height:1.18;font-weight:900;margin:0 0 20px;background:linear-gradient(120deg,#0d50f5,#00a8ff,#7c3aed);-webkit-background-clip:text;color:transparent}.lead{font-size:18px;color:#52627f;max-width:620px;margin:0 0 30px}.hero-actions{display:flex;gap:14px;flex-wrap:wrap}.btn{display:inline-flex;align-items:center;justify-content:center;padding:14px 22px;border-radius:16px;font-weight:900;border:1px solid transparent}.btn.primary{background:linear-gradient(135deg,#1f64ff,#10b8ff);color:white;box-shadow:0 18px 40px rgba(31,100,255,.25)}.btn.ghost{background:#fff;border-color:var(--line);color:#24405f}.hero-card{position:relative}.shot{display:block;width:100%;border-radius:26px;box-shadow:var(--shadow);border:1px solid rgba(255,255,255,.9);background:#fff}.hero-card:before{content:"";position:absolute;inset:28px -18px -24px 28px;border-radius:28px;background:linear-gradient(135deg,rgba(31,100,255,.16),rgba(25,211,255,.1));z-index:-1}.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:14px;margin-top:26px}.stat{background:#fff;border:1px solid var(--line);border-radius:18px;padding:16px 18px}.stat b{display:block;font-size:24px;color:#0d50f5}.stat span{font-size:13px;color:#687790;font-weight:700}
    section{padding:82px 0}.section-head{margin-bottom:32px}.kicker{color:var(--blue);font-weight:950;font-size:14px;letter-spacing:.08em;text-transform:uppercase}.title{font-size:clamp(30px,4vw,48px);line-height:1.12;margin:8px 0 10px;font-weight:950;letter-spacing:-.04em;color:#0b1737}.desc{font-size:17px;color:var(--muted);max-width:760px}.grid-3{display:grid;grid-template-columns:repeat(3,1fr);gap:20px}.pain{background:#fff;border:1px solid var(--line);border-radius:24px;padding:26px;box-shadow:0 12px 36px rgba(40,78,150,.06)}.pain .num{width:42px;height:42px;border-radius:14px;background:var(--soft);display:grid;place-items:center;color:var(--blue);font-weight:950;margin-bottom:16px}.pain h3{font-size:20px;margin:0 0 8px}.pain p{margin:0;color:#66758d;font-size:15px}.case{background:#071531;color:white;border-radius:34px;padding:36px;display:grid;grid-template-columns:1fr .95fr;gap:34px;align-items:center;overflow:hidden;position:relative}.case:after{content:"";position:absolute;width:420px;height:420px;background:rgba(25,211,255,.18);border-radius:50%;filter:blur(70px);right:-120px;top:-120px}.case>*{position:relative;z-index:1}.case .title{color:white}.case .desc{color:#b7c6e4}.steps{display:grid;gap:12px;margin-top:24px}.step{display:grid;grid-template-columns:42px 1fr;gap:14px;align-items:start;padding:14px;border:1px solid rgba(255,255,255,.12);background:rgba(255,255,255,.06);border-radius:18px}.step b{width:42px;height:42px;border-radius:14px;background:rgba(25,211,255,.18);display:grid;place-items:center;color:#57e4ff}.step h4{margin:0 0 2px}.step p{margin:0;color:#b7c6e4;font-size:14px}.image-panel{background:white;border-radius:24px;padding:10px;box-shadow:0 18px 48px rgba(0,0,0,.22)}
    .modules-wrap{display:grid;grid-template-columns:1.05fr .95fr;gap:30px;align-items:start}.module-shot{background:#fff;border:1px solid var(--line);border-radius:28px;padding:12px;box-shadow:var(--shadow);position:sticky;top:94px}.module-list{display:grid;grid-template-columns:1fr 1fr;gap:14px}.module{background:#fff;border:1px solid var(--line);border-radius:20px;padding:18px}.module small{display:inline-block;color:var(--blue);font-weight:900;margin-bottom:5px}.module h3{margin:0 0 6px;font-size:18px}.module p{margin:0;color:#66758d;font-size:14px}.ai{background:linear-gradient(135deg,#0b1638,#101f4e);color:white;overflow:hidden}.ai-grid{display:grid;grid-template-columns:.95fr 1.05fr;gap:34px;align-items:center}.ai .title{color:white}.ai .desc{color:#c2d0ef}.chips{display:flex;flex-wrap:wrap;gap:10px;margin:22px 0}.chip{padding:9px 13px;border-radius:999px;background:rgba(255,255,255,.09);border:1px solid rgba(255,255,255,.13);font-weight:800;font-size:13px;color:#dfe9ff}.ai img{box-shadow:0 24px 60px rgba(0,0,0,.35)}
    .access{background:#fff}.access-grid{display:grid;grid-template-columns:1fr 1fr;gap:28px}.access-card{background:linear-gradient(180deg,#ffffff,#f8fbff);border:1px solid var(--line);border-radius:28px;padding:26px;box-shadow:0 14px 44px rgba(31,100,255,.08)}.access-card h3{margin:0 0 8px;font-size:24px}.tag{display:inline-flex;padding:5px 10px;border-radius:999px;background:var(--soft);color:var(--blue);font-weight:900;font-size:12px;margin-bottom:14px}.access-card p{color:#64748b;margin:0 0 14px}.access-card ul{margin:0;padding-left:20px;color:#485971}.final{padding:80px 0;background:linear-gradient(135deg,#1f64ff,#11bbff);color:white;text-align:center}.final h2{font-size:44px;line-height:1.1;margin:0 0 12px}.final p{margin:0 auto 26px;max-width:720px;color:#e6f6ff}.final .btn{background:#fff;color:#0d50f5}.footer{padding:30px 0;color:#697891;font-size:14px;background:#fff;border-top:1px solid var(--line)}.footer .wrap{display:flex;justify-content:space-between;gap:16px;flex-wrap:wrap}
    @media(max-width:900px){.links{display:none}.hero-grid,.case,.modules-wrap,.ai-grid,.access-grid{grid-template-columns:1fr}.grid-3{grid-template-columns:1fr}.module-shot{position:static}.module-list{grid-template-columns:1fr}h1{font-size:64px}.stats{grid-template-columns:1fr}.hero{padding-top:52px}.wrap{width:min(100% - 28px,1180px)}}
  </style>
</head>
<body>
  <nav class="nav">
    <div class="wrap nav-inner">
      <a class="brand" href="#top"><img src="assets/logo.webp" alt="智绘量子 Logo"><span>智绘量子</span></a>
      <div class="links"><a href="#pain">教学痛点</a><a href="#case">案例</a><a href="#modules">仿真模块</a><a href="#ai">量子小智</a><a href="#access">使用入口</a></div>
      <a class="nav-btn" href="#access">获取平台</a>
    </div>
  </nav>

  <header id="top" class="hero">
    <div class="wrap hero-grid">
      <div>
        <span class="eyebrow"><span class="dot"></span>基于 Python 语言的量子力学 AI 教学仿真平台</span>
        <h1>智绘量子</h1>
        <p class="subtitle">把抽象的量子态，变成可观察、可交互、可追问的学习过程。</p>
        <p class="lead">平台围绕量子力学核心模型，集成二维曲线、三维等概率密度面、动态波包演化、PINN 求解与 AI 学习助手，服务课堂演示、课后探究与自主学习。</p>
        <div class="hero-actions">
          <a class="btn primary" href="#access">获取 Windows 版</a>
          <a class="btn ghost" href="#modules">浏览仿真模块</a>
        </div>
        <div class="stats">
          <div class="stat"><b>8</b><span>核心仿真主题</span></div>
          <div class="stat"><b>AI</b><span>页面感知助教</span></div>
          <div class="stat"><b>4</b><span>独立使用入口</span></div>
        </div>
      </div>
      <div class="hero-card"><img class="shot" src="assets/hero.webp" alt="智绘量子主界面截图"></div>
    </div>
  </header>

  <section id="pain">
    <div class="wrap">
      <div class="section-head"><span class="kicker">Teaching Pain Points</span><h2 class="title">不是多做几个图，而是解决量子力学教学的三个卡点</h2><p class="desc">网页内容不再堆概念，而是直接说明智绘量子为什么有用：学生看不见、看不懂、问不清的问题，要通过仿真和 AI 一起解决。</p></div>
      <div class="grid-3">
        <div class="pain"><div class="num">01</div><h3>量子概念不可直接观察</h3><p>波函数、概率密度、隧穿效应和原子轨道很抽象，学生容易停留在公式记忆，缺少物理图像。</p></div>
        <div class="pain"><div class="num">02</div><h3>公式、参数和图像割裂</h3><p>传统课堂里推导、计算、画图常常分开，学生难以理解参数变化如何影响量子态分布。</p></div>
        <div class="pain"><div class="num">03</div><h3>仿真结果缺少即时解释</h3><p>学生看到图像后仍会追问“为什么这样”，需要能结合当前页面上下文回答的学习助手。</p></div>
      </div>
    </div>
  </section>

  <section id="case">
    <div class="wrap case">
      <div>
        <span class="kicker">Example</span><h2 class="title">以“一维深势阱”为例，把一个知识点讲透</h2><p class="desc">平台不是只展示静态图片，而是让学生从参数设置、数值求解、图像观察到 AI 追问，完整理解量子隧穿与束缚态波函数。</p>
        <div class="steps">
          <div class="step"><b>1</b><div><h4>设置势阱参数</h4><p>调整势阱中心、宽度、深度、网格点数和能级。</p></div></div>
          <div class="step"><b>2</b><div><h4>观察求解结果</h4><p>生成能级位置、波函数曲线和经典/量子概率密度对比。</p></div></div>
          <div class="step"><b>3</b><div><h4>呼出量子小智追问</h4><p>围绕当前页面询问“为什么势阱外波函数没有立刻变成 0”。</p></div></div>
        </div>
      </div>
      <div class="image-panel"><img class="shot" src="assets/modules.webp" alt="八大仿真模块截图合集"></div>
    </div>
  </section>

  <section id="modules">
    <div class="wrap">
      <div class="section-head"><span class="kicker">Simulation Modules</span><h2 class="title">八大仿真主题，覆盖核心量子模型</h2><p class="desc">保留关键截图合集，删掉大量重复大图，页面更轻，但仍能让评委看到平台是真实可运行的。</p></div>
      <div class="modules-wrap">
        <div class="module-shot"><img class="shot" src="assets/modules.webp" alt="智绘量子八大模块真实截图"></div>
        <div class="module-list">
          <div class="module"><small>3D ORBITAL</small><h3>等概率密度面 · 物理视角</h3><p>用 n、l、m 展示氢原子轨道相位和概率密度空间分布。</p></div>
          <div class="module"><small>3D ORBITAL</small><h3>等概率密度面 · 化学视角</h3><p>输入 1s、2p、3d 等轨道符号，生成化学视角轨道形态。</p></div>
          <div class="module"><small>SCHRODINGER</small><h3>一维深势阱</h3><p>调节宽度、深度和能级，对比经典与量子概率密度。</p></div>
          <div class="module"><small>HERMITE</small><h3>一维谐振子</h3><p>观察量子数和势场强度对波函数、能量、节点的影响。</p></div>
          <div class="module"><small>HYDROGEN</small><h3>氢原子径向波函数</h3><p>展示 Rnl(r) 与径向概率密度，理解径向节点和概率峰。</p></div>
          <div class="module"><small>TIME DEPENDENT</small><h3>含时薛定谔方程</h3><p>模拟波包遇到势垒时的反射、透射和隧穿演化。</p></div>
          <div class="module"><small>PINN</small><h3>PINN 求解器</h3><p>展示训练损失、波函数实虚部和概率密度拟合过程。</p></div>
          <div class="module"><small>2D POTENTIAL</small><h3>二维势场求解</h3><p>支持二维势阱、谐振子、量子台球等概率密度等高图。</p></div>
        </div>
      </div>
    </div>
  </section>

  <section id="ai" class="ai">
    <div class="wrap ai-grid">
      <div>
        <span class="kicker">AI Assistant</span><h2 class="title">量子小智不是聊天框，而是嵌在仿真页面里的学习助手</h2><p class="desc">右上角 AI 悬浮按钮可随时唤出量子小智。它会读取当前页面标题、参数、结果和知识点导航，帮助用户解释图像、总结知识、生成检测题。</p>
        <div class="chips"><span class="chip">页面上下文感知</span><span class="chip">总结知识</span><span class="chip">出三道题</span><span class="chip">常见问题</span><span class="chip">支持图文提问</span></div>
      </div>
      <img class="shot" src="assets/ai_cases.webp" alt="量子小智总结知识、出题检测、解释图像截图">
    </div>
  </section>

  <section id="access" class="access">
    <div class="wrap">
      <div class="section-head"><span class="kicker">Access</span><h2 class="title">四种独立入口，降低不同用户的使用门槛</h2><p class="desc">Windows、Skill、FastAPI 和小程序不是互相依赖的包装，而是面向不同使用场景的独立入口。</p></div>
      <div style="margin-bottom:28px"><img class="shot" src="assets/access.webp" alt="Windows、Skill、API、小程序入口展示"></div>
      <div class="access-grid">
        <div class="access-card"><span class="tag">本地完整体验</span><h3>Windows 主程序</h3><p>适合教师课堂演示和学生本地学习，保留完整仿真模块、AI 悬浮按钮与教学说明。</p><ul><li>可直接启动平台主界面</li><li>适合线下答辩和课堂展示</li></ul></div>
        <div class="access-card"><span class="tag">Agent 使用入口</span><h3>AI Skill</h3><p>用户一句话调用 Skill，让 Agent 打开主程序，并按教师或学生身份生成引导内容。</p><ul><li>教师：教案、演示环节、课堂提问</li><li>学生：知识讲解、练习、易错点</li></ul></div>
        <div class="access-card"><span class="tag">系统集成入口</span><h3>FastAPI API</h3><p>将核心功能服务化，便于网页端、小程序、教学平台或其他系统调用。</p><ul><li>提供 /docs 接口文档</li><li>支持 assistant、orbitals、schrodinger 等接口</li></ul></div>
        <div class="access-card"><span class="tag">移动端轻量入口</span><h3>微信小程序</h3><p>面向手机端碎片化学习，按课堂讲解顺序组织八个核心模块。</p><ul><li>首页、模块列表、AI 答疑</li><li>二维码暂未发布，可后续替换</li></ul></div>
      </div>
    </div>
  </section>

  <section class="final">
    <div class="wrap"><h2>开始使用智绘量子</h2><p>轻量版网页只保留关键真实截图和核心说明，适合直接上传 GitHub Pages，不再因为大量原图导致部署超时。</p><a class="btn" href="#access">查看获取方式</a></div>
  </section>

  <footer class="footer"><div class="wrap"><strong>智绘量子｜基于 Python 语言的量子力学 AI 教学仿真平台</strong><span>Lightweight GitHub Pages Edition</span></div></footer>
</body>
</html>
