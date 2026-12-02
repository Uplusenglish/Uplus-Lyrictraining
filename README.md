# 🎧 Dictation Worksheet Project (Uplus Lyrictraining)

Hệ thống tạo và xuất bản các bài tập luyện nghe chép chính tả tiếng Anh tương tác (Karaoke Sync, Auto-Pause, chấm điểm thông minh), quản lý mã nguồn bằng **GitHub** và tự động triển khai trên **Vercel**.

👉 **Xem hướng dẫn chi tiết đầy đủ tại:** [`HUONG_DAN_SU_DUNG.md`](./HUONG_DAN_SU_DUNG.md)

> 💡 **Chưa biết dùng Git / GitHub?** Đừng lo — từ bước đăng nhập GitHub lần đầu, `git pull` mỗi khi làm bài mới cho đến `commit` & `push` lên web, bạn cứ **nhắn trực tiếp cho Antigravity làm giúp nhé!**

---

## ⚡ Quick Start

1. **Tải dự án về máy (lần đầu):**
   ```powershell
   git clone https://github.com/Uplusenglish/Uplus-Lyrictraining.git
   ```
2. **Đồng bộ trước khi làm việc:**
   ```powershell
   git pull origin main
   ```
3. **Tạo bài mới bằng AI:** Mở dự án trong Antigravity IDE (Skill trong `.agents/skills/` sẽ tự kích hoạt) và gửi `TITLE` + `AUDIO_URL` hoặc `YOUTUBE_URL` kèm transcript.
   - Bài học mới lưu trong [`lessons/`](./lessons/) với tên `kebab-case.html` (sử dụng mẫu tại [`templates/`](./templates/)).
   - Cập nhật thẻ bài học trong [`index.html`](./index.html). *(Không cần sửa [`vercel.json`](./vercel.json) vì đã có Clean URL tự động).*
4. **Chạy thử cục bộ (tránh lỗi YouTube Error 153):**
   ```bash
   python -m http.server 3000   # Windows (Mac dùng: python3 -m http.server 3000)
   ```
5. **Xuất bản lên Web (Auto-Deploy Vercel):**
   ```powershell
   git add .
   git commit -m "Add lesson: <ten-bai-hoc>"
   git push origin main
   ```
