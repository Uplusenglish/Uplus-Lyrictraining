# 🎧 HƯỚNG DẪN SỬ DỤNG DỰ ÁN DICTATION WORKSHEET

Chào mừng bạn đến với dự án **Dictation Worksheet** — Hệ thống tạo bài tập luyện nghe chép chính tả tương tác (phong cách Karaoke đồng bộ audio/video).

Tài liệu này giúp bất kỳ ai (dù là người mới) cũng có thể tạo bài học mới và sử dụng ngay lập tức mà không sợ bị nhầm lẫn.

---

## 📁 1. CẤU TRÚC THƯ MỤC DỰ ÁN

```text
dictation/
├── index.html                       # Trang chủ hiển thị danh sách tất cả bài học
├── vercel.json                      # Cấu hình đường dẫn sạch (clean URLs) khi deploy
├── HUONG_DAN_SU_DUNG.md             # File hướng dẫn này
├── README.md                        # Giới thiệu tổng quan dự án
├── lessons/                         # 📚 Thư mục lưu trữ các bài học (.html)
│   ├── should-schoolchildren-have-jobs.html  # Bài mẫu Audio MP3
│   └── 9-2-1.html                            # Bài mẫu Video YouTube
├── templates/                       # 🧩 Thư mục chứa các file HTML mẫu (Templates)
│   ├── template-audio.html          # ⭐ File mẫu chuẩn cho bài nghe Audio MP3
│   └── template-youtube.html        # ⭐ File mẫu chuẩn cho bài nghe Video YouTube
├── tools/                           # 🛠️ Gói cài đặt Skill dự phòng
│   └── dictation-skill-package.zip
└── .agents/skills/                  # 🤖 Skill tự động hóa & Tài liệu quy chuẩn cho AI
    └── dictation-worksheet-creator/
```

---

## 🚀 2. CÁCH HỌC TRỰC TIẾP (OFFLINE & ONLINE)

- **Xem trực tiếp trên mạng (Khuyên dùng):** Sau khi deploy lên Vercel (`vercel deploy --prod`), mở trực tiếp link Vercel của dự án.
- **Học offline trên máy tính:**
  1. Với các bài dùng file **Audio (.mp3)**: Mở trực tiếp file `.html` bằng trình duyệt web bất kỳ.
  2. Với các bài dùng **Video YouTube**: Khuyên dùng Live Server (VS Code) hoặc chạy lệnh `python -m http.server 3000` (hoặc xem trực tiếp trên Vercel) để tránh lỗi YouTube **Error 153** do trình duyệt chặn gửi referrer khi mở file cục bộ (`file:///`).

---

## 📝 3. HƯỚNG DẪN TẠO BÀI HỌC MỚI (DÙNG AI)

Để tạo 1 bài nghe mới, bạn chỉ cần mở AI (Chatbot/Assistant) và copy đoạn Prompt mẫu dưới đây, **điền thông tin bài học thật** rồi gửi cho AI:

### 💡 Mẫu Prompt 1: Tạo từ file Audio `.mp3` (dùng `template-audio.html`)
```text
Tạo giúp mình 1 bài Dictation Worksheet mới (dùng template-audio.html) với thông tin sau:

TITLE = [Điền tên bài nghe, ví dụ: 6 Minute English - Climate Change]
AUDIO_URL = [Điền link file mp3 thật, ví dụ: https://example.com/audio/climate-change.mp3]

TRANSCRIPT_DATA = [
  { "id": 1, "start": 0.0, "end": 5.2, "text": "NEIL: Hello and welcome to 6 Minute English." },
  { "id": 2, "start": 5.3, "end": 9.8, "text": "BETH: I'm Beth and today we are discussing climate change." }
]
```

### 💡 Mẫu Prompt 2: Tạo từ Video YouTube (dùng `template-youtube.html`)
*(Xem mã nguồn mẫu trong file `template-youtube.html` và spec tại `dictation_youtube_prompt.md`)*
```text
Tạo giúp mình 1 bài Dictation Worksheet từ video YouTube (dùng template-youtube.html):

TITLE = [BẮT BUỘC: Điền tên bài nghe, ví dụ: IELTS Listening Practice Test 1]
YOUTUBE_URL = [BẮT BUỘC: Dán link video YouTube THẬT của bài nghe, ví dụ: https://www.youtube.com/watch?v=xxxxxxxxxxx]

Yêu cầu:
- Tự động bóc tách phụ đề từ YouTube sang mốc thời gian transcript giúp mình.
- Sử dụng mẫu template-youtube.html có nhúng YouTube Player API ở sidebar.
- TUYỆT ĐỐI KHÔNG dùng link/ID mẫu.
```

> [!WARNING]
> **LƯU Ý QUAN TRỌNG VỀ LINK YOUTUBE:**
> - Luôn luôn thay `YOUTUBE_URL` bằng đường link video thật của bài học cần làm.
> - Nếu chưa có link video thật, hãy yêu cầu người giao việc cung cấp trước, **tuyệt đối không để trống hoặc giữ nguyên video mẫu**.

### 🌐 Yêu cầu Deploy lên Web
Nếu muốn đưa bài học lên Vercel để học sinh/bạn bè truy cập ngay, hãy thêm câu này vào cuối prompt gửi AI:
```text
-> Hãy thêm route bài này vào vercel.json và deploy lên Vercel giúp mình nhé!
```

---

## ✅ 4. CHECKLIST NGHIỆM THU TRƯỚC KHI BÀN GIAO (30 GIÂY)

Khi người khác hoặc AI bàn giao bài học mới, hãy kiểm tra nhanh 4 bước sau:

1. **Kiểm tra Video/Audio:** Bấm nút Play, kiểm tra xem có đúng là bài học không.
2. **Kiểm tra hiển thị:** Video/Audio có phát trơn tru không (không bị báo màn hình đen "Error 153").
3. **Kiểm tra tương tác:** Chờ chữ chạy theo kiểu karaoke, gõ thử 1 từ vào ô trống và nhấn Enter xem có tự dừng và nhận đáp án không.
4. **Kiểm tra liên kết:** Đã có nút `← Trang chủ` ở đầu trang và đã thêm thẻ bài mới trong `index.html` chưa.

---

## 🛠️ 5. TÍNH NĂNG NỔI BẬT CỦA BÀI HỌC

- **Karaoke Sync**: Chữ tự động tô màu theo đúng mốc thời gian audio/video phát.
- **Tự động tạm dừng (Auto-Pause)**: Audio/video tự động dừng lại khi đến vị trí có từ cần điền.
- **Chấm điểm thông minh**: Phân biệt đúng tuyệt đối, gần đúng (Near-miss) và gõ sai.
- **Phím tắt tiện lợi**:
  - `Space`: Phát / Tạm dừng audio.
  - `Alt`: Phát lại câu hiện tại (Replay).
  - `Tab`: Bỏ qua ô trống hiện tại.
- **Tra từ điển**: Click vào từ vựng sai/bỏ qua để tra trực tiếp trên từ điển Cambridge.

---

## 🤝 6. ĐÓNG GÓP & PHÁT TRIỂN

Mọi bài học mới được tạo theo định dạng `<ten-bai-hoc>.html` nên được tự động liên kết thẻ bài học trong file `index.html` để xuất hiện trên trang chủ.

---

## 📦 7. HƯỚNG DẪN CHUYỂN GIAO SKILL CHO NGƯỜI KHÁC

Bạn có thể chuyển giao trọn gói công cụ này cho bạn bè, đồng nghiệp hoặc học viên theo **2 cách cực kỳ đơn giản**:

### Cách 1: Gửi nguyên thư mục dự án (Tự động kích hoạt 100% - Khuyên dùng)
Trong thư mục dự án đã có sẵn folder `.agents/skills/dictation-worksheet-creator/`.  
👉 Người nhận chỉ cần tải nguyên thư mục `dictation` về máy và mở bằng Antigravity IDE: **Skill sẽ tự động được nhận diện (Auto-discovered) mà không cần cài đặt thêm bất kỳ thứ gì!**

### Cách 2: Gửi file gói `tools/dictation-skill-package.zip` (Để dùng trên toàn máy tính)
Nếu người nhận muốn AI của họ ở bất kỳ project nào cũng biết tạo Dictation:
1. Gửi cho họ file [`tools/dictation-skill-package.zip`](./tools/dictation-skill-package.zip).
2. Họ chỉ cần giải nén thư mục `dictation-worksheet-creator` vào thư mục Skill cá nhân của họ:
   - **Windows:** `C:\Users\<Tên_User>\.gemini\config\skills\`
   - **Mac/Linux:** `~/.gemini/config/skills/`
3. Khởi động lại Antigravity/Gemini — AI sẽ tự động kích hoạt skill `dictation-worksheet-creator` vĩnh viễn!

