# UI_MAP.md — Cấu Trúc Giao Diện & Luồng Dữ Liệu Thỏ Hồng Store

## 🌐 1. Kiến Trúc Tổng Hệ Thống

```mermaid
graph TD
    Client[Khách Hàng / Browser] -->|Xem sản phẩm / Đặt hàng| Express[Server Node.js / Vercel]
    AdminUI[Admin Dashboard Modal] -->|Quản lý SP / POS Sync| Express
    Express -->|Query/Batch SQL HTTP| Turso[Turso Cloud DB]
    Express -->|Push Order V2| POS[Pancake POS V2 API]
    Express -->|Notify| Telegram[Telegram Bot Channel]
```

---

## 📄 2. Danh Sách Trang & Component Frontend (`public/index.html`)

### 🛒 Trang Khách Hàng (Customer View)
- **Chức năng**: Hiển thị danh mục sản phẩm, tìm kiếm, lọc `<5`, thẻ sản phẩm lưới/danh sách 3 mốc giá, Quick View nhiều ảnh, Lightbox Zoom, Chi tiết SP (Live Calculator, Media Kit CTV, 3 Tab), Trợ lý lên đơn (Dán SKU + Bốc ngân sách), Giỏ hàng (Trọng lượng, Tiết kiệm, In/Copy báo giá, VietQR động), form nhập địa chỉ và xác nhận đơn hàng.
- **Vai trò**: UI thuần + Client State Management (LocalStorage giỏ hàng & thông tin khách).
- **Đọc/Ghi data**:
  - Đọc: `GET /api/products`, `GET /api/categories`, `GET /api/settings`
  - Ghi: `POST /api/orders`
- **Liên kết**: Mở Quick View (`#quickViewModal`), Lightbox (`#lightboxModal`), Smart Order (`#smartOrderModal`), Modal Chi tiết Sản phẩm (`#detailModalOverlay`), Modal Giỏ hàng (`#cartModal`), chuyển sang `/studio`, `/blog`, `/dia-chi`.

### 📸 Studio Đăng Bài Nhóm Sỉ Công Khai (`/studio`)
- **Chức năng**: Lưu giữ bộ 10 SP đang dùng qua F5 (`localStorage` + `IndexedDB`, khi tạo mới xóa 10 ảnh cũ), khóa delay `30s` chống spam tạo mới, tăng/giảm % giá bán lại, bật/tắt logo Thỏ Hồng & tồn kho, dựng ảnh `.JPG` 1000×1000px, nút chính `🚀 Chia sẻ 10 ảnh + Chữ` (`#studioShareModal` chuẩn Zalo 5+5 / Telegram 10 ảnh / 1 Poster / tải album), Poster 2×5 (`#studioPosterModal`) và tính năng `📷 Thử ảnh gốc từ máy` khóa riêng cho Admin (`isAdmin`).
- **Vai trò**: Reseller & Admin Content Studio (Client Canvas + IndexedDB Cache + CORS Proxy + Smart Share Hub).
- **Đọc/Ghi data**:
  - Đọc: `GET /api/products`, `GET /api/proxy-image?url=...`
  - Ghi: `localStorage` (`thohong_studio_posted_v1`, `thohong_studio_cache_v1`, `thohong_studio_cooldown_v1`), `IndexedDB` (`thohong_studio_idb_v1`)
- **Liên kết**: Điều hướng từ Header (`/studio`) hoặc Hero CTA; mở modal Chia Sẻ (`#studioShareModal`) và Poster Preview (`#studioPosterModal`).

### 🔐 Modal Quản Trị (Admin Panel)
- **Chức năng**: Đăng nhập Admin, quản lý kho hàng, đổi giá, import Excel, đồng bộ POS thủ công, viết bài Blog AI.
- **Vai trò**: Admin Management Data Module.
- **Đọc/Ghi data**:
  - Đọc: `GET /api/settings/private`, `GET /api/pos/history`, `GET /api/admin/blog`, `GET /api/admin/keywords`
  - Ghi: `POST /api/login`, `POST /api/products`, `DELETE /api/products/:id`, `GET /api/pos/sync`, `POST /api/admin/blog/generate`
- **Liên kết**: Đăng nhập JWT -> Mở bảng điều khiển Admin -> Logout.

### 📱 PWA Cài Đặt App Web & Mobile (`/manifest.json`, `/sw.js`)
- **Chức năng**: Cung cấp khả năng cài đặt Thỏ Hồng thành ứng dụng độc lập trên Desktop (Chrome/Edge), Android (Chrome `beforeinstallprompt`), và iOS (Safari Thêm vào MH chính) thông qua nút `#thohongHeaderInstallBtn`, link Footer `#thohongFooterInstallBtn`, Mobile bottom banner `#thohongPwaBottomBanner` (tự động nâng `#floatingContact` tránh đè nút Hotline), và `#thohongPwaModal` hướng dẫn 3 bước theo HĐH.
- **Vai trò**: App Shell, Offline Fallback & Install Conversion Layer.
- **Đọc/Ghi data**:
  - Đọc: `GET /manifest.json`, `GET /sw.js`, `GET /icons/pwa-thohong-192.png`, `GET /icons/pwa-thohong-512.png`
  - Ghi: `localStorage` (`thohong_pwa_dismissed_v1`), Cache Storage (`thohong-static-thohong-pwa-v1`, `thohong-html-thohong-pwa-v1`)
- **Liên kết**: Gắn trên Header Desktop, Footer, và trượt lên sau 2.5s trên Mobile; gọi `window.openPwaInstallModal()` / `window.triggerPwaInstall()`.

---

## 🎨 3. Quy Chuẩn Thiết Kế Giao Diện Menu Admin CP & Collapsible Sections

### 📐 A. Cấu Trúc Khung Admin Panel Modal Chuẩn
Để tránh lỗi kẹp kép overflow và mất nút lưu trên mobile, toàn bộ Admin Panel tuân theo kiến trúc Flex:
1. **Modal Outer Overlay**: `position: fixed; inset: 0; z-index: 1000;`
2. **Modal Box (`.admin-modal`)**:
   ```css
   max-width: 920px; width: 95%; padding: 0; display: flex; flex-direction: column; max-height: 90vh;
   ```
   *(Tuyệt đối KHÔNG đặt `overflow: hidden` ở container cha nếu bên trong có cuộn).*
3. **Thanh Tab Menu Cuộn Ngang (Mobile-First)**:
   ```css
   display: flex; gap: 4px; padding: 8px 12px; border-bottom: 2px solid #e2e8f0; background: #f8fafc;
   overflow-x: auto; flex-shrink: 0; scrollbar-width: none; -webkit-overflow-scrolling: touch;
   ```
4. **Tab Content Wrapper**:
   ```css
   padding: 1.5rem; flex: 1; overflow-y: auto; min-height: 0;
   ```

---

### 🔽 B. Pattern Đóng / Mở Section (Collapsible Sections Pattern)

Khi xây dựng hoặc mở rộng các Tab Menu Admin lớn chứa nhiều khối tính năng (API Key, Hàng đợi, Form cấu hình, Log bài viết...), BẮT BUỘC áp dụng Pattern 3 thành phần này:

#### 1. CSS Standard (Dùng Sibling Selector `:not(:first-child)`)
```css
/* Ẩn toàn bộ con trừ Header (con đầu tiên) khi collapsed */
.blog-sec-collapsed > *:not(:first-child) { display: none !important; }
.blog-sec-collapsed { padding-bottom: 6px !important; margin-bottom: 0.6rem !important; opacity: 0.85; }

/* Icon mũi tên xoay -90deg khi thu gọn */
.sec-toggle-arrow { 
    display: inline-flex; align-items: center; justify-content: center; 
    width: 22px; height: 22px; border-radius: 6px; background: rgba(0,0,0,0.06); 
    font-size: 0.6rem; color: #64748b; transition: transform 0.3s ease; flex-shrink: 0; 
}
.blog-sec-collapsed .sec-toggle-arrow { transform: rotate(-90deg); background: rgba(0,0,0,0.1); }
.blog-sec-collapsed:hover { opacity: 1; }
```

#### 2. JavaScript Standard (Lưu Trạng Thái Đóng/Mở vào LocalStorage)
```javascript
function toggleBlogSection(id, ev) {
    // Tránh trigger toggle khi click nút bấm hoặc input nằm trong Header
    if (ev && ev.target.closest('button, a, input, select')) return;
    const el = document.getElementById(id);
    if (!el) return;
    const collapsed = el.classList.toggle('blog-sec-collapsed');
    try {
        const st = JSON.parse(localStorage.getItem('blogSecStates') || '{}');
        st[id] = collapsed;
        localStorage.setItem('blogSecStates', JSON.stringify(st));
    } catch(e) {}
}

// Khôi phục trạng thái đã lưu khi mở trang
(function initBlogSections() {
    try {
        const st = JSON.parse(localStorage.getItem('blogSecStates') || '{}');
        for (const [id, v] of Object.entries(st)) {
            if (v) {
                const el = document.getElementById(id);
                if (el) el.classList.add('blog-sec-collapsed');
            }
        }
    } catch(e) {}
})();
```

#### 3. HTML Markup Chuẩn
```html
<!-- Container section phải có ID duy nhất & transition nhẹ -->
<div id="blogSecX" style="background:#f8fafc; border:1px solid #e2e8f0; border-radius:10px; padding:1.2rem; margin-bottom:1rem; transition:all 0.2s;">
    <!-- Header PHẢI là phần tử con đầu tiên (:first-child) -->
    <div onclick="toggleBlogSection('blogSecX', event)" style="font-weight:700; cursor:pointer; user-select:none; display:flex; justify-content:space-between; align-items:center;">
        <span>📝 Tiêu Đề Block <span class="sec-toggle-arrow">▾</span></span>
        <!-- Nút bấm con (nếu có) không bị ảnh hưởng nhờ ev.target.closest() -->
        <button class="btn btn-primary" onclick="doAction()">Action</button>
    </div>

    <!-- Nội dung bên trong giữ nguyên, không cần div wrapper phụ -->
    <div>Nội dung 1...</div>
    <div>Nội dung 2...</div>
</div>
```

