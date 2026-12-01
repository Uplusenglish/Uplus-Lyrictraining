---
name: dictation-worksheet-creator
description: >-
  Tự động tạo file HTML bài tập chép chính tả (Dictation Worksheet) tương tác
  từ file Audio MP3 hoặc Video YouTube, đồng bộ karaoke từng chữ, tự động dừng audio
  khi gặp ô trống, chấm điểm thông minh, cập nhật trang chủ index.html và tuỳ chọn deploy lên Vercel.
  Trigger khi người dùng yêu cầu "tạo worksheet", "tạo bài dictation", "tạo bài nghe",
  "deploy bài nghe", hoặc cung cấp AUDIO_URL / YOUTUBE_URL kèm transcript.
---

# Dictation Worksheet Creator

## 📌 Tổng quan

Skill này giúp AI tự động hoá 100% quy trình từ dữ liệu thô (Audio MP3 hoặc Video YouTube + Transcript) thành một trang web bài tập Dictation tương tác hoàn chỉnh và cập nhật vào hệ thống.

---

## 📥 1. Dữ liệu đầu vào (Input)

Kiểm tra người dùng cung cấp 1 trong 2 dạng bài nghe:

### Dạng A: Bài nghe từ File Audio (.mp3)
* `AUDIO_URL`: Link file mp3 trực tiếp (công khai).
* `TITLE`: Tiêu đề bài nghe.
* `TRANSCRIPT_DATA`: Mảng JSON `{ id, start, end, text }`.

### Dạng B: Bài nghe từ Video YouTube
* `YOUTUBE_URL`: Link video YouTube thật (Ví dụ: `https://www.youtube.com/watch?v=VIDEO_ID`).
* `TITLE`: Tiêu đề bài nghe.
* `TRANSCRIPT_DATA`: Mảng JSON `{ id, start, end, text }` (hoặc yêu cầu AI tự bóc tách phụ đề/CC từ YouTube).

---

## 🛠️ 2. Quy trình thực hiện (Workflow)

### Bước 1: Xác định loại bài học & Chọn Template
* Nếu là **Audio MP3** → Sử dụng file mẫu `templates/template-audio.html`.
* Nếu là **Video YouTube** → Sử dụng file mẫu `templates/template-youtube.html`.

### Bước 2: Tạo file HTML bài học mới trong thư mục `lessons/`
1. **Đặt tên file**: Slug hóa `TITLE` thành `lessons/kebab-case.html` — **chỉ dùng chữ thường không dấu, số và dấu gạch ngang `-`** (`[a-z0-9-]`, ví dụ: *"Smart Cities"* → `lessons/smart-cities.html`, *"9.2.1"* → `lessons/9-2-1.html`). File sẽ tự động khớp route động trong `vercel.json` mà **không cần sửa `vercel.json`**.
2. **Thay thế dữ liệu trong Template**:
   - Thay `<title>` và `<h1 class="header-title">` bằng `TITLE`.
   - Với Audio: thay `src="LINK_AUDIO_MP3_VAO_DAY"` bằng `AUDIO_URL`.
   - Với YouTube: thay `const YOUTUBE_VIDEO_ID = '...'` bằng ID thật của video (11 ký tự).
   - Thay `const transcriptData = [...]` bằng dữ liệu `TRANSCRIPT_DATA`.
   - **Xử lý kịch bản (Script Matching)**: Chỉ giữ lại đúng các câu xuất hiện trong Script do người dùng cung cấp. **Loại bỏ hoàn toàn** các câu dẫn hướng dẫn thi ngoài lề của Narrator (như *"You will hear..."*, *"Section 2..."*, *"First you have some time..."*, *"Now listen carefully..."*). Player sẽ tự động tua thẳng đến câu đầu tiên của bài khi bấm Phát và tự động tua qua các đoạn nghỉ/dạo giữa các phần.
   - **Xử lý từ bỏ qua từ file PDF (nếu có)**: Nếu người dùng cung cấp file PDF có từ gạch chân / đóng khung đánh dấu, trích xuất danh sách các từ đó và điền vào `const skipWords = new Set([...]);` để không đục lỗ các từ này.
3. **Giữ nguyên 100%** toàn bộ phần logic JS (Karaoke, Auto-Pause, Levenshtein, Shortcuts, Tra từ điển) và CSS style.

### Bước 3: Cập nhật Trang chủ (`index.html`)
Thêm thẻ card bài học mới vào bên trong `.lessons-grid` của file `index.html`:
```html
<a href="/<slug-bai-hoc>" class="lesson-card">
  <div class="lesson-tag">🎧 Bài mới</div>
  <div class="lesson-title"><TITLE></div>
  <div class="lesson-meta">
    <span>⏱️ ~5 phút</span>
    <span>📝 B1–B2</span>
  </div>
  <div class="lesson-footer">
    <div>
      <div style="font-size:0.72rem;color:var(--muted);margin-bottom:4px;">Độ khó</div>
      <div class="difficulty-bar medium">
        <span></span><span></span><span></span>
      </div>
    </div>
    <div class="lesson-arrow">▶</div>
  </div>
</a>
```

### Bước 4: Đẩy lên GitHub & Deploy lên Vercel (Tùy chọn)
* **Chỉ thực hiện khi người dùng yêu cầu push / deploy**.
* **Cách chuẩn (Khuyên dùng — Auto-Deploy qua GitHub → Vercel):**
  1. Kiểm tra `git status` để chắc chắn chỉ đưa các file hợp lệ (không lẫn file audio/video tạm).
  2. Chạy lần lượt:
     ```powershell
     git pull --rebase origin main
     git add lessons/<slug-bai-hoc>.html index.html
     git commit -m "Add lesson: <TITLE>"
     git push origin main
     ```
  3. Vercel (`uplus-lyrictrainings`) sẽ tự động build và xuất bản bản mới sau ~15–30 giây.
* **Cách dự phòng (Vercel CLI):** Chỉ chạy `vercel deploy --prod --yes` khi người dùng yêu cầu rõ deploy trực tiếp qua CLI; đồng thời nhắc người dùng nên `git push` để tránh bị lần push Git tiếp theo ghi đè mất bài.
* Báo lại đường dẫn bài học mới (ví dụ: `/<slug-bai-hoc>` trên tên miền Vercel của dự án).
