# HRM · Sổ tay Quản lý nghỉ phép

Hệ thống quản lý nghỉ phép năm, Đại học Y Dược TP. Hồ Chí Minh.

```
Trình duyệt ──► Cloudflare Pages (public/)  ──fetch──►  Google Apps Script Web App  ──►  Google Sheet
                giao diện tĩnh                          API (apps-script/Code.gs)          dữ liệu
```

- **Giao diện** (`public/`) được lưu trên GitHub và Cloudflare Pages tự động triển khai.
- **API và dữ liệu** vẫn là Google Apps Script cùng Google Sheet như hiện tại. Không cần di chuyển dữ liệu.

## Cấu trúc thư mục

| Đường dẫn | Mô tả |
|---|---|
| `public/index.html` | Toàn bộ giao diện (HTML/CSS/JS) |
| `public/config.js` | **Nơi duy nhất cần sửa**: `API_URL` của Web App |
| `public/_headers` | Header bảo mật và cache cho Cloudflare Pages |
| `apps-script/Code.gs` | Mã backend, dán vào dự án Apps Script |
| `apps-script/appsscript.json` | Manifest (chỉ cần khi dùng `clasp`) |
| `tests/` | Kiểm thử backend chạy bằng Node (`npm test`) |

---

## Bước 1: Cập nhật Apps Script (backend)

1. Mở dự án Apps Script đang chạy.
2. Thay nội dung `Code.gs` bằng file `apps-script/Code.gs`.
3. Sửa dòng `APP_URL` thành địa chỉ Cloudflare Pages (xem bước 3). Link này được dùng trong email thông báo.
4. File `index.html` trong Apps Script **có thể xóa**. Nếu giữ lại cũng không ảnh hưởng.
5. Chọn **Triển khai → Quản lý các lần triển khai → biểu tượng bút chì → Phiên bản: Phiên bản mới → Triển khai**.
   - Thực thi dưới dạng: **Tôi** (tài khoản chủ Sheet)
   - Ai có quyền truy cập: **Bất kỳ ai**
   - Nên **sửa lần triển khai cũ** thay vì tạo mới, để URL `/exec` giữ nguyên.
6. Sao chép **URL ứng dụng web** (kết thúc bằng `/exec`).

> Kiểm tra nhanh: mở `URL/exec?action=ping` trên trình duyệt. Nếu thấy `{"success":true,"version":"HRM_V370",...}` là backend đã sẵn sàng.

## Bước 2: Đưa mã lên GitHub

1. Tạo repository mới trên GitHub, ví dụ `hrm-nghiphep`. Nên để ở chế độ **Private**.
2. Mở `public/config.js` và dán URL `/exec` vào `API_URL`.
3. Đẩy mã lên:

```bash
git init
git add .
git commit -m "HRM nghỉ phép: giao diện Cloudflare Pages"
git branch -M main
git remote add origin https://github.com/<tai-khoan>/hrm-nghiphep.git
git push -u origin main
```

Nếu không dùng dòng lệnh: trên GitHub chọn **Add file → Upload files** rồi kéo toàn bộ thư mục vào.

## Bước 3: Kết nối Cloudflare Pages

1. Đăng nhập [dash.cloudflare.com](https://dash.cloudflare.com), chọn **Workers & Pages → Create → Pages → Connect to Git**.
2. Chọn repository `hrm-nghiphep`.
3. Cấu hình build:
   - Framework preset: **None**
   - Build command: *(để trống)*
   - Build output directory: **`public`**
4. Bấm **Save and Deploy**. Sau khoảng 1 phút sẽ có địa chỉ dạng `https://hrm-nghiphep.pages.dev`.
5. (Tùy chọn) Vào **Custom domains** để gắn tên miền riêng, ví dụ `nghiphep.ump.edu.vn`.
6. Quay lại **Bước 1, mục 3** để cập nhật `APP_URL` bằng địa chỉ thật, rồi triển khai lại phiên bản mới.

Từ nay, mỗi lần `git push` lên nhánh `main`, Cloudflare sẽ tự động cập nhật giao diện.

---

## Cập nhật về sau

| Thay đổi | Việc cần làm |
|---|---|
| Giao diện (`public/`) | `git push`, Cloudflare tự triển khai |
| Backend (`Code.gs`) | Dán lại vào Apps Script, rồi **Quản lý các lần triển khai → Phiên bản mới** |
| URL Web App thay đổi | Sửa `public/config.js`, rồi `git push` |

## Xử lý sự cố

| Hiện tượng | Nguyên nhân thường gặp |
|---|---|
| "Chưa cấu hình API_URL trong config.js" | Chưa dán URL `/exec` vào `config.js` |
| "Máy chủ trả về dữ liệu không hợp lệ" | Web App chưa để **Bất kỳ ai**, hoặc đang dùng URL `/dev` thay cho `/exec` |
| Sửa `Code.gs` nhưng không có tác dụng | Chưa tạo **phiên bản mới** trong Quản lý các lần triển khai |
| Phản hồi chậm 1–3 giây | Đặc điểm bình thường của Apps Script |
| Email thông báo dẫn link cũ | Chưa sửa `APP_URL` trong `Code.gs` |

## Lưu ý bảo mật

- Web App ở chế độ "Bất kỳ ai" nên ai có URL `/exec` đều gọi được API. Mọi thao tác vẫn yêu cầu token đăng nhập, nhưng việc đăng nhập hiện **chỉ dựa trên số CCCD**. Nên bổ sung mật khẩu hoặc mã OTP qua email.
- Không đưa ID Google Sheet hay thông tin nhạy cảm nào khác vào thư mục `public/`.

---

## Lịch sử phiên bản

### HRM_V370: gộp V360 với bản v6 (người duyệt đơn của trưởng đơn vị)

Giữ toàn bộ V360 (mật khẩu cho mọi tài khoản, Nhân sự chỉ quản đơn vị mình) và thêm tính năng của bản v6:

- Sheet **UNITS** thêm cột F `nguoi_duyet_truong_cccd`, G `nguoi_duyet_truong_ten`.
- Trưởng đơn vị tạo đơn → nếu cột F có CCCD: chờ người đó duyệt → Nhân sự xác nhận. Cột F trống: tự duyệt → Nhân sự như trước.
- Người duyệt thấy đơn của các trưởng đơn vị đó trong "Chờ phê duyệt", nhận email, xem được phép và thống kê của họ.
- "Kiểm tra dữ liệu" (chỉ Quản trị) báo khi người duyệt không có trong EMPLOYEES.
- Giao diện (`public/`) giữ nguyên bản V360.

**Trước khi triển khai:** mở Google Sheet đang dùng, sheet UNITS, kiểm tra hàng tiêu đề đã có cột F `nguoi_duyet_truong_cccd` và G `nguoi_duyet_truong_ten` chưa. Nếu chưa, gõ thêm hai tiêu đề này rồi điền CCCD người duyệt (ví dụ Nguyễn Đức Tuấn) cho các đơn vị cần. Hệ thống **không tự thêm cột** vào sheet đã có dữ liệu; khi cột F trống, trưởng đơn vị vẫn tự duyệt như cũ.

### HRM_V360
- Mọi tài khoản đăng nhập bằng CCCD + mật khẩu. Lần đầu mật khẩu là số CCCD và bắt buộc đổi ngay.
- Nhân sự chỉ xem/xử lý đơn và nhân viên thuộc đơn vị mình; Quản trị xem toàn hệ thống.
- Nhân sự đặt lại được mật khẩu nhân viên trong đơn vị mình; Quản trị đặt lại được mọi tài khoản.

### HRM_V350 (v6), HRM_V340 (v5)
- v6: người duyệt đơn của trưởng đơn vị (đã gộp vào V370 ở trên).
- v5: vai trò chỉ ghi một nơi (EMPLOYEES `role`: employee/hr/admin; ASSIGNMENTS: đơn vị chính, kiêm nhiệm, giảng viên/nhân viên; UNITS `head_cccd`: trưởng đơn vị), bỏ bước chọn đơn vị khi đăng nhập, nút "Kiểm tra dữ liệu", nghỉ hè/ngày lễ/nghỉ bù hè, bỏ trần 18 ngày.
- Việc còn lại từ v5 (chỉ làm sau khi đã triển khai): EMPLOYEES đổi role manager → employee và gộp dòng trùng bằng hàm `chayMigration4_GonVaiTro` (có sao lưu).

## Kiểm thử

Cần Node.js 18 trở lên. Chạy `npm test` (hoặc `node tests/backend.test.js` cho từng file). Kết quả V370: backend 80/80 · headapprover 26/26 · holidays 22/22 · roles 40/40 · units 25/25.
