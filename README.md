# SEO Production Hub — Tổng hợp Repo Dự án Team SEO

> [!CAUTION]
> **LƯU Ý BẢO MẬT (REPO PUBLIC):**
> Repo này đang ở chế độ **Public** để cả team dễ tra cứu danh mục dự án.
> - **CHỈ** lưu link repo dự án, tên dự án, PIC/Lead và trạng thái.
> - Mỗi repo dự án riêng lẻ (`seo-<client>`) **BẮT BUỘC đặt chế độ `Private`**.
> - **TUYỆT ĐỐI KHÔNG** upload dữ liệu khách hàng, hợp đồng, báo cáo, tài khoản, API key hay file credential (`.env`, `service-account.json`) vào repo này.

---

## 1. Kho Master Template (Nguồn gốc)

| Hệ thống | Repo GitHub | Quyền | Ghi chú |
|---|---|---|---|
| **SEO Production (Master)** | [GTV-SEO-Agency/seo-production](https://github.com/GTV-SEO-Agency/seo-production) | Private | Template gốc client-neutral — nhân bản thành `seo-<client>`, không ghi dữ liệu client vào Master |
| **Content Production (Master)** | [GTV-SEO-Agency/content-production](https://github.com/GTV-SEO-Agency/content-production) | Private | Pipeline sản xuất content gốc GTV |

---

## 2. Bảng Danh mục Repo Dự án (SEO Production)

> Team tự cập nhật link repo dự án của mình trực tiếp vào bảng bên dưới (xem [mục 3](#3-hướng-dẫn-team-tự-cập-nhật-dự-án)).

| STT | Dự án | Repo GitHub (Private) | Master Template | Lead | PIC Triển khai | Trạng thái | Cập nhật |
|---:|---|---|---|---|---|---|---|
| 1 | **CareerViet** | [GTV-SEO-Agency/seo-careerviet](https://github.com/huyphan-gtvseo/seo-careerviet) | `seo-production` | Huy | Huy, Khánh Duy | 🟢 Đang chạy | 2026-12-18 |
| 2 | **An Cường** | [nghipham-paul/seo-ancuong](https://github.com/nghipham-paul/seo-ancuong) | `seo-production` | Quốc Tuấn | Nghị | 🟢 Đang chạy | 2026-12-18 |
| 3 | **Apohair** | [Tam-Nguyen-Dac/seo-apohair](https://github.com/Tam-Nguyen-Dac/seo-apohair) | `seo-production` | Tâm | Tâm, Tú | 🟢 Đang chạy | 2026-12-18 |
| 4 | **Chinsu** | _[thaouyen11/seo-chin-su](https://github.com/thaouyen11/seo-chin-su)_ | `seo-production` | Phong | Uyên | 🟢 Đang chạy | — |
| 5 | **Dinh Dưỡng Mẹ & Bé (AVN)** | [nguyenngoctoan3107-star/seo-avn](https://github.com/nguyenngoctoan3107-star/seo-avn) | `seo-production` | Quốc Tuấn | Toàn | 🟢 Đang chạy | 2026-12-18 |
| 6 | **Indochina Light** | [nghipham-paul/seo-indochinalight](https://github.com/nghipham-paul/seo-indochinalight) | `seo-production` | Tâm | Nghị | 🟢 Đang chạy | 2026-12-18 |
| 7 | **Phế Liệu Sơn Báu** | [vantrinh103/seo-phelieusonbau](https://github.com/vantrinh103/seo-phelieusonbau) | `seo-production` | Trình / Tâm | Trình | 🟢 Đang chạy | 2026-12-18 |
| 8 | **Chan Long** | [vantrinh103/seo-chanlong](https://github.com/vantrinh103/seo-chanlong) | `seo-production` | Quốc Tuấn / Trình | Trình | 🟢 Đang chạy | 2026-12-18 |

### Quy ước trạng thái
- `🟢 Đang chạy` — Đã có repo Private trên GitHub và đang đồng bộ đều.
- `🟡 Chờ up repo` — Đang làm ở máy local, cần tạo repo Private và điền link vào bảng.
- `🔵 Duy trì` — Đã qua giai đoạn đẩy chính, đang bảo trì/duy trì.
- `⚪ Đã đóng / Archive` — Dự án kết thúc hoặc tạm dừng.

---

## 3. Hướng dẫn Team tự cập nhật dự án

### Cách 1 — Sửa trực tiếp trên Web GitHub (nhanh nhất, không cần biết Git)
*(Yêu cầu: đã được Lead mời làm Collaborator của repo này)*

1. Mở trang chủ repo này → bấm biểu tượng cây bút **✏️ (Edit this file)** ở góc trên bên phải khung `README.md`.
2. Tìm đúng dòng dự án của bạn (hoặc copy 1 dòng để thêm dự án mới) và điền:
   - Cột **Repo GitHub**: dán link theo dạng `[org/seo-ten-du-an](https://github.com/<org>/seo-<ten-du-an>)`
   - Cột **Trạng thái**: đổi thành `🟢 Đang chạy`
   - Cột **Cập nhật**: ghi ngày theo dạng `YYYY-MM-DD`
3. Bấm **Commit changes...** (góc trên phải) → nhập mô tả ngắn gọn `update: thêm repo <tên dự án>` → bấm **Commit changes**.

### Cách 2 — Gửi qua tab Issues (nếu chưa có quyền sửa trực tiếp)
1. Bấm tab **Issues** trên thanh menu → bấm **New issue**.
2. Chọn mẫu **Đăng ký / Cập nhật Repo Dự án**.
3. Điền Tên dự án, Link repo, Lead/PIC, Trạng thái → bấm **Submit new issue** để Lead duyệt và cập nhật vào bảng.

---

## 4. Quy chuẩn khi tạo Repo Dự án riêng lẻ

Chi tiết từng bước đẩy folder từ máy tính lên GitHub xem tại **[CONTRIBUTING.md](CONTRIBUTING.md)**.

Tóm tắt 4 quy tắc bắt buộc:
1. **Tên repo chuẩn:** `seo-<slug-khong-dau>` (chữ thường, nối bằng dấu gạch ngang — ví dụ: `seo-ancuong`, `seo-apohair`, `seo-chinsu`).
2. **Quyền truy cập:** luôn chọn **Private** khi tạo repo dự án khách hàng.
3. **Kiểm tra `.gitignore`:** đảm bảo không đẩy nhầm file `.env`, Google service account JSON, hay token cá nhân.
4. **Cập nhật lại Hub:** ngay khi push xong lần đầu, quay lại repo này dán link vào bảng ở mục 2.
