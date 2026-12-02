# RULE FILE — DICTATION WORKSHEET 8.2.1

Quick reference. Tra nhanh khi cần kiểm tra 1 điểm cụ thể.

---

## 1. INPUT

| Biến | Mô tả |
|------|-------|
| `AUDIO_URL` | Link mp3 trực tiếp |
| `TITLE` | → `<title>` và `<h1.header-title>` |
| `TRANSCRIPT_DATA` | Mảng `{ id, start, end, text }` |

**Transcript format:**
- SPEAKER viết HOA + `": "` (có space)
- Timestamp: float giây, không overlap

---

## 2. BLANK SELECTION

**Bỏ qua câu mở đầu (Narrator/Intro):**
- Toàn bộ các câu bắt đầu bằng `NARRATOR:`, `ANNOUNCER:`, `INTRO:` được **giữ nguyên 100% chữ, KHÔNG tạo ô trống**, audio phát qua liên tục không dừng.

**Eligible** nếu ĐỒNG THỜI:
- `!isNarrator` (không thuộc câu Narrator)
- `isWord = true` (có ký tự chữ/số)
- `!isSpeakerLabel` (không đứng ngay trước `:`)
- `!simpleWords` (không trong danh sách từ đơn giản)
- `!skipWords` (không thuộc danh sách từ bỏ qua, ví dụ trích xuất từ file PDF)
- `!/^[A-Z0-9]/.test(word)` (không bắt đầu HOA hoặc số)

**Tỉ lệ:** easy=20% | medium=40% | hard=70%

---

## 3. TIMING & AUDIO SYNC

**Word Timing:** Tính bằng phép nội suy đơn giản trên tổng số từ (trừ speaker label).
```js
word.wordTime = segData.start + (wordCounter / Math.max(totalNonSpeakerWords, 1)) * segDur;
```

**Highlight:** Dựa vào `wordTime`.
```js
if (curTime >= wordTime) { span.classList.add('played'); }
```

---

## 4. PAUSE LOGIC (END OF SEGMENT)

Không còn dùng chunk. Thay vào đó, tự động dừng audio ở **cuối đoạn (segment)** nếu đoạn đó chưa được điền xong.
- Điều kiện dừng: `!isSegmentFullyFilled(seg) && curTime >= (seg.end - 0.4) && !hasAutoPaused`
- Khi dừng: 
  1. `audio.pause(); hasAutoPaused = true;`
  2. Focus vào `.blank-input:not(.correct)` đầu tiên của đoạn.

---

## 5. RESUME LOGIC (LÙI 5 GIÂY)

Khi người dùng nhấn Enter/chọn đáp án xong cho 1 blank:
- Audio sẽ lùi lại 5 giây: `audio.currentTime = Math.max(0, audio.currentTime - 5);`
- Nếu đoạn vẫn còn chỗ trống (`!isSegmentFullyFilled(seg)`), focus vào ô tiếp theo.
- Tiếp tục phát: `audio.play(); hasAutoPaused = false;`

---

## 6. KEYBOARD SHORTCUTS

| Phím | Hành động | Điều kiện |
|------|-----------|-----------|
| `Space` | togglePlay() | `activeElement.tagName !== 'INPUT'` |
| `Alt` | replaySegment() — lùi 7 giây | bất kỳ |
| `Tab` | skipSegment() — điền đáp án đúng, bỏ qua | bất kỳ |
| `Enter` | submit đáp án | khi focus vào blank-input |

---

## 7. GRADING

- **Chỉ chấm đáp án khi người dùng nhấn `Enter`** (KHÔNG tự động chấm hoặc chấp nhận kết quả trong sự kiện `oninput` khi người dùng đang gõ). Nếu ô trống rỗng thì bỏ qua khi nhấn Enter.
- Exact match khi nhấn Enter -> correct.
- Khoảng cách Levenshtein <= 1 (từ ngắn) hoặc <= 2 (từ > 5 ký tự) khi nhấn Enter -> near-miss.
- Sai -> `.incorrect`, disabled, `isFilled = true`, shake animation, và trigger `resumePlayback`.
