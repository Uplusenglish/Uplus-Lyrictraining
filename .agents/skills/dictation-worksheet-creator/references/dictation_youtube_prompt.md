# PROMPT — DICTATION WORKSHEET GENERATOR (YOUTUBE EDITION)

Tài liệu quy chuẩn dùng để đưa vào **AI (ChatGPT, Claude, Gemini...)** để tạo ra một file HTML bài tập chép chính tả (Dictation Worksheet) tương tác hoàn chỉnh từ **Video YouTube**.

---

## 📌 I. CÁCH SỬ DỤNG FILE NÀY

Khi muốn tạo một bài học mới dạng YouTube, copy toàn bộ nội dung trong mục **II (INPUT)** và **III (YÊU CẦU CHO AI)** gửi cho AI.

---

## 📥 II. THÔNG TIN ĐẦU VÀO CẦN CUNG CẤP (INPUT)

```text
TITLE = [Điền tiêu đề bài nghe, ví dụ: IELTS Listening Practice Test 1]
YOUTUBE_URL = [BẮT BUỘC: Điền link video YouTube thật, ví dụ: https://www.youtube.com/watch?v=AbCdEfGh123]

TRANSCRIPT_DATA = [
  {
    "speaker": "RECEPTIONIST",
    "parts": [
      { "text": "Good morning, West Bay Hotel " },
      { "blank": "reservation", "hint": "r__________" },
      { "text": " desk. How can I help you today?" }
    ]
  },
  {
    "speaker": "CUSTOMER",
    "parts": [
      { "text": "Hello, I'd like to book a " },
      { "blank": "double", "hint": "d_____" },
      { "text": " room for three nights starting next " },
      { "blank": "Friday", "hint": "F_____" },
      { "text": "." }
    ]
  }
]
```

*(Lưu ý: Nếu chỉ có transcript thô, yêu cầu AI tự động đục lỗ 30% - 40% các từ vựng quan trọng theo định dạng trên).*

---

## 🤖 III. YÊU CẦU & BỘ QUY TẮC BẮT BUỘC CHO AI

AI khi tạo file HTML bài học YouTube phải tuân thủ nghiêm ngặt các quy tắc sau:

### 1. Quy tắc Video YouTube (Chống lỗi Error 153)
* **Bắt buộc có meta referrer:** Trong thẻ `<head>` phải có:
  ```html
  <meta name="referrer" content="strict-origin-when-cross-origin">
  ```
* **Bắt buộc cấu hình thẻ `<iframe>` chuẩn:**
  ```html
  <iframe id="ytPlayer" class="w-full h-full border-0" 
    src="https://www.youtube.com/embed/{YOUTUBE_ID}?enablejsapi=1" 
    title="Audio Video Player" 
    referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" 
    allowfullscreen>
  </iframe>
  ```
* **Chống video giả / Rickroll:**
  - **TUYỆT ĐỐI KHÔNG** dùng video ID `dQw4w9WgXcQ` (Never Gonna Give You Up) hoặc bất kỳ video ca nhạc placeholder nào.
  - Tự động tách lấy `{YOUTUBE_ID}` từ `YOUTUBE_URL` (ví dụ `v=AbCdEfGh123` hoặc `youtu.be/AbCdEfGh123`).
  - Nếu người dùng chưa cung cấp `YOUTUBE_URL`, AI phải **dừng lại hỏi link**, KHÔNG được tự ý điền link bừa.

### 2. Giao diện & Trải nghiệm (UI/UX)
* Dùng **Tailwind CSS qua CDN** (`https://cdn.tailwindcss.com`) kết hợp font chữ `Inter`.
* Bố cục 2 cột responsive (`lg:grid-cols-12`):
  * **Cột trái (8 phần):** Danh sách các câu bài nghe với ô input điền từ `.blank-input`, nút nghe lại từng câu.
  * **Cột phải (4 phần, Sticky cố định khi cuộn):** Khung video YouTube tỉ lệ 16:9 + Bảng thống kê (Độ chính xác %, Số từ đúng/sai/gần đúng, Đồng hồ bấm giờ, Danh sách từ vựng đã gõ đúng).
* **Phím tắt:**
  * `Enter` hoặc `Tab`: Chuyển nhanh sang ô trống tiếp theo.
  * `Shift + Enter` hoặc `Shift + Tab`: Lùi về ô trống trước.
  * `Alt + R` hoặc phím `Alt`: Nghe lại câu hiện tại.

---

## 💻 IV. MÃ NGUỒN MẪU HOÀN CHỈNH (TEMPLATE CODE)

Dưới đây là khung code chuẩn đã được tối ưu bảo mật và chống lỗi Error 153. AI cần giữ nguyên cấu trúc khung này và chỉ thay thế `TITLE`, `YOUTUBE_ID` và `lessonData`:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <!-- Bắt buộc để tránh YouTube Error 153 -->
  <meta name="referrer" content="strict-origin-when-cross-origin">
  <title>Dictation: {{TITLE}}</title>
  
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            brand: {
              pink: '#fce7f3',
              pinkHover: '#fbcfe8',
              blue: '#dbeafe',
              blueBtn: '#93c5fd',
            }
          }
        }
      }
    }
  </script>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');
    body {
      font-family: 'Inter', sans-serif;
      background-color: #f4f7fb;
      color: #334155;
    }
    .blank-input {
      border: none;
      border-bottom: 2px solid #93c5fd;
      background-color: rgba(239, 246, 255, 0.7);
      padding: 2px 8px;
      margin: 0 4px;
      border-radius: 4px;
      text-align: center;
      font-weight: 600;
      color: #1e40af;
      outline: none;
      transition: all 0.2s ease;
    }
    .blank-input:focus {
      border-bottom-color: #2563eb;
      background-color: #eff6ff;
      box-shadow: 0 0 0 2px rgba(147, 197, 253, 0.4);
    }
    .blank-input.correct {
      border-bottom-color: #22c55e !important;
      background-color: #dcfce7 !important;
      color: #15803d !important;
    }
    .blank-input.incorrect {
      border-bottom-color: #ef4444 !important;
      background-color: #fee2e2 !important;
      color: #b91c1c !important;
    }
    .blank-input.partial {
      border-bottom-color: #eab308 !important;
      background-color: #fef9c3 !important;
      color: #a16207 !important;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- Header Navigation -->
  <header class="bg-white/80 backdrop-blur-md sticky top-0 z-50 border-b border-gray-100 shadow-xs">
    <div class="max-w-7xl mx-auto px-4 h-16 flex items-center justify-between">
      <div class="flex items-center gap-3">
        <a href="/" class="w-9 h-9 rounded-xl bg-pink-100 text-pink-600 flex items-center justify-center hover:bg-pink-200 transition">
          <span class="text-sm font-bold">←</span>
        </a>
        <h1 class="font-bold text-slate-800 text-base md:text-lg tracking-tight">{{TITLE}}</h1>
      </div>
      <div class="flex items-center gap-3">
        <div class="hidden sm:flex items-center gap-2 text-xs text-gray-500 bg-gray-50 border border-gray-200 px-3 py-1.5 rounded-lg">
          <kbd class="bg-white px-1.5 py-0.5 rounded shadow-2xs font-mono font-semibold">Enter</kbd> Next
          <kbd class="bg-white px-1.5 py-0.5 rounded shadow-2xs font-mono font-semibold ml-1">Alt</kbd> Replay
        </div>
      </div>
    </div>
  </header>

  <!-- Main Content Grid -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 py-6 grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
    
    <!-- Left: Transcript Area (~65% width) -->
    <section class="lg:col-span-8 bg-white rounded-2xl p-6 md:p-8 shadow-sm border border-gray-100 space-y-6">
      <div class="flex justify-between items-center border-b border-gray-100 pb-4">
        <div>
          <h2 class="font-bold text-slate-800 text-lg">Bài tập điền từ</h2>
          <p class="text-xs text-gray-500 mt-0.5">Nghe video và hoàn thành các ô trống bên dưới.</p>
        </div>
        <div class="flex gap-2">
          <button onclick="skipCurrentBlank()" class="px-3 py-1.5 rounded-xl border border-gray-200 text-xs font-semibold hover:bg-gray-50 transition text-gray-600">Bỏ qua (Tab)</button>
          <button onclick="showHint()" class="px-3 py-1.5 rounded-xl border border-blue-200 bg-blue-50 text-blue-700 text-xs font-semibold hover:bg-blue-100 transition">Gợi ý từ</button>
        </div>
      </div>

      <div id="transcriptContainer" class="space-y-4 text-sm md:text-base">
        <!-- Lines injected by JS -->
      </div>
    </section>

    <!-- Right Sidebar (~35% width) -->
    <aside class="lg:col-span-4 space-y-6">
      
      <!-- Video Player Container (Bảo mật referrerpolicy chống lỗi 153) -->
      <div class="bg-black rounded-2xl overflow-hidden shadow-md border border-gray-800 aspect-video relative">
        <iframe id="ytPlayer" class="w-full h-full border-0" 
          src="https://www.youtube.com/embed/{{YOUTUBE_ID}}?enablejsapi=1" 
          title="Audio Video Player" 
          referrerpolicy="strict-origin-when-cross-origin"
          allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" 
          allowfullscreen>
        </iframe>
      </div>

      <!-- Stats Card -->
      <div class="bg-white rounded-2xl p-6 shadow-sm border border-gray-100 space-y-5">
        <div class="flex justify-between items-center border-b border-gray-100 pb-3">
          <h3 class="font-bold text-slate-800 text-base">Thống kê kết quả</h3>
          <div class="bg-pink-100 text-pink-700 font-mono font-bold px-3 py-1 rounded-full text-sm">
            <span id="timer">00:00</span>
          </div>
        </div>

        <div class="grid grid-cols-2 gap-3">
          <div class="bg-blue-50/80 rounded-xl p-4 text-center border border-blue-100">
            <div id="statAccuracy" class="text-2xl font-bold text-slate-800">0%</div>
            <div class="text-xs text-gray-500 font-medium mt-1">Độ chính xác</div>
          </div>
          <div class="bg-blue-50/80 rounded-xl p-4 text-center border border-blue-100">
            <div id="statCorrect" class="text-2xl font-bold text-slate-800">0</div>
            <div class="text-xs text-gray-500 font-medium mt-1">Đúng</div>
          </div>
          <div class="bg-amber-50/80 rounded-xl p-4 text-center border border-amber-100">
            <div id="statPartial" class="text-2xl font-bold text-slate-800">0</div>
            <div class="text-xs text-gray-500 font-medium mt-1">Gần đúng</div>
          </div>
          <div class="bg-red-50/80 rounded-xl p-4 text-center border border-red-100">
            <div id="statWrong" class="text-2xl font-bold text-slate-800">0</div>
            <div class="text-xs text-gray-500 font-medium mt-1">Chưa đúng</div>
          </div>
        </div>

        <!-- Correct Words Collection -->
        <div>
          <h4 class="text-xs font-bold text-gray-400 uppercase tracking-wider mb-2">Từ vựng đã hoàn thành</h4>
          <div id="correctWordsList" class="flex flex-wrap gap-1.5 max-h-36 overflow-y-auto pr-1">
            <span class="text-xs text-gray-400 italic">Chưa có từ nào...</span>
          </div>
        </div>
      </div>
    </aside>
  </main>

  <script>
    const lessonData = {
      title: "{{TITLE}}",
      sentences: [
        /* DATA INJECTED HERE */
      ]
    };

    let timerSeconds = 0;
    let timerInterval = null;
    const correctWords = new Set();
    const blankStates = {};

    function initApp() {
      const container = document.getElementById('transcriptContainer');
      container.innerHTML = '';
      let globalBlankCount = 0;

      lessonData.sentences.forEach((sentence) => {
        const lineEl = document.createElement('div');
        lineEl.className = 'flex items-start gap-3 py-1.5 hover:bg-slate-50/50 rounded-lg p-2 transition';

        const playBtn = document.createElement('button');
        playBtn.className = 'mt-1 w-6 h-6 rounded-full bg-pink-400 hover:bg-pink-500 text-white flex items-center justify-center shrink-0 transition text-xs shadow-xs';
        playBtn.innerHTML = '►';
        playBtn.title = 'Nghe lại câu này';
        playBtn.onclick = () => playSentenceAudio(sentence);

        const contentEl = document.createElement('div');
        contentEl.className = 'flex-1 flex flex-wrap items-center gap-y-2 leading-relaxed';

        const speakerEl = document.createElement('span');
        speakerEl.className = 'font-bold text-slate-800 mr-2 uppercase text-sm tracking-wide';
        speakerEl.textContent = `${sentence.speaker} :`;
        contentEl.appendChild(speakerEl);

        sentence.parts.forEach((part) => {
          if (part.text) {
            const textNode = document.createElement('span');
            textNode.textContent = part.text;
            contentEl.appendChild(textNode);
          } else if (part.blank) {
            const blankIdx = globalBlankCount++;
            blankStates[blankIdx] = {
              answer: part.blank.trim().toLowerCase(),
              status: 'pending',
              hint: part.hint || ''
            };

            const input = document.createElement('input');
            input.type = 'text';
            input.dataset.index = blankIdx;
            input.className = 'blank-input';
            const widthCh = Math.max(part.blank.length + 2, 6);
            input.style.width = `${widthCh * 0.75}rem`;

            input.onkeydown = (e) => handleKeyDown(e);

            contentEl.appendChild(input);
          }
        });

        lineEl.appendChild(playBtn);
        lineEl.appendChild(contentEl);
        container.appendChild(lineEl);
      });

      startTimer();
      updateStats();
    }

    function checkInput(inputEl) {
      const idx = parseInt(inputEl.dataset.index);
      const userVal = inputEl.value.trim().toLowerCase();
      const targetVal = blankStates[idx].answer;

      if (!userVal) {
        inputEl.className = 'blank-input';
        blankStates[idx].status = 'pending';
      } else if (userVal === targetVal) {
        inputEl.className = 'blank-input correct';
        blankStates[idx].status = 'correct';
        correctWords.add(targetVal);
        focusNextBlank(idx);
      } else if (targetVal.startsWith(userVal)) {
        inputEl.className = 'blank-input partial';
        blankStates[idx].status = 'partial';
      } else {
        inputEl.className = 'blank-input incorrect';
        blankStates[idx].status = 'incorrect';
      }

      updateStats();
    }

    function focusNextBlank(currentIdx) {
      const inputs = document.querySelectorAll('.blank-input');
      if (currentIdx + 1 < inputs.length) {
        inputs[currentIdx + 1].focus();
      }
    }

    function handleKeyDown(e) {
      if (e.key === 'Enter') {
        e.preventDefault();
        checkInput(e.target);
        return;
      }
      if (e.key === 'Tab') {
        e.preventDefault();
        const inputs = Array.from(document.querySelectorAll('.blank-input'));
        const currentIdx = inputs.indexOf(e.target);
        if (e.shiftKey) {
          if (currentIdx > 0) inputs[currentIdx - 1].focus();
        } else {
          if (currentIdx < inputs.length - 1) inputs[currentIdx + 1].focus();
        }
      }
    }

    function updateStats() {
      const total = Object.keys(blankStates).length;
      let correct = 0, partial = 0, wrong = 0;

      Object.values(blankStates).forEach(st => {
        if (st.status === 'correct') correct++;
        else if (st.status === 'partial') partial++;
        else if (st.status === 'incorrect') wrong++;
      });

      const accuracy = total > 0 ? Math.round((correct / total) * 100) : 0;

      document.getElementById('statAccuracy').textContent = `${accuracy}%`;
      document.getElementById('statCorrect').textContent = correct;
      document.getElementById('statPartial').textContent = partial;
      document.getElementById('statWrong').textContent = wrong;

      const wordsListEl = document.getElementById('correctWordsList');
      if (correctWords.size === 0) {
        wordsListEl.innerHTML = '<span class="text-xs text-gray-400 italic">Chưa có từ nào...</span>';
      } else {
        wordsListEl.innerHTML = Array.from(correctWords).map(w => 
          `<span class="bg-emerald-50 text-emerald-700 border border-emerald-200 px-2.5 py-1 rounded-lg font-medium text-xs shadow-2xs">${w}</span>`
        ).join('');
      }
    }

    function playSentenceAudio(sentence) {
      const fullText = sentence.parts.map(p => p.text || p.blank).join(' ');
      if ('speechSynthesis' in window) {
        window.speechSynthesis.cancel();
        const utterance = new SpeechSynthesisUtterance(fullText);
        utterance.lang = 'en-US';
        utterance.rate = 1.0;
        window.speechSynthesis.speak(utterance);
      }
    }

    function replayCurrentLine() {
      const activeEl = document.activeElement;
      if (activeEl && activeEl.classList.contains('blank-input')) {
        const idx = parseInt(activeEl.dataset.index);
        let count = 0;
        for (const sentence of lessonData.sentences) {
          for (const part of sentence.parts) {
            if (part.blank) {
              if (count === idx) {
                playSentenceAudio(sentence);
                return;
              }
              count++;
            }
          }
        }
      } else if (lessonData.sentences.length > 0) {
        playSentenceAudio(lessonData.sentences[0]);
      }
    }

    function skipCurrentBlank() {
      const activeEl = document.activeElement;
      const inputs = Array.from(document.querySelectorAll('.blank-input'));
      let currentIdx = inputs.indexOf(activeEl);
      if (currentIdx === -1) currentIdx = 0;
      
      const blankInfo = blankStates[currentIdx];
      if (blankInfo && blankInfo.status !== 'correct') {
        inputs[currentIdx].value = blankInfo.answer;
        checkInput(inputs[currentIdx]);
      }
      
      if (currentIdx < inputs.length - 1) {
        inputs[currentIdx + 1].focus();
      }
    }

    function showHint() {
      const activeEl = document.activeElement;
      if (activeEl && activeEl.classList.contains('blank-input')) {
        const idx = parseInt(activeEl.dataset.index);
        const blankInfo = blankStates[idx];
        if (blankInfo) {
          const ans = blankInfo.answer;
          const currentVal = activeEl.value;
          if (currentVal.length < ans.length) {
            activeEl.value = ans.substring(0, currentVal.length + 1);
            checkInput(activeEl);
          }
        }
      }
    }

    function startTimer() {
      if (timerInterval) clearInterval(timerInterval);
      timerSeconds = 0;
      timerInterval = setInterval(() => {
        timerSeconds++;
        const mins = String(Math.floor(timerSeconds / 60)).padStart(2, '0');
        const secs = String(timerSeconds % 60).padStart(2, '0');
        document.getElementById('timer').textContent = `${mins}:${secs}`;
      }, 1000);
    }

    document.addEventListener('keydown', (e) => {
      if (e.altKey && (e.key === 'r' || e.key === 'R' || e.key === 'Alt')) {
        e.preventDefault();
        replayCurrentLine();
      }
    });

    window.onload = initApp;
  </script>
</body>
</html>
```
