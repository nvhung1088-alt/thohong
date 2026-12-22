# HƯỚNG DẪN KẾT NỐI & DEPLOY — `thohong.top`

## 1. Thông tin hệ thống
- **Website:** https://www.thohong.top (https://thohong.top)
- **Thư mục code trên máy:** `c:\Users\ADMIN\OneDrive\Desktop\thohong`
- **GitHub Repository:** https://github.com/nvhung1088-alt/thohong.git
- **Tài khoản GitHub:** `nvhung1088-alt` (`nvhung1088@gmail.com`)
- **Hosting:** **Vercel** (IP `76.76.21.21`, team `dhtk2026`, project `thohong` / `https://thohong.vercel.app`)
- **Quản lý tên miền (DNS):** **iNET** (`ns1.inet.vn`, `ns2.inet.vn`, `ns3.inet.vn`)

---

## 2. Quy trình sửa code & tự động deploy lên `thohong.top`
Vercel đã kết nối trực tiếp với nhánh `main` của repo `nvhung1088-alt/thohong`. Mỗi khi push code lên `main`, Vercel sẽ tự động build và cập nhật lên `thohong.top`.

Mở terminal tại thư mục `c:\Users\ADMIN\OneDrive\Desktop\thohong` và chạy:

```powershell
# 1. Kéo code mới nhất về trước khi sửa
git pull origin main

# 2. (Sửa code xong) Kiểm tra các file đã thay đổi
git status

# 3. Lưu thay đổi và đẩy lên GitHub để Vercel tự deploy
git add .
git commit -m "mo ta ngan gon thay doi"
git push origin main
```

---

## 3. Kiểm tra trạng thái deploy
- Xem lịch sử deploy trên GitHub: https://github.com/nvhung1088-alt/thohong/deployments
- Hoặc đăng nhập Vercel (team `dhtk2026`) để xem log build nếu web chưa cập nhật.
