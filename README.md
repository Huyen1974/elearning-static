# Trang tĩnh elearning.incomexsaigoncorp.vn (đang «ngủ»)

Repo này giữ **trang thông báo «Chương trình đang nâng cấp»** của khoá học tiếng Nhật trực tuyến.
GitHub Pages phục vụ trang và **tự gia hạn HTTPS**. Không có máy chủ, không có việc định kỳ, không có gì phải nhớ.

## Đang chạy thế nào
- Tên miền `elearning.incomexsaigoncorp.vn` có DNS ở **Mắt Bão** (ns1/ns2.matbao.com). Bản ghi là **CNAME → `huyen1974.github.io`**.
- Repo này → Settings → Pages: nguồn `main` / thư mục gốc, Custom domain `elearning.incomexsaigoncorp.vn`, bật «Enforce HTTPS».
- Tệp:
  - `index.html` — trang thông báo.
  - `404.html` — bản sao của `index.html`, để mọi đường dẫn cũ như `/bai-hoc/5` vẫn hiện thông báo (máy chủ trả mã 404, người xem vẫn thấy trang).
  - `service-worker.js`, `expo-service-worker.js` — worker tự gỡ: máy học viên còn bản app cũ sẽ xoá cache và về trang này.
  - `CNAME` — tên miền.
  - `.nojekyll` — tắt Jekyll.

## Muốn đổi chữ trên trang
Sửa `index.html` ngay trên GitHub (nút bút chì), rồi chép y hệt sang `404.html`. Khoảng 1 phút sau trang tự cập nhật.

## Muốn mở lại khoá học thật (đánh thức)
Mọi thứ cần để dựng lại đã có, đọc theo thứ tự:
1. **Bản lưu đầy đủ** (mã nguồn, cơ sở dữ liệu MySQL, giao diện, cấu hình, tháng 08/2026) nằm trên Google Drive, đã mã hoá:
   `gdrive-backup:incomex-encrypted-v1/rescue/vpsup-bk1/VPSUP-BK1-20260928-01/elearning/elearning-vps2-backup-20260809.tar.gpg`
2. **Hướng dẫn giải mã và khôi phục từng bước**: tệp `README-KHOI-PHUC.md` trong thư mục Drive `gdrive-backup:incomex-encrypted-v1/rescue/p41-50-vps2/`.
   Bản sao của hướng dẫn này cũng nằm trong repo riêng tư https://github.com/Huyen1974/elearning-archive (nhánh `main`).
3. **Mã nguồn đã làm sạch** (không chứa mật khẩu): repo riêng tư https://github.com/Huyen1974/elearning-archive.
4. **Mật khẩu, khoá** của app (tệp `.env`, khoá OAuth, khoá Google API): Google Secret Manager, dự án `github-chatgpt-ggcloud`, tên bắt đầu bằng `vps2-elearning-`.
5. Dựng app trên một máy chủ bất kỳ. Xong thì ở Mắt Bão đổi bản ghi `elearning` từ CNAME `huyen1974.github.io` sang **A → IP máy chủ mới**, rồi tắt Pages ở repo này (Settings → Pages → Unpublish).

## Muốn quay lại trang thông báo
Ở Mắt Bão đặt lại CNAME `elearning` → `huyen1974.github.io`. Repo này → Settings → Pages → bật lại như trên.

_Lập 14/12/2026 (#41 P41-50, Claude Code). Trước đó trang chạy bằng nginx trên VPS2 (169.58.141.250). VPS2 nay chỉ là phòng thử, bị chặn đường ra internet nên không tự gia hạn chứng chỉ được. Vì vậy trang được chuyển sang đây._
