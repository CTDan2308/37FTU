# 🛒 CLB Quản Lý Bán Hàng v3.0

> Hệ thống quản lý bán hàng nội bộ cho **Câu lạc bộ Sinh viên bán hàng Gây quỹ** — tạo đơn, pha chế, giao hàng, theo dõi KPI và báo cáo doanh thu trong từng ca.

**Demo single-file React app** chạy hoàn toàn trên trình duyệt, không cần backend, không cần build.

---

## ✨ Tính năng

- 📋 **Tạo đơn nhanh** — tách rõ *Người tạo đơn* và *Người nhận KPI*
- ☕ **KDS (Kitchen Display)** — kanban 3 cột Mới / Đang pha / Sẵn sàng, có công thức từng món
- 🛵 **Quản lý giao hàng** — phân công shipper, theo dõi trạng thái
- 🎯 **KPI cá nhân** — bảng xếp hạng theo doanh thu KPI
- 📊 **Báo cáo cuối ca** — xuất CSV (Excel mở được, có BOM UTF-8)
- ⚙️ **Cài đặt linh hoạt** — thêm/sửa nhân sự, giá, công thức, phí ship theo zone
- 💾 **Tự động lưu** — `localStorage` giữ dữ liệu giữa các phiên

---

## 🚀 Chạy ngay (local)

Chỉ cần mở file `index.html` bằng trình duyệt:

```bash
# Cách 1 — mở trực tiếp
start index.html        # Windows
open index.html         # macOS

# Cách 2 — chạy qua local server (tránh lỗi CORS với một số browser)
python -m http.server 8000
# rồi mở http://localhost:8000
```

> Lưu ý: vì dùng React + Babel qua CDN, lần đầu tải sẽ chậm hơn build sẵn. Cần kết nối Internet để tải CDN.

---

## 🌐 Deploy lên GitHub Pages

### Bước 1 — Tạo GitHub repo

```bash
cd C:\Users\HP\clb-banhang

git init
git add .
git commit -m "Initial commit: CLB Quản Lý Bán Hàng v3.0"
git branch -M main
```

### Bước 2 — Push lên GitHub

1. Tạo repo mới trên https://github.com/new (đặt tên VD: `clb-banhang`)
2. Copy URL repo, rồi:

```bash
git remote add origin https://github.com/<USERNAME>/clb-banhang.git
git push -u origin main
```

### Bước 3 — Bật GitHub Pages

1. Vào repo trên GitHub → **Settings** → **Pages**
2. Trong mục **Source**, chọn:
   - Branch: `main`
   - Folder: `/ (root)`
3. Bấm **Save**
4. Chờ 30–60 giây, GitHub sẽ deploy. URL công khai sẽ là:

```
https://<USERNAME>.github.io/clb-banhang/
```

> File `.nojekyll` đã có sẵn để Pages không bỏ qua các file bắt đầu bằng `_`.

---

## 📁 Cấu trúc

```
clb-banhang/
├── index.html         # Toàn bộ app (React + Babel CDN)
├── README.md          # File này
├── .nojekyll          # Tắt Jekyll trên GitHub Pages
└── .gitignore
```

---

## 🎨 Hệ màu (Shopee-inspired)

| Token  | Mã        | Dùng cho                       |
|--------|-----------|--------------------------------|
| `--or`  | `#EE4D2D` | Primary (button, active, total) |
| `--orl` | `#FFF4F0` | Background nhẹ, sidebar active  |
| `--ord` | `#C73D22` | Hover state                     |
| `--bg`  | `#F5F5F5` | Background chính                |
| `--bd`  | `#E8E8E8` | Border                          |
| `--text`| `#212121` | Text chính                      |
| `--mut` | `#767676` | Text mờ                         |

---

## 👥 Vai trò & Quyền

| Role        | Mô tả                                           |
|-------------|-------------------------------------------------|
| `truong_ca` | Trưởng ca — giám sát toàn bộ, báo cáo, phân công|
| `truc_don`  | Trực đơn — tạo đơn, tiếp nhận khách, thu tiền   |
| `pha_che`   | Pha chế — xem KDS, pha, đánh dấu hoàn thành     |
| `shipper`   | Shipper — xem đơn giao, xác nhận đã giao        |
| `admin`     | Admin — toàn quyền, cấu hình hệ thống           |

Demo dùng nút **Switch User** ở góc phải TopBar để chuyển vai. Khi triển khai thật, cần Auth bằng PIN 4 số (đã có field PIN trong Settings).

---

## 🛣️ Roadmap → Production

Demo này đã hoàn chỉnh các luồng UI. Khi nâng lên production:

- [ ] **Backend** — Supabase (PostgreSQL + Realtime)
- [ ] **Auth** — Supabase Auth + PIN-based login
- [ ] **Realtime sync** — KDS + Shipper screen subscribe Supabase channels
- [ ] **VietQR API** — sinh QR động theo từng đơn
- [ ] **Multi-shift** — quản lý nhiều ca trong ngày, lưu lịch sử
- [ ] **Inventory** — nhập kho, cảnh báo hết hàng tự động
- [ ] **Frontend** — chuyển sang Next.js + Vercel

---

## 📝 License

MIT — dùng tự do cho mục đích học tập và CLB sinh viên.

---

*Phát triển cho Câu lạc bộ Sinh viên bán hàng Gây quỹ — Learn to Leap*
