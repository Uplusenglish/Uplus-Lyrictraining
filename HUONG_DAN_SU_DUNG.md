# 🎧 HƯỚNG DẪN SỬ DỤNG DỰ ÁN DICTATION WORKSHEET

Chào mừng bạn đến với dự án **Uplus Lyrictraining (Dictation Worksheet)** — hệ thống tạo và xuất bản bài tập luyện nghe chép chính tả tiếng Anh tương tác (Karaoke đồng bộ theo chữ, tự động dừng khi gặp ô trống, chấm điểm thông minh).

Tài liệu này hướng dẫn trọn quy trình làm việc chuẩn khi dự án đã được kết nối **GitHub** và **Vercel**: từ lúc tải dự án về máy, tạo bài mới bằng AI, kiểm tra thử cho đến lúc đẩy lên web trực tuyến.

> **Thông tin dự án:**
> - **GitHub Repository:** `https://github.com/Uplusenglish/Uplus-Lyrictraining` (nhánh chính: `main`)
> - **Vercel Project:** `uplus-lyrictrainings` (tự động deploy từ GitHub)
> - **Đường dẫn bài học:** `https://<ten-mien-vercel>/<slug-bai-hoc>` (ví dụ: `/should-schoolchildren-have-jobs`, `/9-2-1`)

> [!TIP]
> **🤖 Dành cho người chưa biết dùng Git / GitHub:**  
> Bạn **không cần nhớ bất kỳ câu lệnh Git nào**! Mọi thao tác như đăng nhập GitHub, tải bản mới nhất (`git pull`) trước khi làm bài, hay lưu và đẩy bài lên web (`git commit` & `git push`), **Antigravity đều có thể làm giúp bạn**.  
> Nếu không biết làm hoặc gặp lỗi, bạn chỉ cần mở khung chat và nhắn thẳng cho **Antigravity**:
> - Lần đầu cài đặt: *"Hướng dẫn mình cài Git và đăng nhập GitHub trên máy này nhé"*
> - Trước mỗi lần làm bài mới: *"Pull code mới nhất về giúp mình nhé"*
> - Sau khi làm xong bài: *"Commit và push bài mới lên GitHub giúp mình nhé"*

---

## 📁 1. CẤU TRÚC THƯ MỤC DỰ ÁN

```text
Uplus-Lyrictraining/
├── index.html                       # Trang chủ hiển thị danh sách toàn bộ bài học
├── vercel.json                      # Cấu hình Clean URL tự động cho mọi bài trong lessons/
├── .gitignore                       # Chặn đẩy nhầm file tạm (.mp3, .m4a, yt-dlp.exe, .vercel/)
├── HUONG_DAN_SU_DUNG.md             # Tài liệu hướng dẫn chi tiết (file này)
├── README.md                        # Giới thiệu nhanh dự án
├── lessons/                         # 📚 Thư mục chứa toàn bộ bài học (.html)
│   ├── should-schoolchildren-have-jobs.html
│   ├── the-impact-of-plastic.html
│   ├── l8-2-1.html
│   ├── l8-2-2.html
│   ├── l9-2-2.html
│   ├── l90.html
│   ├── 9-2-1.html
│   └── 15-4-2.html
├── templates/                       # 🧩 File HTML mẫu chuẩn (KHÔNG sửa trực tiếp khi tạo bài mới)
│   ├── template-audio.html          # ⭐ Mẫu chuẩn cho bài nghe Audio MP3
│   └── template-youtube.html        # ⭐ Mẫu chuẩn cho bài nghe Video YouTube
├── tools/                           # 🛠️ Gói Skill dự phòng để cài toàn máy
│   └── dictation-skill-package.zip
└── .agents/skills/                  # 🤖 Skill tự động hóa cho AI (tự nhận diện khi mở repo)
    └── dictation-worksheet-creator/
```

---

## 💻 2. THIẾT LẬP LẦN ĐẦU (CHO NGƯỜI MỚI)

Bạn chỉ cần làm bước này **1 lần duy nhất** trên máy tính mới:

### Bước 1: Cài đặt Git & Cấp quyền GitHub
1. **Kiểm tra máy đã có Git chưa:** Mở **CMD / PowerShell** (Windows) hoặc **Terminal** (Mac: nhấn `Cmd + Space` → gõ `Terminal`) và chạy:
   ```bash
   git --version
   ```
   - Nếu hiện số phiên bản (ví dụ `git version 2.xx.x`) → Máy đã có sẵn Git, chuyển sang mục 2 bên dưới.
   - Nếu chưa có Git → Cài nhanh theo hệ điều hành của bạn:

   **🪟 Trên Windows (chỉ mất ~1 phút):**
   - **Cách nhanh (Windows 10/11):** Chạy lệnh sau trong CMD / PowerShell:
     ```powershell
     winget install --id Git.Git -e --source winget
     ```
   - **Cách thủ công:** Tải bộ cài tại [git-scm.com/downloads](https://git-scm.com/downloads), mở file cài đặt và bấm **Next** đến khi hoàn tất.
   - Cài xong **tắt cửa sổ CMD/PowerShell rồi mở lại** để lệnh `git` có hiệu lực.

   **🍎 Trên macOS (Mac):**
   - Khi bạn gõ `git --version` lần đầu trên máy Mac chưa cài Git, hệ thống sẽ **tự hiện hộp thoại mời cài Xcode Command Line Tools** → chỉ cần bấm **Install** và chờ cài xong.
   - Hoặc tự kích hoạt cài bằng lệnh trong Terminal:
     ```bash
     xcode-select --install
     ```
   - *(Nếu máy đã cài Homebrew, cũng có thể chạy `brew install git`).*
   - Cài xong **tắt Terminal rồi mở lại**, gõ `git --version` thấy hiện số phiên bản là thành công.

2. **Đăng nhập GitHub trên máy local & Cấp quyền truy cập repo (`Uplusenglish/Uplus-Lyrictraining`):**
   - **Bước 2a — Khai báo tên và email Git trên máy (chỉ cần chạy 1 lần duy nhất):**
     ```bash
     git config --global user.name "Ten cua ban"
     git config --global user.email "email-github-cua-ban@gmail.com"
     ```
   - **Bước 2b — Đăng nhập tài khoản GitHub trên máy local:**
     - **🪟 Windows:** Bộ cài Git đã có sẵn *Git Credential Manager*. Bạn có thể đăng nhập theo 1 trong 2 cách:
       - *Cách 1 (Khuyên dùng — ngay trong Antigravity IDE / VS Code):* Bấm vào biểu tượng hình người (**Accounts**) ở góc dưới bên trái → chọn **Sign in with GitHub** → đăng nhập trên trình duyệt bằng tài khoản trung tâm (`upload10.uplus@gmail.com`) rồi bấm **Authorize**.
       - *Cách 2 (Tự động bật khi push):* Lần đầu chạy `git push`, cửa sổ trình duyệt sẽ tự bật ra → chọn **Sign in with your browser** → đăng nhập tài khoản trung tâm (`upload10.uplus@gmail.com`) để lưu phiên đăng nhập vĩnh viễn trên máy.
     - **🍎 macOS:** Đăng nhập GitHub trực tiếp ngay trong **Antigravity IDE / VS Code** (bấm biểu tượng tài khoản góc dưới bên trái → *Sign in with GitHub*) hoặc dùng GitHub CLI:
       ```bash
       brew install gh
       gh auth login
       ```
       Sau đó lần lượt chọn `GitHub.com` → `HTTPS` → `Login with a web browser` và đăng nhập bằng tài khoản trung tâm (`upload10.uplus@gmail.com`) *(lưu ý: GitHub không còn hỗ trợ nhập mật khẩu trực tiếp trong Terminal Mac)*.
   - **💡 Nếu bạn chưa rành thao tác này:** Đừng ngại, cứ nhắn trực tiếp cho **Antigravity** (*"Hỗ trợ mình cấu hình và đăng nhập GitHub trên máy này nhé"*), Antigravity sẽ kiểm tra và dẫn bạn từng bước!

> [!IMPORTANT]
> **Ngoại lệ — Nếu máy bạn đã đăng nhập sẵn tài khoản GitHub cá nhân từ trước:**  
> Để không bị lỗi từ chối quyền (`403 Permission denied`) khi đẩy bài mà vẫn giữ nguyên tài khoản cá nhân của bạn:
> 1. Mở trình duyệt (hoặc tab ẩn danh), đăng nhập GitHub bằng tài khoản của trung tâm: **`upload10.uplus@gmail.com`**.
> 2. Vào repo `Uplusenglish/Uplus-Lyrictraining` → chọn **Settings** → **Collaborators** → bấm **Add people**.
> 3. Nhập username/email tài khoản GitHub cá nhân của bạn để tự mời mình làm **Collaborator**.
> 4. Vào email hoặc thông báo trên tài khoản GitHub cá nhân bấm **Accept invitation** là xong — từ đó bạn `git push` bình thường bằng chính tài khoản cá nhân!

### Bước 2: Tải dự án từ GitHub về máy (Clone)
Mở Terminal / PowerShell tại thư mục bạn muốn lưu dự án và chạy:

```powershell
git clone https://github.com/Uplusenglish/Uplus-Lyrictraining.git
cd Uplus-Lyrictraining
```

### Bước 3: Mở dự án bằng Antigravity / VS Code
- **Trên Antigravity:** Tạo một **Project mới** → bấm **Add Folder** → chọn thư mục `Uplus-Lyrictraining` vừa clone về máy.
- **Trên VS Code (nếu dùng):** Chọn **File → Open Folder...** và mở thư mục `Uplus-Lyrictraining`.
- Vì dự án đã tích hợp sẵn `.agents/skills/dictation-worksheet-creator/`, **AI trong Antigravity sẽ tự động nhận diện Skill** mà không cần cài đặt thêm gì!

> [!TIP]
> **Muốn dùng Skill ở các thư mục/dự án khác trên máy?**  
> Giải nén file [`tools/dictation-skill-package.zip`](./tools/dictation-skill-package.zip) vào thư mục Skill cá nhân:
> - **Windows:** `C:\Users\<Ten_User>\.gemini\config\skills\`
> - **Mac/Linux:** `~/.gemini/config/skills/`

---

## 🔄 3. QUY TRÌNH LÀM VIỆC CHUẨN (HẰNG NGÀY)

Mỗi khi cần thêm bài học mới hoặc chỉnh sửa, luôn đi theo đúng **4 bước** sau:

```text
1. git pull  ──▶  2. Nhờ AI tạo bài  ──▶  3. Chạy thử kiểm tra  ──▶  4. git push (Vercel tự deploy)
```

### 🔹 Bước 1: Đồng bộ code mới nhất (`git pull`) — BẮT BUỘC MỖI KHI LÀM BÀI MỚI
Mỗi lần chuẩn bị tạo bài mới hoặc chỉnh sửa, **bắt buộc phải kéo bản mới nhất từ GitHub về máy** để cập nhật các bài đồng nghiệp vừa làm và tránh xung đột (đặc biệt là file `index.html`):

```powershell
git pull origin main
```

*(🤖 **Không biết dùng Git?** Bạn chỉ cần nhắn cho **Antigravity**: **"Pull code mới nhất về giúp mình nhé"** là Antigravity tự làm giúp luôn!)*

---

### 🔹 Bước 2: Tạo bài học mới bằng AI
Mở khung chat AI trong dự án, copy một trong hai mẫu prompt dưới đây, điền thông tin thật rồi gửi:

#### 🎵 Mẫu A: Bài nghe từ file Audio `.mp3`
```text
Tạo giúp mình 1 bài Dictation Worksheet mới (dùng templates/template-audio.html):

TITLE = [Tên bài nghe, ví dụ: 6 Minute English - Climate Change]
AUDIO_URL = [Link file .mp3 công khai, ví dụ: https://example.com/climate-change.mp3]

TRANSCRIPT_DATA = [
  { "id": 1, "start": 0.0, "end": 5.2, "text": "NEIL: Hello and welcome to 6 Minute English." },
  { "id": 2, "start": 5.3, "end": 9.8, "text": "BETH: Today we are discussing climate change." }
]

Yêu cầu:
- Lưu file vào thư mục lessons/ theo tên chuẩn kebab-case.
- Cập nhật thẻ bài học mới vào index.html.
```

#### 🎬 Mẫu B: Bài nghe từ Video YouTube
```text
Tạo giúp mình 1 bài Dictation Worksheet từ video YouTube (dùng templates/template-youtube.html):

TITLE = [BẮT BUỘC: Tên bài nghe, ví dụ: IELTS Listening Practice Test 1]
YOUTUBE_URL = [BẮT BUỘC: Link YouTube thật, ví dụ: https://www.youtube.com/watch?v=xxxxxxxxxxx]

Yêu cầu:
- Tự bóc tách phụ đề/timestamp từ YouTube (hoặc khớp theo kịch bản mình gửi kèm bên dưới).
- Loại bỏ các câu dẫn hướng dẫn thi ngoài lề của Narrator nếu có.
- (Tuỳ chọn) Nếu mình gửi kèm danh sách từ gạch chân/PDF, đưa các từ đó vào skipWords để không đục lỗ.
- Lưu file vào thư mục lessons/ và cập nhật thẻ bài mới trong index.html.
```

> [!WARNING]
> **2 quy tắc bắt buộc khi tạo bài:**
> 1. **Tên file phải là `kebab-case`** (chỉ gồm chữ thường `a-z`, số `0-9` và dấu gạch ngang `-`, không dấu tiếng Việt, không khoảng trắng). Ví dụ: `lessons/smart-cities.html`, `lessons/15-4-2.html`.
> 2. **Không dùng link/ID YouTube mẫu.** Nếu chưa có link video thật, cần lấy link thật trước khi tạo bài.

---

### 🔹 Bước 3: Chạy thử & Nghiệm thu trên máy (30 giây)

Để test đúng như môi trường web thật (đặc biệt là tránh lỗi YouTube **Error 153** khi mở trực tiếp bằng `file:///`), hãy bật một máy chủ cục bộ nhanh:

```bash
# Trên Windows:
python -m http.server 3000

# Trên macOS (Mac):
python3 -m http.server 3000
```
*(Hoặc bấm nút **Go Live** nếu dùng extension Live Server trong VS Code).*

Sau đó mở trình duyệt vào `http://localhost:3000` (hoặc `http://localhost:3000/lessons/<ten-file>.html`) và kiểm tra nhanh 4 điểm:

1. **Đúng nguồn phát:** Bấm Play, kiểm tra đúng Audio/Video của bài cần làm.
2. **Hiển thị ổn định:** Video YouTube phát bình thường, không màn hình đen hay báo Error 153.
3. **Tương tác chuẩn:** Chữ chạy karaoke theo tiếng, đến cuối câu chưa điền đủ thì tự dừng, gõ thử 1 từ nhấn `Enter` để kiểm tra chấm điểm.
4. **Liên kết trang chủ:** Trên `index.html` đã có thẻ bài mới, bấm vào đúng đường dẫn `/<slug-bai-hoc>`, và trong bài có nút `← Trang chủ`.

---

### 🔹 Bước 4: Lưu (`commit`) & Đẩy lên GitHub (`push`) để tự động Deploy lên Vercel

Sau khi kiểm tra bài đã ổn, bạn **cần commit và push lên GitHub** thì bài mới được lưu lại và tự động xuất bản lên web:

```powershell
git add .
git commit -m "Add lesson: <tên-bài-học>"
git push origin main
```

*(🤖 **Không biết chạy lệnh Git?** Cứ nhắn trực tiếp cho **Antigravity**: **"Commit và push bài mới lên GitHub giúp mình nhé!"** — Antigravity sẽ tự kiểm tra `git status`, commit và đẩy lên cho bạn).*

Sau khi `git push` thành công, **Vercel sẽ tự động nhận thay đổi từ GitHub và deploy bản mới trong khoảng 15–30 giây**.

---

## 🌐 4. CÁCH HOẠT ĐỘNG CỦA VERCEL & CLEAN URL

### 🚀 Hai cách Deploy lên Vercel

| Phương thức | Cách thực hiện | Khi nào nên dùng |
| :--- | :--- | :--- |
| **Cách 1: Auto-Deploy qua Git (Khuyên dùng)** | `git push origin main` | **Mặc định cho mọi trường hợp.** Đảm bảo GitHub và web Vercel luôn đồng bộ 100%, không lo mất bài của thành viên khác. |
| **Cách 2: Deploy qua Vercel CLI (Dự phòng)** | `vercel deploy --prod` | Chỉ dùng khi cần test gấp hoặc GitHub đang lỗi kết nối. |

> [!CAUTION]
> **Lưu ý khi dùng `vercel deploy --prod`:**  
> Nếu bạn deploy bằng CLI mà **quên `git push`**, thì ngay khi có người khác (hoặc chính bạn) push một commit mới lên GitHub, Vercel sẽ build lại theo code trên GitHub và **bài bạn deploy tay sẽ bị mất khỏi web**. Vì vậy hãy luôn ưu tiên đẩy qua Git!

### 🔗 Clean URL tự động (`vercel.json`)
File [`vercel.json`](./vercel.json) đã được cấu hình sẵn `{ "handle": "filesystem" }` cùng các quy tắc động:
```json
{ "src": "^/lessons/([^/]+)/?$", "dest": "/lessons/$1.html" },
{ "src": "^/([^/]+)\\.html$", "dest": "/lessons/$1.html" },
{ "src": "^/([^/]+)/?$", "dest": "/lessons/$1.html" }
```
👉 **Ý nghĩa:** Bạn **KHÔNG cần sửa `vercel.json`** mỗi khi thêm bài mới! Chỉ cần tạo file trong `lessons/` (khuyên dùng chuẩn `kebab-case` cho gọn đẹp, nhưng ngay cả khi lỡ có dấu `.`, `_` hay dấu `/` cuối link vẫn không bị lỗi 404):
- File: `lessons/my-new-lesson.html`
- Link truy cập: `https://<ten-mien-vercel>/my-new-lesson`
- Link trong `index.html`: `<a href="/my-new-lesson" class="lesson-card">` *(khi test trên `localhost`, `index.html` tự động trỏ về `/lessons/my-new-lesson.html` nên bấm trực tiếp không bị 404)*

---

## 🎓 5. TÍNH NĂNG & PHÍM TẮT KHI HỌC

- **Karaoke Sync:** Chữ tự động đổi màu khớp theo tiến độ âm thanh đang phát.
- **Tự động tạm dừng (Auto-Pause):** Audio/Video tự dừng ở cuối đoạn nếu còn ô trống chưa điền xong; sau khi điền xong sẽ tự lùi nhẹ để bạn bắt nhịp nghe tiếp.
- **3 mức độ khó & điều chỉnh tốc độ:** Dễ (`20%`), Trung bình (`40%`), Khó (`70%`) và tốc độ từ `0.5×` đến `1.5×`.
- **Chấm điểm thông minh:** Phân biệt **Đúng tuyệt đối**, **Gần đúng (Near-miss)** theo khoảng cách chính tả (Levenshtein), và **Sai/Bỏ qua**.
- **Tra từ điển nhanh:** Click tra từ trực tiếp trên từ điển Cambridge và sao chép nhanh danh sách từ cần ôn.
- **Phím tắt tiện lợi:**
  - `Space`: Phát / Tạm dừng (khi không đặt con trỏ trong ô nhập chữ).
  - `Alt` *(Mac: `Option`)*: Nghe lại (tua lùi 7 giây).
  - `Tab`: Bỏ qua ô hiện tại và hiện đáp án đúng.
  - `Enter`: Xác nhận và chấm điểm từ vừa gõ (hệ thống chỉ chấm sau khi nhấn `Enter`).

---

## 🛟 6. XỬ LÝ CÁC LỖI THƯỜNG GẶP (TROUBLESHOOTING)

### 1. Lỗi không `git push` được (`rejected - fetch first`) hoặc xung đột file `index.html`
**Nguyên nhân:** Có người khác vừa đẩy bài mới lên GitHub trước bạn.  
**Cách xử lý:**
```powershell
git pull --rebase origin main
```
Nếu Git báo conflict (thường chỉ xảy ra ở `index.html` do 2 người cùng thêm thẻ bài mới ở cuối danh sách), hãy mở file hoặc nhờ AI: *"Xử lý giúp mình git conflict ở `index.html`, giữ lại cả hai bài học rồi push lên nhé!"*.

### 2. Mở bài YouTube bị màn hình đen hoặc báo `Error 153`
**Nguyên nhân:** Mở trực tiếp file HTML bằng đường dẫn `file:///...` khiến trình duyệt không gửi thông tin Referrer cho YouTube.  
**Cách xử lý:** Luôn xem qua **link Vercel** hoặc chạy máy chủ local (`python -m http.server 3000` trên Windows / `python3 -m http.server 3000` trên Mac / VS Code Live Server).

### 3. Mở link bài mới trên Vercel bị lỗi `404 NOT_FOUND`
Kiểm tra 2 lý do phổ biến nhất:
1. File trong `lessons/` và `index.html` đã được `git add`, `git commit`, và `git push origin main` thành công chưa? (Đợi 15–30 giây để Vercel build xong).
2. Kiểm tra thẻ `href` trong `index.html` có khớp chính xác tên file trong `lessons/` (kể cả chữ hoa/thường) không — ví dụ `href="/9-2-1"` phải khớp đúng `lessons/9-2-1.html`.

### 4. Đẩy nhầm file audio/video nặng hoặc file tạm lên Git?
File [`.gitignore`](./.gitignore) đã tự động bỏ qua `.vercel/`, `yt-dlp.exe`, `*.mp3`, `*.m4a`, `*.wav`, `*.aac`. Trước khi commit, bạn nên chạy nhanh `git status` để chắc chắn chỉ commit các file HTML bài học và `index.html`.
