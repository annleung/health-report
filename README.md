<!DOCTYPE html>
<html lang="zh">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1">
<title>健康档案</title>
<style>
  * { margin:0; padding:0; box-sizing:border-box; }
  body {
    font-family: -apple-system,'PingFang SC',sans-serif;
    background: #f5c8d8;
    display:flex; justify-content:center; align-items:center; min-height:100vh;
  }
  .phone {
    width:375px; height:780px; background:#fff0f3;
    border-radius:40px; box-shadow:0 20px 60px rgba(0,0,0,0.2);
    overflow:hidden; position:relative; display:flex; flex-direction:column;
  }
  .header {
    background:linear-gradient(135deg,#ff6b9d,#ffa0c0);
    padding:18px 20px 14px; color:#fff; flex-shrink:0;
  }
  .header-top { display:flex; justify-content:space-between; align-items:center; }
  .greeting { font-size:13px; opacity:.85; }
  .username { font-size:18px; font-weight:700; margin-top:2px; }
  .avatar { width:42px; height:42px; border-radius:50%; background:rgba(255,255,255,0.25); border:2px solid #fff; display:flex; align-items:center; justify-content:center; font-size:22px; }
  .last-check { margin-top:10px; background:rgba(255,255,255,0.2); border-radius:10px; padding:7px 12px; display:flex; align-items:center; gap:6px; font-size:12px; }
  .last-check strong { font-size:13px; }
  .content { flex:1; overflow-y:auto; overflow-x:hidden; padding:0 0 62px; }
  .content::-webkit-scrollbar { display:none; }
  .summary { display:flex; gap:8px; padding:12px 16px 0; }
  .stat-card { flex:1; border-radius:14px; padding:10px 8px; text-align:center; background:#fff; box-shadow:0 2px 10px rgba(255,107,157,.1); }
  .stat-num { font-size:22px; font-weight:700; }
  .stat-label { font-size:10px; color:#aaa; margin-top:2px; }
  .normal .stat-num { color:#4cd97b; }
  .abnormal .stat-num { color:#ff6b6b; }
  .unchecked .stat-num { color:#c0c0c0; }

  .body-section { position:relative; margin:8px auto 0; width:340px; height:415px; }

  .dot {
    position:absolute; width:20px; height:20px; border-radius:50%;
    border:2.5px solid #fff; cursor:pointer;
    display:flex; align-items:center; justify-content:center;
    font-size:9px; color:#fff; font-weight:700;
    box-shadow:0 2px 8px rgba(0,0,0,.18);
    transition:transform .15s; z-index:10;
    transform:translate(-50%,-50%);
  }
  .dot:active { transform:translate(-50%,-50%) scale(1.3); }
  .dot.normal { background:#4cd97b; }
  .dot.abnormal { background:#ff6b6b; animation:pulse 1.5s infinite; }
  .dot.unchecked { background:#c8c8c8; }
  @keyframes pulse {
    0%,100%{box-shadow:0 2px 8px rgba(255,107,107,.3);}
    50%{box-shadow:0 0 0 7px rgba(255,107,107,.12);}
  }

  .overlay { position:absolute; inset:0; background:rgba(0,0,0,.35); z-index:50; display:none; align-items:flex-end; }
  .overlay.show { display:flex; }
  .card { width:100%; background:#fff; border-radius:24px 24px 0 0; padding:20px 20px 28px; animation:slideUp .25s ease; }
  @keyframes slideUp { from{transform:translateY(100%)} to{transform:translateY(0)} }
  .card-handle { width:36px; height:4px; background:#eee; border-radius:2px; margin:0 auto 16px; }
  .card-header { display:flex; align-items:center; gap:10px; margin-bottom:14px; }
  .card-icon { font-size:28px; }
  .card-title { font-size:17px; font-weight:700; color:#333; }
  .card-date { font-size:11px; color:#aaa; margin-top:2px; }
  .card-status { display:inline-block; padding:3px 10px; border-radius:20px; font-size:12px; font-weight:600; margin-left:auto; }
  .card-status.normal { background:#e8faf0; color:#4cd97b; }
  .card-status.abnormal { background:#fff0f0; color:#ff6b6b; }
  .card-status.unchecked { background:#f5f5f5; color:#aaa; }
  .card-items { display:flex; flex-direction:column; gap:8px; }
  .card-item { background:#fafafa; border-radius:12px; padding:10px 14px; display:flex; justify-content:space-between; align-items:center; }
  .item-name { font-size:13px; color:#555; }
  .item-val { font-size:13px; font-weight:600; }
  .item-val.ok { color:#4cd97b; }
  .item-val.bad { color:#ff6b6b; }
  .item-val.na { color:#ccc; }
  .card-tip { margin-top:12px; background:#fff8fb; border-left:3px solid #ff6b9d; padding:8px 12px; border-radius:0 8px 8px 0; font-size:12px; color:#e05080; line-height:1.6; }

  .tabbar { position:absolute; bottom:0; left:0; right:0; height:58px; background:#fff; display:flex; box-shadow:0 -1px 12px rgba(255,107,157,.12); border-radius:0 0 40px 40px; overflow:hidden; }
  .tab { flex:1; display:flex; flex-direction:column; align-items:center; justify-content:center; gap:3px; cursor:pointer; font-size:10px; color:#ccc; }
  .tab.active { color:#ff6b9d; }
  .tab-icon { font-size:20px; }
  .hint { text-align:center; font-size:11px; color:#ffaac8; padding:2px 0 4px; }
</style>
</head>
<body>
<div class="phone">
  <div class="header">
    <div class="header-top">
      <div>
        <div class="greeting">早上好 👋</div>
        <div class="username">李小美</div>
      </div>
      <div class="avatar">🌸</div>
    </div>
    <div class="last-check">
      <span>📋</span>
      <span>最近体检：<strong>2025年12月08日</strong> &nbsp;|&nbsp; 综合评分 <strong>82分</strong></span>
    </div>
  </div>

  <div class="content">
    <div class="summary">
      <div class="stat-card normal"><div class="stat-num">7</div><div class="stat-label">正常项</div></div>
      <div class="stat-card abnormal"><div class="stat-num">3</div><div class="stat-label">异常项</div></div>
      <div class="stat-card unchecked"><div class="stat-num">2</div><div class="stat-label">未检测</div></div>
    </div>

    <div class="body-section">
      <svg width="340" height="415" viewBox="0 0 340 415" xmlns="http://www.w3.org/2000/svg">
        <defs>
          <!-- 皮肤色 -->
          <linearGradient id="skinL" x1="0%" y1="0%" x2="100%" y2="0%">
            <stop offset="0%" stop-color="#fde0c8"/>
            <stop offset="100%" stop-color="#f5c8a8"/>
          </linearGradient>
          <!-- 内部背景色 -->
          <linearGradient id="innerBg" x1="0%" y1="0%" x2="100%" y2="0%">
            <stop offset="0%" stop-color="#ffe8e8"/>
            <stop offset="100%" stop-color="#ffd0d8"/>
          </linearGradient>
          <!-- 衣服 -->
          <linearGradient id="clothL" x1="0%" y1="0%" x2="100%" y2="100%">
            <stop offset="0%" stop-color="#ffb8d0"/>
            <stop offset="100%" stop-color="#ff80aa"/>
          </linearGradient>
          <!-- 裤子 -->
          <linearGradient id="pantsL" x1="0%" y1="0%" x2="100%" y2="100%">
            <stop offset="0%" stop-color="#c4b5fd"/>
            <stop offset="100%" stop-color="#8b5cf6"/>
          </linearGradient>
          <!-- 头发 -->
          <linearGradient id="hairG" x1="0%" y1="0%" x2="100%" y2="100%">
            <stop offset="0%" stop-color="#4a2000"/>
            <stop offset="100%" stop-color="#2a0e00"/>
          </linearGradient>
          <!-- 中间分割线渐变 -->
          <linearGradient id="divLine" x1="0%" y1="0%" x2="0%" y2="100%">
            <stop offset="0%" stop-color="#ff6b9d" stop-opacity="0"/>
            <stop offset="20%" stop-color="#ff6b9d" stop-opacity="0.8"/>
            <stop offset="80%" stop-color="#ff6b9d" stop-opacity="0.8"/>
            <stop offset="100%" stop-color="#ff6b9d" stop-opacity="0"/>
          </linearGradient>

          <filter id="glow">
            <feGaussianBlur stdDeviation="1.5" result="blur"/>
            <feMerge><feMergeNode in="blur"/><feMergeNode in="SourceGraphic"/></feMerge>
          </filter>
          <filter id="softDrop">
            <feDropShadow dx="1" dy="2" stdDeviation="2" flood-opacity="0.1"/>
          </filter>

          <!-- 裁剪：左半身 -->
          <clipPath id="leftHalf">
            <rect x="0" y="0" width="170" height="415"/>
          </clipPath>
          <!-- 裁剪：右半身 -->
          <clipPath id="rightHalf">
            <rect x="170" y="0" width="170" height="415"/>
          </clipPath>
          <!-- 人体轮廓裁剪（用于内部器官）-->
          <clipPath id="bodyClip">
            <path d="
              M170 28 Q204 28 210 60 Q218 68 218 82
              Q218 96 210 104 Q206 112 204 120
              Q216 126 228 138 Q246 152 248 175 L246 260
              Q238 266 230 264 L228 190 Q226 176 218 168
              L218 270 Q214 300 210 330 L210 395 Q196 402 182 400
              L182 335 Q178 308 176 280 L164 280
              Q162 308 158 335 L158 400 Q144 402 130 395
              L130 330 Q126 300 122 270 L122 168
              Q114 176 112 190 L110 264 Q102 266 94 260
              L92 175 Q94 152 112 138 Q124 126 136 120
              Q134 112 130 104 Q122 96 122 82
              Q122 68 130 60 Q136 28 170 28Z
            "/>
          </clipPath>
        </defs>

        <!-- 背景光晕 -->
        <ellipse cx="170" cy="215" rx="115" ry="195" fill="#ffe0ec" opacity="0.4"/>

        <!-- ══════════ 完整人体轮廓（基础层）══════════ -->
        <path id="bodyShape" d="
          M170 28 Q204 28 210 60 Q218 68 218 82
          Q218 96 210 104 Q206 112 204 120
          Q216 126 228 138 Q246 152 248 175 L246 260
          Q238 266 230 264 L228 190 Q226 176 218 168
          L218 270 Q214 300 210 330 L210 395 Q196 402 182 400
          L182 335 Q178 308 176 280 L164 280
          Q162 308 158 335 L158 400 Q144 402 130 395
          L130 330 Q126 300 122 270 L122 168
          Q114 176 112 190 L110 264 Q102 266 94 260
          L92 175 Q94 152 112 138 Q124 126 136 120
          Q134 112 130 104 Q122 96 122 82
          Q122 68 130 60 Q136 28 170 28Z
        " fill="#fde0c8" filter="url(#softDrop)"/>

        <!-- ══════════ 左半身：皮肤外表 ══════════ -->
        <g clip-path="url(#leftHalf)">
          <!-- 皮肤填充 -->
          <path d="
            M170 28 Q136 28 130 60 Q122 68 122 82
            Q122 96 130 104 Q134 112 136 120
            Q124 126 112 138 Q94 152 92 175 L94 260
            Q102 266 110 264 L112 190 Q114 176 122 168
            L122 270 Q126 300 130 330 L130 395 Q144 402 158 400
            L158 335 Q162 308 164 280 L170 280 L170 28Z
          " fill="#fde0c8"/>

          <!-- 衣服（左半） -->
          <path d="M122 138 Q124 126 136 120 L170 118 L170 272 L122 270 L122 168 Q114 176 112 190 L110 264 Q102 266 94 260 L92 175 Q94 152 112 138Z" fill="url(#clothL)" opacity="0.92"/>
          <!-- 衣服高光 -->
          <ellipse cx="138" cy="185" rx="6" ry="22" fill="#fff" opacity="0.18" transform="rotate(-5,138,185)"/>

          <!-- 裤子左 -->
          <path d="M122 270 L170 272 L170 282 L164 282 Q162 310 158 336 L158 400 Q144 402 130 395 L130 330 Q126 300 122 270Z" fill="url(#pantsL)" opacity="0.95"/>

          <!-- 左手臂皮肤 -->
          <path d="M122 138 Q112 148 106 165 Q100 185 102 215 Q104 230 110 238 Q116 232 120 220 Q116 200 120 178 Q124 158 134 146Z" fill="#fde0c8"/>
          <!-- 袖子遮住上臂 -->
          <path d="M122 138 Q112 148 106 165 Q102 180 104 200 Q108 195 114 188 Q116 176 122 168Z" fill="url(#clothL)" opacity="0.9"/>

          <!-- 左手 -->
          <ellipse cx="108" cy="242" rx="10" ry="12" fill="#fde0c8"/>
          <!-- 手指 -->
          <ellipse cx="98" cy="238" rx="3.5" ry="6" fill="#fde0c8" transform="rotate(-20,98,238)"/>
          <ellipse cx="99" cy="247" rx="3.5" ry="6" fill="#fde0c8" transform="rotate(5,99,247)"/>
          <ellipse cx="107" cy="252" rx="3.5" ry="5.5" fill="#fde0c8"/>
          <ellipse cx="116" cy="249" rx="3.5" ry="5.5" fill="#fde0c8" transform="rotate(-8,116,249)"/>
          <!-- 指甲 -->
          <ellipse cx="98" cy="234" rx="2.5" ry="2" fill="#ffb8c8" opacity="0.7" transform="rotate(-20,98,234)"/>
          <ellipse cx="99" cy="243" rx="2.5" ry="2" fill="#ffb8c8" opacity="0.7"/>
          <ellipse cx="107" cy="248" rx="2.5" ry="2" fill="#ffb8c8" opacity="0.7"/>
          <ellipse cx="116" cy="245" rx="2.5" ry="2" fill="#ffb8c8" opacity="0.7"/>

          <!-- 左腿皮肤（裤子以下） -->
          <rect x="122" y="360" width="36" height="36" rx="10" fill="#fde0c8"/>
          <!-- 左鞋 -->
          <ellipse cx="140" cy="400" rx="20" ry="8" fill="#fff"/>
          <rect x="122" y="393" width="20" height="9" rx="5" fill="#ff8ab0"/>
          <ellipse cx="132" cy="397" rx="8" ry="3" fill="#fff" opacity="0.5"/>
        </g>

        <!-- ══════════ 右半身：内部器官 ══════════ -->
        <g clip-path="url(#rightHalf)">
          <!-- 内部底色 -->
          <path d="
            M170 28 Q204 28 210 60 Q218 68 218 82
            Q218 96 210 104 Q206 112 204 120
            Q216 126 228 138 Q246 152 248 175 L246 260
            Q238 266 230 264 L228 190 Q226 176 218 168
            L218 270 Q214 300 210 330 L210 395 Q196 402 182 400
            L182 335 Q178 308 176 280 L170 280 L170 28Z
          " fill="#ffe8f0"/>

          <!-- 骨骼结构线（淡） -->
          <!-- 脊柱 -->
          <line x1="170" y1="120" x2="170" y2="278" stroke="#ffb8cc" stroke-width="3" stroke-linecap="round" opacity="0.5"/>
          <line x1="170" y1="120" x2="170" y2="278" stroke="#ff88aa" stroke-width="1.5" stroke-dasharray="5 4" opacity="0.7"/>
          <!-- 肋骨右侧（4根） -->
          <path d="M171 145 Q192 142 200 155 Q198 162 186 162 Q176 158 171 155Z" fill="none" stroke="#ffaacc" stroke-width="1.5" opacity="0.6"/>
          <path d="M171 160 Q194 157 202 170 Q200 177 188 177 Q178 173 171 170Z" fill="none" stroke="#ffaacc" stroke-width="1.5" opacity="0.6"/>
          <path d="M171 175 Q193 173 200 186 Q198 192 186 191 Q177 188 171 185Z" fill="none" stroke="#ffaacc" stroke-width="1.5" opacity="0.55"/>
          <path d="M171 189 Q190 188 196 200 Q194 205 184 204 Q176 202 171 200Z" fill="none" stroke="#ffaacc" stroke-width="1.4" opacity="0.5"/>

          <!-- 肺（右侧） -->
          <path d="M173 130 Q192 128 202 145 Q210 162 206 182 Q200 198 188 200 Q178 198 173 185 Z" fill="#ffb0c8" opacity="0.75"/>
          <path d="M174 135 Q188 133 196 148 Q202 162 198 178 Q193 190 183 191" fill="none" stroke="#ff80aa" stroke-width="1" opacity="0.5"/>

          <!-- 心脏（跨中线偏右显示轮廓） -->
          <path d="M170 143 Q172 136 180 136 Q190 136 192 148 Q193 158 184 168 Q178 174 170 178Z" fill="#ff6b9d" opacity="0.85"/>
          <path d="M170 143 Q172 136 180 136 Q190 136 192 148 Q193 158 184 168 Q178 174 170 178Z" fill="none" stroke="#e84d85" stroke-width="1" opacity="0.6"/>
          <!-- 心脏高光 -->
          <ellipse cx="178" cy="148" rx="5" ry="7" fill="#fff" opacity="0.25" transform="rotate(-20,178,148)"/>

          <!-- 肝脏 -->
          <path d="M173 200 Q196 196 206 210 Q210 222 204 232 Q196 240 182 240 Q173 237 173 226Z" fill="#e8956a" opacity="0.8"/>
          <path d="M174 205 Q192 202 200 213 Q203 222 198 230" fill="none" stroke="#c87040" stroke-width="1" opacity="0.5"/>

          <!-- 胃 -->
          <path d="M173 210 Q180 206 186 210 Q194 218 192 232 Q188 242 178 244 Q173 242 173 234Z" fill="#a8d8a0" opacity="0.8"/>

          <!-- 肾（右侧） -->
          <ellipse cx="200" cy="248" rx="12" ry="17" fill="#f4a460" opacity="0.8"/>
          <ellipse cx="200" cy="248" rx="7" ry="11" fill="#e8834a" opacity="0.5"/>

          <!-- 肠道（简化） -->
          <path d="M173 252 Q186 250 194 258 Q200 266 194 274 Q186 280 175 278 Q173 272 173 264Z" fill="#f0c080" opacity="0.75" stroke="#d8a050" stroke-width="1"/>

          <!-- 右臂（内部） -->
          <path d="M218 138 Q228 148 234 165 Q240 185 238 215 Q236 230 230 238 Q224 232 220 220 Q224 200 220 178 Q216 158 206 146Z" fill="#ffe8f0"/>
          <!-- 骨头线 -->
          <line x1="234" y1="155" x2="230" y2="228" stroke="#ffb8cc" stroke-width="2" stroke-linecap="round" opacity="0.5"/>
          <!-- 袖子 -->
          <path d="M218 138 Q228 148 234 165 Q238 180 236 200 Q232 195 226 188 Q224 176 218 168Z" fill="url(#clothL)" opacity="0.85"/>

          <!-- 右手 -->
          <ellipse cx="232" cy="242" rx="10" ry="12" fill="#fde0c8"/>
          <ellipse cx="242" cy="238" rx="3.5" ry="6" fill="#fde0c8" transform="rotate(20,242,238)"/>
          <ellipse cx="241" cy="247" rx="3.5" ry="6" fill="#fde0c8" transform="rotate(-5,241,247)"/>
          <ellipse cx="233" cy="252" rx="3.5" ry="5.5" fill="#fde0c8"/>
          <ellipse cx="224" cy="249" rx="3.5" ry="5.5" fill="#fde0c8" transform="rotate(8,224,249)"/>
          <ellipse cx="242" cy="234" rx="2.5" ry="2" fill="#ffb8c8" opacity="0.7" transform="rotate(20,242,234)"/>
          <ellipse cx="241" cy="243" rx="2.5" ry="2" fill="#ffb8c8" opacity="0.7"/>
          <ellipse cx="233" cy="248" rx="2.5" ry="2" fill="#ffb8c8" opacity="0.7"/>
          <ellipse cx="224" cy="245" rx="2.5" ry="2" fill="#ffb8c8" opacity="0.7"/>

          <!-- 右腿骨 -->
          <line x1="192" y1="285" x2="192" y2="370" stroke="#ffb8cc" stroke-width="3" stroke-linecap="round" opacity="0.45"/>
          <!-- 右腿裤子 -->
          <path d="M170 272 L218 270 L210 330 L210 395 Q196 402 182 400 L182 335 Q178 308 176 282Z" fill="url(#pantsL)" opacity="0.92"/>
          <!-- 右腿皮肤 -->
          <rect x="182" y="360" width="28" height="36" rx="10" fill="#fde0c8"/>
          <!-- 右鞋 -->
          <ellipse cx="200" cy="400" rx="20" ry="8" fill="#fff"/>
          <rect x="198" y="393" width="20" height="9" rx="5" fill="#ff8ab0"/>
          <ellipse cx="208" cy="397" rx="8" ry="3" fill="#fff" opacity="0.5"/>
        </g>

        <!-- ══════════ 头部（完整，在最上层）══════════ -->
        <!-- 头部皮肤 -->
        <ellipse cx="170" cy="72" rx="42" ry="46" fill="#fde0c8"/>
        <!-- 耳朵 -->
        <ellipse cx="129" cy="77" rx="7" ry="10" fill="#fde0c8"/>
        <ellipse cx="129" cy="77" rx="4" ry="6" fill="#f5c0a0"/>
        <ellipse cx="211" cy="77" rx="7" ry="10" fill="#fde0c8"/>
        <ellipse cx="211" cy="77" rx="4" ry="6" fill="#f5c0a0"/>
        <!-- 头发 -->
        <path d="M130 68 Q132 28 170 24 Q208 28 210 68 Q198 52 186 54 Q178 44 170 44 Q162 44 154 54 Q142 52 130 68Z" fill="url(#hairG)"/>
        <path d="M128 75 Q124 92 128 108" stroke="#2a0e00" stroke-width="8" stroke-linecap="round" fill="none"/>
        <path d="M212 75 Q216 92 212 108" stroke="#2a0e00" stroke-width="8" stroke-linecap="round" fill="none"/>
        <!-- 发丝高光 -->
        <path d="M150 32 Q165 26 180 30" stroke="#7a3a10" stroke-width="2" fill="none" stroke-linecap="round" opacity="0.5"/>

        <!-- 左眼（写实可爱） -->
        <!-- 眼白 -->
        <ellipse cx="157" cy="74" rx="9" ry="7.5" fill="#fff"/>
        <!-- 虹膜 -->
        <ellipse cx="157" cy="75" rx="6" ry="6.5" fill="#4a2a7a"/>
        <!-- 瞳孔 -->
        <ellipse cx="157" cy="75" rx="3.5" ry="4" fill="#1a0a20"/>
        <!-- 高光 -->
        <ellipse cx="159" cy="73" rx="1.8" ry="1.5" fill="#fff"/>
        <ellipse cx="155" cy="77" rx="0.8" ry="0.8" fill="#fff" opacity="0.6"/>
        <!-- 上眼睑 -->
        <path d="M148 70 Q157 66 166 70" stroke="#2a0a00" stroke-width="1.8" fill="none" stroke-linecap="round"/>
        <!-- 睫毛 -->
        <line x1="149" y1="70" x2="147" y2="67" stroke="#1a0a00" stroke-width="1.2" stroke-linecap="round"/>
        <line x1="153" y1="68" x2="152" y2="65" stroke="#1a0a00" stroke-width="1.2" stroke-linecap="round"/>
        <line x1="157" y1="67" x2="157" y2="64" stroke="#1a0a00" stroke-width="1.2" stroke-linecap="round"/>
        <line x1="161" y1="68" x2="162" y2="65" stroke="#1a0a00" stroke-width="1.2" stroke-linecap="round"/>
        <line x1="165" y1="70" x2="167" y2="67" stroke="#1a0a00" stroke-width="1.2" stroke-linecap="round"/>

        <!-- 右眼 -->
        <ellipse cx="183" cy="74" rx="9" ry="7.5" fill="#fff"/>
        <ellipse cx="183" cy="75" rx="6" ry="6.5" fill="#4a2a7a"/>
        <ellipse cx="183" cy="75" rx="3.5" ry="4" fill="#1a0a20"/>
        <ellipse cx="185" cy="73" rx="1.8" ry="1.5" fill="#fff"/>
        <ellipse cx="181" cy="77" rx="0.8" ry="0.8" fill="#fff" opacity="0.6"/>
        <path d="M174 70 Q183 66 192 70" stroke="#2a0a00" stroke-width="1.8" fill="none" stroke-linecap="round"/>
        <line x1="175" y1="70" x2="173" y2="67" stroke="#1a0a00" stroke-width="1.2" stroke-linecap="round"/>
        <line x1="179" y1="68" x2="178" y2="65" stroke="#1a0a00" stroke-width="1.2" stroke-linecap="round"/>
        <line x1="183" y1="67" x2="183" y2="64" stroke="#1a0a00" stroke-width="1.2" stroke-linecap="round"/>
        <line x1="187" y1="68" x2="188" y2="65" stroke="#1a0a00" stroke-width="1.2" stroke-linecap="round"/>
        <line x1="191" y1="70" x2="193" y2="67" stroke="#1a0a00" stroke-width="1.2" stroke-linecap="round"/>

        <!-- 眉毛 -->
        <path d="M148 65 Q157 61 166 64" stroke="#3a1a00" stroke-width="2.2" fill="none" stroke-linecap="round"/>
        <path d="M174 64 Q183 61 192 65" stroke="#3a1a00" stroke-width="2.2" fill="none" stroke-linecap="round"/>
        <!-- 鼻子 -->
        <path d="M167 85 Q170 91 173 85" stroke="#d0906a" stroke-width="1.8" fill="none" stroke-linecap="round"/>
        <ellipse cx="164.5" cy="89" rx="2.5" ry="1.8" fill="#e8a888" opacity="0.5"/>
        <ellipse cx="175.5" cy="89" rx="2.5" ry="1.8" fill="#e8a888" opacity="0.5"/>
        <!-- 嘴唇 -->
        <path d="M161 97 Q165.5 94 170 95 Q174.5 94 179 97 Q174.5 102 170 103 Q165.5 102 161 97Z" fill="#e87090"/>
        <path d="M161 97 Q170 100 179 97" stroke="#c85070" stroke-width="0.8" fill="none"/>
        <!-- 腮红 -->
        <ellipse cx="147" cy="86" rx="9" ry="5.5" fill="#ffb0b0" opacity="0.38"/>
        <ellipse cx="193" cy="86" rx="9" ry="5.5" fill="#ffb0b0" opacity="0.38"/>

        <!-- 发饰 -->
        <circle cx="145" cy="50" r="6" fill="#ff6b9d"/>
        <circle cx="145" cy="50" r="3.5" fill="#ffcce0"/>
        <circle cx="195" cy="44" r="5" fill="#a78bfa"/>
        <circle cx="195" cy="44" r="3" fill="#ddd6fe"/>

        <!-- 脖子 -->
        <rect x="161" y="112" width="18" height="24" rx="8" fill="#fde0c8"/>

        <!-- ══════════ 中间分割线 ══════════ -->
        <line x1="170" y1="115" x2="170" y2="395" stroke="url(#divLine)" stroke-width="2" stroke-dasharray="6 3"/>

        <!-- 左右标签 -->
        <rect x="96" y="125" width="38" height="16" rx="8" fill="#ff6b9d" opacity="0.9"/>
        <text x="115" y="137" font-size="9" fill="#fff" text-anchor="middle" font-family="PingFang SC,sans-serif" font-weight="600">外观皮肤</text>
        <rect x="208" y="125" width="38" height="16" rx="8" fill="#e84d85" opacity="0.9"/>
        <text x="227" y="137" font-size="9" fill="#fff" text-anchor="middle" font-family="PingFang SC,sans-serif" font-weight="600">内部器官</text>
      </svg>

      <!-- 标注点 -->
      <!-- 左侧（外观） -->
      <div class="dot normal"   style="left:18%;top:14%" onclick="showCard('eye')">✓</div>
      <div class="dot normal"   style="left:18%;top:28%" onclick="showCard('skin')">✓</div>
      <div class="dot abnormal" style="left:22%;top:53%" onclick="showCard('hand')">!</div>
      <div class="dot normal"   style="left:16%;top:73%" onclick="showCard('knee')">✓</div>

      <!-- 右侧（器官） -->
      <div class="dot abnormal" style="left:72%;top:22%" onclick="showCard('thyroid')">!</div>
      <div class="dot abnormal" style="left:62%;top:36%" onclick="showCard('heart')">!</div>
      <div class="dot normal"   style="left:78%;top:33%" onclick="showCard('lung')">✓</div>
      <div class="dot abnormal" style="left:78%;top:50%" onclick="showCard('liver')">!</div>
      <div class="dot normal"   style="left:62%;top:52%" onclick="showCard('stomach')">✓</div>
      <div class="dot normal"   style="left:82%;top:62%" onclick="showCard('kidney')">✓</div>
      <div class="dot normal"   style="left:68%;top:68%" onclick="showCard('bowel')">✓</div>
    </div>

    <div class="hint">← 外观皮肤 &nbsp;|&nbsp; 内部器官 →&nbsp; 点击查看详情</div>
  </div>

  <!-- 弹出卡片 -->
  <div class="overlay" id="overlay" onclick="handleOverlayClick(event)">
    <div class="card" onclick="event.stopPropagation()">
      <div class="card-handle"></div>
      <div class="card-header">
        <div class="card-icon" id="cIcon"></div>
        <div>
          <div class="card-title" id="cTitle"></div>
          <div class="card-date" id="cDate"></div>
        </div>
        <div class="card-status" id="cStatus"></div>
      </div>
      <div class="card-items" id="cItems"></div>
      <div class="card-tip" id="cTip"></div>
    </div>
  </div>

  <div class="tabbar">
    <div class="tab active"><div class="tab-icon">🏠</div>首页</div>
    <div class="tab"><div class="tab-icon">📤</div>上传</div>
    <div class="tab"><div class="tab-icon">📊</div>趋势</div>
    <div class="tab"><div class="tab-icon">👤</div>我的</div>
  </div>
</div>

<script>
const data = {
  eye:     { icon:'👁️', title:'眼科检查', date:'2025-12-08', status:'normal', items:[{name:'裸眼视力',val:'4.8/4.9',ok:true},{name:'眼压',val:'15 mmHg',ok:true},{name:'眼底',val:'未见异常',ok:true}], tip:'✅ 眼部状态良好，建议每年复查。' },
  skin:    { icon:'🌿', title:'皮肤检查', date:'2025-12-08', status:'normal', items:[{name:'皮肤弹性',val:'良好',ok:true},{name:'色素沉着',val:'无',ok:true},{name:'皮疹/病变',val:'未见异常',ok:true}], tip:'✅ 皮肤状态健康，注意防晒保湿。' },
  hand:    { icon:'🖐️', title:'皮肤/末梢循环', date:'2025-12-08', status:'abnormal', items:[{name:'末梢血氧',val:'94% ↓',ok:false},{name:'手部皮肤',val:'轻度干燥',ok:false},{name:'甲床颜色',val:'正常',ok:true}], tip:'⚠️ 末梢循环偏弱，建议注意保暖，适当活动手部。' },
  knee:    { icon:'🦵', title:'膝关节检查', date:'2025-12-08', status:'normal', items:[{name:'关节X光',val:'未见异常',ok:true},{name:'关节活动度',val:'正常',ok:true},{name:'下肢皮肤',val:'正常',ok:true}], tip:'✅ 关节状态良好，运动前注意热身。' },
  thyroid: { icon:'🦋', title:'甲状腺检查', date:'2025-12-08', status:'abnormal', items:[{name:'甲状腺B超',val:'结节 3mm',ok:false},{name:'TSH',val:'偏高 5.8',ok:false},{name:'T3/T4',val:'正常',ok:true}], tip:'⚠️ 发现甲状腺小结节，建议3个月后复查。' },
  heart:   { icon:'❤️', title:'心脏 / 心电图', date:'2025-12-08', status:'abnormal', items:[{name:'心电图',val:'窦性心律不齐',ok:false},{name:'心率',val:'88次/分',ok:true},{name:'心脏彩超',val:'未见明显异常',ok:true}], tip:'⚠️ 窦性心律不齐，建议规律作息，避免过劳。' },
  lung:    { icon:'🫁', title:'肺部检查', date:'2025-12-08', status:'normal', items:[{name:'胸部X光',val:'未见异常',ok:true},{name:'肺功能',val:'正常',ok:true},{name:'血氧饱和度',val:'98%',ok:true}], tip:'✅ 肺部健康，保持无烟环境，适当有氧运动。' },
  liver:   { icon:'🟤', title:'肝脏 / 肝功能', date:'2025-12-08', status:'abnormal', items:[{name:'谷丙转氨酶',val:'68 U/L ↑',ok:false},{name:'总胆红素',val:'正常',ok:true},{name:'乙肝表面抗原',val:'阴性',ok:true}], tip:'⚠️ 转氨酶轻度升高，近期避免饮酒，复查肝功能。' },
  stomach: { icon:'🫙', title:'胃部 / 消化系统', date:'2025-12-08', status:'normal', items:[{name:'幽门螺旋杆菌',val:'阴性',ok:true},{name:'胃镜',val:'轻度浅表性胃炎',ok:true},{name:'大便常规',val:'正常',ok:true}], tip:'✅ 消化系统基本正常，注意饮食规律。' },
  kidney:  { icon:'🫘', title:'肾脏 / 泌尿系统', date:'2025-12-08', status:'normal', items:[{name:'肌酐',val:'68 μmol/L',ok:true},{name:'尿素氮',val:'正常',ok:true},{name:'尿常规',val:'未见异常',ok:true}], tip:'✅ 肾功能正常，保持充足饮水。' },
  bowel:   { icon:'🌀', title:'肠道检查', date:'2025-12-08', status:'normal', items:[{name:'大肠镜',val:'未见异常',ok:true},{name:'肠道菌群',val:'均衡',ok:true},{name:'肠蠕动',val:'正常',ok:true}], tip:'✅ 肠道健康，保持高纤维饮食习惯。' },
};

function showCard(key) {
  const d = data[key];
  document.getElementById('cIcon').textContent = d.icon;
  document.getElementById('cTitle').textContent = d.title;
  document.getElementById('cDate').textContent = '检测日期：' + d.date;
  const st = document.getElementById('cStatus');
  st.textContent = d.status === 'normal' ? '正常' : d.status === 'abnormal' ? '异常' : '未检测';
  st.className = 'card-status ' + d.status;
  document.getElementById('cItems').innerHTML = d.items.map(i => `
    <div class="card-item">
      <span class="item-name">${i.name}</span>
      <span class="item-val ${i.ok===true?'ok':i.ok===false?'bad':'na'}">${i.val}</span>
    </div>`).join('');
  document.getElementById('cTip').textContent = d.tip;
  document.getElementById('overlay').classList.add('show');
}
function handleOverlayClick() {
  document.getElementById('overlay').classList.remove('show');
}
</script>
</body>
</html>
