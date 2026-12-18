# Hướng dẫn đưa Dự án SEO Production lên GitHub & Cập nhật vào Hub

Tài liệu dành cho thành viên team SEO lần đầu đưa folder `SEO Production - <Dự án>` từ máy tính lên GitHub và gắn link vào bảng tổng hợp.

---

## Phần 1 — Đẩy folder dự án từ máy lên repo Private mới

### Bước 1: Tạo repo trống (Private) trên GitHub
1. Truy cập https://github.com/new (hoặc tạo trong Organization nếu được phân quyền).
2. **Repository name:** đặt theo mẫu `seo-<ten-du-an-khong-dau>` (ví dụ: `seo-ancuong`, `seo-apohair`, `seo-chinsu`, `seo-indochinalight`).
3. **Visibility:** **BẮT BUỘC chọn `Private`**.
4. **Không** tick thêm `Add a README file` hoặc `.gitignore` (vì folder dự án đã có sẵn).
5. Bấm **Create repository** và copy đường dẫn HTTPS (ví dụ: `https://github.com/<org-hoac-user>/seo-ancuong.git`).

### Bước 2: Kiểm tra nhanh trước khi push (chống lộ key)
Đảm bảo trong folder dự án **không commit** các file chứa mật khẩu / credential:
- `.env`, `.env.local`
- File JSON của Google Service Account (`*credentials*.json`, `*service-account*.json`)
- File `*.key`, `*.pem`, token cá nhân

*(Folder chuẩn từ master `seo-production` đã có sẵn `.gitignore`, nhưng luôn kiểm tra lại khi chạy `git status`.)*

### Bước 3: Đẩy code lên GitHub

#### Cách A — Dùng GitHub Desktop (dễ nhất cho người mới)
1. Mở **GitHub Desktop** → `File` → `Add Local Repository...` → chọn folder `SEO Production - <Dự án>`.
2. Nếu ứng dụng báo chưa phải Git repository → bấm **create a repository** ngay trong hộp thoại đó.
3. Ở ô Commit (góc dưới trái), nhập `init: khởi tạo repo dự án <tên dự án>` → bấm **Commit to main**.
4. Chọn **Publish repository** (nhớ tick **Keep this code private**), hoặc vào `Repository` → `Repository Settings` → `Remote` dán URL repo vừa tạo ở Bước 1 → bấm **Push origin**.

#### Cách B — Dùng Terminal
Mở Terminal ngay bên trong folder dự án và chạy lần lượt:

```bash
git init -b main
git status   # kiểm tra nhanh không có file credential nhạy cảm
git add -A
git commit -m "init: khởi tạo repo dự án <tên dự án>"
git remote add origin https://github.com/<org-hoac-user>/seo-<ten-du-an>.git
git push -u origin main
```

---

## Phần 2 — Tự cập nhật link vào SEO Production Hub

Sau khi push xong repo dự án:

1. Quay lại repo **SEO Production Hub** (`README.md`).
2. Bấm nút **✏️ (Edit this file)** góc trên phải.
3. Cập nhật dòng dự án của bạn:
   ```markdown
   | 2 | **An Cường** | [org/seo-ancuong](https://github.com/<org>/seo-ancuong) | `seo-production` | Quốc Tuấn | Nghị | 🟢 Đang chạy | 2026-12-18 |
   ```
4. Bấm **Commit changes...** → nhập `update: thêm link repo <tên dự án>` → xác nhận.

> Nếu bạn chưa có quyền sửa trực tiếp trên `README.md`, hãy mở một **Issue** bằng mẫu **Đăng ký / Cập nhật Repo Dự án** để Lead cập nhật và cấp quyền Collaborator cho bạn.

---

## Phần 3 — Phân quyền trong từng repo dự án

Trong từng repo `seo-<client>` (Private):
1. Vào **Settings** → **Collaborators** (hoặc **Collaborators and teams**).
2. Mời **SEO Manager (Lead)** và các thành viên **PIC trực tiếp của dự án đó**.
3. Sau khi đồng bộ xong, tuân thủ nhịp `git pull` trước ca và `git push` sau mỗi khối việc theo file `SYNC.md` có sẵn trong repo dự án.
