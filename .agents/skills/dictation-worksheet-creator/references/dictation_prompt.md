# PROMPT — DICTATION WORKSHEET GENERATOR 8.2.1

Tạo một file HTML dictation worksheet **hoàn chỉnh, single-file, không dùng framework ngoài**.
Chỉ thay 3 chỗ: `AUDIO_URL`, `TITLE`, `TRANSCRIPT_DATA`. Giữ nguyên toàn bộ còn lại.

---

## INPUT CẦN CUNG CẤP

```
AUDIO_URL       = https://...mp3
TITLE           = Tiêu đề bài nghe
TRANSCRIPT_DATA = [
  { id: 2, start: 4.0, end: 7.9,  text: "NEIL: Hello and welcome to 6 Minute English." },
  { id: 3, start: 8.0, end: 12.9, text: "DAN: Hi everyone." },
  ...
]
```

---

## A. CSS (Copy exactly)
```css
:root {
      --primary-accent:   #B8D7F5;
      --secondary-accent: #FBD1DC;
      --bg-card:          #E4EFFC;
      --highlight:        #FCE2E9;
      --text-main:        #2D3748;
      --text-muted:       #718096;
      --success:          #48BB78;
      --warning:          #ED8936;
      --danger:           #F56565;
      --white:            #FFFFFF;
      --bg-body:          #F7FAFC;
      --radius-sm:        8px;
      --radius-md:        16px;
      --radius-lg:        24px;
      --shadow-soft:      0 4px 15px rgba(0,0,0,0.05);
      --shadow-hover:     0 6px 20px rgba(0,0,0,0.1);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: var(--bg-body);
      color: var(--text-main);
    }

    /* ── TOP AREA ── */
    .top-area {
      position: fixed;
      top: 0; left: 0; right: 0;
      z-index: 1000;
      background: white;
      padding: 20px 24px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.08);
      text-align: center;
    }
    .header-title {
      color: #4A5568;
      font-size: 1.6rem;
      margin-bottom: 4px;
    }
    .header-instructions {
      color: var(--text-muted);
      font-size: 0.95rem;
      margin-bottom: 15px;
    }
    .audio-container {
      display: flex;
      justify-content: center;
      margin-bottom: 12px;
    }
    audio {
      width: 100%;
      max-width: 600px;
      border-radius: var(--radius-md);
    }
    .controls-grid {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 12px;
      align-items: center;
    }

    /* ── BUTTONS BASE ── */
    button, select {
      border: none;
      padding: 10px 18px;
      border-radius: 8px;
      font-size: 0.95rem;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.2s ease;
      color: var(--text-main);
      background: var(--bg-card);
      box-shadow: 0 2px 4px rgba(0,0,0,0.05);
      font-family: inherit;
    }
    button:hover, select:hover {
      transform: translateY(-2px);
      box-shadow: var(--shadow-hover);
    }
    button:active, select:active {
      transform: translateY(0);
    }
    .btn-primary   { background: #B8D7F5; }
    .btn-secondary { background: #FBD1DC; }
    .btn-outline   { background: transparent; border: 2px solid #B8D7F5; }
    .btn-danger    { background: #F56565; color: #FFFFFF; }

    /* ── SELECT ── */
    select {
      border: 2px solid #B8D7F5;
      background: #FFFFFF;
      appearance: none;
      padding-right: 30px;
      background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='10' height='6' viewBox='0 0 10 6'%3E%3Cpath fill='%232D3748' d='M0 0l5 6 5-6z'/%3E%3C/svg%3E");
      background-repeat: no-repeat;
      background-position: right 10px center;
    }

    /* ── LAYOUT ── */
    .main-content {
      max-width: 1200px;
      margin: 260px auto 40px;
      padding: 0 20px;
      display: grid;
      grid-template-columns: 1fr;
      gap: 20px;
    }
    @media (min-width: 992px) {
      .main-content {
        grid-template-columns: 2fr 1fr;
      }
    }

    /* ── DICTATION AREA ── */
    .dictation-area {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }
    #dictation-container {
      display: flex;
      flex-direction: column;
    }
    .dictation-footer {
      display: flex;
      gap: 12px;
      margin-top: 8px;
      flex-wrap: wrap;
    }

    /* ── SIDEBAR ── */
    .sidebar-sticky-wrapper {
      position: sticky;
      top: 260px;
      display: flex;
      flex-direction: column;
      gap: 20px;
    }

    /* ── PANELS ── */
    .panel {
      background: #FFFFFF;
      border-radius: 24px;
      padding: 20px;
      box-shadow: var(--shadow-soft);
    }
    .panel-header {
      font-size: 1.1rem;
      font-weight: bold;
      color: #4A5568;
      margin-bottom: 15px;
      padding-bottom: 8px;
      border-bottom: 2px solid #E4EFFC;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    /* ── STAT GRID ── */
    .stat-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
    }
    .stat-item {
      background: #E4EFFC;
      padding: 12px;
      border-radius: 8px;
      text-align: center;
    }
    .stat-item.near-miss-bg  { background: #FFFFAF; }
    .stat-item.missed-bg     { background: #FFF5F5; }
    .stat-value {
      font-size: 1.5rem;
      font-weight: bold;
    }
    .stat-label {
      font-size: 0.8rem;
      color: #718096;
    }

    /* ── TIMER ── */
    .timer-display {
      font-family: monospace;
      font-size: 1.2rem;
      background: #FCE2E9;
      padding: 4px 12px;
      border-radius: 8px;
      display: inline-block;
      margin-bottom: 12px;
    }

    /* ── SEGMENT ── */
    .segment {
      padding: 16px;
      margin-bottom: 12px;
      border-radius: 16px;
      font-size: 1.2rem;
      line-height: 2;
      transition: all 0.3s ease;
      border-left: 4px solid transparent;
      background: var(--bg-body);
    }
    .segment.active {
      background: #FFFFFF;
      border-left-color: #FBD1DC;
      box-shadow: 0 2px 12px rgba(0,0,0,0.08);
    }
    .segment.active .word-wrapper {
      color: #A0AEC0;
    }
    .word-wrapper {
      display: inline;
      transition: color 0.15s, font-weight 0.15s;
    }
    /* Karaoke: word already spoken / being spoken */
    .word-wrapper.played {
      color: #2D3748;
    }

    .speaker-part {
      display: inline-block;
      font-weight: 700;
      color: #4A5568;
      margin-right: 4px;
    }

    /* ── BLANK INPUT ── */
    .blank-input {
      border: none;
      border-bottom: 2px solid #B8D7F5;
      background: rgba(255,255,255,0.7);
      border-radius: 4px 4px 0 0;
      padding: 0 4px 2px 4px;
      font-size: 1.1rem;
      text-align: center;
      color: #2D3748;
      font-family: inherit;
      outline: none;
      vertical-align: baseline;
    }
    .blank-input:focus {
      background: #FFFFFF;
      border-bottom-color: #FBD1DC;
      box-shadow: 0 4px 6px rgba(251,209,220,0.3);
    }
    .blank-input.correct {
      border-bottom-color: #48BB78;
      color: #48BB78;
      background: #F0FFF4;
      pointer-events: none;
    }
    .blank-input.near-miss {
      border-bottom-color: #ED8936;
      color: #ED8936;
      background: #FFFAF0;
    }
    .blank-input.incorrect {
      border-bottom-color: #F56565;
      color: #F56565;
      background: #FFF5F5;
      animation: shake 0.4s;
    }
    @keyframes shake {
      0%,100% { transform: translateX(0); }
      25%      { transform: translateX(-4px); }
      75%      { transform: translateX(4px); }
    }

    /* ── BADGES ── */
    .correct-word-badge {
      display: inline-block;
      background: #F0FFF4;
      color: #38A169;
      border: 1px solid #C6F6D5;
      padding: 4px 10px;
      border-radius: 12px;
      font-size: 0.85rem;
      font-weight: 600;
      margin: 3px;
    }
    .near-miss-word-badge {
      display: inline-block;
      background: #FFFAF0;
      color: #DD6B20;
      border: 1px solid #FEEBC8;
      padding: 4px 10px;
      border-radius: 12px;
      font-size: 0.85rem;
      font-weight: 600;
      margin: 3px;
    }
    #correct-words-container,
    #near-miss-words-container {
      display: flex;
      flex-wrap: wrap;
      gap: 4px;
    }

    /* ── VOCAB LIST ── */
    .vocab-list {
      list-style: none;
      max-height: 200px;
      overflow-y: auto;
      padding: 0;
    }
    .vocab-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 8px;
      margin-bottom: 6px;
      background: #E4EFFC;
      border-radius: 8px;
      font-size: 0.95rem;
      transition: background 0.2s;
    }
    .vocab-item:hover { background: #B8D7F5; }
    .lookup-btn {
      background: #FFFFFF;
      border-radius: 4px;
      padding: 4px 8px;
      font-size: 0.8rem;
      font-weight: 600;
      border: none;
      cursor: pointer;
      transition: all 0.2s ease;
      box-shadow: none;
      color: var(--text-main);
    }
    .lookup-btn:hover {
      transform: translateY(-1px);
      box-shadow: 0 2px 4px rgba(0,0,0,0.1);
    }

    /* ── DICT PANEL ── */
    .dict-input-row {
      display: flex;
      gap: 8px;
    }
    #dict-input {
      flex: 1;
      border: 2px solid #B8D7F5;
      border-radius: 8px;
      padding: 8px 12px;
      font-size: 0.95rem;
      font-family: inherit;
      outline: none;
      color: var(--text-main);
      background: #FFFFFF;
    }
    #dict-input:focus { border-color: #FBD1DC; }

    /* ── MODAL ── */
    .modal-overlay {
      position: fixed;
      inset: 0;
      background: rgba(0,0,0,0.5);
      backdrop-filter: blur(4px);
      z-index: 2000;
      display: flex;
      justify-content: center;
      align-items: center;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.3s;
    }
    .modal-overlay.active {
      opacity: 1;
      pointer-events: auto;
    }
    .modal-content {
      background: #FFFFFF;
      padding: 32px;
      border-radius: 24px;
      width: 90%;
      max-width: 500px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.2);
      text-align: center;
      transform: translateY(20px);
      transition: transform 0.3s;
    }
    .modal-overlay.active .modal-content {
      transform: translateY(0);
    }
    .modal-emoji { font-size: 3rem; margin-bottom: 12px; }
    .modal-title { font-size: 1.4rem; font-weight: bold; color: #4A5568; margin-bottom: 8px; }
    .modal-time-row {
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 8px;
      margin-bottom: 20px;
      color: var(--text-muted);
      font-size: 0.95rem;
    }
    #modal-timer {
      font-family: monospace;
      font-size: 1.2rem;
      background: #FCE2E9;
      padding: 4px 12px;
      border-radius: 8px;
    }
    .modal-buttons {
      display: flex;
      gap: 12px;
      justify-content: center;
      margin-top: 20px;
      flex-wrap: wrap;
    }

    /* ── SMALL BUTTONS (sidebar) ── */
    .btn-sm {
      padding: 4px 10px;
      font-size: 0.8rem;
    }

    /* ── SCROLLBAR ── */
    ::-webkit-scrollbar { width: 8px; }
    ::-webkit-scrollbar-track { background: #F7FAFC; border-radius: 4px; }
    ::-webkit-scrollbar-thumb { background: #B8D7F5; border-radius: 4px; }
    ::-webkit-scrollbar-thumb:hover { background: #9bbfe2; }
```

---

## B. HTML BODY (Copy exactly, replace TITLE and AUDIO_URL)
```html
<!-- ══ TOP AREA ══ -->
  <div class="top-area">
    <a href="/" class="back-home-link" style="display:inline-flex;align-items:center;gap:6px;font-size:0.82rem;font-weight:600;color:#D53F8C;text-decoration:none;margin-bottom:12px;opacity:0.85;transition:opacity 0.2s;">← Trang chủ</a>
    <h1 class="header-title">TIÊU ĐỀ BÀI NGHE</h1>
    <p class="header-instructions">Nghe đoạn băng và điền từ còn thiếu. Audio sẽ tự động dừng nếu bạn chưa điền kịp.</p>
    <div class="audio-container">
      <audio id="main-audio" controls preload="auto">
        <source src="LINK_AUDIO_MP3_VAO_DAY" type="audio/mpeg">
      </audio>
    </div>
    <div class="controls-grid">
      <button class="btn-primary" id="btn-play-pause" onclick="togglePlay()">Phát</button>
      <button class="btn-secondary" onclick="replaySegment()">Nghe lại (Alt)</button>
      <button class="btn-outline" onclick="skipSegment()">Bỏ qua (Tab)</button>
      <button class="btn-secondary" onclick="giveHint()">Gợi ý</button>
      <select id="speed-selector" onchange="changeSpeed()">
        <option value="0.5">0.5×</option>
        <option value="1.0" selected>1.0×</option>
        <option value="1.05">1.05×</option>
        <option value="1.1">1.1×</option>
        <option value="1.15">1.15×</option>
        <option value="1.2">1.2×</option>
        <option value="1.25">1.25×</option>
        <option value="1.3">1.3×</option>
        <option value="1.35">1.35×</option>
        <option value="1.4">1.4×</option>
        <option value="1.45">1.45×</option>
        <option value="1.5">1.5×</option>
      </select>
      <select id="difficulty-selector" onchange="initDictation()">
        <option value="easy">Độ khó: Dễ</option>
        <option value="medium" selected>Độ khó: Trung bình</option>
        <option value="hard">Độ khó: Khó</option>
      </select>
    </div>
  </div>

  <!-- ══ MAIN CONTENT ══ -->
  <div class="main-content">

    <!-- Dictation Area -->
    <div class="dictation-area">
      <div id="dictation-container"></div>
      <div class="dictation-footer">
        <button class="btn-outline" onclick="restartTest()">Làm lại</button>
        <button class="btn-primary" onclick="finishTest()">Hoàn thành</button>
      </div>
    </div>

    <!-- Sidebar -->
    <div class="sidebar">
      <div class="sidebar-sticky-wrapper">

        <!-- Panel 1: Stats -->
        <div class="panel">
          <div class="panel-header">Thống kê kết quả</div>
          <div id="timer" class="timer-display">00:00</div>
          <div class="stat-grid">
            <div class="stat-item">
              <div class="stat-value" id="stat-accuracy">0%</div>
              <div class="stat-label">Độ chính xác</div>
            </div>
            <div class="stat-item">
              <div class="stat-value" id="stat-correct">0</div>
              <div class="stat-label">Đúng</div>
            </div>
            <div class="stat-item near-miss-bg">
              <div class="stat-value" id="stat-near">0</div>
              <div class="stat-label">Gần đúng</div>
            </div>
            <div class="stat-item missed-bg">
              <div class="stat-value" id="stat-missed">0</div>
              <div class="stat-label">Bỏ qua/Sai</div>
            </div>
          </div>
        </div>

        <!-- Panel 2: Correct Words -->
        <div class="panel">
          <div class="panel-header">Từ đã điền đúng</div>
          <div id="correct-words-container"></div>
        </div>

        <!-- Panel 3: Near Miss -->
        <div class="panel">
          <div class="panel-header">
            Từ gần đúng
            <button class="btn-primary btn-sm" id="copy-near-miss-btn" onclick="copyNearMissWords()">Sao chép</button>
          </div>
          <div id="near-miss-words-container"></div>
        </div>

        <!-- Panel 4: Vocab -->
        <div class="panel">
          <div class="panel-header">
            Từ vựng đáng chú ý
            <button class="btn-primary btn-sm" id="copy-vocab-btn" onclick="copyVocab()">Sao chép</button>
          </div>
          <ul id="vocab-list-ul" class="vocab-list"></ul>
        </div>

        <!-- Panel 5: Dictionary -->
        <div class="panel">
          <div class="panel-header">Tra từ điển nhanh</div>
          <div class="dict-input-row">
            <input id="dict-input" type="text" placeholder="Nhập từ cần tra..." onkeydown="if(event.key==='Enter') lookupManualWord()">
            <button class="btn-primary" onclick="lookupManualWord()">Tra từ</button>
          </div>
        </div>

      </div>
    </div>
  </div>

  <!-- ══ MODAL ══ -->
  <div class="modal-overlay" id="stats-modal">
    <div class="modal-content">
      <div class="modal-emoji">🎉</div>
      <div class="modal-title">Bài làm đã hoàn thành!</div>
      <div class="modal-time-row">
        Thời gian: <span id="modal-timer">00:00</span>
      </div>
      <div class="stat-grid">
        <div class="stat-item">
          <div class="stat-value" id="modal-stat-accuracy">0%</div>
          <div class="stat-label">Độ chính xác</div>
        </div>
        <div class="stat-item">
          <div class="stat-value" id="modal-stat-correct">0</div>
          <div class="stat-label">Đúng</div>
        </div>
        <div class="stat-item near-miss-bg">
          <div class="stat-value" id="modal-stat-near">0</div>
          <div class="stat-label">Gần đúng</div>
        </div>
        <div class="stat-item missed-bg">
          <div class="stat-value" id="modal-stat-missed">0</div>
          <div class="stat-label">Bỏ qua/Sai</div>
        </div>
      </div>
      <div class="modal-buttons">
        <button class="btn-outline" onclick="closeModalAndRestart()">Làm lại</button>
        <button class="btn-primary" onclick="closeModal()">Xem đáp án</button>
      </div>
    </div>
  </div>
```

---

## C. JAVASCRIPT (Copy exactly, replace TRANSCRIPT_DATA_HERE)
```javascript
// ══ TRANSCRIPT DATA ══
    const transcriptData = TRANSCRIPT_DATA_HERE;

    // ══ STATE VARIABLES ══
    const audio = document.getElementById('main-audio');
    let segments = [];
    let currentSegmentIndex = -1;
    let hasAutoPaused = false;
    let lastPausedKey = null;
    let timerInterval = null;
    let timeSeconds = 0;
    let stats = { totalBlanks: 0, correct: 0, nearMiss: 0, missedOrSkipped: 0 };
    let vocabList = new Set();
    let correctWordsList = new Set();
    let nearMissWordsList = new Set(); // stores "userWord-correctWord" keys
    let autoPauseTimer = null;

    const simpleWords = new Set([
      'a','an','the','is','am','are','was','were','be','been',
      'to','in','on','at','by','for','with','about','of','from',
      'i','you','he','she','it','we','they','me','him','her','us','them',
      'my','your','his','its','our','their','this','that','these','those',
      'and','but','or','so','if','because','yes','no','not','as',
      'do','does','did','have','has','had','can','could','will','would',
      'what','who','where','when','why','how','which',
      'very','too','well','like','just','now','then','there','here',
      'some','any','many','much','all','out','up','down','get','got','go',
      "it's","that's","i'm","i've","i'd","you're","what's","don't","didn't",
      "let's","doesn't","isn't","aren't","i'll","you'll","we'll","they'll",
      "it\u2019s","that\u2019s","i\u2019m","i\u2019ve","i\u2019d","you\u2019re",
      "what\u2019s","don\u2019t","didn\u2019t","let\u2019s","doesn\u2019t",
      "isn\u2019t","aren\u2019t","i\u2019ll","you\u2019ll","we\u2019ll","they\u2019ll"
    ]);

    // ══ LEVENSHTEIN ══
    function getLevenshteinDistance(a, b) {
      const m = a.length, n = b.length;
      const dp = Array.from({length: m+1}, (_, i) => Array.from({length: n+1}, (_, j) => i===0?j:j===0?i:0));
      for (let i = 1; i <= m; i++)
        for (let j = 1; j <= n; j++)
          dp[i][j] = a[i-1]===b[j-1] ? dp[i-1][j-1] : 1 + Math.min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1]);
      return dp[m][n];
    }

    // ══ BLANK SELECTION LOGIC ══
    function buildSegments() {
      const difficulty = document.getElementById('difficulty-selector').value;
      const ratioMap = { easy: 0.2, medium: 0.4, hard: 0.7 };
      const ratio = ratioMap[difficulty];

      segments = transcriptData.map((segData, i) => {
        const rawTokens = segData.text.split(/([a-zA-Z0-9\u2018\u2019'']+)/g).filter(t => t.length > 0);

        // Detect speaker labels: token followed immediately by ":"
        const isSpeakerAt = new Set();
        for (let k = 0; k < rawTokens.length; k++) {
          if (rawTokens[k+1] && rawTokens[k+1].startsWith(':')) {
            isSpeakerAt.add(k);
          }
        }

        const processedWords = rawTokens.map((token, idx) => {
          const isWord = /[a-zA-Z0-9]/.test(token);
          const isSpeakerLabel = isSpeakerAt.has(idx);
          return { text: token, isWord, isBlank: false, isFilled: false, isSpeakerLabel };
        });

        // Find eligible indices for blanking
        const eligibleIndices = processedWords.reduce((acc, w, idx) => {
          if (w.isWord && !w.isSpeakerLabel && !simpleWords.has(w.text.toLowerCase()) && !/^[A-Z0-9]/.test(w.text))
            acc.push(idx);
          return acc;
        }, []);

        const eligibleCount = eligibleIndices.length;
        const numToHide = eligibleCount > 0 ? Math.max(1, Math.floor(eligibleCount * ratio)) : 0;

        const blankIndices = new Set(
          [...eligibleIndices].sort(() => 0.5 - Math.random()).slice(0, numToHide)
        );
        blankIndices.forEach(idx => { processedWords[idx].isBlank = true; });

        // Precompute wordTime cho mỗi token — dùng cùng công thức với pause timing
        const segDur = segData.end - segData.start;
        const totalNonSpeakerWords = processedWords.filter(w => w.isWord && !w.isSpeakerLabel).length;
        let wordCounter = 0;
        let lastWordTime = segData.start;
        processedWords.forEach(word => {
          if (word.isSpeakerLabel) {
            word.wordTime = segData.start;
          } else if (word.isWord) {
            word.wordTime = segData.start + (wordCounter / Math.max(totalNonSpeakerWords, 1)) * segDur;
            lastWordTime = word.wordTime;
            wordCounter++;
          } else {
            // punctuation/space: inherit from previous word position
            word.wordTime = lastWordTime;
          }
        });

        return {
          ...segData,
          index: i,
          words: processedWords,
          isCompleted: numToHide === 0
        };
      });
    }

    // ══ RENDER SEGMENTS ══
    function renderSegments() {
      const container = document.getElementById('dictation-container');
      container.innerHTML = '';
      stats = { totalBlanks: 0, correct: 0, nearMiss: 0, missedOrSkipped: 0 };

      segments.forEach((seg, segIdx) => {
        const div = document.createElement('div');
        div.className = 'segment';
        div.id = `seg-${segIdx}`;

        seg.words.forEach((word, wIdx) => {
          if (word.isBlank) {
            stats.totalBlanks++;
            const input = document.createElement('input');
            input.type = 'text';
            input.className = 'blank-input';
            input.style.width = Math.max(40, word.text.length * 12 + 20) + 'px';
            input.dataset.segIdx = segIdx;
            input.dataset.wordIdx = wIdx;
            input.dataset.target = word.text;
            input.dataset.wordTime = word.wordTime || seg.start;
            input.autocomplete = 'off';
            input.autocorrect = 'off';
            input.autocapitalize = 'off';
            input.spellcheck = false;
            input.oninput = () => handleInput(input, segIdx, wIdx);
            input.onkeydown = (e) => handleKeyDown(e, input, segIdx, wIdx);
            div.appendChild(input);
          } else if (word.isSpeakerLabel) {
            const span = document.createElement('span');
            span.className = 'speaker-part';
            span.textContent = word.text;
            div.appendChild(span);
          } else {
            const span = document.createElement('span');
            span.className = 'word-wrapper';
            span.dataset.segIdx = segIdx;
            span.dataset.wIdx = wIdx;
            span.dataset.wordTime = word.wordTime || seg.start;
            span.textContent = word.text;
            div.appendChild(span);
          }
        });

        container.appendChild(div);
      });

      updateStatsUI();
    }

    // ══ INIT ══
    function initDictation() {
      audio.pause();
      hasAutoPaused = false;
      lastPausedKey = null;
      currentSegmentIndex = -1;
      if (autoPauseTimer) { clearTimeout(autoPauseTimer); autoPauseTimer = null; }
      vocabList = new Set();
      correctWordsList = new Set();
      nearMissWordsList = new Set();
      stopTimer();
      timeSeconds = 0;
      document.getElementById('timer').textContent = '00:00';
      document.getElementById('modal-timer').textContent = '00:00';
      document.getElementById('correct-words-container').innerHTML = '';
      document.getElementById('near-miss-words-container').innerHTML = '';
      document.getElementById('vocab-list-ul').innerHTML = '';

      buildSegments();
      renderSegments();
      updatePlayPauseBtn();

      // Focus first blank by default so user is ready to type immediately
      const firstBlank = document.querySelector('.blank-input:not(:disabled)');
      if (firstBlank) firstBlank.focus();
    }

    // ══ GRADING ══
    function handleInput(input, segIdx, wIdx) {
      const target = input.dataset.target;
      const userVal = input.value.trim().toLowerCase();
      if (userVal === target.toLowerCase()) {
        markCorrect(input, segIdx, wIdx, true, null);
      }
    }

    function handleKeyDown(e, input, segIdx, wIdx) {
      if (e.key !== 'Enter') return;
      if (input.disabled) return;
      e.preventDefault();

      const target = input.dataset.target;
      const userWord = input.value.trim().toLowerCase();
      const targetLower = target.toLowerCase();

      if (userWord === targetLower) {
        markCorrect(input, segIdx, wIdx, true, null);
        return;
      }

      const threshold = target.length > 5 ? 2 : 1;
      if (getLevenshteinDistance(userWord, targetLower) <= threshold && userWord.length > 0) {
        markCorrect(input, segIdx, wIdx, false, userWord);
        return;
      }

      // Incorrect
      input.classList.remove('incorrect');
      void input.offsetWidth;
      input.classList.add('incorrect');
      input.disabled = true;
      stats.missedOrSkipped++;
      addToVocab(target);
      updateStatsUI();
      resumePlayback(wIdx, segIdx);
    }

    function markCorrect(input, segIdx, wIdx, isExact, userWord) {
      const target = input.dataset.target;
      segments[segIdx].words[wIdx].isFilled = true;

      if (isExact) {
        input.classList.add('correct');
        stats.correct++;
        correctWordsList.add(target.toLowerCase());
        renderCorrectWords();
      } else {
        input.classList.add('near-miss');
        stats.nearMiss++;
        const key = `${userWord}-${target.toLowerCase()}`;
        nearMissWordsList.add(key);
        addToVocab(target);
        renderNearMissWords();
      }

      input.disabled = true;
      updateStatsUI();

      // Check if segment complete
      const allFilled = segments[segIdx].words.filter(w => w.isBlank).every(w => w.isFilled);
      if (allFilled) segments[segIdx].isCompleted = true;

      resumePlayback(wIdx, segIdx);
    }

    // ══ FOCUS ══
    function focusNextAvailableInput(currentSegIdx) {
      const sameSegInputs = document.querySelectorAll(`input[data-seg-idx="${currentSegIdx}"]`);
      for (const inp of sameSegInputs) {
        if (!inp.disabled) { inp.focus(); return; }
      }
      for (let s = currentSegIdx + 1; s < segments.length; s++) {
        const inputs = document.querySelectorAll(`input[data-seg-idx="${s}"]`);
        for (const inp of inputs) {
          if (!inp.disabled) { inp.focus(); return; }
        }
      }
    }

    // ══ PAUSE HELPERS ══

    // Returns true when all blanks in the segment are answered
    function isSegmentFullyFilled(seg) {
      return seg.words.filter(w => w.isBlank).every(w => w.isFilled);
    }

    // Called after every blank is graded (correct / incorrect / skipped).
    // If the sentence still has open blanks, focus the next one and stay paused.
    // Once all blanks are done, clear the pause flag and resume audio.
    function resumePlayback(wIdx, segIdx) {
      if (autoPauseTimer) { clearTimeout(autoPauseTimer); autoPauseTimer = null; }
      
      audio.currentTime = Math.max(0, audio.currentTime - 5);
      hasAutoPaused = false;
      
      const seg = segments[segIdx];
      if (!isSegmentFullyFilled(seg)) {
        focusNextAvailableInput(segIdx);
      }
      
      audio.play();
    }

    // ══ AUDIO SYNC ══

    audio.addEventListener('timeupdate', () => {
      const curTime = audio.currentTime;
      let activeIndex = -1;

      // Xác định phân đoạn (segment) đang phát
      for (let i = 0; i < segments.length; i++) {
        if (curTime >= segments[i].start && curTime <= segments[i].end) {
          activeIndex = i;
          break;
        }
      }

      if (activeIndex !== -1 && activeIndex !== currentSegmentIndex) {
        if (currentSegmentIndex !== -1) {
          document.getElementById(`seg-${currentSegmentIndex}`).classList.remove('active');
        }
        currentSegmentIndex = activeIndex;
        const currentSegEl = document.getElementById(`seg-${currentSegmentIndex}`);
        currentSegEl.classList.add('active');
        currentSegEl.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
      }

      // Tô màu Karaoke cho các từ đã phát qua
      if (currentSegmentIndex !== -1) {
        const wordSpans = document.querySelectorAll(`.word-wrapper[data-seg-idx="${currentSegmentIndex}"]`);
        wordSpans.forEach(span => {
          const wordTime = parseFloat(span.dataset.wordTime);
          if (curTime >= wordTime) {
            span.classList.add('played');
          } else {
            span.classList.remove('played');
          }
        });

        // TỰ ĐỘNG DỪNG nếu segment có ô trống chưa điền và audio sắp hết đoạn
        const seg = segments[currentSegmentIndex];
        if (!isSegmentFullyFilled(seg) && curTime >= (seg.end - 0.4) && !hasAutoPaused) {
          audio.pause();
          hasAutoPaused = true;
          const playBtn = document.getElementById('btn-play-pause');
          if (playBtn) playBtn.textContent = 'Phát';

          // Tự động nhảy con trỏ chuột (focus) vào ô trống đầu tiên của đoạn
          const firstBlank = document.querySelector(`.blank-input[data-seg-idx="${currentSegmentIndex}"]:not(.correct)`);
          if (firstBlank) {
            firstBlank.focus();
          }
        }
      }
    });

    audio.addEventListener('seeked', () => {
      hasAutoPaused = false;
      if (autoPauseTimer) { clearTimeout(autoPauseTimer); autoPauseTimer = null; }
    });


    audio.addEventListener('loadedmetadata', () => {
      if (segments.length > 0 && audio.currentTime < segments[0].start) {
        audio.currentTime = segments[0].start;
      }
    });

    audio.addEventListener('play', () => { updatePlayPauseBtn(); startTimer(); });
    audio.addEventListener('pause', () => { updatePlayPauseBtn(); });

    // ══ CONTROLS ══
    function togglePlay() {
      if (audio.paused) {
        // If manually resuming while auto-paused, allow audio to continue
        // past the current sentence even if blanks remain unfilled.
        hasAutoPaused = false;
        audio.play();
      } else {
        audio.pause();
      }
    }

    function updatePlayPauseBtn() {
      document.getElementById('btn-play-pause').innerText = audio.paused ? 'Phát' : 'Tạm dừng';
    }

    function replaySegment() {
      hasAutoPaused = false;
      audio.currentTime = Math.max(0, audio.currentTime - 7);
      audio.play();
    }

    function skipSegment() {
      let targetInput = null;
      const ae = document.activeElement;

      if (ae && ae.classList.contains('blank-input') && !ae.disabled) {
        targetInput = ae;
      } else {
        // Fallback: first non-disabled input in current segment
        const segIdx = currentSegmentIndex >= 0 ? currentSegmentIndex : 0;
        const inputs = document.querySelectorAll(`input[data-seg-idx="${segIdx}"]`);
        for (const inp of inputs) {
          if (!inp.disabled) { targetInput = inp; break; }
        }
        if (!targetInput) {
          // Search all
          const allInputs = document.querySelectorAll('.blank-input:not(:disabled)');
          if (allInputs.length > 0) targetInput = allInputs[0];
        }
      }

      if (!targetInput) return;

      const segIdx = parseInt(targetInput.dataset.segIdx);
      const wIdx = parseInt(targetInput.dataset.wordIdx);
      const target = targetInput.dataset.target;

      targetInput.value = target;
      targetInput.style.borderColor = '#F687B3';
      targetInput.style.background = '#FFF0F5';
      targetInput.style.color = '#D53F8C';
      targetInput.disabled = true;
      segments[segIdx].words[wIdx].isFilled = true;
      stats.missedOrSkipped++;
      addToVocab(target);
      updateStatsUI();
      resumePlayback(wIdx, segIdx);
    }

    function giveHint() {
      let targetInput = null;
      const ae = document.activeElement;

      if (ae && ae.classList.contains('blank-input') && !ae.disabled) {
        targetInput = ae;
      } else {
        const segIdx = currentSegmentIndex >= 0 ? currentSegmentIndex : 0;
        const inputs = document.querySelectorAll(`input[data-seg-idx="${segIdx}"]`);
        for (const inp of inputs) {
          if (!inp.disabled) { targetInput = inp; break; }
        }
        if (!targetInput) {
          const allInputs = document.querySelectorAll('.blank-input:not(:disabled)');
          if (allInputs.length > 0) targetInput = allInputs[0];
        }
      }

      if (!targetInput) return;
      const target = targetInput.dataset.target;
      if (!target) return;
      const firstChar = target[0].toLowerCase();
      const curVal = targetInput.value;
      if (curVal.length === 0 || curVal[0].toLowerCase() !== firstChar) {
        targetInput.value = firstChar;
        targetInput.setSelectionRange(1, 1);
        targetInput.focus();
      }
    }

    function changeSpeed() {
      audio.playbackRate = parseFloat(document.getElementById('speed-selector').value);
    }

    function restartTest() {
      audio.pause();
      if (autoPauseTimer) { clearTimeout(autoPauseTimer); autoPauseTimer = null; }
      hasAutoPaused = false;
      currentSegmentIndex = -1;
      const modal = document.getElementById('stats-modal');
      modal.classList.remove('active');
      initDictation();
      changeSpeed();
      updatePlayPauseBtn();
      window.scrollTo(0, 0);
    }

    function finishTest() {
      stopTimer();
      audio.pause();

      const modal = document.getElementById('stats-modal');

      // Reveal all unfilled blanks
      const allInputs = document.querySelectorAll('.blank-input');
      allInputs.forEach(input => {
        if (!input.disabled) {
          const segIdx = parseInt(input.dataset.segIdx);
          const wIdx = parseInt(input.dataset.wordIdx);
          const target = input.dataset.target;
          input.value = target;
          input.style.borderColor = '#F687B3';
          input.style.background = '#FFF0F5';
          input.style.color = '#D53F8C';
          input.disabled = true;
          if (!segments[segIdx].words[wIdx].isFilled) {
            stats.missedOrSkipped++;
            addToVocab(target);
          }
        }
      });

      segments.forEach(seg => { seg.isCompleted = true; });
      updateStatsUI(true);
      modal.classList.add('active');
    }

    function updateStatsUI(fromFinish = false) {
      const { totalBlanks, correct, nearMiss, missedOrSkipped } = stats;
      const accuracy = totalBlanks > 0 ? Math.round(correct / totalBlanks * 100) : 0;
      const timeStr = formatTime(timeSeconds);

      document.getElementById('stat-accuracy').textContent = accuracy + '%';
      document.getElementById('stat-correct').textContent = correct;
      document.getElementById('stat-near').textContent = nearMiss;
      document.getElementById('stat-missed').textContent = missedOrSkipped;

      document.getElementById('modal-stat-accuracy').textContent = accuracy + '%';
      document.getElementById('modal-stat-correct').textContent = correct;
      document.getElementById('modal-stat-near').textContent = nearMiss;
      document.getElementById('modal-stat-missed').textContent = missedOrSkipped;
      document.getElementById('modal-timer').textContent = timeStr;

      // Auto-finish
      if (!fromFinish && totalBlanks > 0 && correct + nearMiss + missedOrSkipped >= totalBlanks) {
        const modal = document.getElementById('stats-modal');
        if (!modal.classList.contains('active')) {
          setTimeout(finishTest, 600);
        }
      }
    }

    function addToVocab(word) {
      const lower = word.toLowerCase();
      if (!vocabList.has(lower)) {
        vocabList.add(lower);
        renderVocab(lower);
      }
    }

    function renderVocab(word) {
      const ul = document.getElementById('vocab-list-ul');
      const li = document.createElement('li');
      li.className = 'vocab-item';
      li.innerHTML = `<span>${word}</span><button class="lookup-btn btn-primary" onclick="openDictionary('${word}')">Tra từ</button>`;
      ul.appendChild(li);
    }

    function renderCorrectWords() {
      const container = document.getElementById('correct-words-container');
      container.innerHTML = '';
      correctWordsList.forEach(w => {
        const span = document.createElement('span');
        span.className = 'correct-word-badge';
        span.textContent = w;
        container.appendChild(span);
      });
    }

    function renderNearMissWords() {
      const container = document.getElementById('near-miss-words-container');
      container.innerHTML = '';
      nearMissWordsList.forEach(key => {
        const parts = key.split('-');
        const wrong = parts[0];
        const right = parts.slice(1).join('-');
        const span = document.createElement('span');
        span.className = 'near-miss-word-badge';
        span.innerHTML = `<del style="opacity:0.6">${wrong}</del> → ${right}`;
        container.appendChild(span);
      });
    }

    function copyVocab() {
      const btn = document.getElementById('copy-vocab-btn');
      if (vocabList.size === 0) {
        btn.innerText = 'Trống!';
        setTimeout(() => { btn.innerText = 'Sao chép'; }, 2000);
        return;
      }
      const text = [...vocabList].join('\n');
      copyText(text);
      btn.innerText = 'Đã chép!';
      setTimeout(() => { btn.innerText = 'Sao chép'; }, 2000);
    }

    function copyNearMissWords() {
      const btn = document.getElementById('copy-near-miss-btn');
      if (nearMissWordsList.size === 0) {
        btn.innerText = 'Trống!';
        setTimeout(() => { btn.innerText = 'Sao chép'; }, 2000);
        return;
      }
      const lines = [...nearMissWordsList].map(key => {
        const parts = key.split('-');
        return parts[0] + ' -> ' + parts.slice(1).join('-');
      });
      copyText(lines.join('\n'));
      btn.innerText = 'Đã chép!';
      setTimeout(() => { btn.innerText = 'Sao chép'; }, 2000);
    }

    function copyText(text) {
      const ta = document.createElement('textarea');
      ta.value = text;
      ta.style.position = 'fixed';
      ta.style.opacity = '0';
      document.body.appendChild(ta);
      ta.select();
      document.execCommand('copy');
      document.body.removeChild(ta);
    }

    function openDictionary(word) {
      window.open(`https://dictionary.cambridge.org/dictionary/english/${encodeURIComponent(word)}`, '_blank');
    }

    function lookupManualWord() {
      const word = document.getElementById('dict-input').value.trim();
      if (word) openDictionary(word);
    }

    function closeModal() {
      document.getElementById('stats-modal').classList.remove('active');
    }

    function closeModalAndRestart() {
      closeModal();
      restartTest();
    }

    // ══ TIMER ══
    function startTimer() {
      if (timerInterval) return;
      timerInterval = setInterval(() => {
        timeSeconds++;
        const str = formatTime(timeSeconds);
        document.getElementById('timer').textContent = str;
        document.getElementById('modal-timer').textContent = str;
      }, 1000);
    }

    function stopTimer() {
      if (timerInterval) { clearInterval(timerInterval); timerInterval = null; }
    }

    function formatTime(s) {
      const mm = String(Math.floor(s / 60)).padStart(2, '0');
      const ss = String(s % 60).padStart(2, '0');
      return `${mm}:${ss}`;
    }

    // ══ KEYBOARD SHORTCUTS ══
    document.addEventListener('keydown', (e) => {
      if (e.code === 'Space' && document.activeElement.tagName !== 'INPUT') {
        e.preventDefault();
        togglePlay();
        return;
      }
      if (e.altKey && !e.ctrlKey && !e.metaKey && e.key === 'Alt') {
        e.preventDefault();
        replaySegment();
        return;
      }
      if (e.key === 'Tab') {
        e.preventDefault();
        skipSegment();
        return;
      }
    });

    // ══ BOOT ══
    window.onload = () => { initDictation(); };
```
