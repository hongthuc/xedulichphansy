<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>Dịch Vụ Xe Du Lịch Phan Sỹ - Thuê Xe Tự Lái &amp; Có Tài Đà Nẵng | xedulichphansy.com</title>
  <meta name="description" content="Dịch vụ xe du lịch Phan Sỹ tại 183 Nguyễn Tri Phương, Thanh Khê, Đà Nẵng. Chuyên cho thuê xe 4-5-7 chỗ tự lái, xe điện VinFast, xe có tài 4-29 chỗ, Limousine, đưa đón sân bay, Hội An, Bà Nà, Huế. Hotline: 0931.939.326." />

  <!-- Ảnh thumbnail chia sẻ link (Open Graph & Twitter Card sử dụng Logo website) -->
  <meta property="og:type" content="website" />
  <meta property="og:site_name" content="xedulichphansy.com" />
  <meta property="og:url" content="https://xedulichphansy.com/" />
  <meta property="og:title" content="Dịch Vụ Xe Du Lịch Phan Sỹ - Thuê Xe Tự Lái & Có Tài Đà Nẵng" />
  <meta property="og:description" content="Cho thuê xe tự lái 4-5-7 chỗ, xe điện VinFast, xe du lịch 4-29 chỗ & Limousine Đà Nẵng - Hội An - Bà Nà - Huế. Địa chỉ: 183 Nguyễn Tri Phương, Thanh Khê, Đà Nẵng. Hotline: 0931.939.326." />
  <meta property="og:image" content="https://drive.google.com/thumbnail?id=1SQGa90LkJ0RtuZGVJGCK-WNfhpwcsga0&sz=w1200" />
  <meta property="og:image:width" content="1200" />
  <meta property="og:image:height" content="630" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Dịch Vụ Xe Du Lịch Phan Sỹ - xedulichphansy.com" />
  <meta name="twitter:description" content="Thuê xe tự lái & có tài xế uy tín tại Đà Nẵng. Hotline: 0931.939.326." />
  <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1SQGa90LkJ0RtuZGVJGCK-WNfhpwcsga0&sz=w1200" />
  <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1SQGa90LkJ0RtuZGVJGCK-WNfhpwcsga0&sz=w128" />

  <!-- Google Fonts: Inter chuẩn hiện đại, dễ đọc trên Flatsome -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Font Awesome 6 cho icon gọn gàng chuẩn Flatsome -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            brand: {
              DEFAULT: '#0b3d70',
              dark: '#072a4f',
              light: '#165a9e',
              soft: '#eff5fb',
            },
            accent: {
              DEFAULT: '#d97706',
              hover: '#b45309',
              light: '#fef3c7',
            },
            fsprice: '#c81e1e',
          }
        }
      }
    };
  </script>

  <style>
    /* Biến màu đồng bộ theo tông thương hiệu - Dễ dàng đổi màu trong Flatsome Theme Options */
    :root {
      --primary-color: #0b3d70;
      --primary-dark: #072a4f;
      --accent-color: #d97706;
      --price-color: #c81e1e;
      --text-color: #2b2b2b;
      --border-color: #e5e7eb;
    }

    *, *::before, *::after {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
    }

    body {
      font-family: 'Inter', sans-serif;
      color: var(--text-color);
      background-color: #ffffff;
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      -webkit-font-smoothing: antialiased;
    }

    /* Khung container: Mobile 100% gọn gàng, Máy tính chuẩn 98% chiều ngang màn hình, căn giữa tuyệt đối */
    .fs-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 12px;
      padding-right: 12px;
    }

    @media (min-width: 1024px) {
      .fs-container {
        width: 98%;
        max-width: 98%;
        padding-left: 10px;
        padding-right: 10px;
      }
    }

    /* Banner chuẩn kích thước tỷ lệ: Mobile 300x250, Máy tính 1920x1000 */
    .hero-banner-frame {
      position: relative;
      width: 100%;
      aspect-ratio: 300 / 250;
      overflow: hidden;
      background-color: #072a4f;
    }

    @media (min-width: 768px) {
      .hero-banner-frame {
        aspect-ratio: 1920 / 1000;
      }
    }

    .hero-slide {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      opacity: 0;
      visibility: hidden;
      transition: opacity 0.65s ease-in-out, visibility 0.65s ease-in-out;
    }

    .hero-slide.active {
      opacity: 1;
      visibility: visible;
      z-index: 2;
    }

    /* Dropdown danh mục chuẩn Flatsome - mượt, không gây tràn ngang */
    .nav-dropdown-menu {
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: all 0.2s ease;
    }

    .nav-item-group:hover .nav-dropdown-menu,
    .nav-item-group:focus-within .nav-dropdown-menu {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    /* Tiêu đề mục chuẩn Flatsome UX Builder (Đường kẻ mảnh + gạch chân thương hiệu) */
    .fs-section-title {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid #e5e7eb;
      padding-bottom: 8px;
      margin-bottom: 16px;
      gap: 8px;
    }

    .fs-section-title h2 {
      position: relative;
      margin: 0;
      font-weight: 700;
      text-transform: uppercase;
      color: var(--primary-color);
      letter-spacing: 0.02em;
    }

    .fs-section-title h2::after {
      content: "";
      position: absolute;
      left: 0;
      bottom: -10px;
      width: 100%;
      height: 2px;
      background-color: var(--primary-color);
    }

    /* Card sản phẩm chuẩn Flatsome - tối giản để dễ dựng lại bằng UX Builder */
    .fs-product-card {
      background: #ffffff;
      border: 1px solid #ececec;
      border-radius: 6px;
      overflow: hidden;
      transition: box-shadow 0.25s ease, transform 0.25s ease;
      display: flex;
      flex-direction: column;
      height: 100%;
    }

    .fs-product-card:hover {
      box-shadow: 0 8px 20px rgba(11, 61, 112, 0.1);
      transform: translateY(-2px);
    }

    /* Huy hiệu % giảm giá chuẩn Flatsome ở góc trái bên trên */
    .fs-sale-badge {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 5;
      width: 38px;
      height: 38px;
      border-radius: 9999px;
      background-color: var(--accent-color);
      color: #ffffff;
      font-size: 11px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.18);
      line-height: 1;
    }

    @media (min-width: 768px) {
      .fs-sale-badge {
        width: 42px;
        height: 42px;
        font-size: 12px;
        top: 10px;
        left: 10px;
      }
    }

    /* Ẩn thanh cuộn phụ nhưng vẫn vuốt mượt trên mobile */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* Hiệu ứng nhẹ cho nút liên hệ nổi */
    @keyframes pulseRing {
      0% { transform: scale(1); opacity: 0.7; }
      70% { transform: scale(1.28); opacity: 0; }
      100% { transform: scale(1.28); opacity: 0; }
    }
    .contact-pulse::before {
      content: "";
      position: absolute;
      inset: 0;
      border-radius: 9999px;
      background: inherit;
      z-index: -1;
      animation: pulseRing 2s infinite;
    }
  </style>
</head>
<body class="bg-white text-gray-800 antialiased">

  <!-- ==================== HEADER CHUẨN FLATSOME ==================== -->
  <!-- Hàng 1: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng (Không để nút gọi ngay tránh tràn viền) -->
  <!-- Hàng 2: Thanh danh mục nằm gọn trên 1 hàng, không xuống dòng tên danh mục -->
  <header id="site-header" class="sticky top-0 z-40 bg-white shadow-sm border-b border-gray-200 w-full">
    <!-- Hàng trên: Logo, Tìm kiếm, Giỏ hàng -->
    <div class="fs-container py-2 md:py-2.5">
      <div class="flex items-center justify-between gap-2 sm:gap-4">
        <!-- Nút mở menu trên điện thoại -->
        <button
          id="mobile-menu-btn"
          type="button"
          aria-label="Mở danh mục"
          class="lg:hidden flex items-center justify-center w-9 h-9 rounded-md border border-gray-200 text-brand hover:bg-brand-soft transition shrink-0"
        >
          <i class="fa-solid fa-bars text-base"></i>
        </button>

        <!-- Logo chỉnh gọn nhỏ lại -->
        <a href="#trang-chu" class="flex items-center gap-2 shrink-0 min-w-0">
          <img
            src="https://drive.google.com/thumbnail?id=1SQGa90LkJ0RtuZGVJGCK-WNfhpwcsga0&sz=w400"
            onerror="handleImgError(this, '1SQGa90LkJ0RtuZGVJGCK-WNfhpwcsga0', 'PHAN SY')"
            alt="Logo Dịch vụ xe du lịch Phan Sỹ"
            class="h-9 sm:h-10 md:h-11 w-auto max-w-[115px] sm:max-w-[140px] object-contain rounded"
          />
          <div class="hidden sm:flex flex-col leading-tight">
            <span class="text-xs md:text-sm font-extrabold text-brand tracking-tight uppercase">Xe Du Lịch Phan Sỹ</span>
            <span class="text-[10px] md:text-[11px] text-gray-500 font-medium">xedulichphansy.com</span>
          </div>
        </a>

        <!-- Thanh tìm kiếm (Hiển thị gọn ở giữa) -->
        <div class="flex-1 max-w-xl mx-1 sm:mx-3 relative">
          <form id="header-search-form" class="flex items-center w-full" onsubmit="handleSearchSubmit(event)">
            <input
              id="header-search-input"
              type="text"
              placeholder="Tìm xe Vios, Cerato, Xpander, VF5, Hội An..."
              autocomplete="off"
              class="w-full h-9 md:h-10 pl-3 pr-9 text-xs sm:text-sm bg-gray-50 border border-gray-300 rounded-md focus:outline-none focus:border-brand focus:bg-white transition"
            />
            <button
              type="submit"
              aria-label="Tìm kiếm"
              class="absolute right-0 top-0 h-9 md:h-10 w-9 md:w-10 flex items-center justify-center text-gray-500 hover:text-brand transition"
            >
              <i class="fa-solid fa-magnifying-glass text-xs sm:text-sm"></i>
            </button>
          </form>
          <!-- Hộp gợi ý tìm kiếm nhanh -->
          <div
            id="search-suggestions"
            class="hidden absolute left-0 right-0 top-full mt-1 bg-white border border-gray-200 rounded-md shadow-xl z-50 max-h-72 overflow-y-auto"
          ></div>
        </div>

        <!-- Nút Giỏ hàng / Danh sách đặt xe -->
        <button
          id="cart-open-btn"
          type="button"
          onclick="toggleCartDrawer(true)"
          aria-label="Mở giỏ đặt xe"
          class="flex items-center gap-1.5 px-2.5 sm:px-3.5 h-9 md:h-10 rounded-md border border-brand/20 bg-brand-soft hover:bg-brand hover:text-white text-brand transition shrink-0"
        >
          <i class="fa-solid fa-cart-shopping text-sm"></i>
          <span class="hidden md:inline text-xs font-semibold whitespace-nowrap">Giỏ đặt xe</span>
          <span
            id="cart-count-badge"
            class="inline-flex items-center justify-center min-w-[20px] h-5 px-1.5 text-[11px] font-bold rounded-full bg-accent text-white"
          >0</span>
        </button>
      </div>
    </div>

    <!-- Hàng dưới: Thanh Danh Mục Trên Máy Tính (Chữ nhỏ gọn, viết liền trên 1 hàng, không xuống dòng tên danh mục) -->
    <nav aria-label="Danh mục chính" class="hidden lg:block bg-brand text-white border-t border-white/10">
      <div class="fs-container">
        <ul class="flex flex-wrap items-center justify-center gap-x-1 xl:gap-x-3 py-0.5">
          <!-- 1. Trang chủ -->
          <li class="shrink-0">
            <a href="#trang-chu" class="block px-2.5 xl:px-3 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:text-amber-300 transition">
              Trang chủ
            </a>
          </li>

          <!-- 2. Giới thiệu -->
          <li class="shrink-0">
            <a href="#gioi-thieu" class="block px-2.5 xl:px-3 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:text-amber-300 transition">
              Giới thiệu
            </a>
          </li>

          <!-- 3. Thuê xe tự lái (Dropdown) -->
          <li class="relative nav-item-group shrink-0">
            <a href="#thue-xe-tu-lai" onclick="filterSelfDrive('all')" class="flex items-center gap-1 px-2.5 xl:px-3 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:text-amber-300 transition">
              <span>Thuê xe tự lái</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <ul class="nav-dropdown-menu absolute left-0 top-full w-64 bg-white text-gray-800 rounded-b-md shadow-xl border border-gray-200 py-1.5 z-50">
              <li><a href="#thue-xe-tu-lai" onclick="filterSelfDrive('4-cho')" class="block px-4 py-2 text-[12.5px] font-medium hover:bg-brand-soft hover:text-brand whitespace-nowrap">Thuê xe 4 chỗ tự lái</a></li>
              <li><a href="#thue-xe-tu-lai" onclick="filterSelfDrive('5-cho')" class="block px-4 py-2 text-[12.5px] font-medium hover:bg-brand-soft hover:text-brand whitespace-nowrap">Thuê xe 5 chỗ tự lái</a></li>
              <li><a href="#thue-xe-tu-lai" onclick="filterSelfDrive('7-cho')" class="block px-4 py-2 text-[12.5px] font-medium hover:bg-brand-soft hover:text-brand whitespace-nowrap">Thuê xe 7 chỗ tự lái</a></li>
              <li><a href="#thue-xe-tu-lai" onclick="filterSelfDrive('xe-dien')" class="block px-4 py-2 text-[12.5px] font-medium hover:bg-brand-soft hover:text-brand whitespace-nowrap">Thuê xe điện (VinFast VF5, VF6, VF7...)</a></li>
              <li><a href="#thue-xe-tu-lai" onclick="filterSelfDrive('hop-so')" class="block px-4 py-2 text-[12.5px] font-medium hover:bg-brand-soft hover:text-brand whitespace-nowrap">Thuê xe số sàn / Số tự động</a></li>
            </ul>
          </li>

          <!-- 4. Thuê xe có tài xế (Dropdown) -->
          <li class="relative nav-item-group shrink-0">
            <a href="#thue-xe-co-tai" class="flex items-center gap-1 px-2.5 xl:px-3 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:text-amber-300 transition">
              <span>Thuê xe có tài xế</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <ul class="nav-dropdown-menu absolute left-0 top-full w-60 bg-white text-gray-800 rounded-b-md shadow-xl border border-gray-200 py-1.5 z-50">
              <li><a href="#thue-xe-co-tai" onclick="highlightProduct('ct-4cho')" class="block px-4 py-2 text-[12.5px] font-medium hover:bg-brand-soft hover:text-brand whitespace-nowrap">Thuê xe 4 chỗ có tài</a></li>
              <li><a href="#thue-xe-co-tai" onclick="highlightProduct('ct-7cho')" class="block px-4 py-2 text-[12.5px] font-medium hover:bg-brand-soft hover:text-brand whitespace-nowrap">Thuê xe 7 chỗ có tài</a></li>
              <li><a href="#thue-xe-co-tai" onclick="highlightProduct('ct-16cho')" class="block px-4 py-2 text-[12.5px] font-medium hover:bg-brand-soft hover:text-brand whitespace-nowrap">Thuê xe 16 chỗ</a></li>
              <li><a href="#thue-xe-co-tai" onclick="highlightProduct('ct-29cho')" class="block px-4 py-2 text-[12.5px] font-medium hover:bg-brand-soft hover:text-brand whitespace-nowrap">Thuê xe 29 chỗ</a></li>
              <li><a href="#thue-xe-co-tai" onclick="highlightProduct('ct-limo')" class="block px-4 py-2 text-[12.5px] font-medium hover:bg-brand-soft hover:text-brand whitespace-nowrap">Thuê xe Limousine cao cấp</a></li>
            </ul>
          </li>

          <!-- 5. Dịch vụ & Tuyến điểm (Dropdown) -->
          <li class="relative nav-item-group shrink-0">
            <a href="#dich-vu-tuyen-diem" class="flex items-center gap-1 px-2.5 xl:px-3 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:text-amber-300 transition">
              <span>Dịch vụ &amp; Tuyến điểm</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <ul class="nav-dropdown-menu absolute left-0 top-full w-64 bg-white text-gray-800 rounded-b-md shadow-xl border border-gray-200 py-1.5 z-50">
              <li><a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-sanbay')" class="block px-4 py-2 text-[12.5px] font-medium hover:bg-brand-soft hover:text-brand whitespace-nowrap">Đưa đón sân bay Đà Nẵng</a></li>
              <li><a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-hoian')" class="block px-4 py-2 text-[12.5px] font-medium hover:bg-brand-soft hover:text-brand whitespace-nowrap">Thuê xe đi Hội An – Cù Lao Chàm</a></li>
              <li><a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-bana')" class="block px-4 py-2 text-[12.5px] font-medium hover:bg-brand-soft hover:text-brand whitespace-nowrap">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a></li>
              <li><a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-hue')" class="block px-4 py-2 text-[12.5px] font-medium hover:bg-brand-soft hover:text-brand whitespace-nowrap">Thuê xe đi Huế – Lăng Cô</a></li>
              <li><a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-cuoi')" class="block px-4 py-2 text-[12.5px] font-medium hover:bg-brand-soft hover:text-brand whitespace-nowrap">Thuê xe cưới hỏi / Sự kiện</a></li>
              <li><a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-thang')" class="block px-4 py-2 text-[12.5px] font-medium hover:bg-brand-soft hover:text-brand whitespace-nowrap">Thuê xe theo tháng</a></li>
            </ul>
          </li>

          <!-- 6. Bảng giá -->
          <li class="shrink-0">
            <a href="#bang-gia" class="block px-2.5 xl:px-3 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:text-amber-300 transition">
              Bảng giá
            </a>
          </li>

          <!-- 7. Tin tức -->
          <li class="shrink-0">
            <a href="#tin-tuc" class="block px-2.5 xl:px-3 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:text-amber-300 transition">
              Tin tức
            </a>
          </li>

          <!-- 8. Liên hệ -->
          <li class="shrink-0">
            <a href="#lien-he" class="block px-2.5 xl:px-3 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide whitespace-nowrap hover:text-amber-300 transition">
              Liên hệ
            </a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- Thanh danh mục vuốt ngang gọn nhẹ dành riêng cho Điện thoại -->
    <div class="lg:hidden bg-brand text-white border-t border-white/10">
      <div class="flex items-center overflow-x-auto no-scrollbar px-2 py-1.5 gap-1.5">
        <a href="#trang-chu" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded bg-white/15 shrink-0">Trang chủ</a>
        <a href="#thue-xe-tu-lai" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15 shrink-0">Xe tự lái</a>
        <a href="#thue-xe-co-tai" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15 shrink-0">Xe có tài</a>
        <a href="#dich-vu-tuyen-diem" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15 shrink-0">Tuyến điểm</a>
        <a href="#bang-gia" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15 shrink-0">Bảng giá</a>
        <a href="#tin-tuc" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15 shrink-0">Tin tức</a>
        <a href="#lien-he" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded hover:bg-white/15 shrink-0">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- ==================== MENU DRAWER CHO ĐIỆN THOẠI (FLATSOME STYLE) ==================== -->
  <div id="mobile-drawer-overlay" class="fixed inset-0 bg-black/50 z-50 hidden transition-opacity" onclick="closeMobileDrawer()"></div>
  <aside id="mobile-drawer" class="fixed top-0 left-0 bottom-0 w-[82%] max-w-[310px] bg-white z-50 -translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
    <div class="flex items-center justify-between px-4 py-3 bg-brand text-white">
      <span class="text-xs font-bold uppercase tracking-wider">Danh mục Phan Sỹ</span>
      <button type="button" onclick="closeMobileDrawer()" aria-label="Đóng menu" class="w-8 h-8 flex items-center justify-center rounded hover:bg-white/15">
        <i class="fa-solid fa-xmark text-base"></i>
      </button>
    </div>
    <div class="flex-1 overflow-y-auto py-2 divide-y divide-gray-100 text-sm">
      <a href="#trang-chu" onclick="closeMobileDrawer()" class="block px-4 py-2.5 font-semibold text-gray-800 hover:bg-brand-soft hover:text-brand">Trang chủ</a>
      <a href="#gioi-thieu" onclick="closeMobileDrawer()" class="block px-4 py-2.5 font-semibold text-gray-800 hover:bg-brand-soft hover:text-brand">Giới thiệu</a>

      <!-- Accordion Thuê xe tự lái -->
      <div>
        <button type="button" onclick="toggleSubmenu('mob-sub-tulai', this)" class="w-full flex items-center justify-between px-4 py-2.5 font-semibold text-gray-800 hover:bg-brand-soft hover:text-brand">
          <span>Thuê xe tự lái</span>
          <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
        </button>
        <div id="mob-sub-tulai" class="hidden bg-gray-50 pl-6 pr-3 py-1 space-y-1 text-xs">
          <a href="#thue-xe-tu-lai" onclick="filterSelfDrive('4-cho'); closeMobileDrawer();" class="block py-2 text-gray-700 hover:text-brand">Thuê xe 4 chỗ tự lái</a>
          <a href="#thue-xe-tu-lai" onclick="filterSelfDrive('5-cho'); closeMobileDrawer();" class="block py-2 text-gray-700 hover:text-brand">Thuê xe 5 chỗ tự lái</a>
          <a href="#thue-xe-tu-lai" onclick="filterSelfDrive('7-cho'); closeMobileDrawer();" class="block py-2 text-gray-700 hover:text-brand">Thuê xe 7 chỗ tự lái</a>
          <a href="#thue-xe-tu-lai" onclick="filterSelfDrive('xe-dien'); closeMobileDrawer();" class="block py-2 text-gray-700 hover:text-brand">Thuê xe điện (VinFast VF5, VF6, VF7...)</a>
          <a href="#thue-xe-tu-lai" onclick="filterSelfDrive('hop-so'); closeMobileDrawer();" class="block py-2 text-gray-700 hover:text-brand">Thuê xe số sàn / Số tự động</a>
        </div>
      </div>

      <!-- Accordion Thuê xe có tài xế -->
      <div>
        <button type="button" onclick="toggleSubmenu('mob-sub-cotai', this)" class="w-full flex items-center justify-between px-4 py-2.5 font-semibold text-gray-800 hover:bg-brand-soft hover:text-brand">
          <span>Thuê xe có tài xế</span>
          <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
        </button>
        <div id="mob-sub-cotai" class="hidden bg-gray-50 pl-6 pr-3 py-1 space-y-1 text-xs">
          <a href="#thue-xe-co-tai" onclick="highlightProduct('ct-4cho'); closeMobileDrawer();" class="block py-2 text-gray-700 hover:text-brand">Thuê xe 4 chỗ có tài</a>
          <a href="#thue-xe-co-tai" onclick="highlightProduct('ct-7cho'); closeMobileDrawer();" class="block py-2 text-gray-700 hover:text-brand">Thuê xe 7 chỗ có tài</a>
          <a href="#thue-xe-co-tai" onclick="highlightProduct('ct-16cho'); closeMobileDrawer();" class="block py-2 text-gray-700 hover:text-brand">Thuê xe 16 chỗ</a>
          <a href="#thue-xe-co-tai" onclick="highlightProduct('ct-29cho'); closeMobileDrawer();" class="block py-2 text-gray-700 hover:text-brand">Thuê xe 29 chỗ</a>
          <a href="#thue-xe-co-tai" onclick="highlightProduct('ct-limo'); closeMobileDrawer();" class="block py-2 text-gray-700 hover:text-brand">Thuê xe Limousine cao cấp</a>
        </div>
      </div>

      <!-- Accordion Dịch vụ & Tuyến điểm -->
      <div>
        <button type="button" onclick="toggleSubmenu('mob-sub-dichvu', this)" class="w-full flex items-center justify-between px-4 py-2.5 font-semibold text-gray-800 hover:bg-brand-soft hover:text-brand">
          <span>Dịch vụ &amp; Tuyến điểm</span>
          <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
        </button>
        <div id="mob-sub-dichvu" class="hidden bg-gray-50 pl-6 pr-3 py-1 space-y-1 text-xs">
          <a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-sanbay'); closeMobileDrawer();" class="block py-2 text-gray-700 hover:text-brand">Đưa đón sân bay Đà Nẵng</a>
          <a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-hoian'); closeMobileDrawer();" class="block py-2 text-gray-700 hover:text-brand">Thuê xe đi Hội An – Cù Lao Chàm</a>
          <a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-bana'); closeMobileDrawer();" class="block py-2 text-gray-700 hover:text-brand">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a>
          <a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-hue'); closeMobileDrawer();" class="block py-2 text-gray-700 hover:text-brand">Thuê xe đi Huế – Lăng Cô</a>
          <a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-cuoi'); closeMobileDrawer();" class="block py-2 text-gray-700 hover:text-brand">Thuê xe cưới hỏi / Sự kiện</a>
          <a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-thang'); closeMobileDrawer();" class="block py-2 text-gray-700 hover:text-brand">Thuê xe theo tháng</a>
        </div>
      </div>

      <a href="#bang-gia" onclick="closeMobileDrawer()" class="block px-4 py-2.5 font-semibold text-gray-800 hover:bg-brand-soft hover:text-brand">Bảng giá</a>
      <a href="#tin-tuc" onclick="closeMobileDrawer()" class="block px-4 py-2.5 font-semibold text-gray-800 hover:bg-brand-soft hover:text-brand">Tin tức</a>
      <a href="#lien-he" onclick="closeMobileDrawer()" class="block px-4 py-2.5 font-semibold text-gray-800 hover:bg-brand-soft hover:text-brand">Liên hệ</a>
    </div>
    <div class="p-4 bg-gray-50 border-t border-gray-200 text-xs text-gray-600 space-y-1">
      <p class="font-bold text-brand">Dịch vụ xe du lịch Phan Sỹ</p>
      <p><i class="fa-solid fa-location-dot text-accent mr-1"></i>183 Nguyễn Tri Phương, Thanh Khê, Đà Nẵng</p>
      <p><i class="fa-solid fa-phone text-accent mr-1"></i>0931.939.326</p>
    </div>
  </aside>

  <!-- ==================== NỘI DUNG CHÍNH TRANG CHỦ ==================== -->
  <main id="trang-chu" class="w-full overflow-x-hidden">

    <!-- ===== 1. SLIDER 2 BANNER TỰ TRƯỢT 3 GIÂY ===== -->
    <!-- Tỷ lệ chính xác: 1920x1000 trên máy tính | 300x250 trên điện thoại -->
    <!-- Khoảng đệm (padding) rộng đảm bảo toàn bộ chữ nằm gọn trong banner, cách xa viền, không mất chữ -->
    <section class="fs-container pt-2 sm:pt-3 pb-4">
      <div class="hero-banner-frame rounded-lg shadow-md" id="hero-slider">

        <!-- Banner 1 -->
        <div class="hero-slide active">
          <img
            src="https://drive.google.com/thumbnail?id=1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T&sz=w1600"
            onerror="handleImgError(this, '1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T', 'XE DU LICH PHAN SY')"
            alt="Dịch vụ xe du lịch Phan Sỹ Đà Nẵng"
            class="w-full h-full object-cover object-center"
          />
          <div class="absolute inset-0 bg-gradient-to-r from-[#072a4f]/90 via-[#0b3d70]/75 to-[#072a4f]/55"></div>

          <!-- Vùng nội dung chữ cách xa hoàn toàn 4 viền banner -->
          <div class="absolute inset-0 flex items-center justify-center md:justify-start px-9 sm:px-14 md:px-20 lg:px-28 py-7 sm:py-10">
            <div class="max-w-full md:max-w-2xl text-center md:text-left text-white space-y-2 sm:space-y-3 md:space-y-5">
              <p class="text-[10px] sm:text-xs md:text-sm font-semibold uppercase tracking-widest text-amber-300">
                xedulichphansy.com &bull; Đà Nẵng 24/7
              </p>
              <h1 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-snug md:leading-tight">
                DỊCH VỤ XE DU LỊCH PHAN SỸ
              </h1>
              <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-gray-100 leading-relaxed">
                Cho thuê xe tự lái 4 - 5 - 7 chỗ, xe điện VinFast đời mới. Giao xe tận sân bay &amp; khách sạn Đà Nẵng.
              </p>
              <div class="pt-1 sm:pt-2 flex flex-wrap items-center justify-center md:justify-start gap-2 sm:gap-3">
                <a href="#thue-xe-tu-lai" class="px-3.5 sm:px-5 py-1.5 sm:py-2.5 rounded-md bg-accent hover:bg-accent-hover text-white text-[11px] sm:text-sm font-bold transition shadow">
                  Xem xe tự lái
                </a>
                <a href="#form-bao-gia" class="px-3.5 sm:px-5 py-1.5 sm:py-2.5 rounded-md bg-white/15 hover:bg-white/25 border border-white/60 text-white text-[11px] sm:text-sm font-semibold transition">
                  Nhận báo giá
                </a>
              </div>
            </div>
          </div>
        </div>

        <!-- Banner 2 -->
        <div class="hero-slide">
          <img
            src="https://drive.google.com/thumbnail?id=1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo&sz=w1600"
            onerror="handleImgError(this, '1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo', 'DA NANG - HOI AN - BA NA - HUE')"
            alt="Thuê xe có tài Đà Nẵng Hội An Bà Nà Huế"
            class="w-full h-full object-cover object-center"
          />
          <div class="absolute inset-0 bg-gradient-to-r from-[#072a4f]/90 via-[#0b3d70]/75 to-[#072a4f]/55"></div>

          <!-- Vùng nội dung chữ cách xa hoàn toàn 4 viền banner -->
          <div class="absolute inset-0 flex items-center justify-center md:justify-start px-9 sm:px-14 md:px-20 lg:px-28 py-7 sm:py-10">
            <div class="max-w-full md:max-w-2xl text-center md:text-left text-white space-y-2 sm:space-y-3 md:space-y-5">
              <p class="text-[10px] sm:text-xs md:text-sm font-semibold uppercase tracking-widest text-amber-300">
                Đưa đón sân bay &bull; Trọn gói không phát sinh
              </p>
              <h2 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-snug md:leading-tight">
                XE DU LỊCH 4 - 29 CHỖ &amp; LIMOUSINE
              </h2>
              <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-gray-100 leading-relaxed">
                Tuyến Đà Nẵng – Hội An – Bà Nà Hills – Huế – Lăng Cô. Tài xế chuyên nghiệp, đón đúng giờ.
              </p>
              <div class="pt-1 sm:pt-2 flex flex-wrap items-center justify-center md:justify-start gap-2 sm:gap-3">
                <a href="#thue-xe-co-tai" class="px-3.5 sm:px-5 py-1.5 sm:py-2.5 rounded-md bg-accent hover:bg-accent-hover text-white text-[11px] sm:text-sm font-bold transition shadow">
                  Xem xe có tài
                </a>
                <a href="#dich-vu-tuyen-diem" class="px-3.5 sm:px-5 py-1.5 sm:py-2.5 rounded-md bg-white/15 hover:bg-white/25 border border-white/60 text-white text-[11px] sm:text-sm font-semibold transition">
                  Tuyến du lịch
                </a>
              </div>
            </div>
          </div>
        </div>

        <!-- Nút chuyển slide trái / phải (Gọn sát mép, không đè chữ) -->
        <button
          type="button"
          onclick="changeSlide(-1)"
          aria-label="Banner trước"
          class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 z-10 w-7 h-7 sm:w-9 sm:h-9 rounded-full bg-black/35 hover:bg-brand text-white flex items-center justify-center transition"
        >
          <i class="fa-solid fa-chevron-left text-xs sm:text-sm"></i>
        </button>
        <button
          type="button"
          onclick="changeSlide(1)"
          aria-label="Banner tiếp theo"
          class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 z-10 w-7 h-7 sm:w-9 sm:h-9 rounded-full bg-black/35 hover:bg-brand text-white flex items-center justify-center transition"
        >
          <i class="fa-solid fa-chevron-right text-xs sm:text-sm"></i>
        </button>

        <!-- Chấm chỉ báo slide -->
        <div class="absolute bottom-2 sm:bottom-3.5 left-1/2 -translate-x-1/2 z-10 flex items-center gap-2">
          <button type="button" onclick="goToSlide(0)" aria-label="Banner 1" class="banner-dot w-5 sm:w-6 h-1.5 sm:h-2 rounded-full bg-accent transition-all"></button>
          <button type="button" onclick="goToSlide(1)" aria-label="Banner 2" class="banner-dot w-2 sm:w-2.5 h-1.5 sm:h-2 rounded-full bg-white/60 hover:bg-white transition-all"></button>
        </div>
      </div>
    </section>

    <!-- ===== 2. DANH MỤC THUÊ XE TỰ LÁI ===== -->
    <section id="thue-xe-tu-lai" class="fs-container py-5 sm:py-7 scroll-mt-24">
      <div class="fs-section-title">
        <h2 class="text-sm sm:text-base md:text-lg">Thuê xe tự lái Đà Nẵng</h2>
        <span class="text-[11px] sm:text-xs text-gray-500 hidden sm:inline">Giao xe tận nơi &bull; Thủ tục đơn giản</span>
      </div>

      <!-- Bộ lọc phân loại danh mục con gọn nhẹ chuẩn UX Builder Tabs -->
      <div class="flex flex-wrap items-center gap-1.5 sm:gap-2 mb-4" id="self-drive-tabs">
        <button type="button" data-filter="all" onclick="filterSelfDrive('all')" class="sd-tab px-2.5 sm:px-3.5 py-1.5 rounded text-[11px] sm:text-xs font-semibold bg-brand text-white transition">
          Tất cả xe tự lái
        </button>
        <button type="button" data-filter="4-cho" onclick="filterSelfDrive('4-cho')" class="sd-tab px-2.5 sm:px-3.5 py-1.5 rounded text-[11px] sm:text-xs font-semibold bg-gray-100 text-gray-700 hover:bg-brand-soft hover:text-brand transition">
          Xe 4 chỗ tự lái
        </button>
        <button type="button" data-filter="5-cho" onclick="filterSelfDrive('5-cho')" class="sd-tab px-2.5 sm:px-3.5 py-1.5 rounded text-[11px] sm:text-xs font-semibold bg-gray-100 text-gray-700 hover:bg-brand-soft hover:text-brand transition">
          Xe 5 chỗ tự lái
        </button>
        <button type="button" data-filter="7-cho" onclick="filterSelfDrive('7-cho')" class="sd-tab px-2.5 sm:px-3.5 py-1.5 rounded text-[11px] sm:text-xs font-semibold bg-gray-100 text-gray-700 hover:bg-brand-soft hover:text-brand transition">
          Xe 7 chỗ tự lái
        </button>
        <button type="button" data-filter="xe-dien" onclick="filterSelfDrive('xe-dien')" class="sd-tab px-2.5 sm:px-3.5 py-1.5 rounded text-[11px] sm:text-xs font-semibold bg-gray-100 text-gray-700 hover:bg-brand-soft hover:text-brand transition">
          Xe điện VinFast
        </button>
        <button type="button" data-filter="hop-so" onclick="filterSelfDrive('hop-so')" class="sd-tab px-2.5 sm:px-3.5 py-1.5 rounded text-[11px] sm:text-xs font-semibold bg-gray-100 text-gray-700 hover:bg-brand-soft hover:text-brand transition">
          Số sàn / Số tự động
        </button>
      </div>

      <!-- Lưới sản phẩm: 2 cột trên điện thoại, 4 cột trên máy tính -->
      <div id="grid-self-drive" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
    </section>

    <!-- ===== 3. DANH MỤC THUÊ XE CÓ TÀI XẾ ===== -->
    <section id="thue-xe-co-tai" class="bg-gray-50/80 border-y border-gray-100 py-6 sm:py-8 scroll-mt-24">
      <div class="fs-container">
        <div class="fs-section-title">
          <h2 class="text-sm sm:text-base md:text-lg">Thuê xe có tài xế</h2>
          <span class="text-[11px] sm:text-xs text-gray-500 hidden sm:inline">Xe 4 - 7 - 16 - 29 chỗ &amp; Limousine đời mới</span>
        </div>

        <div id="grid-chauffeur" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-2.5 sm:gap-4"></div>
      </div>
    </section>

    <!-- ===== 4. DANH MỤC DỊCH VỤ & TUYẾN ĐIỂM ===== -->
    <section id="dich-vu-tuyen-diem" class="fs-container py-6 sm:py-8 scroll-mt-24">
      <div class="fs-section-title">
        <h2 class="text-sm sm:text-base md:text-lg">Dịch vụ &amp; Tuyến điểm du lịch</h2>
        <span class="text-[11px] sm:text-xs text-gray-500 hidden sm:inline">Đưa đón tận nơi &bull; Giá trọn gói minh bạch</span>
      </div>

      <div id="grid-services" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
    </section>

    <!-- ===== 5. BẢNG GIÁ THAM KHẢO NHANH ===== -->
    <section id="bang-gia" class="bg-gray-50/80 border-y border-gray-100 py-6 sm:py-8 scroll-mt-24">
      <div class="fs-container">
        <div class="fs-section-title">
          <h2 class="text-sm sm:text-base md:text-lg">Bảng giá dịch vụ tham khảo</h2>
          <span class="text-[11px] sm:text-xs text-gray-500 hidden sm:inline">Cập nhật mới nhất tại Đà Nẵng</span>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-4 sm:gap-6">
          <!-- Bảng giá thuê xe tự lái -->
          <div class="bg-white rounded-md border border-gray-200 overflow-hidden shadow-sm">
            <div class="bg-brand text-white px-4 py-2.5 text-xs sm:text-sm font-bold uppercase">
              Bảng giá thuê xe tự lái (Theo ngày / 24h)
            </div>
            <div class="overflow-x-auto">
              <table class="w-full text-left border-collapse text-xs sm:text-[13px]">
                <thead>
                  <tr class="bg-gray-100 text-gray-700 border-b border-gray-200">
                    <th class="py-2.5 px-3 font-semibold">Dòng xe</th>
                    <th class="py-2.5 px-3 font-semibold">Loại xe</th>
                    <th class="py-2.5 px-3 font-semibold text-right">Giá ưu đãi</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-gray-100">
                  <tr class="hover:bg-brand-soft/40">
                    <td class="py-2 px-3 font-medium">Vios 2021 / Elantra / Cerato / Mazda 3</td>
                    <td class="py-2 px-3 text-gray-600">4 chỗ AT</td>
                    <td class="py-2 px-3 text-right font-bold text-fsprice">650.000đ - 800.000đ</td>
                  </tr>
                  <tr class="hover:bg-brand-soft/40">
                    <td class="py-2 px-3 font-medium">Kia Sonet / Mazda CX-3 / CX-5 / Peugeot 3008</td>
                    <td class="py-2 px-3 text-gray-600">5 chỗ Gầm cao</td>
                    <td class="py-2 px-3 text-right font-bold text-fsprice">800.000đ - 1.150.000đ</td>
                  </tr>
                  <tr class="hover:bg-brand-soft/40">
                    <td class="py-2 px-3 font-medium">Xpander 2022 / Sorento / Sedona / Carnival</td>
                    <td class="py-2 px-3 text-gray-600">7 chỗ AT</td>
                    <td class="py-2 px-3 text-right font-bold text-fsprice">850.000đ - 1.800.000đ</td>
                  </tr>
                  <tr class="hover:bg-brand-soft/40">
                    <td class="py-2 px-3 font-medium">VinFast VF5 / VF6 / VF7 / VF8</td>
                    <td class="py-2 px-3 text-gray-600">Xe điện</td>
                    <td class="py-2 px-3 text-right font-bold text-fsprice">750.000đ - 1.550.000đ</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>

          <!-- Bảng giá thuê xe có tài & tuyến du lịch -->
          <div class="bg-white rounded-md border border-gray-200 overflow-hidden shadow-sm">
            <div class="bg-brand text-white px-4 py-2.5 text-xs sm:text-sm font-bold uppercase">
              Bảng giá xe có tài &amp; Tuyến điểm Đà Nẵng
            </div>
            <div class="overflow-x-auto">
              <table class="w-full text-left border-collapse text-xs sm:text-[13px]">
                <thead>
                  <tr class="bg-gray-100 text-gray-700 border-b border-gray-200">
                    <th class="py-2.5 px-3 font-semibold">Tuyến đường / Dịch vụ</th>
                    <th class="py-2.5 px-3 font-semibold text-right">4 chỗ</th>
                    <th class="py-2.5 px-3 font-semibold text-right">7 chỗ</th>
                    <th class="py-2.5 px-3 font-semibold text-right">16 chỗ</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-gray-100">
                  <tr class="hover:bg-brand-soft/40">
                    <td class="py-2 px-3 font-medium">Đưa đón Sân bay Đà Nẵng (1 chiều)</td>
                    <td class="py-2 px-3 text-right font-bold text-fsprice">250k</td>
                    <td class="py-2 px-3 text-right font-bold text-fsprice">300k</td>
                    <td class="py-2 px-3 text-right font-bold text-fsprice">450k</td>
                  </tr>
                  <tr class="hover:bg-brand-soft/40">
                    <td class="py-2 px-3 font-medium">Đà Nẵng – Hội An / Cù Lao Chàm (2 chiều)</td>
                    <td class="py-2 px-3 text-right font-bold text-fsprice">650k</td>
                    <td class="py-2 px-3 text-right font-bold text-fsprice">750k</td>
                    <td class="py-2 px-3 text-right font-bold text-fsprice">1.050k</td>
                  </tr>
                  <tr class="hover:bg-brand-soft/40">
                    <td class="py-2 px-3 font-medium">Đà Nẵng – Bà Nà Hills / Núi Thần Tài</td>
                    <td class="py-2 px-3 text-right font-bold text-fsprice">700k</td>
                    <td class="py-2 px-3 text-right font-bold text-fsprice">850k</td>
                    <td class="py-2 px-3 text-right font-bold text-fsprice">1.150k</td>
                  </tr>
                  <tr class="hover:bg-brand-soft/40">
                    <td class="py-2 px-3 font-medium">Đà Nẵng – Lăng Cô – Huế (1 ngày)</td>
                    <td class="py-2 px-3 text-right font-bold text-fsprice">1.450k</td>
                    <td class="py-2 px-3 text-right font-bold text-fsprice">1.650k</td>
                    <td class="py-2 px-3 text-right font-bold text-fsprice">2.100k</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ===== 6. GIỚI THIỆU NGẮN GỌN ===== -->
    <section id="gioi-thieu" class="fs-container py-6 sm:py-8 scroll-mt-24">
      <div class="fs-section-title">
        <h2 class="text-sm sm:text-base md:text-lg">Giới thiệu Dịch vụ xe du lịch Phan Sỹ</h2>
      </div>
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-center bg-white border border-gray-200 rounded-md p-4 sm:p-6">
        <div class="lg:col-span-5">
          <img
            src="https://drive.google.com/thumbnail?id=1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs&sz=w900"
            onerror="handleImgError(this, '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs', 'PHAN SY DA NANG')"
            alt="Đội xe dịch vụ du lịch Phan Sỹ Đà Nẵng"
            class="w-full aspect-[16/10] object-cover rounded-md border border-gray-100"
          />
        </div>
        <div class="lg:col-span-7 space-y-3 text-xs sm:text-sm text-gray-700 leading-relaxed">
          <h3 class="text-base sm:text-lg font-bold text-brand">Đồng hành an toàn trên mọi nẻo đường Miền Trung</h3>
          <p>
            <strong>Dịch vụ xe du lịch Phan Sỹ (xedulichphansy.com)</strong> có trụ sở tại <strong>183 Nguyễn Tri Phương, Thanh Khê, Đà Nẵng</strong> (sát Sân bay Quốc tế Đà Nẵng), chuyên cung cấp đa dạng dịch vụ cho thuê xe tự lái 4 chỗ, 5 chỗ, 7 chỗ, xe điện VinFast và xe du lịch có tài xế từ 4 chỗ đến 29 chỗ, xe Limousine cao cấp.
          </p>
          <p>
            Toàn bộ đội xe luôn được bảo dưỡng định kỳ, nội thất sạch sẽ, không mùi và đầy đủ bảo hiểm. Chúng tôi cam kết báo giá trọn gói rõ ràng, không phát sinh chi phí ẩn, hỗ trợ giao nhận xe tận sân bay, nhà ga và khách sạn tại Đà Nẵng – Hội An 24/7.
          </p>
          <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 pt-2">
            <div class="p-2.5 rounded bg-brand-soft text-center">
              <div class="text-base sm:text-lg font-extrabold text-brand">100%</div>
              <div class="text-[11px] text-gray-600">Xe đời mới</div>
            </div>
            <div class="p-2.5 rounded bg-brand-soft text-center">
              <div class="text-base sm:text-lg font-extrabold text-brand">24/7</div>
              <div class="text-[11px] text-gray-600">Hỗ trợ đặt xe</div>
            </div>
            <div class="p-2.5 rounded bg-brand-soft text-center">
              <div class="text-base sm:text-lg font-extrabold text-brand">5 phút</div>
              <div class="text-[11px] text-gray-600">Thủ tục nhanh</div>
            </div>
            <div class="p-2.5 rounded bg-brand-soft text-center">
              <div class="text-base sm:text-lg font-extrabold text-brand">0đ</div>
              <div class="text-[11px] text-gray-600">Phí phát sinh</div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ===== 7. FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ ===== -->
    <section id="form-bao-gia" class="bg-brand-soft/70 border-y border-gray-200 py-6 sm:py-8 scroll-mt-24">
      <div class="fs-container">
        <div class="fs-section-title">
          <h2 class="text-sm sm:text-base md:text-lg">Gửi yêu cầu đặt xe &amp; Nhận báo giá nhanh</h2>
        </div>

        <div class="bg-white rounded-md border border-gray-200 shadow-sm p-4 sm:p-6">
          <form id="quote-form" onsubmit="handleQuoteSubmit(event)" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3.5 sm:gap-4">
            <div>
              <label for="q-name" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên *</label>
              <input id="q-name" type="text" required placeholder="Nhập họ tên của bạn" class="w-full h-10 px-3 text-xs sm:text-sm border border-gray-300 rounded-md focus:outline-none focus:border-brand" />
            </div>
            <div>
              <label for="q-phone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
              <input id="q-phone" type="tel" required placeholder="Ví dụ: 0931.939.326" class="w-full h-10 px-3 text-xs sm:text-sm border border-gray-300 rounded-md focus:outline-none focus:border-brand" />
            </div>
            <div>
              <label for="q-service" class="block text-xs font-semibold text-gray-700 mb-1">Loại dịch vụ / Dòng xe</label>
              <select id="q-service" class="w-full h-10 px-3 text-xs sm:text-sm border border-gray-300 rounded-md bg-white focus:outline-none focus:border-brand">
                <option value="Thuê xe 4 chỗ tự lái">Thuê xe 4 chỗ tự lái (Vios, Cerato, Mazda 3, Elantra)</option>
                <option value="Thuê xe 5 chỗ tự lái">Thuê xe 5 chỗ tự lái (Peugeot 3008, CX5, CX-3, Sonet)</option>
                <option value="Thuê xe 7 chỗ tự lái">Thuê xe 7 chỗ tự lái (Sedona, Xpander, Carnival, Sorento)</option>
                <option value="Thuê xe điện VinFast">Thuê xe điện VinFast (VF5, VF6, VF7, VF8)</option>
                <option value="Thuê xe có tài xế">Thuê xe có tài xế (4 - 7 - 16 - 29 chỗ / Limousine)</option>
                <option value="Đưa đón sân bay / Tuyến du lịch">Đưa đón sân bay / Hội An / Bà Nà / Huế</option>
                <option value="Thuê xe cưới hỏi / Theo tháng">Thuê xe cưới hỏi / Sự kiện / Theo tháng</option>
              </select>
            </div>
            <div>
              <label for="q-start" class="block text-xs font-semibold text-gray-700 mb-1">Ngày nhận xe</label>
              <input id="q-start" type="date" class="w-full h-10 px-3 text-xs sm:text-sm border border-gray-300 rounded-md focus:outline-none focus:border-brand" />
            </div>
            <div>
              <label for="q-end" class="block text-xs font-semibold text-gray-700 mb-1">Ngày trả xe</label>
              <input id="q-end" type="date" class="w-full h-10 px-3 text-xs sm:text-sm border border-gray-300 rounded-md focus:outline-none focus:border-brand" />
            </div>
            <div>
              <label for="q-note" class="block text-xs font-semibold text-gray-700 mb-1">Điểm đón &amp; Yêu cầu thêm</label>
              <input id="q-note" type="text" placeholder="Sân bay Đà Nẵng, khách sạn, lịch trình..." class="w-full h-10 px-3 text-xs sm:text-sm border border-gray-300 rounded-md focus:outline-none focus:border-brand" />
            </div>

            <div class="sm:col-span-2 lg:col-span-3 flex flex-col sm:flex-row sm:items-center justify-between gap-3 pt-1">
              <p class="text-[11px] sm:text-xs text-gray-500">
                <i class="fa-solid fa-shield-halved text-brand mr-1"></i>
                Nhân viên Phan Sỹ sẽ gọi lại xác nhận &amp; báo giá chi tiết trong vòng 5 phút.
              </p>
              <button
                type="submit"
                class="w-full sm:w-auto px-6 py-2.5 rounded-md bg-brand hover:bg-brand-dark text-white text-xs sm:text-sm font-bold uppercase tracking-wide transition shadow-sm"
              >
                <i class="fa-solid fa-paper-plane mr-1.5"></i>Gửi yêu cầu báo giá
              </button>
            </div>
          </form>
        </div>
      </div>
    </section>

    <!-- ===== 8. DANH MỤC CÁC BÀI VIẾT (TIN TỨC TRANG CHỦ) ===== -->
    <section id="tin-tuc" class="fs-container py-6 sm:py-8 scroll-mt-24">
      <div class="fs-section-title">
        <h2 class="text-sm sm:text-base md:text-lg">Tin tức &amp; Kinh nghiệm thuê xe</h2>
      </div>

      <div id="grid-articles" class="grid grid-cols-2 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
    </section>

    <!-- ===== 9. GOOGLE MAP & FANPAGE FACEBOOK NGOÀI TRANG CHỦ ===== -->
    <section id="lien-he" class="bg-gray-50/80 border-t border-gray-200 py-6 sm:py-8 scroll-mt-24">
      <div class="fs-container">
        <div class="fs-section-title">
          <h2 class="text-sm sm:text-base md:text-lg">Bản đồ chỉ đường &amp; Fanpage chính thức</h2>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-4 sm:gap-6">
          <!-- Cột 1: Google Map 183 Nguyễn Tri Phương, Thanh Khê, Đà Nẵng -->
          <div class="lg:col-span-7 bg-white rounded-md border border-gray-200 overflow-hidden shadow-sm flex flex-col">
            <div class="px-4 py-2.5 bg-brand text-white flex items-center justify-between gap-2">
              <span class="text-xs sm:text-sm font-bold"><i class="fa-solid fa-map-location-dot mr-1.5"></i>183 Nguyễn Tri Phương, Thanh Khê, Đà Nẵng</span>
              <a
                href="https://www.google.com/maps/search/?api=1&query=183+Nguy%E1%BB%85n+Tri+Ph%C6%B0%C6%A1ng,+Thanh+Kh%C3%AA,+%C4%90%C3%A0+N%E1%BA%B5ng"
                target="_blank"
                rel="noopener noreferrer"
                class="text-[11px] underline text-amber-300 hover:text-white whitespace-nowrap"
              >
                Mở bản đồ
              </a>
            </div>
            <div class="w-full h-[300px] sm:h-[360px] flex-1 bg-gray-100">
              <iframe
                title="Bản đồ Dịch vụ xe du lịch Phan Sỹ - 183 Nguyễn Tri Phương, Thanh Khê, Đà Nẵng"
                src="https://maps.google.com/maps?q=183+Nguy%E1%BB%85n+Tri+Ph%C6%B0%C6%A1ng,+Thanh+Kh%C3%AA,+%C4%90%C3%A0+N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                class="w-full h-full border-0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                allowfullscreen
              ></iframe>
            </div>
          </div>

          <!-- Cột 2: Fanpage Facebook Xe Du Lịch Đà Nẵng Đi Hội An 24/7 -->
          <div class="lg:col-span-5 bg-white rounded-md border border-gray-200 overflow-hidden shadow-sm flex flex-col">
            <div class="px-4 py-2.5 bg-[#1877F2] text-white flex items-center justify-between gap-2">
              <span class="text-xs sm:text-sm font-bold"><i class="fa-brands fa-facebook mr-1.5"></i>Fanpage Facebook Phan Sỹ</span>
              <a
                href="https://www.facebook.com/xedulichdanangdihoian247"
                target="_blank"
                rel="noopener noreferrer"
                class="text-[11px] underline text-white/90 hover:text-white whitespace-nowrap"
              >
                Truy cập trang
              </a>
            </div>
            <div class="p-3 sm:p-4 flex-1 flex flex-col justify-between gap-3">
              <!-- Khung nhúng Facebook Page Plugin chuẩn -->
              <div class="w-full overflow-hidden rounded border border-gray-100 bg-gray-50 flex justify-center">
                <iframe
                  title="Fanpage Dịch vụ xe du lịch Phan Sỹ"
                  src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fxedulichdanangdihoian247&tabs=timeline&width=440&height=260&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                  width="440"
                  height="260"
                  style="border:none; overflow:hidden; max-width:100%;"
                  scrolling="no"
                  frameborder="0"
                  allowfullscreen="true"
                  allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                ></iframe>
              </div>
              <!-- Thông tin kết nối nhanh Fanpage -->
              <div class="flex items-center justify-between gap-2 pt-2 border-t border-gray-100">
                <div class="flex items-center gap-2.5 min-w-0">
                  <img
                    src="https://drive.google.com/thumbnail?id=1SQGa90LkJ0RtuZGVJGCK-WNfhpwcsga0&sz=w200"
                    onerror="handleImgError(this, '1SQGa90LkJ0RtuZGVJGCK-WNfhpwcsga0', 'PS')"
                    alt="Phan Sỹ Fanpage"
                    class="w-10 h-10 rounded-full object-contain border border-gray-200 bg-white shrink-0"
                  />
                  <div class="min-w-0">
                    <p class="text-xs font-bold text-gray-800 truncate">Dịch Vụ Xe Du Lịch Phan Sỹ</p>
                    <p class="text-[11px] text-gray-500 truncate">fb.com/xedulichdanangdihoian247</p>
                  </div>
                </div>
                <a
                  href="https://www.facebook.com/xedulichdanangdihoian247"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="px-3 py-1.5 rounded bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-semibold whitespace-nowrap transition shrink-0"
                >
                  Theo dõi
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
  <footer class="bg-brand-dark text-gray-200 pt-8 pb-20 sm:pb-8 w-full">
    <div class="fs-container">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 pb-7 border-b border-white/10 text-xs sm:text-[13px]">
        <!-- Cột 1 -->
        <div class="space-y-3">
          <div class="flex items-center gap-2.5">
            <img
              src="https://drive.google.com/thumbnail?id=1SQGa90LkJ0RtuZGVJGCK-WNfhpwcsga0&sz=w300"
              onerror="handleImgError(this, '1SQGa90LkJ0RtuZGVJGCK-WNfhpwcsga0', 'PHAN SY')"
              alt="Logo Phan Sỹ"
              class="h-10 w-auto bg-white p-1 rounded object-contain"
            />
            <div>
              <h3 class="text-sm font-bold text-white uppercase">Xe Du Lịch Phan Sỹ</h3>
              <p class="text-[11px] text-amber-300">xedulichphansy.com</p>
            </div>
          </div>
          <p class="text-gray-300 leading-relaxed">
            Chuyên cho thuê xe tự lái 4-5-7 chỗ, xe điện VinFast và xe du lịch có tài xế tại Đà Nẵng – Hội An – Bà Nà – Huế phục vụ 24/7.
          </p>
        </div>

        <!-- Cột 2 -->
        <div>
          <h4 class="text-xs sm:text-sm font-bold text-white uppercase mb-3 border-b border-white/15 pb-1.5">Danh mục thuê xe</h4>
          <ul class="space-y-2 text-gray-300">
            <li><a href="#thue-xe-tu-lai" onclick="filterSelfDrive('4-cho')" class="hover:text-amber-300 transition">Thuê xe 4 chỗ tự lái</a></li>
            <li><a href="#thue-xe-tu-lai" onclick="filterSelfDrive('5-cho')" class="hover:text-amber-300 transition">Thuê xe 5 chỗ tự lái</a></li>
            <li><a href="#thue-xe-tu-lai" onclick="filterSelfDrive('7-cho')" class="hover:text-amber-300 transition">Thuê xe 7 chỗ tự lái</a></li>
            <li><a href="#thue-xe-tu-lai" onclick="filterSelfDrive('xe-dien')" class="hover:text-amber-300 transition">Thuê xe điện VinFast</a></li>
            <li><a href="#thue-xe-co-tai" class="hover:text-amber-300 transition">Thuê xe có tài 4 - 29 chỗ &amp; Limousine</a></li>
          </ul>
        </div>

        <!-- Cột 3 -->
        <div>
          <h4 class="text-xs sm:text-sm font-bold text-white uppercase mb-3 border-b border-white/15 pb-1.5">Dịch vụ nổi bật</h4>
          <ul class="space-y-2 text-gray-300">
            <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300 transition">Đưa đón sân bay Đà Nẵng</a></li>
            <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300 transition">Thuê xe đi Hội An – Cù Lao Chàm</a></li>
            <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300 transition">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a></li>
            <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300 transition">Thuê xe đi Huế – Lăng Cô</a></li>
            <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300 transition">Thuê xe cưới hỏi &amp; Thuê theo tháng</a></li>
          </ul>
        </div>

        <!-- Cột 4 -->
        <div>
          <h4 class="text-xs sm:text-sm font-bold text-white uppercase mb-3 border-b border-white/15 pb-1.5">Thông tin liên hệ</h4>
          <ul class="space-y-2.5 text-gray-300">
            <li class="flex items-start gap-2">
              <i class="fa-solid fa-location-dot text-amber-400 mt-1 shrink-0"></i>
              <span>183 Nguyễn Tri Phương, Thanh Khê, Đà Nẵng</span>
            </li>
            <li class="flex items-center gap-2">
              <i class="fa-solid fa-phone text-amber-400 shrink-0"></i>
              <a href="tel:0931939326" class="font-bold text-white hover:text-amber-300">0931.939.326</a>
            </li>
            <li class="flex items-center gap-2">
              <i class="fa-solid fa-globe text-amber-400 shrink-0"></i>
              <span>xedulichphansy.com</span>
            </li>
            <li class="flex items-center gap-2">
              <i class="fa-brands fa-facebook text-amber-400 shrink-0"></i>
              <a href="https://www.facebook.com/xedulichdanangdihoian247" target="_blank" rel="noopener noreferrer" class="hover:text-amber-300 truncate">fb.com/xedulichdanangdihoian247</a>
            </li>
          </ul>
        </div>
      </div>

      <div class="pt-4 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] sm:text-xs text-gray-400">
        <p>&copy; 2026 Dịch Vụ Xe Du Lịch Phan Sỹ - xedulichphansy.com. All rights reserved.</p>
        <p>Thiết kế chuẩn giao diện Flatsome &bull; Tối ưu Mobile &amp; Desktop</p>
      </div>
    </div>
  </footer>

  <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE) ==================== -->
  <!-- Tương thích mượt mà trên cả Máy tính và Điện thoại, không gây tràn ngang -->
  <div class="fixed right-3 bottom-4 sm:right-5 sm:bottom-6 z-40 flex flex-col items-end gap-2.5">
    <!-- Facebook -->
    <a
      href="https://www.facebook.com/xedulichdanangdihoian247"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Facebook Fanpage Phan Sỹ"
      class="group flex items-center gap-2 bg-[#1877F2] hover:bg-blue-700 text-white rounded-full p-2.5 sm:px-3.5 sm:py-2.5 shadow-lg transition"
    >
      <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Facebook</span>
      <i class="fa-brands fa-facebook-f w-5 h-5 flex items-center justify-center text-sm sm:text-base"></i>
    </a>

    <!-- Zalo -->
    <a
      href="https://zalo.me/0931939326"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Chat Zalo 0931939326"
      class="group flex items-center gap-2 bg-[#0068FF] hover:bg-blue-600 text-white rounded-full p-2.5 sm:px-3.5 sm:py-2.5 shadow-lg transition"
    >
      <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Chat Zalo</span>
      <span class="w-5 h-5 flex items-center justify-center text-[11px] font-extrabold leading-none">Zalo</span>
    </a>

    <!-- Hotline có hiệu ứng nổi bật -->
    <a
      href="tel:0931939326"
      aria-label="Gọi Hotline 0931.939.326"
      class="relative contact-pulse flex items-center gap-2 bg-red-600 hover:bg-red-700 text-white rounded-full p-2.5 sm:px-4 sm:py-2.5 shadow-xl transition"
    >
      <span class="hidden sm:inline text-xs font-extrabold whitespace-nowrap">0931.939.326</span>
      <i class="fa-solid fa-phone-volume w-5 h-5 flex items-center justify-center text-sm sm:text-base"></i>
    </a>
  </div>

  <!-- ==================== GIỎ ĐẶT XE (CART DRAWER) ==================== -->
  <div id="cart-overlay" class="fixed inset-0 bg-black/50 z-50 hidden" onclick="toggleCartDrawer(false)"></div>
  <aside id="cart-drawer" class="fixed top-0 right-0 bottom-0 w-[90%] max-w-[380px] bg-white z-50 translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
    <div class="flex items-center justify-between px-4 py-3.5 bg-brand text-white">
      <h3 class="text-sm font-bold uppercase"><i class="fa-solid fa-cart-shopping mr-1.5"></i>Giỏ đặt xe của bạn</h3>
      <button type="button" onclick="toggleCartDrawer(false)" aria-label="Đóng giỏ hàng" class="w-8 h-8 flex items-center justify-center rounded hover:bg-white/15">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>

    <div id="cart-items-container" class="flex-1 overflow-y-auto p-4 space-y-3"></div>

    <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
      <div class="flex items-center justify-between text-sm">
        <span class="font-semibold text-gray-700">Tạm tính:</span>
        <span id="cart-total-price" class="font-extrabold text-fsprice text-base">0đ</span>
      </div>
      <div class="grid grid-cols-2 gap-2">
        <button
          type="button"
          onclick="clearCart()"
          class="py-2 rounded-md border border-gray-300 bg-white hover:bg-gray-100 text-xs font-semibold text-gray-700 transition"
        >
          Xóa giỏ xe
        </button>
        <button
          type="button"
          onclick="checkoutFromCart()"
          class="py-2 rounded-md bg-accent hover:bg-accent-hover text-white text-xs font-bold transition"
        >
          Gửi yêu cầu đặt xe
        </button>
      </div>
    </div>
  </aside>

  <!-- ==================== MODAL CHI TIẾT XE / BÀI VIẾT ==================== -->
  <div id="detail-modal" class="fixed inset-0 bg-black/60 z-50 hidden items-center justify-center p-3 sm:p-4" onclick="closeDetailModal(event)">
    <div class="bg-white rounded-lg max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative" onclick="event.stopPropagation()">
      <button
        type="button"
        onclick="closeDetailModal()"
        aria-label="Đóng cửa sổ"
        class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-gray-200 text-gray-700 flex items-center justify-center"
      >
        <i class="fa-solid fa-xmark"></i>
      </button>
      <div id="detail-modal-body" class="p-4 sm:p-6"></div>
    </div>
  </div>

  <!-- ==================== THÔNG BÁO TOAST (KHÔNG DÙNG ALERT) ==================== -->
  <div id="toast-box" class="fixed top-4 left-1/2 -translate-x-1/2 z-[60] hidden max-w-[92%] sm:max-w-md bg-brand text-white text-xs sm:text-sm font-medium px-4 py-3 rounded-md shadow-2xl border border-white/20 flex items-center gap-2.5">
    <i class="fa-solid fa-circle-check text-amber-300 text-base shrink-0"></i>
    <span id="toast-message"></span>
  </div>

  <!-- ==================== JAVASCRIPT XỬ LÝ DỮ LIỆU & TƯƠNG TÁC ==================== -->
  <script>
    /* Hàm tạo link ảnh Google Drive ổn định kèm cơ chế dự phòng đa tầng */
    function getDriveImg(id, size = 800) {
      return `https://drive.google.com/thumbnail?id=${id}&sz=w${size}`;
    }

    function handleImgError(img, id, label) {
      if (!img.dataset.retry) {
        img.dataset.retry = '1';
        img.src = `https://lh3.googleusercontent.com/d/${id}=w800`;
      } else {
        img.onerror = null;
        img.src = `https://placehold.co/600x450/0b3d70/ffffff?text=${encodeURIComponent(label || 'Phan Sy')}`;
      }
    }

    /* Định dạng tiền tệ VNĐ chuẩn Flatsome */
    function formatVND(amount) {
      return Number(amount).toLocaleString('vi-VN') + 'đ';
    }

    /* ==================== DỮ LIỆU SẢN PHẨM & DỊCH VỤ CHÍNH XÁC TỪ YÊU CẦU ==================== */
    const selfDriveCars = [
      // Thuê xe 4 chỗ tự lái
      { id: 'sd-vios', name: 'XE VIOS 2021 AT', cat: '4-cho', catLabel: 'Thuê xe 4 chỗ tự lái', gear: 'Số tự động (AT)', seats: '4 chỗ', year: '2021', imgId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0', oldPrice: 750000, price: 650000, unit: '/ngày', discount: 13 },
      { id: 'sd-cerato', name: 'XE KIA CERATO 2020 AT', cat: '4-cho', catLabel: 'Thuê xe 4 chỗ tự lái', gear: 'Số tự động (AT)', seats: '4 chỗ', year: '2020', imgId: '1pbsP_PiarV5TVkY5trlnJiRyFkIX3h1Y', oldPrice: 900000, price: 750000, unit: '/ngày', discount: 17 },
      { id: 'sd-mazda3', name: 'XE MAZDA 3 2019', cat: '4-cho', catLabel: 'Thuê xe 4 chỗ tự lái', gear: 'Số tự động (AT)', seats: '4 chỗ', year: '2019', imgId: '1MzMUewugbWgtpIxC9Q1ihW94fOtSRNng', oldPrice: 900000, price: 780000, unit: '/ngày', discount: 13 },
      { id: 'sd-elantra', name: 'XE ELANTRA 2020 AT', cat: '4-cho', catLabel: 'Thuê xe 4 chỗ tự lái', gear: 'Số tự động (AT)', seats: '4 chỗ', year: '2020', imgId: '18DlmfqGnpFtG_ZERSSJP2MOlbikl77K3', oldPrice: 880000, price: 750000, unit: '/ngày', discount: 15 },

      // Thuê xe 5 chỗ tự lái
      { id: 'sd-peugeot3008', name: 'XE PEUGEOT 3008 2020', cat: '5-cho', catLabel: 'Thuê xe 5 chỗ tự lái', gear: 'Số tự động (AT)', seats: '5 chỗ', year: '2020', imgId: '1Q6dkTG8q8Lnko3XUsP-bU3rPng6SpTLQ', oldPrice: 1350000, price: 1150000, unit: '/ngày', discount: 15 },
      { id: 'sd-cx5', name: 'XE CX5 2021', cat: '5-cho', catLabel: 'Thuê xe 5 chỗ tự lái', gear: 'Số tự động (AT)', seats: '5 chỗ', year: '2021', imgId: '1cK8uMNucSxTTQaeBliWThdlksb9C5o05', oldPrice: 1200000, price: 1050000, unit: '/ngày', discount: 12 },
      { id: 'sd-cx3', name: 'XE MAZDA CX-3 2023', cat: '5-cho', catLabel: 'Thuê xe 5 chỗ tự lái', gear: 'Số tự động (AT)', seats: '5 chỗ', year: '2023', imgId: '1-qLnSSZ4Obif_Cjs41p-En9J8fk1DbuQ', oldPrice: 1050000, price: 900000, unit: '/ngày', discount: 14 },
      { id: 'sd-sonet', name: 'XE KIA SONET 2023', cat: '5-cho', catLabel: 'Thuê xe 5 chỗ tự lái', gear: 'Số tự động (AT)', seats: '5 chỗ', year: '2023', imgId: '13ZyiJM83qbzBT9mOwodmVC_AAUNxHgca', oldPrice: 950000, price: 820000, unit: '/ngày', discount: 14 },

      // Thuê xe 7 chỗ tự lái
      { id: 'sd-sedona', name: 'XE SEDONA 2019', cat: '7-cho', catLabel: 'Thuê xe 7 chỗ tự lái', gear: 'Số tự động (AT)', seats: '7 chỗ', year: '2019', imgId: '1tnAypPlTJxDZwj0P5VNeWtZkyU6Xu9eO', oldPrice: 1400000, price: 1200000, unit: '/ngày', discount: 14 },
      { id: 'sd-xpander', name: 'XE XPANDER 2022 AT', cat: '7-cho', catLabel: 'Thuê xe 7 chỗ tự lái', gear: 'Số tự động / Số sàn', seats: '7 chỗ', year: '2022', imgId: '1PmmOfVbNBjzkqbVy5qDIDJy_EHn7Ow2B', oldPrice: 1000000, price: 850000, unit: '/ngày', discount: 15 },
      { id: 'sd-carnival', name: 'XE CARNIVAL 2022', cat: '7-cho', catLabel: 'Thuê xe 7 chỗ tự lái', gear: 'Số tự động (AT)', seats: '7 chỗ', year: '2022', imgId: '1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T', oldPrice: 2100000, price: 1800000, unit: '/ngày', discount: 14 },
      { id: 'sd-sorento', name: 'XE KIA SORENTO 2021', cat: '7-cho', catLabel: 'Thuê xe 7 chỗ tự lái', gear: 'Số tự động (AT)', seats: '7 chỗ', year: '2021', imgId: '1YeQwsXKH9qRmVim-4My7KwMqOKH_dCk1', oldPrice: 1350000, price: 1150000, unit: '/ngày', discount: 15 },

      // Thuê xe điện VinFast
      { id: 'sd-vf5', name: 'Vinfast VF5', cat: 'xe-dien', catLabel: 'Thuê xe điện VinFast', gear: 'Xe điện tự động', seats: '5 chỗ', year: '2024', imgId: '1QIbzrSaK5R9g0pjxLS4ODh466ilpAyYX', oldPrice: 850000, price: 750000, unit: '/ngày', discount: 12 },
      { id: 'sd-vf6', name: 'Vinfast VF6', cat: 'xe-dien', catLabel: 'Thuê xe điện VinFast', gear: 'Xe điện tự động', seats: '5 chỗ', year: '2024', imgId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU', oldPrice: 1200000, price: 1050000, unit: '/ngày', discount: 13 },
      { id: 'sd-vf7', name: 'Vinfast VF7', cat: 'xe-dien', catLabel: 'Thuê xe điện VinFast', gear: 'Xe điện tự động', seats: '5 chỗ', year: '2024', imgId: '1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM', oldPrice: 1650000, price: 1450000, unit: '/ngày', discount: 12 },
      { id: 'sd-mt-at', name: 'Thuê xe số sàn / Số tự động', cat: 'hop-so', catLabel: 'Số sàn & Số tự động', gear: 'Số sàn (MT) / Số tự động (AT)', seats: '4 - 7 chỗ', year: '2020 - 2024', imgId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0', oldPrice: 700000, price: 600000, unit: '/ngày', discount: 14 }
    ];

    const chauffeurCars = [
      { id: 'ct-4cho', name: 'Thuê xe 4 chỗ có tài', catLabel: 'Thuê xe có tài xế', gear: 'Kèm tài xế', seats: '4 chỗ', year: 'Đời mới', imgId: '1ScfkGZEfvkofHgw2faCRbAkRYPW4mIGq', oldPrice: 1100000, price: 950000, unit: '/ngày', discount: 14 },
      { id: 'ct-7cho', name: 'Thuê xe 7 chỗ có tài', catLabel: 'Thuê xe có tài xế', gear: 'Kèm tài xế', seats: '7 chỗ', year: 'Đời mới', imgId: '1xL1CMakh8_ojGMe1ALRkZAlotSNTEkD8', oldPrice: 1300000, price: 1100000, unit: '/ngày', discount: 15 },
      { id: 'ct-16cho', name: 'Thuê xe 16 chỗ', catLabel: 'Thuê xe có tài xế', gear: 'Kèm tài xế', seats: '16 chỗ', year: 'Ford Transit / Solati', imgId: '1_m6E9-mPBG0fC9p8GBYhEqcUB7X1m5KP', oldPrice: 1650000, price: 1450000, unit: '/ngày', discount: 12 },
      { id: 'ct-29cho', name: 'Thuê xe 29 chỗ', catLabel: 'Thuê xe có tài xế', gear: 'Kèm tài xế', seats: '29 chỗ', year: 'Thaco / Samco', imgId: '1oSGMsYNQDx6es_sGUcQV41gmAyRBNp8A', oldPrice: 2500000, price: 2200000, unit: '/ngày', discount: 12 },
      { id: 'ct-limo', name: 'Thuê xe Limousine cao cấp', catLabel: 'Thuê xe có tài xế', gear: 'Kèm tài xế', seats: '9 - 11 chỗ', year: 'DCar Limousine', imgId: '1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG', oldPrice: 2800000, price: 2400000, unit: '/ngày', discount: 14 }
    ];

    const routeServices = [
      { id: 'dv-sanbay', name: 'Đưa đón sân bay Đà Nẵng', catLabel: 'Dịch vụ & Tuyến điểm', gear: 'Đón trả tận nơi', seats: '4 - 29 chỗ', year: 'Phục vụ 24/7', imgId: '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs', oldPrice: 300000, price: 250000, unit: '/lượt', discount: 17 },
      { id: 'dv-hoian', name: 'Thuê xe đi Hội An – Cù Lao Chàm', catLabel: 'Dịch vụ & Tuyến điểm', gear: 'Trọn gói 2 chiều', seats: '4 - 29 chỗ', year: 'Khứ hồi trong ngày', imgId: '1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo', oldPrice: 750000, price: 650000, unit: '/chuyến', discount: 13 },
      { id: 'dv-bana', name: 'Thuê xe đi Bà Nà Hills – Núi Thần Tài', catLabel: 'Dịch vụ & Tuyến điểm', gear: 'Trọn gói 2 chiều', seats: '4 - 29 chỗ', year: 'Chờ khách miễn phí', imgId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5', oldPrice: 850000, price: 700000, unit: '/chuyến', discount: 18 },
      { id: 'dv-hue', name: 'Thuê xe đi Huế – Lăng Cô', catLabel: 'Dịch vụ & Tuyến điểm', gear: 'Tham quan 1 ngày', seats: '4 - 29 chỗ', year: 'Đèo Hải Vân / Hầm', imgId: '1YCHMVQdFaqDyAZJUWhqXfW_c5vl-7Umy', oldPrice: 1700000, price: 1450000, unit: '/chuyến', discount: 15 },
      { id: 'dv-cuoi', name: 'Thuê xe cưới hỏi / Sự kiện', catLabel: 'Dịch vụ & Tuyến điểm', gear: 'Xe hoa & Xe họ', seats: '4 - 29 chỗ', year: 'Hỗ trợ trang trí', imgId: '1A-Gm6OCi-GjeytqOd3iiNXnswv2sbJkb', oldPrice: 1500000, price: 1250000, unit: '/gói', discount: 17 },
      { id: 'dv-thang', name: 'Thuê xe theo tháng', catLabel: 'Dịch vụ & Tuyến điểm', gear: 'Hợp đồng doanh nghiệp', seats: '4 - 29 chỗ', year: 'Xuất hóa đơn VAT', imgId: '1y0rm3UBjqL_tj0WI89aBOHoZBh_wd9Xy', oldPrice: 16500000, price: 14500000, unit: '/tháng', discount: 12 }
    ];

    /* Dữ liệu Bài viết Tin tức ngoài trang chủ */
    const newsArticles = [
      {
        id: 'art-1',
        title: 'Kinh nghiệm thuê xe tự lái Đà Nẵng từ sân bay nhanh gọn, không phát sinh',
        date: '10/12/2026',
        imgId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
        excerpt: 'Hướng dẫn chuẩn bị giấy tờ CCCD, bằng lái B1/B2 và cách kiểm tra xe kỹ lưỡng khi nhận xe tại Đà Nẵng.',
        content: 'Khi du lịch Đà Nẵng, thuê xe tự lái giúp gia đình chủ động lịch trình tham quan Hội An, Bà Nà Hills và Bán đảo Sơn Trà. Tại Dịch vụ xe du lịch Phan Sỹ (183 Nguyễn Tri Phương, Thanh Khê), bạn chỉ cần CCCD gắn chip, bằng lái xe hợp lệ và nhận xe trực tiếp tại sảnh sân bay trong 5 phút.'
      },
      {
        id: 'art-2',
        title: 'Lịch trình du lịch Đà Nẵng – Hội An – Cù Lao Chàm 1 ngày tiện lợi nhất',
        date: '05/12/2026',
        imgId: '1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo',
        excerpt: 'Gợi ý khung giờ khởi hành, điểm ăn trưa hải sản ngon và cách chọn xe 4 - 7 - 16 chỗ tiết kiệm chi phí.',
        content: 'Xuất phát từ trung tâm Đà Nẵng lúc 7h30 sáng xuống cảng Cửa Đại đi cano ra đảo Cù Lao Chàm, chiều về tham quan Phố cổ Hội An và ngắm đèn lồng buổi tối. Thuê xe có tài trọn gói giúp cả đoàn nghỉ ngơi thoải mái mà không lo nắng gió hay tìm bãi đỗ xe.'
      },
      {
        id: 'art-3',
        title: 'Trải nghiệm xe điện VinFast VF5, VF6, VF7 tự lái khám phá Đà Nẵng',
        date: '28/11/2026',
        imgId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
        excerpt: 'Xe điện vận hành êm ái, tiết kiệm chi phí nhiên liệu, hệ thống trạm sạc phủ khắp Đà Nẵng và Hội An.',
        content: 'Các dòng xe điện VinFast VF5, VF6 và VF7 đang trở thành xu hướng hàng đầu của du khách đến Đà Nẵng nhờ cảm giác lái mượt mà, nhiều công nghệ an toàn và chi phí vận hành siêu tiết kiệm. Liên hệ Phan Sỹ 0931.939.326 để giữ xe đời mới.'
      },
      {
        id: 'art-4',
        title: 'Bảng giá thuê xe Đà Nẵng đi Bà Nà Hills & Huế trọn gói mới nhất',
        date: '20/11/2026',
        imgId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
        excerpt: 'Cập nhật giá thuê xe 4 chỗ, 7 chỗ, 16 chỗ và Limousine tuyến Bà Nà, Núi Thần Tài, Lăng Cô, Huế.',
        content: 'Giá thuê xe đã bao gồm xăng dầu, phí cầu đường và lương tài xế. Tài xế Phan Sỹ am hiểu tuyến đèo Hải Vân, hầm Hải Vân và các điểm check-in đẹp tại Lăng Cô – Đại Nội Huế, luôn đón trả đúng giờ và nhiệt tình hỗ trợ hành khách.'
      }
    ];

    const allProducts = [...selfDriveCars, ...chauffeurCars, ...routeServices];
    let cart = [];

    /* ==================== RENDER CARD SẢN PHẨM CHUẨN FLATSOME ==================== */
    /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, hiển thị trọn vẹn không bị cắt/tràn, % giảm giá ở góc trái trên */
    function createProductCardHTML(item) {
      return `
        <article id="card-${item.id}" class="fs-product-card group">
          <div class="relative aspect-[4/3] w-full overflow-hidden bg-gray-100 cursor-pointer" onclick="openProductModal('${item.id}')">
            <span class="fs-sale-badge">-${item.discount}%</span>
            <img
              src="${getDriveImg(item.imgId, 700)}"
              onerror="handleImgError(this, '${item.imgId}', '${item.name}')"
              alt="${item.name}"
              loading="lazy"
              class="w-full h-full object-cover object-center transition-transform duration-500 group-hover:scale-105"
            />
          </div>
          <div class="p-2.5 sm:p-3 flex-1 flex flex-col justify-between gap-2">
            <div>
              <p class="text-[10px] text-gray-400 uppercase tracking-wide truncate mb-0.5">${item.catLabel}</p>
              <h3
                onclick="openProductModal('${item.id}')"
                class="text-[12px] sm:text-[13px] font-semibold text-gray-800 hover:text-brand leading-snug cursor-pointer break-words whitespace-normal"
              >
                ${item.name}
              </h3>
            </div>

            <div class="space-y-2 pt-1 border-t border-gray-100">
              <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5 leading-tight">
                <span class="text-[10.5px] sm:text-[11.5px] text-gray-400 line-through">${formatVND(item.oldPrice)}</span>
                <span class="text-[12.5px] sm:text-[14px] font-bold text-fsprice">${formatVND(item.price)}<span class="text-[10px] font-normal text-gray-500">${item.unit}</span></span>
              </div>
              <div class="flex items-center gap-1.5">
                <button
                  type="button"
                  onclick="addToCart('${item.id}')"
                  class="flex-1 py-1.5 px-2 rounded bg-brand hover:bg-brand-dark text-white text-[11px] sm:text-xs font-semibold transition text-center whitespace-nowrap"
                >
                  Đặt xe
                </button>
                <button
                  type="button"
                  onclick="openProductModal('${item.id}')"
                  aria-label="Xem chi tiết ${item.name}"
                  class="py-1.5 px-2 sm:px-2.5 rounded border border-gray-200 hover:border-brand text-gray-600 hover:text-brand text-[11px] sm:text-xs transition"
                >
                  <i class="fa-regular fa-eye"></i>
                </button>
              </div>
            </div>
          </div>
        </article>
      `;
    }

    function renderSelfDrive(filter = 'all') {
      const container = document.getElementById('grid-self-drive');
      let list = selfDriveCars;
      if (filter !== 'all') {
        if (filter === 'hop-so') {
          list = selfDriveCars.filter(c => c.cat === 'hop-so' || c.gear.includes('AT') || c.gear.includes('Số sàn'));
        } else {
          list = selfDriveCars.filter(c => c.cat === filter);
        }
      }
      container.innerHTML = list.map(createProductCardHTML).join('');
    }

    function filterSelfDrive(filter) {
      renderSelfDrive(filter);
      document.querySelectorAll('.sd-tab').forEach(btn => {
        if (btn.dataset.filter === filter) {
          btn.classList.remove('bg-gray-100', 'text-gray-700');
          btn.classList.add('bg-brand', 'text-white');
        } else {
          btn.classList.remove('bg-brand', 'text-white');
          btn.classList.add('bg-gray-100', 'text-gray-700');
        }
      });
    }

    function renderChauffeur() {
      document.getElementById('grid-chauffeur').innerHTML = chauffeurCars.map(createProductCardHTML).join('');
    }

    function renderServices() {
      document.getElementById('grid-services').innerHTML = routeServices.map(createProductCardHTML).join('');
    }

    function renderArticles() {
      const container = document.getElementById('grid-articles');
      container.innerHTML = newsArticles.map(art => `
        <article onclick="openArticleModal('${art.id}')" class="fs-product-card group cursor-pointer">
          <div class="aspect-[16/10] w-full overflow-hidden bg-gray-100">
            <img
              src="${getDriveImg(art.imgId, 700)}"
              onerror="handleImgError(this, '${art.imgId}', 'Tin tuc Phan Sy')"
              alt="${art.title}"
              loading="lazy"
              class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105"
            />
          </div>
          <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between gap-2">
            <div>
              <p class="text-[10px] text-gray-400 mb-1"><i class="fa-regular fa-calendar mr-1"></i>${art.date}</p>
              <h3 class="text-[12px] sm:text-[13.5px] font-bold text-gray-800 group-hover:text-brand leading-snug mb-1.5 break-words">
                ${art.title}
              </h3>
              <p class="text-[11px] sm:text-xs text-gray-600 leading-relaxed line-clamp-2">
                ${art.excerpt}
              </p>
            </div>
            <span class="text-[11px] font-semibold text-brand inline-flex items-center gap-1 pt-1">
              Xem chi tiết <i class="fa-solid fa-arrow-right text-[10px]"></i>
            </span>
          </div>
        </article>
      `).join('');
    }

    /* ==================== SLIDER 2 BANNER TỰ TRƯỢT 3 GIÂY ==================== */
    let currentSlide = 0;
    const totalSlides = 2;
    let slideTimer = null;

    function updateSlideUI() {
      const slides = document.querySelectorAll('#hero-slider .hero-slide');
      const dots = document.querySelectorAll('#hero-slider .banner-dot');
      slides.forEach((slide, idx) => {
        slide.classList.toggle('active', idx === currentSlide);
      });
      dots.forEach((dot, idx) => {
        if (idx === currentSlide) {
          dot.classList.add('bg-accent', 'w-5', 'sm:w-6');
          dot.classList.remove('bg-white/60', 'w-2', 'sm:w-2.5');
        } else {
          dot.classList.remove('bg-accent', 'w-5', 'sm:w-6');
          dot.classList.add('bg-white/60', 'w-2', 'sm:w-2.5');
        }
      });
    }

    function changeSlide(step) {
      currentSlide = (currentSlide + step + totalSlides) % totalSlides;
      updateSlideUI();
      resetSlideTimer();
    }

    function goToSlide(index) {
      currentSlide = index;
      updateSlideUI();
      resetSlideTimer();
    }

    function resetSlideTimer() {
      if (slideTimer) clearInterval(slideTimer);
      slideTimer = setInterval(() => {
        currentSlide = (currentSlide + 1) % totalSlides;
        updateSlideUI();
      }, 3000); // Tự trượt đúng 3 giây
    }

    /* ==================== TÌM KIẾM NHANH TRÊN HEADER ==================== */
    const searchInput = document.getElementById('header-search-input');
    const searchBox = document.getElementById('search-suggestions');

    searchInput.addEventListener('input', function () {
      const q = this.value.trim().toLowerCase();
      if (!q) {
        searchBox.classList.add('hidden');
        searchBox.innerHTML = '';
        return;
      }
      const matches = allProducts.filter(p =>
        p.name.toLowerCase().includes(q) || p.catLabel.toLowerCase().includes(q)
      ).slice(0, 8);

      if (matches.length === 0) {
        searchBox.innerHTML = '<div class="p-3 text-xs text-gray-500">Không tìm thấy dòng xe phù hợp. Gọi 0931.939.326 để được tư vấn nhanh!</div>';
      } else {
        searchBox.innerHTML = matches.map(item => `
          <div onclick="selectSearchItem('${item.id}')" class="flex items-center gap-2.5 p-2.5 hover:bg-brand-soft cursor-pointer border-b border-gray-100 last:border-b-0">
            <img src="${getDriveImg(item.imgId, 200)}" onerror="handleImgError(this, '${item.imgId}', 'Xe')" alt="${item.name}" class="w-12 h-9 object-cover rounded shrink-0" />
            <div class="min-w-0 flex-1">
              <p class="text-xs font-semibold text-gray-800 truncate">${item.name}</p>
              <p class="text-[11px] font-bold text-fsprice">${formatVND(item.price)}${item.unit}</p>
            </div>
          </div>
        `).join('');
      }
      searchBox.classList.remove('hidden');
    });

    document.addEventListener('click', (e) => {
      if (!e.target.closest('#header-search-form') && !e.target.closest('#search-suggestions')) {
        searchBox.classList.add('hidden');
      }
    });

    function selectSearchItem(id) {
      searchBox.classList.add('hidden');
      searchInput.value = '';
      openProductModal(id);
    }

    function handleSearchSubmit(e) {
      e.preventDefault();
      const q = searchInput.value.trim().toLowerCase();
      if (!q) return;
      const found = allProducts.find(p => p.name.toLowerCase().includes(q) || p.catLabel.toLowerCase().includes(q));
      if (found) {
        selectSearchItem(found.id);
      } else {
        showToast('Không tìm thấy xe "' + searchInput.value.trim() + '". Vui lòng gọi 0931.939.326 để kiểm tra xe sẵn.');
      }
    }

    function highlightProduct(id) {
      setTimeout(() => {
        const el = document.getElementById('card-' + id);
        if (el) {
          el.scrollIntoView({ behavior: 'smooth', block: 'center' });
          el.classList.add('ring-2', 'ring-accent');
          setTimeout(() => el.classList.remove('ring-2', 'ring-accent'), 1800);
        }
      }, 150);
    }

    /* ==================== GIỎ ĐẶT XE (CART) ==================== */
    function addToCart(id) {
      const product = allProducts.find(p => p.id === id);
      if (!product) return;
      const existing = cart.find(c => c.id === id);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...product, qty: 1 });
      }
      updateCartUI();
      showToast(`Đã thêm "${product.name}" vào giỏ đặt xe!`);
    }

    function updateQty(id, delta) {
      const idx = cart.findIndex(c => c.id === id);
      if (idx === -1) return;
      cart[idx].qty += delta;
      if (cart[idx].qty <= 0) cart.splice(idx, 1);
      updateCartUI();
    }

    function clearCart() {
      cart = [];
      updateCartUI();
      showToast('Đã làm trống giỏ đặt xe.');
    }

    function updateCartUI() {
      const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
      const totalMoney = cart.reduce((sum, item) => sum + item.price * item.qty, 0);
      document.getElementById('cart-count-badge').textContent = totalQty;
      document.getElementById('cart-total-price').textContent = formatVND(totalMoney);

      const container = document.getElementById('cart-items-container');
      if (cart.length === 0) {
        container.innerHTML = `
          <div class="text-center py-10 text-gray-400 space-y-2">
            <i class="fa-solid fa-car text-3xl opacity-40"></i>
            <p class="text-xs">Chưa có xe hoặc dịch vụ nào trong giỏ.</p>
          </div>
        `;
        return;
      }

      container.innerHTML = cart.map(item => `
        <div class="flex items-center gap-3 p-2.5 rounded-md border border-gray-200 bg-white">
          <img src="${getDriveImg(item.imgId, 240)}" onerror="handleImgError(this, '${item.imgId}', 'Xe')" alt="${item.name}" class="w-16 h-12 object-cover rounded shrink-0" />
          <div class="flex-1 min-w-0">
            <p class="text-xs font-semibold text-gray-800 leading-snug break-words">${item.name}</p>
            <p class="text-xs font-bold text-fsprice mt-0.5">${formatVND(item.price)}${item.unit}</p>
            <div class="flex items-center gap-2 mt-1.5">
              <button type="button" onclick="updateQty('${item.id}', -1)" class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">-</button>
              <span class="text-xs font-semibold">${item.qty}</span>
              <button type="button" onclick="updateQty('${item.id}', 1)" class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">+</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    function toggleCartDrawer(open) {
      const drawer = document.getElementById('cart-drawer');
      const overlay = document.getElementById('cart-overlay');
      if (open) {
        overlay.classList.remove('hidden');
        drawer.classList.remove('translate-x-full');
      } else {
        overlay.classList.add('hidden');
        drawer.classList.add('translate-x-full');
      }
    }

    function checkoutFromCart() {
      if (cart.length === 0) {
        showToast('Vui lòng chọn ít nhất 1 xe hoặc dịch vụ trước khi gửi yêu cầu.');
        return;
      }
      const names = cart.map(i => `${i.name} (x${i.qty})`).join(', ');
      document.getElementById('q-note').value = 'Đặt xe từ giỏ: ' + names;
      toggleCartDrawer(false);
      document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
      showToast('Đã chuyển danh sách xe vào Form báo giá. Vui lòng điền SĐT để xác nhận!');
    }

    /* ==================== MODAL CHI TIẾT XE & BÀI VIẾT ==================== */
    function openProductModal(id) {
      const item = allProducts.find(p => p.id === id);
      if (!item) return;
      const body = document.getElementById('detail-modal-body');
      body.innerHTML = `
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 items-start">
          <div class="relative rounded-md overflow-hidden border border-gray-200 bg-gray-100 aspect-[4/3]">
            <span class="fs-sale-badge">-${item.discount}%</span>
            <img src="${getDriveImg(item.imgId, 900)}" onerror="handleImgError(this, '${item.imgId}', '${item.name}')" alt="${item.name}" class="w-full h-full object-cover" />
          </div>
          <div class="space-y-3">
            <p class="text-[11px] uppercase tracking-wider text-gray-400 font-semibold">${item.catLabel}</p>
            <h3 class="text-base sm:text-lg font-bold text-brand leading-snug">${item.name}</h3>
            <div class="flex items-baseline gap-2">
              <span class="text-xs text-gray-400 line-through">${formatVND(item.oldPrice)}</span>
              <span class="text-lg font-extrabold text-fsprice">${formatVND(item.price)}<span class="text-xs font-normal text-gray-500">${item.unit}</span></span>
            </div>
            <ul class="text-xs text-gray-700 space-y-1.5 border-y border-gray-100 py-3">
              <li><i class="fa-solid fa-car-side text-brand w-4"></i> <strong>Số chỗ:</strong> ${item.seats}</li>
              <li><i class="fa-solid fa-gears text-brand w-4"></i> <strong>Hình thức:</strong> ${item.gear}</li>
              <li><i class="fa-regular fa-calendar-check text-brand w-4"></i> <strong>Thông tin:</strong> ${item.year}</li>
              <li><i class="fa-solid fa-location-dot text-brand w-4"></i> <strong>Giao nhận:</strong> Sân bay &amp; 183 Nguyễn Tri Phương, Đà Nẵng</li>
            </ul>
            <div class="grid grid-cols-2 gap-2 pt-1">
              <button type="button" onclick="addToCart('${item.id}'); closeDetailModal();" class="py-2.5 px-3 rounded-md bg-brand hover:bg-brand-dark text-white text-xs font-bold transition">
                <i class="fa-solid fa-cart-plus mr-1"></i>Thêm vào giỏ
              </button>
              <a href="tel:0931939326" class="py-2.5 px-3 rounded-md bg-accent hover:bg-accent-hover text-white text-xs font-bold text-center transition">
                <i class="fa-solid fa-phone mr-1"></i>0931.939.326
              </a>
            </div>
          </div>
        </div>
      `;
      const modal = document.getElementById('detail-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function openArticleModal(id) {
      const art = newsArticles.find(a => a.id === id);
      if (!art) return;
      const body = document.getElementById('detail-modal-body');
      body.innerHTML = `
        <div class="space-y-3">
          <p class="text-xs text-gray-400"><i class="fa-regular fa-calendar mr-1"></i>${art.date} &bull; Dịch vụ xe du lịch Phan Sỹ</p>
          <h3 class="text-base sm:text-xl font-bold text-brand leading-snug">${art.title}</h3>
          <img src="${getDriveImg(art.imgId, 900)}" onerror="handleImgError(this, '${art.imgId}', 'Tin tuc')" alt="${art.title}" class="w-full max-h-72 object-cover rounded-md" />
          <p class="text-xs sm:text-sm text-gray-700 leading-relaxed">${art.excerpt}</p>
          <p class="text-xs sm:text-sm text-gray-700 leading-relaxed">${art.content}</p>
          <div class="pt-3 border-t border-gray-100 flex flex-wrap items-center justify-between gap-2">
            <span class="text-xs text-gray-500">Địa chỉ: 183 Nguyễn Tri Phương, Thanh Khê, Đà Nẵng</span>
            <a href="#form-bao-gia" onclick="closeDetailModal()" class="px-4 py-2 rounded bg-brand text-white text-xs font-bold">Đặt xe ngay</a>
          </div>
        </div>
      `;
      const modal = document.getElementById('detail-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeDetailModal() {
      const modal = document.getElementById('detail-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    /* ==================== XỬ LÝ FORM YÊU CẦU BÁO GIÁ ==================== */
    function handleQuoteSubmit(e) {
      e.preventDefault();
      const name = document.getElementById('q-name').value.trim();
      const phone = document.getElementById('q-phone').value.trim();
      const service = document.getElementById('q-service').value;
      showToast(`Cảm ơn ${name}! Yêu cầu "${service}" (SĐT: ${phone}) đã được gửi tới Phan Sỹ. Chúng tôi sẽ gọi lại ngay!`);
      e.target.reset();
    }

    /* ==================== MENU ĐIỆN THOẠI ==================== */
    document.getElementById('mobile-menu-btn').addEventListener('click', () => {
      document.getElementById('mobile-drawer-overlay').classList.remove('hidden');
      document.getElementById('mobile-drawer').classList.remove('-translate-x-full');
    });

    function closeMobileDrawer() {
      document.getElementById('mobile-drawer-overlay').classList.add('hidden');
      document.getElementById('mobile-drawer').classList.add('-translate-x-full');
    }

    function toggleSubmenu(id, btn) {
      const sub = document.getElementById(id);
      const icon = btn.querySelector('i');
      sub.classList.toggle('hidden');
      icon.classList.toggle('rotate-180');
    }

    /* ==================== THÔNG BÁO TOAST ==================== */
    let toastTimer = null;
    function showToast(msg) {
      const box = document.getElementById('toast-box');
      document.getElementById('toast-message').textContent = msg;
      box.classList.remove('hidden');
      if (toastTimer) clearTimeout(toastTimer);
      toastTimer = setTimeout(() => box.classList.add('hidden'), 3600);
    }

    /* ==================== KHỞI TẠO TRANG ==================== */
    window.onload = function () {
      renderSelfDrive('all');
      renderChauffeur();
      renderServices();
      renderArticles();
      updateCartUI();
      resetSlideTimer();
    };
  </script>
</body>
</html>
