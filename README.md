<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>ĐÀ NẴNG Moving - Dịch Vụ Chuyển Nhà, Chuyển Trọ, Thuê Xe Tải Đà Nẵng | danangmoving.com</title>
  <meta name="description" content="ĐÀ NẴNG Moving (danangmoving.com) chuyên thuê xe tải chở đồ, chuyển trọ trọn gói A-Z, chuyển phòng trọ sinh viên giá rẻ, chuyển nhà chung cư, chuyển văn phòng nhỏ, bốc xếp tháo lắp nội thất tại Đà Nẵng. Hotline: 0707.751.751." />

  <!-- Meta Thumbnail Open Graph & Twitter khi chia sẻ link trang web (sử dụng Logo trang web) -->
  <meta property="og:type" content="website" />
  <meta property="og:url" content="https://danangmoving.com/" />
  <meta property="og:title" content="ĐÀ NẴNG Moving - Chuyển Nhà, Chuyển Trọ, Thuê Xe Tải Uy Tín Đà Nẵng" />
  <meta property="og:description" content="Dịch vụ chuyển trọ trọn gói, chuyển nhà, thuê xe tải 500kg - 2 tấn giá rẻ tại Đà Nẵng. Địa chỉ: 112 Trần Cao Vân, Thanh Khê, Đà Nẵng. Hotline: 0707.751.751." />
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/18pYw43-J-r91fJPghBI34L2_EUq96YSQ=w1200" />
  <meta property="og:image:alt" content="Logo ĐÀ NẴNG Moving" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="ĐÀ NẴNG Moving - danangmoving.com" />
  <meta name="twitter:description" content="Chuyển trọ trọn gói, thuê xe tải chở đồ, chuyển nhà & văn phòng tại Đà Nẵng. Hotline: 0707.751.751." />
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/18pYw43-J-r91fJPghBI34L2_EUq96YSQ=w1200" />
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/18pYw43-J-r91fJPghBI34L2_EUq96YSQ=w200" />

  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Font Awesome 6 Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            brand: {
              primary: '#0B3C5D',      /* Xanh navy đậm hài hòa màu logo vận tải */
              dark: '#07263D',         /* Xanh nền đậm cho banner & footer */
              mid: '#125582',          /* Xanh trung tính hover */
              accent: '#F59E0B',       /* Vàng cam nổi bật đồng phục & nhận diện moving */
              accentDark: '#D97706',   /* Vàng cam đậm khi hover */
              light: '#F4F7FA',        /* Nền xám xanh dịu chuẩn Flatsome */
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Reset chuẩn đảm bảo không tràn viền, không lệch sang phải trên mọi thiết bị */
    *, *::before, *::after {
      box-sizing: border-box;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      color: #1E293B;
      background-color: #FFFFFF;
      scroll-behavior: smooth;
      -webkit-font-smoothing: antialiased;
    }

    /* Chiều ngang giao diện trên máy tính bằng 98% kích thước màn hình, trên điện thoại gọn gàng không tràn viền */
    .site-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 12px;
      padding-right: 12px;
    }

    @media (min-width: 768px) {
      .site-container {
        width: 98%;
        max-width: 98%;
        padding-left: 14px;
        padding-right: 14px;
      }
    }

    /* Banner tự trượt: Tỷ lệ chuẩn 300x250 trên điện thoại và 1920x1000 trên máy tính */
    .hero-banner-viewport {
      position: relative;
      width: 100%;
      overflow: hidden;
      background-color: #07263D;
      aspect-ratio: 300 / 250;
      min-height: 250px;
    }

    @media (min-width: 768px) {
      .hero-banner-viewport {
        aspect-ratio: 1920 / 1000;
        min-height: 360px;
        max-height: 760px;
      }
    }

    .hero-banner-track {
      display: flex;
      width: 100%;
      height: 100%;
      transition: transform 0.65s cubic-bezier(0.4, 0, 0.2, 1);
      will-change: transform;
    }

    .hero-banner-slide {
      flex: 0 0 100%;
      width: 100%;
      height: 100%;
      position: relative;
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    /* Lớp nền tối đậm trong banner giúp chữ nổi bật và đọc rõ tuyệt đối */
    .hero-dark-overlay {
      position: absolute;
      inset: 0;
      background: linear-gradient(105deg, rgba(5, 22, 38, 0.92) 0%, rgba(11, 60, 93, 0.85) 55%, rgba(5, 22, 38, 0.82) 100%);
      z-index: 1;
    }

    /* Phong cách chuẩn Flatsome Product Card & Sale Badge ở góc trái trên */
    .flatsome-card {
      background: #FFFFFF;
      border: 1px solid #E5E7EB;
      border-radius: 6px;
      overflow: hidden;
      transition: transform 0.22s ease, box-shadow 0.22s ease, border-color 0.22s ease;
      display: flex;
      flex-direction: column;
      height: 100%;
    }

    .flatsome-card:hover {
      transform: translateY(-2px);
      box-shadow: 0 10px 24px rgba(11, 60, 93, 0.09);
      border-color: #CBD5E1;
    }

    .flatsome-sale-badge {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 10;
      width: 40px;
      height: 40px;
      border-radius: 9999px;
      background-color: #E11D48;
      color: #FFFFFF;
      font-size: 11px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 3px 8px rgba(225, 29, 72, 0.35);
      line-height: 1;
    }

    @media (min-width: 768px) {
      .flatsome-sale-badge {
        width: 44px;
        height: 44px;
        font-size: 12px;
      }
    }

    /* Đường gạch tiêu đề Section chuẩn Flatsome */
    .flatsome-section-title {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 14px;
      margin-bottom: 18px;
    }

    .flatsome-section-title::before,
    .flatsome-section-title::after {
      content: "";
      flex: 1;
      height: 1px;
      background-color: #E2E8F0;
    }

    /* Menu danh mục desktop không bị xuống dòng tên danh mục */
    .desktop-nav-link {
      white-space: nowrap;
      word-break: keep-all;
    }

    /* Dropdown menu chuẩn Flatsome */
    .nav-dropdown-wrapper {
      position: relative;
    }

    .nav-dropdown-menu {
      position: absolute;
      top: 100%;
      left: 0;
      min-width: 265px;
      background: #FFFFFF;
      border: 1px solid #E2E8F0;
      border-top: 2px solid #F59E0B;
      border-radius: 0 0 8px 8px;
      box-shadow: 0 14px 30px rgba(7, 38, 61, 0.14);
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: all 0.18s ease;
      z-index: 60;
    }

    .nav-dropdown-wrapper:hover .nav-dropdown-menu,
    .nav-dropdown-wrapper:focus-within .nav-dropdown-menu {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    /* Hiệu ứng rung nhẹ cho nút Hotline nổi */
    @keyframes softPulse {
      0%, 100% { box-shadow: 0 0 0 0 rgba(220, 38, 38, 0.45); }
      50% { box-shadow: 0 0 0 10px rgba(220, 38, 38, 0); }
    }

    .hotline-pulse {
      animation: softPulse 2s infinite;
    }

    /* Ẩn thanh cuộn thừa cho thanh danh mục trên mobile */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>

<body class="bg-white text-slate-800 antialiased pb-16 md:pb-0">

  <!-- ==================== HEADER FLATSOME (2 HÀNG: HÀNG TRÊN LOGO + TÌM KIẾM + GIỎ HÀNG; HÀNG DƯỚI DANH MỤC) ==================== -->
  <header class="sticky top-0 z-40 bg-white shadow-sm border-b border-slate-200 w-full">
    <!-- Hàng 1: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng (Không để nút gọi ngay tránh tràn viền) -->
    <div class="site-container py-2 sm:py-2.5">
      <div class="flex items-center justify-between gap-2 sm:gap-4">
        <!-- Nút mở menu trên điện thoại -->
        <button
          id="mobileMenuBtn"
          type="button"
          aria-label="Mở danh mục"
          class="lg:hidden flex items-center justify-center w-9 h-9 rounded-md border border-slate-200 text-brand-primary hover:bg-slate-50 flex-shrink-0"
        >
          <i class="fa-solid fa-bars text-base"></i>
        </button>

        <!-- Logo ĐÀ NẴNG Moving chỉnh gọn nhỏ lại -->
        <a href="#trang-chu" class="flex items-center gap-2 flex-shrink-0 min-w-0">
          <img
            src="https://lh3.googleusercontent.com/d/18pYw43-J-r91fJPghBI34L2_EUq96YSQ=w400"
            alt="Logo ĐÀ NẴNG Moving"
            data-drive-id="18pYw43-J-r91fJPghBI34L2_EUq96YSQ"
            data-fallback-label="DA+NANG+MOVING"
            onerror="handleDriveImageError(this)"
            class="h-8 sm:h-10 w-auto max-w-[115px] sm:max-w-[140px] object-contain rounded"
          />
          <div class="hidden sm:flex flex-col leading-tight">
            <span class="text-sm font-extrabold tracking-tight text-brand-primary">ĐÀ NẴNG MOVING</span>
            <span class="text-[10.5px] font-medium text-slate-500">danangmoving.com</span>
          </div>
        </a>

        <!-- Thanh tìm kiếm dịch vụ ở hàng trên -->
        <div class="relative flex-1 max-w-xl mx-1 sm:mx-4">
          <form id="headerSearchForm" class="flex items-center w-full" onsubmit="handleSearchSubmit(event)">
            <input
              id="headerSearchInput"
              type="text"
              placeholder="Tìm dịch vụ chuyển trọ, xe tải..."
              autocomplete="off"
              class="w-full h-9 sm:h-10 pl-3 pr-9 text-xs sm:text-sm bg-slate-50 border border-slate-300 rounded-md focus:outline-none focus:border-brand-primary focus:bg-white transition-colors"
            />
            <button
              type="submit"
              aria-label="Tìm kiếm"
              class="absolute right-0 top-0 h-9 sm:h-10 w-9 sm:w-10 flex items-center justify-center text-white bg-brand-primary hover:bg-brand-mid rounded-r-md transition-colors"
            >
              <i class="fa-solid fa-magnifying-glass text-xs sm:text-sm"></i>
            </button>
          </form>
          <!-- Kết quả tìm kiếm nhanh -->
          <div
            id="searchSuggestions"
            class="hidden absolute left-0 right-0 top-full mt-1 bg-white border border-slate-200 rounded-md shadow-xl z-50 max-h-72 overflow-y-auto"
          ></div>
        </div>

        <!-- Nút Giỏ hàng chuẩn Flatsome ở hàng trên -->
        <button
          id="openCartBtn"
          type="button"
          onclick="toggleCartDrawer(true)"
          aria-label="Giỏ dịch vụ"
          class="relative flex items-center gap-1.5 px-2.5 sm:px-3.5 h-9 sm:h-10 rounded-md border border-slate-200 hover:border-brand-primary text-brand-primary bg-white hover:bg-slate-50 transition-colors flex-shrink-0"
        >
          <span class="hidden md:inline text-xs font-semibold whitespace-nowrap">Giỏ dịch vụ</span>
          <i class="fa-solid fa-bag-shopping text-base sm:text-lg"></i>
          <span
            id="cartCountBadge"
            class="absolute -top-1.5 -right-1.5 min-w-[19px] h-[19px] px-1 rounded-full bg-brand-accent text-brand-dark text-[10px] font-extrabold flex items-center justify-center shadow"
          >0</span>
        </button>
      </div>
    </div>

    <!-- Hàng 2: Thanh Danh mục (Desktop: viết liền 1 hàng chữ nhỏ gọn, tuyệt đối không xuống dòng tên danh mục) -->
    <nav aria-label="Danh mục chính" class="hidden lg:block bg-brand-primary text-white border-t border-white/10">
      <div class="site-container">
        <ul class="flex items-center justify-center flex-wrap gap-x-1 xl:gap-x-3 py-0 m-0 list-none">
          <li>
            <a href="#trang-chu" class="desktop-nav-link inline-flex items-center px-3 py-2.5 text-[12.5px] font-semibold uppercase tracking-wide text-white hover:text-brand-accent transition-colors">
              TRANG CHỦ
            </a>
          </li>

          <!-- Dropdown DỊCH VỤ -->
          <li class="nav-dropdown-wrapper">
            <a href="#dich-vu" class="desktop-nav-link inline-flex items-center gap-1 px-3 py-2.5 text-[12.5px] font-semibold uppercase tracking-wide text-white hover:text-brand-accent transition-colors">
              DỊCH VỤ <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <ul class="nav-dropdown-menu py-1.5 m-0 list-none">
              <li><a href="#dich-vu" onclick="filterServicesByCat('xe-tai')" class="block px-4 py-2 text-[13px] text-slate-700 hover:bg-slate-50 hover:text-brand-primary font-medium whitespace-nowrap">Thuê xe tải chở đồ</a></li>
              <li><a href="#dich-vu" onclick="filterServicesByCat('chuyen-tro-az')" class="block px-4 py-2 text-[13px] text-slate-700 hover:bg-slate-50 hover:text-brand-primary font-medium whitespace-nowrap">Chuyển trọ trọn gói (A-Z)</a></li>
              <li><a href="#dich-vu" onclick="filterServicesByCat('sinh-vien')" class="block px-4 py-2 text-[13px] text-slate-700 hover:bg-slate-50 hover:text-brand-primary font-medium whitespace-nowrap">Chuyển phòng trọ sinh viên (Giá rẻ)</a></li>
              <li><a href="#dich-vu" onclick="filterServicesByCat('chuyen-nha')" class="block px-4 py-2 text-[13px] text-slate-700 hover:bg-slate-50 hover:text-brand-primary font-medium whitespace-nowrap">Chuyển nhà / Căn hộ chung cư</a></li>
              <li><a href="#dich-vu" onclick="filterServicesByCat('van-phong')" class="block px-4 py-2 text-[13px] text-slate-700 hover:bg-slate-50 hover:text-brand-primary font-medium whitespace-nowrap">Chuyển văn phòng nhỏ</a></li>
              <li><a href="#dich-vu" onclick="filterServicesByCat('boc-xep')" class="block px-4 py-2 text-[13px] text-slate-700 hover:bg-slate-50 hover:text-brand-primary font-medium whitespace-nowrap">Dịch vụ bốc xếp / Tháo lắp nội thất</a></li>
            </ul>
          </li>

          <!-- Dropdown BẢNG GIÁ -->
          <li class="nav-dropdown-wrapper">
            <a href="#bang-gia" class="desktop-nav-link inline-flex items-center gap-1 px-3 py-2.5 text-[12.5px] font-semibold uppercase tracking-wide text-white hover:text-brand-accent transition-colors">
              BẢNG GIÁ <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <ul class="nav-dropdown-menu py-1.5 m-0 list-none">
              <li><a href="#bang-gia" onclick="switchPriceTab('xe-tai')" class="block px-4 py-2 text-[13px] text-slate-700 hover:bg-slate-50 hover:text-brand-primary font-medium whitespace-nowrap">Bảng giá thuê xe theo tải trọng</a></li>
              <li><a href="#bang-gia" onclick="switchPriceTab('tron-goi')" class="block px-4 py-2 text-[13px] text-slate-700 hover:bg-slate-50 hover:text-brand-primary font-medium whitespace-nowrap">Bảng giá gói chuyển trọ trọn gói</a></li>
              <li><a href="#bang-gia" onclick="switchPriceTab('phu-phi')" class="block px-4 py-2 text-[13px] text-slate-700 hover:bg-slate-50 hover:text-brand-primary font-medium whitespace-nowrap">Phụ phí (phí chờ, đi tỉnh, lên lầu)</a></li>
            </ul>
          </li>

          <li>
            <a href="#quy-trinh" class="desktop-nav-link inline-flex items-center px-3 py-2.5 text-[12.5px] font-semibold uppercase tracking-wide text-white hover:text-brand-accent transition-colors">
              QUY TRÌNH
            </a>
          </li>
          <li>
            <a href="#tin-tuc" class="desktop-nav-link inline-flex items-center px-3 py-2.5 text-[12.5px] font-semibold uppercase tracking-wide text-white hover:text-brand-accent transition-colors">
              TIN TỨC
            </a>
          </li>
          <li>
            <a href="#lien-he" class="desktop-nav-link inline-flex items-center px-3 py-2.5 text-[12.5px] font-semibold uppercase tracking-wide text-white hover:text-brand-accent transition-colors">
              LIÊN HỆ
            </a>
          </li>
        </ul>
      </div>
    </nav>
  </header>

  <!-- ==================== MOBILE NAVIGATION DRAWER ==================== -->
  <div id="mobileDrawerBackdrop" class="fixed inset-0 bg-black/50 z-50 hidden" onclick="toggleMobileMenu(false)"></div>
  <aside
    id="mobileDrawer"
    class="fixed top-0 left-0 bottom-0 w-[82%] max-w-[310px] bg-white z-50 shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col overflow-y-auto"
  >
    <div class="flex items-center justify-between px-4 py-3 bg-brand-primary text-white">
      <div class="flex items-center gap-2">
        <img
          src="https://lh3.googleusercontent.com/d/18pYw43-J-r91fJPghBI34L2_EUq96YSQ=w200"
          alt="Logo ĐÀ NẴNG Moving"
          data-drive-id="18pYw43-J-r91fJPghBI34L2_EUq96YSQ"
          data-fallback-label="LOGO"
          onerror="handleDriveImageError(this)"
          class="h-7 w-auto object-contain bg-white rounded px-1"
        />
        <span class="text-xs font-bold tracking-wide">ĐÀ NẴNG MOVING</span>
      </div>
      <button type="button" onclick="toggleMobileMenu(false)" aria-label="Đóng menu" class="w-8 h-8 flex items-center justify-center rounded hover:bg-white/10">
        <i class="fa-solid fa-xmark text-base"></i>
      </button>
    </div>

    <nav class="p-3 flex-1">
      <ul class="space-y-1 list-none p-0 m-0 text-sm">
        <li>
          <a href="#trang-chu" onclick="toggleMobileMenu(false)" class="block px-3 py-2.5 rounded-md font-semibold text-slate-800 hover:bg-slate-100">TRANG CHỦ</a>
        </li>

        <!-- Accordion Dịch vụ -->
        <li>
          <button
            type="button"
            onclick="toggleMobileSubmenu('mobileSubDichVu', this)"
            class="w-full flex items-center justify-between px-3 py-2.5 rounded-md font-semibold text-slate-800 hover:bg-slate-100"
          >
            <span>DỊCH VỤ</span>
            <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
          </button>
          <ul id="mobileSubDichVu" class="hidden pl-4 mt-1 space-y-1 border-l-2 border-brand-accent/60 ml-3 list-none">
            <li><a href="#dich-vu" onclick="filterServicesByCat('xe-tai'); toggleMobileMenu(false)" class="block py-1.5 px-2 text-xs text-slate-600 hover:text-brand-primary">Thuê xe tải chở đồ</a></li>
            <li><a href="#dich-vu" onclick="filterServicesByCat('chuyen-tro-az'); toggleMobileMenu(false)" class="block py-1.5 px-2 text-xs text-slate-600 hover:text-brand-primary">Chuyển trọ trọn gói (A-Z)</a></li>
            <li><a href="#dich-vu" onclick="filterServicesByCat('sinh-vien'); toggleMobileMenu(false)" class="block py-1.5 px-2 text-xs text-slate-600 hover:text-brand-primary">Chuyển phòng trọ sinh viên (Giá rẻ)</a></li>
            <li><a href="#dich-vu" onclick="filterServicesByCat('chuyen-nha'); toggleMobileMenu(false)" class="block py-1.5 px-2 text-xs text-slate-600 hover:text-brand-primary">Chuyển nhà / Căn hộ chung cư</a></li>
            <li><a href="#dich-vu" onclick="filterServicesByCat('van-phong'); toggleMobileMenu(false)" class="block py-1.5 px-2 text-xs text-slate-600 hover:text-brand-primary">Chuyển văn phòng nhỏ</a></li>
            <li><a href="#dich-vu" onclick="filterServicesByCat('boc-xep'); toggleMobileMenu(false)" class="block py-1.5 px-2 text-xs text-slate-600 hover:text-brand-primary">Dịch vụ bốc xếp / Tháo lắp nội thất</a></li>
          </ul>
        </li>

        <!-- Accordion Bảng giá -->
        <li>
          <button
            type="button"
            onclick="toggleMobileSubmenu('mobileSubBangGia', this)"
            class="w-full flex items-center justify-between px-3 py-2.5 rounded-md font-semibold text-slate-800 hover:bg-slate-100"
          >
            <span>BẢNG GIÁ</span>
            <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
          </button>
          <ul id="mobileSubBangGia" class="hidden pl-4 mt-1 space-y-1 border-l-2 border-brand-accent/60 ml-3 list-none">
            <li><a href="#bang-gia" onclick="switchPriceTab('xe-tai'); toggleMobileMenu(false)" class="block py-1.5 px-2 text-xs text-slate-600 hover:text-brand-primary">Bảng giá thuê xe theo tải trọng</a></li>
            <li><a href="#bang-gia" onclick="switchPriceTab('tron-goi'); toggleMobileMenu(false)" class="block py-1.5 px-2 text-xs text-slate-600 hover:text-brand-primary">Bảng giá gói chuyển trọ trọn gói</a></li>
            <li><a href="#bang-gia" onclick="switchPriceTab('phu-phi'); toggleMobileMenu(false)" class="block py-1.5 px-2 text-xs text-slate-600 hover:text-brand-primary">Phụ phí (chờ, đi tỉnh, lên lầu)</a></li>
          </ul>
        </li>

        <li>
          <a href="#quy-trinh" onclick="toggleMobileMenu(false)" class="block px-3 py-2.5 rounded-md font-semibold text-slate-800 hover:bg-slate-100">QUY TRÌNH</a>
        </li>
        <li>
          <a href="#tin-tuc" onclick="toggleMobileMenu(false)" class="block px-3 py-2.5 rounded-md font-semibold text-slate-800 hover:bg-slate-100">TIN TỨC</a>
        </li>
        <li>
          <a href="#lien-he" onclick="toggleMobileMenu(false)" class="block px-3 py-2.5 rounded-md font-semibold text-slate-800 hover:bg-slate-100">LIÊN HỆ</a>
        </li>
      </ul>

      <div class="mt-5 p-3 rounded-lg bg-slate-50 border border-slate-200 text-xs space-y-2 text-slate-600">
        <p class="font-bold text-brand-primary">ĐÀ NẴNG Moving</p>
        <p><i class="fa-solid fa-location-dot text-brand-accent mr-1.5"></i>112 Trần Cao Vân, Thanh Khê, Đà Nẵng</p>
        <p><i class="fa-solid fa-phone text-brand-accent mr-1.5"></i>Hotline: <a href="tel:0707751751" class="font-bold text-brand-primary">0707.751.751</a></p>
      </div>
    </nav>
  </aside>

  <!-- ==================== MAIN CONTENT ==================== -->
  <main id="trang-chu" class="w-full overflow-hidden">

    <!-- FLATSOME SECTION 1: HERO BANNER SLIDER (2 ẢNH BẰNG NHAU, TỰ TRƯỢT 3 GIÂY, NỀN ĐẬM, CHỮ CÁCH XA VIỀN) -->
    <section aria-label="Banner khuyến mãi và dịch vụ" class="w-full bg-brand-dark">
      <div class="site-container !px-0 md:!px-3.5 md:py-3">
        <div id="heroBanner" class="hero-banner-viewport md:rounded-lg shadow-md">
          <div id="heroBannerTrack" class="hero-banner-track">

            <!-- SLIDE 1: Chuyển nhà, chuyển trọ trọn gói -->
            <div class="hero-banner-slide">
              <img
                src="https://lh3.googleusercontent.com/d/1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I=w1600"
                alt="Dịch vụ xe tải chuyển nhà Đà Nẵng Moving"
                data-drive-id="1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I"
                data-fallback-label="DA+NANG+MOVING+BANNER+1"
                onerror="handleDriveImageError(this)"
                class="absolute inset-0 w-full h-full object-cover object-center"
              />
              <div class="hero-dark-overlay"></div>

              <!-- Nội dung nằm hoàn toàn bên trong, cách xa 4 viền banner trên cả điện thoại và máy tính -->
              <div class="relative z-10 w-full h-full flex items-center justify-center px-9 py-6 sm:px-16 sm:py-10 lg:px-24 lg:py-14">
                <div class="w-full max-w-4xl text-center">
                  <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-[0.18em] text-brand-accent mb-1.5 sm:mb-3">
                    ĐÀ NẴNG MOVING • DANANGMOVING.COM
                  </p>
                  <h1 class="text-[16px] sm:text-3xl md:text-4xl lg:text-5xl font-extrabold text-white leading-snug sm:leading-tight mb-2 sm:mb-4 drop-shadow">
                    CHUYỂN NHÀ &amp; CHUYỂN TRỌ TRỌN GÓI ĐÀ NẴNG
                  </h1>
                  <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-slate-100 leading-relaxed max-w-2xl mx-auto mb-3.5 sm:mb-6">
                    Đội xe tải 500kg – 2 tấn phục vụ 24/7. Đóng gói cẩn thận, tháo lắp tận nơi, báo giá minh bạch không phát sinh.
                  </p>
                  <div class="flex items-center justify-center gap-2 sm:gap-3 flex-wrap">
                    <a
                      href="#bao-gia-nhanh"
                      class="inline-flex items-center justify-center px-3.5 py-2 sm:px-6 sm:py-3 rounded-md bg-brand-accent hover:bg-brand-accentDark text-brand-dark font-bold text-[11px] sm:text-sm transition-colors shadow"
                    >
                      Nhận báo giá ngay
                    </a>
                    <a
                      href="#bang-gia"
                      class="inline-flex items-center justify-center px-3.5 py-2 sm:px-6 sm:py-3 rounded-md bg-white/15 hover:bg-white/25 text-white border border-white/40 font-semibold text-[11px] sm:text-sm transition-colors"
                    >
                      Xem bảng giá
                    </a>
                  </div>
                </div>
              </div>
            </div>

            <!-- SLIDE 2: Thuê xe tải giá rẻ & Chuyển trọ sinh viên -->
            <div class="hero-banner-slide">
              <img
                src="https://lh3.googleusercontent.com/d/1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0=w1600"
                alt="Chuyển trọ trọn gói A-Z giá rẻ Đà Nẵng"
                data-drive-id="1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0"
                data-fallback-label="DA+NANG+MOVING+BANNER+2"
                onerror="handleDriveImageError(this)"
                class="absolute inset-0 w-full h-full object-cover object-center"
              />
              <div class="hero-dark-overlay"></div>

              <!-- Nội dung nằm hoàn toàn bên trong, cách xa 4 viền banner trên cả điện thoại và máy tính -->
              <div class="relative z-10 w-full h-full flex items-center justify-center px-9 py-6 sm:px-16 sm:py-10 lg:px-24 lg:py-14">
                <div class="w-full max-w-4xl text-center">
                  <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-[0.18em] text-brand-accent mb-1.5 sm:mb-3">
                    ƯU ĐÃI GIẢM ĐẾN 20% HÔM NAY
                  </p>
                  <h2 class="text-[16px] sm:text-3xl md:text-4xl lg:text-5xl font-extrabold text-white leading-snug sm:leading-tight mb-2 sm:mb-4 drop-shadow">
                    THUÊ XE TẢI CHỞ ĐỒ &amp; CHUYỂN TRỌ SINH VIÊN
                  </h2>
                  <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-slate-100 leading-relaxed max-w-2xl mx-auto mb-3.5 sm:mb-6">
                    Có mặt nhanh sau 20 phút tại Thanh Khê, Hải Châu, Sơn Trà, Liên Chiểu, Cẩm Lệ, Ngũ Hành Sơn. Hotline: 0707.751.751.
                  </p>
                  <div class="flex items-center justify-center gap-2 sm:gap-3 flex-wrap">
                    <a
                      href="#dich-vu"
                      class="inline-flex items-center justify-center px-3.5 py-2 sm:px-6 sm:py-3 rounded-md bg-brand-accent hover:bg-brand-accentDark text-brand-dark font-bold text-[11px] sm:text-sm transition-colors shadow"
                    >
                      Khám phá dịch vụ
                    </a>
                    <a
                      href="tel:0707751751"
                      class="inline-flex items-center justify-center px-3.5 py-2 sm:px-6 sm:py-3 rounded-md bg-white/15 hover:bg-white/25 text-white border border-white/40 font-semibold text-[11px] sm:text-sm transition-colors"
                    >
                      0707.751.751
                    </a>
                  </div>
                </div>
              </div>
            </div>

          </div>

          <!-- Nút điều hướng trượt trái/phải gọn sát mép không che chữ -->
          <button
            type="button"
            onclick="prevBannerSlide()"
            aria-label="Banner trước"
            class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition-colors"
          >
            <i class="fa-solid fa-chevron-left text-xs sm:text-sm"></i>
          </button>
          <button
            type="button"
            onclick="nextBannerSlide()"
            aria-label="Banner kế tiếp"
            class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition-colors"
          >
            <i class="fa-solid fa-chevron-right text-xs sm:text-sm"></i>
          </button>

          <!-- Chấm chỉ báo 2 banner -->
          <div class="absolute bottom-2 sm:bottom-3.5 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
            <button type="button" onclick="goToBannerSlide(0)" aria-label="Slide 1" class="banner-dot w-6 h-1.5 rounded-full bg-brand-accent transition-all"></button>
            <button type="button" onclick="goToBannerSlide(1)" aria-label="Slide 2" class="banner-dot w-2.5 h-1.5 rounded-full bg-white/50 transition-all"></button>
          </div>
        </div>
      </div>
    </section>

    <!-- FLATSOME SECTION 2: DANH MỤC DỊCH VỤ NHANH (CHỮ NHỎ GỌN, 1 HÀNG TRÊN MÁY TÍNH HOẶC XUỐNG HÀNG NGUYÊN MỤC, KHÔNG NGẮT TÊN DANH MỤC) -->
    <section class="bg-brand-light border-b border-slate-200 py-3">
      <div class="site-container">
        <div
          id="categoryFilterBar"
          class="flex items-center md:justify-center gap-1.5 sm:gap-2 overflow-x-auto md:overflow-visible md:flex-wrap no-scrollbar py-0.5"
        >
          <button type="button" data-cat="all" onclick="filterServicesByCat('all')" class="cat-pill whitespace-nowrap flex-shrink-0 px-3 py-1.5 rounded-md text-[11.5px] sm:text-[12.5px] font-semibold bg-brand-primary text-white border border-brand-primary transition-colors">
            Tất cả dịch vụ
          </button>
          <button type="button" data-cat="xe-tai" onclick="filterServicesByCat('xe-tai')" class="cat-pill whitespace-nowrap flex-shrink-0 px-3 py-1.5 rounded-md text-[11.5px] sm:text-[12.5px] font-medium bg-white text-slate-700 border border-slate-200 hover:border-brand-primary hover:text-brand-primary transition-colors">
            Thuê xe tải chở đồ
          </button>
          <button type="button" data-cat="chuyen-tro-az" onclick="filterServicesByCat('chuyen-tro-az')" class="cat-pill whitespace-nowrap flex-shrink-0 px-3 py-1.5 rounded-md text-[11.5px] sm:text-[12.5px] font-medium bg-white text-slate-700 border border-slate-200 hover:border-brand-primary hover:text-brand-primary transition-colors">
            Chuyển trọ trọn gói (A-Z)
          </button>
          <button type="button" data-cat="sinh-vien" onclick="filterServicesByCat('sinh-vien')" class="cat-pill whitespace-nowrap flex-shrink-0 px-3 py-1.5 rounded-md text-[11.5px] sm:text-[12.5px] font-medium bg-white text-slate-700 border border-slate-200 hover:border-brand-primary hover:text-brand-primary transition-colors">
            Chuyển phòng trọ sinh viên
          </button>
          <button type="button" data-cat="chuyen-nha" onclick="filterServicesByCat('chuyen-nha')" class="cat-pill whitespace-nowrap flex-shrink-0 px-3 py-1.5 rounded-md text-[11.5px] sm:text-[12.5px] font-medium bg-white text-slate-700 border border-slate-200 hover:border-brand-primary hover:text-brand-primary transition-colors">
            Chuyển nhà / Chung cư
          </button>
          <button type="button" data-cat="van-phong" onclick="filterServicesByCat('van-phong')" class="cat-pill whitespace-nowrap flex-shrink-0 px-3 py-1.5 rounded-md text-[11.5px] sm:text-[12.5px] font-medium bg-white text-slate-700 border border-slate-200 hover:border-brand-primary hover:text-brand-primary transition-colors">
            Chuyển văn phòng nhỏ
          </button>
          <button type="button" data-cat="boc-xep" onclick="filterServicesByCat('boc-xep')" class="cat-pill whitespace-nowrap flex-shrink-0 px-3 py-1.5 rounded-md text-[11.5px] sm:text-[12.5px] font-medium bg-white text-slate-700 border border-slate-200 hover:border-brand-primary hover:text-brand-primary transition-colors">
            Bốc xếp / Tháo lắp nội thất
          </button>
        </div>
      </div>
    </section>

    <!-- FLATSOME SECTION 3: DỊCH VỤ CHÍNH (2 CỘT TRÊN ĐIỆN THOẠI, 3 CỘT TRÊN MÁY TÍNH, TÊN NHỎ CHUẨN FLATSOME, % GIẢM GIÁ GÓC TRÁI TRÊN) -->
    <section id="dich-vu" class="py-8 sm:py-11 bg-white">
      <div class="site-container">
        <div class="flatsome-section-title">
          <h2 class="text-base sm:text-xl font-bold uppercase tracking-wide text-brand-primary text-center">
            DỊCH VỤ VẬN CHUYỂN ĐÀ NẴNG MOVING
          </h2>
        </div>

        <!-- Lưới sản phẩm/dịch vụ chuẩn Flatsome: 2 cột mobile, 3 cột tablet/desktop -->
        <div id="servicesGrid" class="grid grid-cols-2 md:grid-cols-3 gap-3 sm:gap-5">
          <!-- Render động qua JavaScript từ danh sách dịch vụ chuẩn -->
        </div>
      </div>
    </section>

    <!-- FLATSOME SECTION 4: BẢNG GIÁ CHI TIẾT (XE TẢI THEO TẢI TRỌNG, GÓI CHUYỂN TRỌ TRỌN GÓI, PHỤ PHÍ) -->
    <section id="bang-gia" class="py-8 sm:py-11 bg-brand-light border-y border-slate-200">
      <div class="site-container">
        <div class="flatsome-section-title">
          <h2 class="text-base sm:text-xl font-bold uppercase tracking-wide text-brand-primary text-center">
            BẢNG GIÁ DỊCH VỤ MINH BẠCH
          </h2>
        </div>

        <!-- Thanh Tab chuyển bảng giá chuẩn UX Builder Tabs -->
        <div class="flex items-center justify-center flex-wrap gap-2 mb-6">
          <button type="button" data-price-tab="xe-tai" onclick="switchPriceTab('xe-tai')" class="price-tab-btn px-3.5 py-2 rounded-md text-xs sm:text-sm font-semibold bg-brand-primary text-white shadow-sm transition-colors">
            Thuê xe theo tải trọng
          </button>
          <button type="button" data-price-tab="tron-goi" onclick="switchPriceTab('tron-goi')" class="price-tab-btn px-3.5 py-2 rounded-md text-xs sm:text-sm font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-primary transition-colors">
            Gói chuyển trọ trọn gói
          </button>
          <button type="button" data-price-tab="phu-phi" onclick="switchPriceTab('phu-phi')" class="price-tab-btn px-3.5 py-2 rounded-md text-xs sm:text-sm font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-primary transition-colors">
            Phụ phí vận chuyển
          </button>
        </div>

        <!-- TAB 1: Bảng giá thuê xe tải theo tải trọng (500kg, 1 tấn, 1.5 tấn, 2 tấn) -->
        <div id="pricePanel-xe-tai" class="price-panel space-y-6">
          <!-- 4 Gói xe tải dạng Flatsome Card (2 cột mobile, 4 cột desktop) -->
          <div id="truckPackagesGrid" class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4"></div>

          <!-- Bảng cước chi tiết theo km -->
          <div class="bg-white rounded-lg border border-slate-200 shadow-sm overflow-hidden">
            <div class="px-4 py-3 bg-brand-primary text-white text-xs sm:text-sm font-bold">
              Bảng giá thuê xe tải theo tải trọng (Nội thành Đà Nẵng)
            </div>
            <div class="overflow-x-auto">
              <table class="w-full text-left border-collapse text-xs sm:text-sm min-w-[540px]">
                <thead>
                  <tr class="bg-slate-50 border-b border-slate-200 text-slate-700">
                    <th class="py-3 px-3.5 font-semibold">Loại xe tải</th>
                    <th class="py-3 px-3.5 font-semibold">Kích thước thùng (D×R×C)</th>
                    <th class="py-3 px-3.5 font-semibold">Giá mở cửa (4km đầu)</th>
                    <th class="py-3 px-3.5 font-semibold">Từ km thứ 5</th>
                    <th class="py-3 px-3.5 font-semibold">Phí chờ</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-100">
                  <tr class="hover:bg-slate-50">
                    <td class="py-3 px-3.5 font-semibold text-brand-primary">Xe tải 500kg</td>
                    <td class="py-3 px-3.5 text-slate-600">2.0m × 1.3m × 1.3m</td>
                    <td class="py-3 px-3.5 font-bold text-rose-600">180.000đ</td>
                    <td class="py-3 px-3.5">13.000đ / km</td>
                    <td class="py-3 px-3.5">60.000đ / giờ</td>
                  </tr>
                  <tr class="hover:bg-slate-50">
                    <td class="py-3 px-3.5 font-semibold text-brand-primary">Xe tải 1 tấn</td>
                    <td class="py-3 px-3.5 text-slate-600">3.0m × 1.6m × 1.6m</td>
                    <td class="py-3 px-3.5 font-bold text-rose-600">250.000đ</td>
                    <td class="py-3 px-3.5">15.000đ / km</td>
                    <td class="py-3 px-3.5">70.000đ / giờ</td>
                  </tr>
                  <tr class="hover:bg-slate-50">
                    <td class="py-3 px-3.5 font-semibold text-brand-primary">Xe tải 1.5 tấn</td>
                    <td class="py-3 px-3.5 text-slate-600">3.5m × 1.7m × 1.7m</td>
                    <td class="py-3 px-3.5 font-bold text-rose-600">320.000đ</td>
                    <td class="py-3 px-3.5">17.000đ / km</td>
                    <td class="py-3 px-3.5">80.000đ / giờ</td>
                  </tr>
                  <tr class="hover:bg-slate-50">
                    <td class="py-3 px-3.5 font-semibold text-brand-primary">Xe tải 2 tấn</td>
                    <td class="py-3 px-3.5 text-slate-600">4.3m × 1.8m × 1.8m</td>
                    <td class="py-3 px-3.5 font-bold text-rose-600">400.000đ</td>
                    <td class="py-3 px-3.5">20.000đ / km</td>
                    <td class="py-3 px-3.5">100.000đ / giờ</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>
        </div>

        <!-- TAB 2: Bảng giá gói chuyển trọ trọn gói -->
        <div id="pricePanel-tron-goi" class="price-panel hidden">
          <div class="bg-white rounded-lg border border-slate-200 shadow-sm overflow-hidden">
            <div class="px-4 py-3 bg-brand-primary text-white text-xs sm:text-sm font-bold">
              Bảng giá gói chuyển trọ trọn gói A–Z tại Đà Nẵng
            </div>
            <div class="overflow-x-auto">
              <table class="w-full text-left border-collapse text-xs sm:text-sm min-w-[540px]">
                <thead>
                  <tr class="bg-slate-50 border-b border-slate-200 text-slate-700">
                    <th class="py-3 px-3.5 font-semibold">Gói chuyển trọ</th>
                    <th class="py-3 px-3.5 font-semibold">Phương tiện &amp; Nhân lực</th>
                    <th class="py-3 px-3.5 font-semibold">Hạng mục bao gồm</th>
                    <th class="py-3 px-3.5 font-semibold">Giá tham khảo</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-100">
                  <tr class="hover:bg-slate-50">
                    <td class="py-3 px-3.5 font-semibold text-brand-primary">Gói Sinh Viên Tiết Kiệm</td>
                    <td class="py-3 px-3.5">Xe 500kg + 1 phụ hỗ trợ</td>
                    <td class="py-3 px-3.5 text-slate-600">Chuyển đồ cá nhân, bàn học, tủ nhựa, quạt, đồ bếp trong bán kính 5km</td>
                    <td class="py-3 px-3.5 font-bold text-rose-600 whitespace-nowrap">350.000đ – 450.000đ</td>
                  </tr>
                  <tr class="hover:bg-slate-50">
                    <td class="py-3 px-3.5 font-semibold text-brand-primary">Gói Chuyển Trọ Tiêu Chuẩn</td>
                    <td class="py-3 px-3.5">Xe 1 tấn + 2 nhân viên</td>
                    <td class="py-3 px-3.5 text-slate-600">Bốc xếp trọn gói 2 đầu, bọc màng PE tủ lạnh, máy giặt, nệm</td>
                    <td class="py-3 px-3.5 font-bold text-rose-600 whitespace-nowrap">600.000đ – 800.000đ</td>
                  </tr>
                  <tr class="hover:bg-slate-50">
                    <td class="py-3 px-3.5 font-semibold text-brand-primary">Gói Chuyển Trọ Trọn Gói A–Z</td>
                    <td class="py-3 px-3.5">Xe 1.5 tấn + 3 nhân viên</td>
                    <td class="py-3 px-3.5 text-slate-600">Đóng gói thùng carton, tháo lắp giường tủ, sắp xếp tại phòng mới</td>
                    <td class="py-3 px-3.5 font-bold text-rose-600 whitespace-nowrap">950.000đ – 1.250.000đ</td>
                  </tr>
                  <tr class="hover:bg-slate-50">
                    <td class="py-3 px-3.5 font-semibold text-brand-primary">Gói Chung Cư / Nhà Nguyên Căn</td>
                    <td class="py-3 px-3.5">Xe 1.5 – 2 tấn + 4 nhân viên</td>
                    <td class="py-3 px-3.5 text-slate-600">Khảo sát miễn phí, tháo lắp nội thất &amp; điện lạnh, bảo hiểm đồ đạc 100%</td>
                    <td class="py-3 px-3.5 font-bold text-rose-600 whitespace-nowrap">Từ 1.400.000đ</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>
        </div>

        <!-- TAB 3: Phụ phí (Phí chờ, phí đi tỉnh, phí bưng bê lên lầu) -->
        <div id="pricePanel-phu-phi" class="price-panel hidden">
          <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
            <div class="bg-white p-5 rounded-lg border border-slate-200 shadow-sm">
              <div class="flex items-center gap-2.5 mb-2.5">
                <span class="w-9 h-9 rounded-md bg-brand-primary/10 text-brand-primary flex items-center justify-center">
                  <i class="fa-regular fa-clock"></i>
                </span>
                <h3 class="text-sm font-bold text-brand-primary">Phí chờ xe</h3>
              </div>
              <ul class="text-xs sm:text-[13px] text-slate-600 space-y-1.5 list-disc pl-4 m-0">
                <li>Miễn phí 30 phút đầu chờ lên/xuống hàng.</li>
                <li>Xe 500kg – 1 tấn: 60.000đ – 70.000đ / giờ.</li>
                <li>Xe 1.5 tấn – 2 tấn: 80.000đ – 100.000đ / giờ.</li>
              </ul>
            </div>

            <div class="bg-white p-5 rounded-lg border border-slate-200 shadow-sm">
              <div class="flex items-center gap-2.5 mb-2.5">
                <span class="w-9 h-9 rounded-md bg-brand-primary/10 text-brand-primary flex items-center justify-center">
                  <i class="fa-solid fa-route"></i>
                </span>
                <h3 class="text-sm font-bold text-brand-primary">Phí đi tỉnh đường dài</h3>
              </div>
              <ul class="text-xs sm:text-[13px] text-slate-600 space-y-1.5 list-disc pl-4 m-0">
                <li>Tuyến Đà Nẵng ↔ Hội An, Tam Kỳ, Quảng Nam, Huế, Quảng Ngãi.</li>
                <li>Giảm 15% – 25% đơn giá km với chặng trên 30km.</li>
                <li>Phí cầu đường/bến bãi tính theo hóa đơn thực tế (nếu có).</li>
              </ul>
            </div>

            <div class="bg-white p-5 rounded-lg border border-slate-200 shadow-sm">
              <div class="flex items-center gap-2.5 mb-2.5">
                <span class="w-9 h-9 rounded-md bg-brand-primary/10 text-brand-primary flex items-center justify-center">
                  <i class="fa-solid fa-stairs"></i>
                </span>
                <h3 class="text-sm font-bold text-brand-primary">Phí bưng bê lên lầu &amp; hẻm sâu</h3>
              </div>
              <ul class="text-xs sm:text-[13px] text-slate-600 space-y-1.5 list-disc pl-4 m-0">
                <li>Miễn phí tầng trệt và chung cư có thang máy vận chuyển.</li>
                <li>Thang bộ từ lầu 1 trở lên: 50.000đ – 100.000đ / lầu tùy đồ.</li>
                <li>Kiệt/hẻm nhỏ xe không vào được (&gt;30m): báo giá trước khi làm.</li>
              </ul>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- FLATSOME SECTION 5: QUY TRÌNH ĐẶT XE & VẬN CHUYỂN -->
    <section id="quy-trinh" class="py-8 sm:py-11 bg-white">
      <div class="site-container">
        <div class="flatsome-section-title">
          <h2 class="text-base sm:text-xl font-bold uppercase tracking-wide text-brand-primary text-center">
            QUY TRÌNH ĐẶT XE &amp; VẬN CHUYỂN
          </h2>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-3.5 sm:gap-4">
          <div class="bg-slate-50 border border-slate-200 rounded-lg p-4 text-center flex flex-col items-center">
            <div class="w-11 h-11 rounded-full bg-brand-primary text-brand-accent font-extrabold text-sm flex items-center justify-center mb-3 shadow-sm">01</div>
            <h3 class="text-[13px] sm:text-sm font-bold text-brand-primary mb-1.5">Tiếp nhận yêu cầu</h3>
            <p class="text-xs text-slate-600 leading-relaxed">Khách hàng liên hệ qua Hotline 0707.751.751, Zalo hoặc gửi form báo giá trên web.</p>
          </div>

          <div class="bg-slate-50 border border-slate-200 rounded-lg p-4 text-center flex flex-col items-center">
            <div class="w-11 h-11 rounded-full bg-brand-primary text-brand-accent font-extrabold text-sm flex items-center justify-center mb-3 shadow-sm">02</div>
            <h3 class="text-[13px] sm:text-sm font-bold text-brand-primary mb-1.5">Khảo sát &amp; Báo giá</h3>
            <p class="text-xs text-slate-600 leading-relaxed">Tư vấn loại xe phù hợp, báo giá trọn gói trong 5 phút, cam kết không phát sinh.</p>
          </div>

          <div class="bg-slate-50 border border-slate-200 rounded-lg p-4 text-center flex flex-col items-center">
            <div class="w-11 h-11 rounded-full bg-brand-primary text-brand-accent font-extrabold text-sm flex items-center justify-center mb-3 shadow-sm">03</div>
            <h3 class="text-[13px] sm:text-sm font-bold text-brand-primary mb-1.5">Đóng gói &amp; Tháo lắp</h3>
            <p class="text-xs text-slate-600 leading-relaxed">Phân loại đồ đạc, bọc màng PE chống trầy, tháo lắp giường tủ, máy giặt gọn gàng.</p>
          </div>

          <div class="bg-slate-50 border border-slate-200 rounded-lg p-4 text-center flex flex-col items-center">
            <div class="w-11 h-11 rounded-full bg-brand-primary text-brand-accent font-extrabold text-sm flex items-center justify-center mb-3 shadow-sm">04</div>
            <h3 class="text-[13px] sm:text-sm font-bold text-brand-primary mb-1.5">Vận chuyển an toàn</h3>
            <p class="text-xs text-slate-600 leading-relaxed">Xe tải thùng kín sạch sẽ di chuyển đúng lộ trình, đúng giờ hẹn tại Đà Nẵng.</p>
          </div>

          <div class="bg-slate-50 border border-slate-200 rounded-lg p-4 text-center flex flex-col items-center sm:col-span-2 lg:col-span-1">
            <div class="w-11 h-11 rounded-full bg-brand-primary text-brand-accent font-extrabold text-sm flex items-center justify-center mb-3 shadow-sm">05</div>
            <h3 class="text-[13px] sm:text-sm font-bold text-brand-primary mb-1.5">Nghiệm thu &amp; Thanh toán</h3>
            <p class="text-xs text-slate-600 leading-relaxed">Sắp xếp lại đồ đạc, khách hàng kiểm tra đầy đủ nguyên vẹn mới tiến hành thanh toán.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- FLATSOME SECTION 6: DANH MỤC CÁC BÀI VIẾT TIN TỨC TRANG CHỦ -->
    <section id="tin-tuc" class="py-8 sm:py-11 bg-brand-light border-y border-slate-200">
      <div class="site-container">
        <div class="flatsome-section-title">
          <h2 class="text-base sm:text-xl font-bold uppercase tracking-wide text-brand-primary text-center">
            TIN TỨC &amp; KINH NGHIỆM CHUYỂN NHÀ
          </h2>
        </div>

        <div id="newsGrid" class="grid grid-cols-1 md:grid-cols-3 gap-4 sm:gap-5">
          <!-- Render động 3 bài viết với 3 ảnh Google Drive của bạn -->
        </div>
      </div>
    </section>

    <!-- FLATSOME SECTION 7: FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ -->
    <section id="bao-gia-nhanh" class="py-8 sm:py-11 bg-white">
      <div class="site-container">
        <div class="flatsome-section-title">
          <h2 class="text-base sm:text-xl font-bold uppercase tracking-wide text-brand-primary text-center">
            YÊU CẦU TƯ VẤN &amp; BÁO GIÁ NHANH
          </h2>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-stretch">
          <!-- Cột thông tin hỗ trợ -->
          <div class="lg:col-span-5 bg-brand-primary text-white rounded-lg p-5 sm:p-6 flex flex-col justify-between">
            <div>
              <h3 class="text-base sm:text-lg font-bold text-brand-accent mb-2">ĐÀ NẴNG Moving hỗ trợ 24/7</h3>
              <p class="text-xs sm:text-sm text-slate-200 leading-relaxed mb-5">
                Điền nhanh thông tin chuyển trọ, chuyển nhà hoặc loại xe tải bạn cần. Nhân viên điều phối sẽ liên hệ báo giá trọn gói tốt nhất chỉ sau 5 phút.
              </p>

              <div class="space-y-3 text-xs sm:text-sm">
                <div class="flex items-start gap-3">
                  <span class="w-8 h-8 rounded bg-white/10 flex items-center justify-center flex-shrink-0 text-brand-accent">
                    <i class="fa-solid fa-location-dot"></i>
                  </span>
                  <div>
                    <p class="font-semibold text-white">Địa chỉ văn phòng</p>
                    <p class="text-slate-200">112 Trần Cao Vân, Thanh Khê, Đà Nẵng</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <span class="w-8 h-8 rounded bg-white/10 flex items-center justify-center flex-shrink-0 text-brand-accent">
                    <i class="fa-solid fa-phone-volume"></i>
                  </span>
                  <div>
                    <p class="font-semibold text-white">Hotline / Zalo đặt xe nhanh</p>
                    <a href="tel:0707751751" class="text-brand-accent font-bold text-base hover:underline">0707.751.751</a>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <span class="w-8 h-8 rounded bg-white/10 flex items-center justify-center flex-shrink-0 text-brand-accent">
                    <i class="fa-solid fa-globe"></i>
                  </span>
                  <div>
                    <p class="font-semibold text-white">Website chính thức</p>
                    <p class="text-slate-200">danangmoving.com</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="mt-6 pt-4 border-t border-white/15 flex flex-wrap gap-2">
              <a href="https://zalo.me/0707751751" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-md bg-[#0068FF] hover:opacity-95 text-white text-xs font-semibold">
                <i class="fa-solid fa-comment-dots"></i> Chat Zalo báo giá
              </a>
              <a href="https://www.facebook.com/profile.php?id=61569189057652" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-md bg-[#1877F2] hover:opacity-95 text-white text-xs font-semibold">
                <i class="fa-brands fa-facebook-f"></i> Nhắn tin Fanpage
              </a>
            </div>
          </div>

          <!-- Cột Form Báo Giá -->
          <div class="lg:col-span-7 bg-slate-50 border border-slate-200 rounded-lg p-5 sm:p-6">
            <form id="quoteForm" onsubmit="handleQuoteSubmit(event)" class="space-y-3.5">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                <div>
                  <label for="qName" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
                  <input id="qName" type="text" required placeholder="Nhập họ tên của bạn" class="w-full h-10 px-3 text-sm bg-white border border-slate-300 rounded-md focus:outline-none focus:border-brand-primary" />
                </div>
                <div>
                  <label for="qPhone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                  <input id="qPhone" type="tel" required placeholder="Ví dụ: 0905 xxx xxx" class="w-full h-10 px-3 text-sm bg-white border border-slate-300 rounded-md focus:outline-none focus:border-brand-primary" />
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                <div>
                  <label for="qService" class="block text-xs font-semibold text-slate-700 mb-1">Dịch vụ cần báo giá *</label>
                  <select id="qService" class="w-full h-10 px-3 text-sm bg-white border border-slate-300 rounded-md focus:outline-none focus:border-brand-primary">
                    <option value="Thuê xe tải chở đồ">Thuê xe tải chở đồ (500kg - 2 tấn)</option>
                    <option value="Chuyển trọ trọn gói (A-Z)">Chuyển trọ trọn gói (A-Z)</option>
                    <option value="Chuyển phòng trọ sinh viên (Giá rẻ)">Chuyển phòng trọ sinh viên (Giá rẻ)</option>
                    <option value="Chuyển nhà / Căn hộ chung cư">Chuyển nhà / Căn hộ chung cư</option>
                    <option value="Chuyển văn phòng nhỏ">Chuyển văn phòng nhỏ</option>
                    <option value="Dịch vụ bốc xếp / Tháo lắp nội thất">Dịch vụ bốc xếp / Tháo lắp nội thất</option>
                  </select>
                </div>
                <div>
                  <label for="qDate" class="block text-xs font-semibold text-slate-700 mb-1">Ngày dự kiến chuyển</label>
                  <input id="qDate" type="date" class="w-full h-10 px-3 text-sm bg-white border border-slate-300 rounded-md focus:outline-none focus:border-brand-primary" />
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                <div>
                  <label for="qFrom" class="block text-xs font-semibold text-slate-700 mb-1">Địa chỉ đi (Quận/Phường)</label>
                  <input id="qFrom" type="text" placeholder="VD: Trần Cao Vân, Thanh Khê" class="w-full h-10 px-3 text-sm bg-white border border-slate-300 rounded-md focus:outline-none focus:border-brand-primary" />
                </div>
                <div>
                  <label for="qTo" class="block text-xs font-semibold text-slate-700 mb-1">Địa chỉ đến (Quận/Phường)</label>
                  <input id="qTo" type="text" placeholder="VD: Nguyễn Văn Linh, Hải Châu" class="w-full h-10 px-3 text-sm bg-white border border-slate-300 rounded-md focus:outline-none focus:border-brand-primary" />
                </div>
              </div>

              <div>
                <label for="qNote" class="block text-xs font-semibold text-slate-700 mb-1">Ghi chú đồ đạc (lầu mấy, có thang máy, đồ cần tháo lắp...)</label>
                <textarea id="qNote" rows="3" placeholder="Ví dụ: 1 tủ lạnh, 1 máy giặt, 1 nệm, 5 thùng đồ cá nhân, phòng tầng 2..." class="w-full p-3 text-sm bg-white border border-slate-300 rounded-md focus:outline-none focus:border-brand-primary"></textarea>
              </div>

              <button type="submit" class="w-full sm:w-auto px-6 py-2.5 rounded-md bg-brand-accent hover:bg-brand-accentDark text-brand-dark font-bold text-sm transition-colors shadow-sm">
                <i class="fa-solid fa-paper-plane mr-1.5"></i>Gửi yêu cầu nhận báo giá
              </button>

              <!-- Hộp thông báo sau khi gửi form (không dùng alert) -->
              <div id="quoteFeedback" class="hidden p-3.5 rounded-md bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs sm:text-sm"></div>
            </form>
          </div>
        </div>
      </div>
    </section>

    <!-- FLATSOME SECTION 8: BẢN ĐỒ GOOGLE MAP & FANPAGE FACEBOOK NGAY NGOÀI TRANG CHỦ -->
    <section id="lien-he" class="py-8 sm:py-11 bg-brand-light border-t border-slate-200">
      <div class="site-container">
        <div class="flatsome-section-title">
          <h2 class="text-base sm:text-xl font-bold uppercase tracking-wide text-brand-primary text-center">
            BẢN ĐỒ ĐỊA CHỈ &amp; FANPAGE CHÍNH THỨC
          </h2>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-5">
          <!-- Bản đồ Google Map 112 Trần Cao Vân, Thanh Khê, Đà Nẵng -->
          <div class="bg-white rounded-lg border border-slate-200 shadow-sm overflow-hidden flex flex-col">
            <div class="px-4 py-3 bg-white border-b border-slate-100 flex items-center justify-between gap-2">
              <div class="min-w-0">
                <h3 class="text-sm font-bold text-brand-primary">Bản đồ ĐÀ NẴNG Moving</h3>
                <p class="text-xs text-slate-500">112 Trần Cao Vân, Thanh Khê, Đà Nẵng</p>
              </div>
              <a
                href="https://www.google.com/maps/search/?api=1&query=112+Tr%E1%BA%A7n+Cao+V%C3%A2n,+Thanh+Kh%C3%AA,+%C4%90%C3%A0+N%E1%BA%B5ng"
                target="_blank"
                rel="noopener noreferrer"
                class="whitespace-nowrap px-3 py-1.5 rounded bg-brand-primary text-white text-xs font-semibold hover:bg-brand-mid transition-colors"
              >
                Chỉ đường
              </a>
            </div>
            <div class="w-full h-[320px] sm:h-[360px] bg-slate-100">
              <iframe
                title="Bản đồ 112 Trần Cao Vân, Thanh Khê, Đà Nẵng"
                src="https://maps.google.com/maps?q=112%20Tr%E1%BA%A7n%20Cao%20V%C3%A2n,%20Thanh%20Kh%C3%AA,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                width="100%"
                height="100%"
                style="border:0;"
                allowfullscreen=""
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>
          </div>

          <!-- Fanpage Facebook ĐÀ NẴNG Moving ngay ngoài trang chủ -->
          <div class="bg-white rounded-lg border border-slate-200 shadow-sm overflow-hidden flex flex-col">
            <div class="px-4 py-3 bg-white border-b border-slate-100 flex items-center justify-between gap-2">
              <div class="flex items-center gap-2.5 min-w-0">
                <img
                  src="https://lh3.googleusercontent.com/d/18pYw43-J-r91fJPghBI34L2_EUq96YSQ=w200"
                  alt="Avatar Fanpage ĐÀ NẴNG Moving"
                  data-drive-id="18pYw43-J-r91fJPghBI34L2_EUq96YSQ"
                  data-fallback-label="FB"
                  onerror="handleDriveImageError(this)"
                  class="w-9 h-9 rounded-full object-contain border border-slate-200 bg-white p-0.5 flex-shrink-0"
                />
                <div class="min-w-0">
                  <h3 class="text-sm font-bold text-brand-primary">Fanpage ĐÀ NẴNG Moving</h3>
                  <p class="text-xs text-slate-500">Cập nhật hình ảnh thực tế &amp; ưu đãi hằng ngày</p>
                </div>
              </div>
              <a
                href="https://www.facebook.com/profile.php?id=61569189057652"
                target="_blank"
                rel="noopener noreferrer"
                class="whitespace-nowrap px-3 py-1.5 rounded bg-[#1877F2] text-white text-xs font-semibold hover:opacity-95 transition-opacity"
              >
                <i class="fa-brands fa-facebook-f mr-1"></i>Xem Fanpage
              </a>
            </div>

            <div class="flex-1 bg-slate-50 flex flex-col items-center justify-center p-3">
              <!-- Facebook Page Plugin chính thức -->
              <div class="w-full max-w-[500px] h-[300px] sm:h-[330px] overflow-hidden rounded border border-slate-200 bg-white">
                <iframe
                  title="Fanpage ĐÀ NẴNG Moving"
                  src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D61569189057652&tabs=timeline&width=500&height=330&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                  width="100%"
                  height="330"
                  style="border:none;overflow:hidden;width:100%;"
                  scrolling="no"
                  frameborder="0"
                  allowfullscreen="true"
                  allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                ></iframe>
              </div>
              <p class="mt-2 text-[11px] text-slate-500 text-center">
                Nếu trình duyệt chặn khung nhúng Facebook, bạn có thể bấm trực tiếp vào nút
                <a href="https://www.facebook.com/profile.php?id=61569189057652" target="_blank" rel="noopener noreferrer" class="text-[#1877F2] font-semibold hover:underline">Xem Fanpage ĐÀ NẴNG Moving</a>.
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
  <footer class="bg-brand-dark text-slate-300 pt-10 pb-6 border-t-4 border-brand-accent">
    <div class="site-container">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-7 pb-8 border-b border-white/10">
        <!-- Cột 1: Thông tin thương hiệu -->
        <div class="space-y-3">
          <div class="flex items-center gap-2.5">
            <img
              src="https://lh3.googleusercontent.com/d/18pYw43-J-r91fJPghBI34L2_EUq96YSQ=w300"
              alt="Logo ĐÀ NẴNG Moving"
              data-drive-id="18pYw43-J-r91fJPghBI34L2_EUq96YSQ"
              data-fallback-label="MOVING"
              onerror="handleDriveImageError(this)"
              class="h-9 w-auto object-contain bg-white rounded px-1.5 py-0.5"
            />
            <span class="text-sm font-extrabold text-white tracking-wide">ĐÀ NẴNG MOVING</span>
          </div>
          <p class="text-xs leading-relaxed text-slate-300">
            Đơn vị cung cấp dịch vụ thuê xe tải chở đồ, chuyển trọ sinh viên, chuyển nhà chung cư và bốc xếp tháo lắp nội thất uy tín hàng đầu tại Đà Nẵng.
          </p>
          <ul class="text-xs space-y-1.5 list-none p-0 m-0">
            <li><i class="fa-solid fa-location-dot text-brand-accent mr-2"></i>112 Trần Cao Vân, Thanh Khê, Đà Nẵng</li>
            <li><i class="fa-solid fa-phone text-brand-accent mr-2"></i>Hotline: <a href="tel:0707751751" class="text-white font-bold hover:text-brand-accent">0707.751.751</a></li>
            <li><i class="fa-solid fa-globe text-brand-accent mr-2"></i>Website: danangmoving.com</li>
          </ul>
        </div>

        <!-- Cột 2: Danh mục dịch vụ -->
        <div>
          <h4 class="text-xs font-bold uppercase tracking-wider text-white mb-3 pb-1.5 border-b border-white/10">Dịch vụ chính</h4>
          <ul class="text-xs space-y-2 list-none p-0 m-0">
            <li><a href="#dich-vu" onclick="filterServicesByCat('xe-tai')" class="hover:text-brand-accent transition-colors">Thuê xe tải chở đồ</a></li>
            <li><a href="#dich-vu" onclick="filterServicesByCat('chuyen-tro-az')" class="hover:text-brand-accent transition-colors">Chuyển trọ trọn gói (A-Z)</a></li>
            <li><a href="#dich-vu" onclick="filterServicesByCat('sinh-vien')" class="hover:text-brand-accent transition-colors">Chuyển phòng trọ sinh viên (Giá rẻ)</a></li>
            <li><a href="#dich-vu" onclick="filterServicesByCat('chuyen-nha')" class="hover:text-brand-accent transition-colors">Chuyển nhà / Căn hộ chung cư</a></li>
            <li><a href="#dich-vu" onclick="filterServicesByCat('van-phong')" class="hover:text-brand-accent transition-colors">Chuyển văn phòng nhỏ</a></li>
            <li><a href="#dich-vu" onclick="filterServicesByCat('boc-xep')" class="hover:text-brand-accent transition-colors">Dịch vụ bốc xếp / Tháo lắp nội thất</a></li>
          </ul>
        </div>

        <!-- Cột 3: Bảng giá & Hỗ trợ -->
        <div>
          <h4 class="text-xs font-bold uppercase tracking-wider text-white mb-3 pb-1.5 border-b border-white/10">Bảng giá &amp; Thông tin</h4>
          <ul class="text-xs space-y-2 list-none p-0 m-0">
            <li><a href="#bang-gia" onclick="switchPriceTab('xe-tai')" class="hover:text-brand-accent transition-colors">Bảng giá thuê xe theo tải trọng</a></li>
            <li><a href="#bang-gia" onclick="switchPriceTab('tron-goi')" class="hover:text-brand-accent transition-colors">Bảng giá gói chuyển trọ trọn gói</a></li>
            <li><a href="#bang-gia" onclick="switchPriceTab('phu-phi')" class="hover:text-brand-accent transition-colors">Phụ phí (phí chờ, đi tỉnh, lên lầu)</a></li>
            <li><a href="#quy-trinh" class="hover:text-brand-accent transition-colors">Quy trình đặt xe &amp; vận chuyển</a></li>
            <li><a href="#tin-tuc" class="hover:text-brand-accent transition-colors">Tin tức &amp; kinh nghiệm chuyển nhà</a></li>
          </ul>
        </div>

        <!-- Cột 4: Kết nối & Thời gian làm việc -->
        <div>
          <h4 class="text-xs font-bold uppercase tracking-wider text-white mb-3 pb-1.5 border-b border-white/10">Giờ làm việc &amp; Kết nối</h4>
          <p class="text-xs leading-relaxed mb-3">
            Phục vụ liên tục <strong class="text-white">24/7</strong> tất cả các ngày trong tuần, kể cả Thứ 7, Chủ nhật và ngày lễ.
          </p>
          <div class="flex items-center gap-2.5">
            <a href="https://zalo.me/0707751751" target="_blank" rel="noopener noreferrer" aria-label="Zalo" class="w-9 h-9 rounded-full bg-[#0068FF] text-white flex items-center justify-center text-xs font-bold hover:scale-105 transition-transform">
              Zalo
            </a>
            <a href="https://www.facebook.com/profile.php?id=61569189057652" target="_blank" rel="noopener noreferrer" aria-label="Facebook" class="w-9 h-9 rounded-full bg-[#1877F2] text-white flex items-center justify-center hover:scale-105 transition-transform">
              <i class="fa-brands fa-facebook-f"></i>
            </a>
            <a href="tel:0707751751" aria-label="Gọi Hotline" class="w-9 h-9 rounded-full bg-rose-600 text-white flex items-center justify-center hover:scale-105 transition-transform">
              <i class="fa-solid fa-phone"></i>
            </a>
          </div>
        </div>
      </div>

      <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11.5px] text-slate-400">
        <p>© 2026 <strong class="text-white">ĐÀ NẴNG Moving</strong> (danangmoving.com). Bảo lưu mọi quyền.</p>
        <p>Địa chỉ: 112 Trần Cao Vân, Thanh Khê, Đà Nẵng • SĐT: 0707.751.751</p>
      </div>
    </div>
  </footer>

  <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE) ==================== -->
  <!-- Giao diện Máy tính: Cụm nút dọc gọn gàng góc phải dưới -->
  <div class="hidden md:flex fixed right-4 bottom-6 z-40 flex-col items-end gap-2.5">
    <a
      href="https://zalo.me/0707751751"
      target="_blank"
      rel="noopener noreferrer"
      class="flex items-center gap-2 pl-3.5 pr-2 py-2 rounded-full bg-[#0068FF] text-white shadow-lg hover:scale-105 transition-transform"
    >
      <span class="text-xs font-bold">Chat Zalo</span>
      <span class="w-8 h-8 rounded-full bg-white text-[#0068FF] font-extrabold text-[11px] flex items-center justify-center">Zalo</span>
    </a>

    <a
      href="https://www.facebook.com/profile.php?id=61569189057652"
      target="_blank"
      rel="noopener noreferrer"
      class="flex items-center gap-2 pl-3.5 pr-2 py-2 rounded-full bg-[#1877F2] text-white shadow-lg hover:scale-105 transition-transform"
    >
      <span class="text-xs font-bold">Facebook</span>
      <span class="w-8 h-8 rounded-full bg-white text-[#1877F2] flex items-center justify-center">
        <i class="fa-brands fa-facebook-f text-sm"></i>
      </span>
    </a>

    <a
      href="tel:0707751751"
      class="hotline-pulse flex items-center gap-2 pl-3.5 pr-2 py-2 rounded-full bg-rose-600 text-white shadow-lg hover:scale-105 transition-transform"
    >
      <span class="text-xs font-bold">0707.751.751</span>
      <span class="w-8 h-8 rounded-full bg-white text-rose-600 flex items-center justify-center">
        <i class="fa-solid fa-phone-volume text-sm"></i>
      </span>
    </a>
  </div>

  <!-- Giao diện Điện thoại: Thanh liên hệ cố định dưới đáy 3 nút đều nhau, không tràn viền -->
  <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-slate-200 shadow-[0_-4px_14px_rgba(0,0,0,0.08)] grid grid-cols-3 gap-1.5 p-1.5">
    <a
      href="tel:0707751751"
      class="flex items-center justify-center gap-1.5 py-2.5 rounded-md bg-rose-600 text-white text-[11.5px] font-bold active:opacity-90"
    >
      <i class="fa-solid fa-phone-volume"></i>
      <span>Gọi ngay</span>
    </a>
    <a
      href="https://zalo.me/0707751751"
      target="_blank"
      rel="noopener noreferrer"
      class="flex items-center justify-center gap-1.5 py-2.5 rounded-md bg-[#0068FF] text-white text-[11.5px] font-bold active:opacity-90"
    >
      <i class="fa-solid fa-comment-dots"></i>
      <span>Zalo</span>
    </a>
    <a
      href="https://www.facebook.com/profile.php?id=61569189057652"
      target="_blank"
      rel="noopener noreferrer"
      class="flex items-center justify-center gap-1.5 py-2.5 rounded-md bg-[#1877F2] text-white text-[11.5px] font-bold active:opacity-90"
    >
      <i class="fa-brands fa-facebook-f"></i>
      <span>Facebook</span>
    </a>
  </div>

  <!-- ==================== GIỎ DỊCH VỤ (FLATSOME CART DRAWER) ==================== -->
  <div id="cartBackdrop" class="fixed inset-0 bg-black/50 z-50 hidden" onclick="toggleCartDrawer(false)"></div>
  <aside
    id="cartDrawer"
    class="fixed top-0 right-0 bottom-0 w-[90%] max-w-[360px] bg-white z-50 shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col"
  >
    <div class="flex items-center justify-between px-4 py-3.5 bg-brand-primary text-white">
      <h3 class="text-sm font-bold uppercase tracking-wide">Giỏ dịch vụ của bạn</h3>
      <button type="button" onclick="toggleCartDrawer(false)" aria-label="Đóng giỏ hàng" class="w-8 h-8 flex items-center justify-center rounded hover:bg-white/10">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>

    <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-4 space-y-3">
      <!-- Render động -->
    </div>

    <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
      <div class="flex items-center justify-between text-sm">
        <span class="font-medium text-slate-600">Tạm tính dự kiến:</span>
        <span id="cartTotalText" class="font-extrabold text-brand-primary text-base">0đ</span>
      </div>
      <button
        type="button"
        onclick="proceedCartToQuote()"
        class="w-full py-2.5 rounded-md bg-brand-accent hover:bg-brand-accentDark text-brand-dark font-bold text-sm transition-colors"
      >
        Đặt lịch &amp; Nhận báo giá ngay
      </button>
    </div>
  </aside>

  <!-- ==================== MODAL CHI TIẾT DỊCH VỤ & BÀI VIẾT ==================== -->
  <div id="detailModal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-5 bg-black/60" onclick="if(event.target===this) closeDetailModal()">
    <div class="bg-white rounded-lg shadow-2xl w-full max-w-2xl max-h-[88vh] overflow-y-auto">
      <div class="sticky top-0 bg-white px-4 py-3 border-b border-slate-200 flex items-center justify-between gap-2 z-10">
        <h3 id="modalTitle" class="text-sm sm:text-base font-bold text-brand-primary">Chi tiết</h3>
        <button type="button" onclick="closeDetailModal()" aria-label="Đóng" class="w-8 h-8 rounded-full hover:bg-slate-100 flex items-center justify-center text-slate-600">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <div id="modalBody" class="p-4 sm:p-5"></div>
    </div>
  </div>

  <!-- Thông báo Toast nhẹ góc dưới -->
  <div id="toastBox" class="fixed bottom-20 md:bottom-6 left-1/2 -translate-x-1/2 z-50 hidden px-4 py-2.5 rounded-md bg-brand-dark text-white text-xs sm:text-sm font-medium shadow-xl border border-brand-accent/40"></div>

  <!-- ==================== JAVASCRIPT LOGIC ==================== -->
  <script>
    /* ========== 1. DỮ LIỆU DỊCH VỤ, GÓI XE TẢI & TIN TỨC (SỬ DỤNG ĐÚNG ẢNH GOOGLE DRIVE CỦA BẠN) ========== */
    const SERVICES = [
      {
        id: 'dv-xe-tai',
        category: 'xe-tai',
        categoryLabel: 'Thuê xe tải',
        name: 'Thuê xe tải chở đồ Đà Nẵng (500kg - 2 tấn)',
        driveId: '1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I',
        oldPrice: 220000,
        price: 180000,
        discount: 18,
        unit: '/ chuyến',
        desc: 'Cung cấp xe tải thùng kín đời mới từ 500kg, 1 tấn, 1.5 tấn đến 2 tấn. Tài xế rành đường Đà Nẵng, hỗ trợ sắp xếp đồ lên xe an toàn, đúng giờ.'
      },
      {
        id: 'dv-chuyen-tro-az',
        category: 'chuyen-tro-az',
        categoryLabel: 'Chuyển trọ A-Z',
        name: 'Chuyển trọ trọn gói (A-Z) tại Đà Nẵng',
        driveId: '1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0',
        oldPrice: 750000,
        price: 600000,
        discount: 20,
        unit: '/ trọn gói',
        desc: 'Dịch vụ chuyển phòng trọ trọn gói từ A đến Z: đóng gói đồ đạc, bọc màng PE chống trầy, bốc xếp 2 đầu và lắp đặt lại gọn gàng tại phòng mới.'
      },
      {
        id: 'dv-sinh-vien',
        category: 'sinh-vien',
        categoryLabel: 'Ưu đãi sinh viên',
        name: 'Chuyển phòng trọ sinh viên (Giá rẻ)',
        driveId: '1wVJURAIBSqDqaTltm5w27VGSk_c0__Zt',
        oldPrice: 450000,
        price: 350000,
        discount: 22,
        unit: '/ gói',
        desc: 'Gói chuyển trọ siêu tiết kiệm dành riêng cho sinh viên các trường Đại học tại Đà Nẵng. Hỗ trợ bốc xếp nhiệt tình, không thu phụ phí ẩn.'
      },
      {
        id: 'dv-chuyen-nha',
        category: 'chuyen-nha',
        categoryLabel: 'Chuyển nhà',
        name: 'Chuyển nhà / Căn hộ chung cư trọn gói',
        driveId: '1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n',
        oldPrice: 1650000,
        price: 1400000,
        discount: 15,
        unit: '/ trọn gói',
        desc: 'Chuyên chuyển nhà nguyên căn, căn hộ chung cư cao tầng tại Đà Nẵng. Đội ngũ 3-4 nhân viên chuyên nghiệp, có bảo hiểm tài sản 100%.'
      },
      {
        id: 'dv-van-phong',
        category: 'van-phong',
        categoryLabel: 'Văn phòng',
        name: 'Chuyển văn phòng nhỏ, cửa hàng trọn gói',
        driveId: '14bYOmXe7wOl4GHeUJvYHZzbIewwdfkeN',
        oldPrice: 1200000,
        price: 990000,
        discount: 18,
        unit: '/ trọn gói',
        desc: 'Di dời bàn ghế làm việc, hồ sơ tài liệu, máy tính, kệ trưng bày cho văn phòng nhỏ và shop kinh doanh nhanh gọn trong ngày.'
      },
      {
        id: 'dv-boc-xep',
        category: 'boc-xep',
        categoryLabel: 'Bốc xếp - Tháo lắp',
        name: 'Dịch vụ bốc xếp / Tháo lắp nội thất',
        driveId: '1WmhFO-N9owwlmwGlJu7yyVgqdJyw8k3D',
        oldPrice: 300000,
        price: 250000,
        discount: 17,
        unit: '/ nhân công',
        desc: 'Cung cấp nhân công bốc xếp hàng hóa theo giờ/chuyến và thợ tháo lắp giường, tủ gỗ, bàn ghế, máy giặt, bình nóng lạnh chuyên nghiệp.'
      }
    ];

    const TRUCK_PACKAGES = [
      {
        id: 'xe-500kg',
        categoryLabel: 'Tải trọng 500kg',
        name: 'Thuê xe tải 500kg (Thùng dài 2m)',
        driveId: '1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I',
        oldPrice: 220000,
        price: 180000,
        discount: 18,
        unit: '/ 4km đầu',
        desc: 'Phù hợp chở đồ phòng trọ nhỏ, sinh viên, hàng gọn nhẹ, dễ dàng đi vào các tuyến đường nhỏ nội thành Đà Nẵng.'
      },
      {
        id: 'xe-1tan',
        categoryLabel: 'Tải trọng 1 tấn',
        name: 'Thuê xe tải 1 tấn (Thùng dài 3m)',
        driveId: '1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0',
        oldPrice: 300000,
        price: 250000,
        discount: 17,
        unit: '/ 4km đầu',
        desc: 'Lựa chọn phổ biến nhất khi chuyển phòng trọ đầy đủ nội thất (tủ lạnh, máy giặt, nệm, bàn ghế).'
      },
      {
        id: 'xe-15tan',
        categoryLabel: 'Tải trọng 1.5 tấn',
        name: 'Thuê xe tải 1.5 tấn (Thùng dài 3.5m)',
        driveId: '1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n',
        oldPrice: 380000,
        price: 320000,
        discount: 16,
        unit: '/ 4km đầu',
        desc: 'Thùng xe rộng rãi, chở gọn đồ đạc căn hộ chung cư 1-2 phòng ngủ hoặc văn phòng nhỏ chỉ trong 1 chuyến.'
      },
      {
        id: 'xe-2tan',
        categoryLabel: 'Tải trọng 2 tấn',
        name: 'Thuê xe tải 2 tấn (Thùng dài 4.3m)',
        driveId: '14bYOmXe7wOl4GHeUJvYHZzbIewwdfkeN',
        oldPrice: 480000,
        price: 400000,
        discount: 17,
        unit: '/ 4km đầu',
        desc: 'Chuyên chở đồ nhà nguyên căn, hàng hóa cồng kềnh, đi tỉnh Quảng Nam, Hội An, Huế với mức cước cực tốt.'
      }
    ];

    const NEWS_ARTICLES = [
      {
        id: 'tin-1',
        title: 'Kinh nghiệm chuyển phòng trọ sinh viên tại Đà Nẵng tiết kiệm, không lo phát sinh',
        date: '15/12/2026',
        category: 'Kinh nghiệm chuyển trọ',
        driveId: '1jYpAHLvOQwCXmjZDAGpvbT0TvMxIvr76',
        excerpt: 'Bí quyết phân loại đồ đạc, chọn giờ đặt xe và gói chuyển trọ phù hợp giúp các bạn sinh viên tối ưu chi phí hiệu quả nhất.',
        content: `
          <p class="mb-3">Chuyển phòng trọ là nỗi lo của rất nhiều sinh viên tại Đà Nẵng mỗi dịp cuối kỳ hoặc đổi chỗ ở gần trường. Để tiết kiệm tối đa thời gian và chi phí, bạn nên áp dụng 4 mẹo nhỏ sau:</p>
          <ul class="list-disc pl-5 space-y-2 mb-3">
            <li><strong>Phân loại và thanh lý đồ không dùng đến:</strong> Giảm bớt sách báo cũ, đồ hỏng giúp giảm khối lượng vận chuyển đáng kể.</li>
            <li><strong>Đóng gói sẵn vào thùng carton hoặc bao tải dứa:</strong> Ghi chú bên ngoài đồ dễ vỡ để tài xế sắp xếp lên trên cùng.</li>
            <li><strong>Chọn đúng tải trọng xe:</strong> Với phòng trọ 1-2 người, xe tải 500kg hoặc 1 tấn của ĐÀ NẴNG Moving là vừa vặn và tiết kiệm nhất.</li>
            <li><strong>Đặt lịch trước 1 ngày:</strong> Giúp giữ xe đẹp, đúng giờ và nhận thêm ưu đãi dành riêng cho sinh viên qua Hotline 0707.751.751.</li>
          </ul>
        `
      },
      {
        id: 'tin-2',
        title: 'Hướng dẫn bọc lót tủ lạnh, máy giặt và đồ dễ vỡ an toàn trước khi xe tải đến',
        date: '20/12/2026',
        category: 'Hướng dẫn đóng gói',
        driveId: '1ZxESJj2puuNI7S6QaaI9rb2q1Pep5d_0',
        excerpt: 'Những lưu ý quan trọng khi xả đông tủ lạnh, cố định lồng máy giặt và dùng màng PE bảo vệ nội thất không bị trầy xước.',
        content: `
          <p class="mb-3">Các thiết bị điện lạnh và nội thất gỗ rất dễ hư hỏng nếu không được xử lý đúng kỹ thuật trước khi vận chuyển:</p>
          <ul class="list-disc pl-5 space-y-2 mb-3">
            <li><strong>Tủ lạnh:</strong> Rút điện trước 4 – 6 tiếng, lấy hết thực phẩm và xả sạch nước ngăn đá, dán băng keo cố định cánh cửa.</li>
            <li><strong>Máy giặt:</strong> Tháo sạch nước tồn trong ống xả, quấn gọn dây nguồn và bọc màng PE chống trầy vỏ ngoài.</li>
            <li><strong>Đồ thủy tinh, chén bát:</strong> Bọc riêng từng chiếc bằng giấy báo hoặc xốp nổ, xếp thẳng đứng vào thùng carton cứng.</li>
            <li><strong>Lưu ý sau khi chuyển đến nơi mới:</strong> Nên để tủ lạnh ổn định gas từ 2 – 3 tiếng rồi mới cắm điện trở lại.</li>
          </ul>
        `
      },
      {
        id: 'tin-3',
        title: 'Cách chọn tải trọng xe tải (500kg, 1 tấn, 1.5 tấn, 2 tấn) phù hợp khi chuyển nhà chung cư',
        date: '26/12/2026',
        category: 'Tư vấn xe tải',
        driveId: '1ZE7jS4g09LBQeNh3lzlClqg_kW9xxaHt',
        excerpt: 'Tránh tình trạng thuê xe quá nhỏ phải đi 2 chuyến hoặc thuê xe quá lớn gây lãng phí chi phí vận chuyển của gia đình.',
        content: `
          <p class="mb-3">Việc ước lượng đúng kích thước thùng xe giúp chuyến chuyển nhà của bạn hoàn tất gọn gàng chỉ trong 1 lượt duy nhất:</p>
          <ul class="list-disc pl-5 space-y-2 mb-3">
            <li><strong>Xe tải 500kg (thùng 2m):</strong> Phù hợp phòng trọ nhỏ, chở lẻ 1 tủ lạnh + 1 máy giặt + đồ cá nhân.</li>
            <li><strong>Xe tải 1 tấn (thùng 3m):</strong> Phù hợp căn hộ studio, phòng trọ gia đình nhỏ có giường tháo rời và nệm.</li>
            <li><strong>Xe tải 1.5 tấn (thùng 3.5m):</strong> Lý tưởng cho căn hộ chung cư 2 phòng ngủ đầy đủ sofa, tủ quần áo, bàn ăn.</li>
            <li><strong>Xe tải 2 tấn (thùng 4.3m):</strong> Dành cho nhà nguyên căn nhiều đồ nội thất hoặc chuyển văn phòng công ty.</li>
          </ul>
          <p>Bạn chỉ cần chụp ảnh đồ đạc gửi qua Zalo <strong>0707.751.751</strong>, ĐÀ NẴNG Moving sẽ chọn xe chuẩn xác hoàn toàn miễn phí!</p>
        `
      }
    ];

    /* ========== 2. XỬ LÝ ẢNH GOOGLE DRIVE CÓ FALLBACK AN TOÀN ========== */
    function getDriveImageUrl(id, size = 900) {
      return `https://lh3.googleusercontent.com/d/${id}=w${size}`;
    }

    function handleDriveImageError(img) {
      const step = parseInt(img.dataset.fallbackStep || '0', 10);
      const id = img.dataset.driveId;
      const label = img.dataset.fallbackLabel || 'DA+NANG+MOVING';

      if (step === 0 && id) {
        img.dataset.fallbackStep = '1';
        img.src = `https://drive.google.com/thumbnail?id=${id}&sz=w1000`;
      } else if (step === 1) {
        img.dataset.fallbackStep = '2';
        img.src = `https://placehold.co/800x600/0B3C5D/F59E0B?text=${encodeURIComponent(label.replace(/\+/g, ' '))}`;
      }
    }

    function formatVND(num) {
      return num.toLocaleString('vi-VN') + 'đ';
    }

    /* ========== 3. RENDER CARD SẢN PHẨM CHUẨN FLATSOME (CHỮ NHỎ, KHÔNG TRÀN, % GIẢM GIÁ GÓC TRÁI TRÊN) ========== */
    function buildFlatsomeCardHTML(item) {
      return `
        <article class="flatsome-card group">
          <div class="relative w-full aspect-[4/3] bg-slate-100 overflow-hidden cursor-pointer" onclick="openItemDetail('${item.id}')">
            <span class="flatsome-sale-badge">-${item.discount}%</span>
            <img
              src="${getDriveImageUrl(item.driveId, 800)}"
              alt="${item.name}"
              data-drive-id="${item.driveId}"
              data-fallback-label="${item.categoryLabel}"
              onerror="handleDriveImageError(this)"
              loading="lazy"
              class="w-full h-full object-cover object-center group-hover:scale-105 transition-transform duration-300"
            />
          </div>

          <div class="p-2.5 sm:p-3.5 flex flex-col flex-1 justify-between">
            <div>
              <p class="text-[10px] sm:text-[11px] uppercase tracking-wider text-slate-400 font-medium mb-1">
                ${item.categoryLabel}
              </p>
              <h3
                onclick="openItemDetail('${item.id}')"
                class="text-[12px] sm:text-[13.5px] font-medium text-slate-800 hover:text-brand-primary leading-snug break-words cursor-pointer mb-2"
              >
                ${item.name}
              </h3>
            </div>

            <div class="pt-1 border-t border-slate-100">
              <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5 mb-2.5">
                <span class="text-[10.5px] sm:text-xs text-slate-400 line-through">${formatVND(item.oldPrice)}</span>
                <span class="text-[13px] sm:text-[15px] font-bold text-brand-primary">${formatVND(item.price)}</span>
                <span class="text-[10px] sm:text-[11px] text-slate-500">${item.unit}</span>
              </div>

              <div class="flex items-center gap-1.5">
                <button
                  type="button"
                  onclick="addToCart('${item.id}')"
                  class="flex-1 py-1.5 sm:py-2 px-2 rounded bg-brand-primary hover:bg-brand-mid text-white text-[11px] sm:text-xs font-semibold transition-colors text-center"
                >
                  <i class="fa-solid fa-cart-plus mr-1 hidden sm:inline"></i>Đặt dịch vụ
                </button>
                <button
                  type="button"
                  onclick="openItemDetail('${item.id}')"
                  aria-label="Xem chi tiết"
                  class="py-1.5 sm:py-2 px-2.5 rounded border border-slate-200 hover:border-brand-primary text-slate-600 hover:text-brand-primary text-[11px] sm:text-xs transition-colors"
                >
                  <i class="fa-regular fa-eye"></i>
                </button>
              </div>
            </div>
          </div>
        </article>
      `;
    }

    function renderServices(cat = 'all') {
      const container = document.getElementById('servicesGrid');
      const filtered = cat === 'all' ? SERVICES : SERVICES.filter((s) => s.category === cat);
      container.innerHTML = filtered.map(buildFlatsomeCardHTML).join('');
    }

    function renderTruckPackages() {
      const container = document.getElementById('truckPackagesGrid');
      container.innerHTML = TRUCK_PACKAGES.map(buildFlatsomeCardHTML).join('');
    }

    function renderNews() {
      const container = document.getElementById('newsGrid');
      container.innerHTML = NEWS_ARTICLES.map((post) => `
        <article class="flatsome-card group">
          <div class="relative w-full aspect-[16/10] bg-slate-100 overflow-hidden cursor-pointer" onclick="openNewsDetail('${post.id}')">
            <img
              src="${getDriveImageUrl(post.driveId, 800)}"
              alt="${post.title}"
              data-drive-id="${post.driveId}"
              data-fallback-label="TIN+TUC"
              onerror="handleDriveImageError(this)"
              loading="lazy"
              class="w-full h-full object-cover object-center group-hover:scale-105 transition-transform duration-300"
            />
          </div>
          <div class="p-3.5 sm:p-4 flex flex-col flex-1 justify-between">
            <div>
              <div class="flex items-center gap-2 text-[11px] text-slate-400 mb-1.5">
                <span class="font-semibold text-brand-accentDark">${post.category}</span>
                <span>•</span>
                <span>${post.date}</span>
              </div>
              <h3
                onclick="openNewsDetail('${post.id}')"
                class="text-[13.5px] sm:text-sm font-bold text-slate-800 hover:text-brand-primary leading-snug cursor-pointer mb-2"
              >
                ${post.title}
              </h3>
              <p class="text-xs text-slate-600 leading-relaxed mb-3">${post.excerpt}</p>
            </div>
            <button
              type="button"
              onclick="openNewsDetail('${post.id}')"
              class="self-start text-xs font-semibold text-brand-primary hover:text-brand-accentDark transition-colors"
            >
              Đọc chi tiết <i class="fa-solid fa-arrow-right text-[10px] ml-1"></i>
            </button>
          </div>
        </article>
      `).join('');
    }

    /* ========== 4. LỌC DANH MỤC & CHUYỂN TAB BẢNG GIÁ ========== */
    function filterServicesByCat(cat) {
      renderServices(cat);
      document.querySelectorAll('.cat-pill').forEach((btn) => {
        const isActive = btn.dataset.cat === cat;
        btn.className = isActive
          ? 'cat-pill whitespace-nowrap flex-shrink-0 px-3 py-1.5 rounded-md text-[11.5px] sm:text-[12.5px] font-semibold bg-brand-primary text-white border border-brand-primary transition-colors'
          : 'cat-pill whitespace-nowrap flex-shrink-0 px-3 py-1.5 rounded-md text-[11.5px] sm:text-[12.5px] font-medium bg-white text-slate-700 border border-slate-200 hover:border-brand-primary hover:text-brand-primary transition-colors';
      });
    }

    function switchPriceTab(tabName) {
      document.querySelectorAll('.price-panel').forEach((panel) => {
        panel.classList.toggle('hidden', panel.id !== `pricePanel-${tabName}`);
      });

      document.querySelectorAll('.price-tab-btn').forEach((btn) => {
        const active = btn.dataset.priceTab === tabName;
        btn.className = active
          ? 'price-tab-btn px-3.5 py-2 rounded-md text-xs sm:text-sm font-semibold bg-brand-primary text-white shadow-sm transition-colors'
          : 'price-tab-btn px-3.5 py-2 rounded-md text-xs sm:text-sm font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-primary transition-colors';
      });
    }

    /* ========== 5. HERO BANNER SLIDER TỰ TRƯỢT 3 GIÂY + HỖ TRỢ VUỐT ĐIỆN THOẠI ========== */
    let currentBannerIndex = 0;
    const totalBanners = 2;
    let bannerTimer = null;

    function updateBannerPosition() {
      const track = document.getElementById('heroBannerTrack');
      track.style.transform = `translateX(-${currentBannerIndex * 100}%)`;

      document.querySelectorAll('.banner-dot').forEach((dot, idx) => {
        if (idx === currentBannerIndex) {
          dot.classList.remove('w-2.5', 'bg-white/50');
          dot.classList.add('w-6', 'bg-brand-accent');
        } else {
          dot.classList.remove('w-6', 'bg-brand-accent');
          dot.classList.add('w-2.5', 'bg-white/50');
        }
      });
    }

    function nextBannerSlide() {
      currentBannerIndex = (currentBannerIndex + 1) % totalBanners;
      updateBannerPosition();
      restartBannerAutoSlide();
    }

    function prevBannerSlide() {
      currentBannerIndex = (currentBannerIndex - 1 + totalBanners) % totalBanners;
      updateBannerPosition();
      restartBannerAutoSlide();
    }

    function goToBannerSlide(index) {
      currentBannerIndex = index;
      updateBannerPosition();
      restartBannerAutoSlide();
    }

    function restartBannerAutoSlide() {
      if (bannerTimer) clearInterval(bannerTimer);
      bannerTimer = setInterval(() => {
        currentBannerIndex = (currentBannerIndex + 1) % totalBanners;
        updateBannerPosition();
      }, 3000); // Tự trượt sau mỗi 3 giây
    }

    function initBannerTouchSwipe() {
      const hero = document.getElementById('heroBanner');
      let touchStartX = 0;
      let touchEndX = 0;

      hero.addEventListener('touchstart', (e) => {
        touchStartX = e.changedTouches[0].screenX;
      }, { passive: true });

      hero.addEventListener('touchend', (e) => {
        touchEndX = e.changedTouches[0].screenX;
        const diff = touchStartX - touchEndX;
        if (Math.abs(diff) > 40) {
          if (diff > 0) nextBannerSlide();
          else prevBannerSlide();
        }
      }, { passive: true });
    }

    /* ========== 6. GIỎ DỊCH VỤ (CART DRAWER) ========== */
    let cart = [];

    function findCatalogItem(id) {
      return [...SERVICES, ...TRUCK_PACKAGES].find((item) => item.id === id);
    }

    function addToCart(id) {
      const item = findCatalogItem(id);
      if (!item) return;

      const existing = cart.find((c) => c.id === id);
      if (existing) existing.qty += 1;
      else cart.push({ ...item, qty: 1 });

      renderCart();
      showToast(`Đã thêm "${item.name}" vào giỏ dịch vụ`);
    }

    function updateCartQty(id, delta) {
      const item = cart.find((c) => c.id === id);
      if (!item) return;
      item.qty += delta;
      if (item.qty <= 0) cart = cart.filter((c) => c.id !== id);
      renderCart();
    }

    function renderCart() {
      const badge = document.getElementById('cartCountBadge');
      const container = document.getElementById('cartItemsContainer');
      const totalText = document.getElementById('cartTotalText');

      const totalQty = cart.reduce((sum, i) => sum + i.qty, 0);
      const totalAmount = cart.reduce((sum, i) => sum + i.price * i.qty, 0);

      badge.textContent = totalQty;
      totalText.textContent = formatVND(totalAmount);

      if (cart.length === 0) {
        container.innerHTML = `
          <div class="text-center py-10 text-slate-400">
            <i class="fa-solid fa-bag-shopping text-3xl mb-2 opacity-40"></i>
            <p class="text-xs sm:text-sm">Chưa có dịch vụ nào được chọn.</p>
          </div>
        `;
        return;
      }

      container.innerHTML = cart.map((item) => `
        <div class="flex items-start gap-3 p-2.5 rounded-md border border-slate-200 bg-white">
          <img
            src="${getDriveImageUrl(item.driveId, 240)}"
            alt="${item.name}"
            data-drive-id="${item.driveId}"
            data-fallback-label="DV"
            onerror="handleDriveImageError(this)"
            class="w-14 h-14 rounded object-cover flex-shrink-0"
          />
          <div class="flex-1 min-w-0">
            <p class="text-xs font-semibold text-slate-800 leading-snug mb-1">${item.name}</p>
            <p class="text-xs font-bold text-brand-primary mb-2">${formatVND(item.price)}</p>
            <div class="flex items-center gap-2">
              <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">-</button>
              <span class="text-xs font-semibold">${item.qty}</span>
              <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">+</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    function toggleCartDrawer(open) {
      const drawer = document.getElementById('cartDrawer');
      const backdrop = document.getElementById('cartBackdrop');
      if (open) {
        backdrop.classList.remove('hidden');
        drawer.classList.remove('translate-x-full');
      } else {
        backdrop.classList.add('hidden');
        drawer.classList.add('translate-x-full');
      }
    }

    function proceedCartToQuote() {
      toggleCartDrawer(false);
      if (cart.length > 0) {
        const summary = cart.map((i) => `${i.name} (x${i.qty})`).join('; ');
        const noteEl = document.getElementById('qNote');
        noteEl.value = `Dịch vụ đã chọn: ${summary}`;
      }
      document.getElementById('bao-gia-nhanh').scrollIntoView({ behavior: 'smooth' });
      showToast('Đã điền dịch vụ vào form báo giá nhanh');
    }

    /* ========== 7. TÌM KIẾM NHANH TRÊN HEADER ========== */
    function initHeaderSearch() {
      const input = document.getElementById('headerSearchInput');
      const box = document.getElementById('searchSuggestions');

      input.addEventListener('input', () => {
        const kw = input.value.trim().toLowerCase();
        if (!kw) {
          box.classList.add('hidden');
          box.innerHTML = '';
          return;
        }

        const matchedItems = [...SERVICES, ...TRUCK_PACKAGES].filter(
          (i) => i.name.toLowerCase().includes(kw) || i.categoryLabel.toLowerCase().includes(kw)
        );
        const matchedNews = NEWS_ARTICLES.filter((n) => n.title.toLowerCase().includes(kw));

        if (matchedItems.length === 0 && matchedNews.length === 0) {
          box.innerHTML = `<div class="p-3 text-xs text-slate-500">Không tìm thấy dịch vụ phù hợp với "${input.value}".</div>`;
          box.classList.remove('hidden');
          return;
        }

        box.innerHTML = [
          ...matchedItems.map((i) => `
            <button type="button" onclick="openItemDetail('${i.id}'); document.getElementById('searchSuggestions').classList.add('hidden');" class="w-full text-left flex items-center gap-2.5 p-2.5 hover:bg-slate-50 border-b border-slate-100">
              <img src="${getDriveImageUrl(i.driveId, 160)}" data-drive-id="${i.driveId}" onerror="handleDriveImageError(this)" class="w-10 h-10 rounded object-cover flex-shrink-0" />
              <div class="min-w-0 flex-1">
                <p class="text-xs font-semibold text-slate-800 leading-snug">${i.name}</p>
                <p class="text-[11px] font-bold text-brand-primary">${formatVND(i.price)} <span class="text-slate-400 font-normal">${i.unit}</span></p>
              </div>
            </button>
          `),
          ...matchedNews.map((n) => `
            <button type="button" onclick="openNewsDetail('${n.id}'); document.getElementById('searchSuggestions').classList.add('hidden');" class="w-full text-left flex items-center gap-2.5 p-2.5 hover:bg-slate-50 border-b border-slate-100">
              <span class="w-10 h-10 rounded bg-brand-light text-brand-primary flex items-center justify-center flex-shrink-0"><i class="fa-regular fa-newspaper"></i></span>
              <div class="min-w-0 flex-1">
                <p class="text-xs font-semibold text-slate-800 leading-snug">${n.title}</p>
                <p class="text-[10.5px] text-slate-400">Tin tức • ${n.date}</p>
              </div>
            </button>
          `)
        ].join('');

        box.classList.remove('hidden');
      });

      document.addEventListener('click', (e) => {
        if (!e.target.closest('#headerSearchForm') && !e.target.closest('#searchSuggestions')) {
          box.classList.add('hidden');
        }
      });
    }

    function handleSearchSubmit(e) {
      e.preventDefault();
      const kw = document.getElementById('headerSearchInput').value.trim().toLowerCase();
      document.getElementById('searchSuggestions').classList.add('hidden');
      if (!kw) return;
      document.getElementById('dich-vu').scrollIntoView({ behavior: 'smooth' });
      const filtered = SERVICES.filter(
        (s) => s.name.toLowerCase().includes(kw) || s.desc.toLowerCase().includes(kw) || s.categoryLabel.toLowerCase().includes(kw)
      );
      const container = document.getElementById('servicesGrid');
      if (filtered.length > 0) {
        container.innerHTML = filtered.map(buildFlatsomeCardHTML).join('');
      } else {
        renderServices('all');
        showToast('Hiển thị tất cả dịch vụ hiện có của ĐÀ NẴNG Moving');
      }
    }

    /* ========== 8. MODAL XEM CHI TIẾT DỊCH VỤ & BÀI VIẾT ========== */
    function openItemDetail(id) {
      const item = findCatalogItem(id);
      if (!item) return;

      document.getElementById('modalTitle').textContent = item.name;
      document.getElementById('modalBody').innerHTML = `
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 items-start">
          <div class="relative rounded-md overflow-hidden border border-slate-200">
            <span class="flatsome-sale-badge">-${item.discount}%</span>
            <img
              src="${getDriveImageUrl(item.driveId, 900)}"
              alt="${item.name}"
              data-drive-id="${item.driveId}"
              onerror="handleDriveImageError(this)"
              class="w-full aspect-[4/3] object-cover"
            />
          </div>
          <div class="space-y-3">
            <span class="inline-block text-[11px] font-semibold uppercase tracking-wide text-brand-accentDark">${item.categoryLabel}</span>
            <div class="flex items-baseline gap-2">
              <span class="text-sm text-slate-400 line-through">${formatVND(item.oldPrice)}</span>
              <span class="text-xl font-extrabold text-brand-primary">${formatVND(item.price)}</span>
              <span class="text-xs text-slate-500">${item.unit}</span>
            </div>
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">${item.desc}</p>
            <ul class="text-xs text-slate-600 space-y-1.5 list-none p-0 m-0">
              <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Có mặt nhanh sau 20 - 30 phút nội thành Đà Nẵng</li>
              <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Báo giá trọn gói trước khi làm, không phát sinh</li>
              <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Hỗ trợ 24/7 qua Hotline / Zalo: 0707.751.751</li>
            </ul>
            <div class="flex flex-wrap gap-2 pt-2">
              <button type="button" onclick="addToCart('${item.id}'); closeDetailModal();" class="flex-1 py-2.5 px-4 rounded-md bg-brand-primary hover:bg-brand-mid text-white text-xs sm:text-sm font-bold">
                Thêm vào giỏ dịch vụ
              </button>
              <a href="tel:0707751751" class="py-2.5 px-4 rounded-md bg-brand-accent hover:bg-brand-accentDark text-brand-dark text-xs sm:text-sm font-bold">
                Gọi 0707.751.751
              </a>
            </div>
          </div>
        </div>
      `;

      const modal = document.getElementById('detailModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function openNewsDetail(id) {
      const post = NEWS_ARTICLES.find((p) => p.id === id);
      if (!post) return;

      document.getElementById('modalTitle').textContent = post.title;
      document.getElementById('modalBody').innerHTML = `
        <div class="space-y-4">
          <div class="text-xs text-slate-500 flex items-center gap-2">
            <span class="font-semibold text-brand-accentDark">${post.category}</span>
            <span>•</span>
            <span>${post.date}</span>
          </div>
          <img
            src="${getDriveImageUrl(post.driveId, 1000)}"
            alt="${post.title}"
            data-drive-id="${post.driveId}"
            onerror="handleDriveImageError(this)"
            class="w-full max-h-[320px] object-cover rounded-md border border-slate-200"
          />
          <div class="text-xs sm:text-sm text-slate-700 leading-relaxed">${post.content}</div>
          <div class="pt-3 border-t border-slate-200 flex items-center justify-between flex-wrap gap-2">
            <span class="text-xs font-semibold text-brand-primary">Cần tư vấn chuyển nhà nhanh? Gọi 0707.751.751</span>
            <a href="#bao-gia-nhanh" onclick="closeDetailModal()" class="px-4 py-2 rounded-md bg-brand-accent text-brand-dark text-xs font-bold">Nhận báo giá ngay</a>
          </div>
        </div>
      `;

      const modal = document.getElementById('detailModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeDetailModal() {
      const modal = document.getElementById('detailModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    /* ========== 9. XỬ LÝ FORM YÊU CẦU & BÁO GIÁ (KHÔNG DÙNG ALERT) ========== */
    function handleQuoteSubmit(e) {
      e.preventDefault();
      const name = document.getElementById('qName').value.trim();
      const phone = document.getElementById('qPhone').value.trim();
      const service = document.getElementById('qService').value;
      const from = document.getElementById('qFrom').value.trim() || 'Đà Nẵng';
      const to = document.getElementById('qTo').value.trim() || 'Đà Nẵng';

      const feedback = document.getElementById('quoteFeedback');
      feedback.innerHTML = `
        <p class="font-bold mb-1"><i class="fa-solid fa-circle-check mr-1"></i>Đã gửi yêu cầu báo giá thành công!</p>
        <p>Cảm ơn <strong>${name}</strong> (${phone}). ĐÀ NẴNG Moving đã tiếp nhận yêu cầu <strong>${service}</strong> (${from} → ${to}) và sẽ gọi lại báo giá trong 5 phút. Cần gấp vui lòng gọi <a href="tel:0707751751" class="underline font-bold">0707.751.751</a>.</p>
      `;
      feedback.classList.remove('hidden');
      e.target.reset();
      showToast('Gửi yêu cầu báo giá thành công!');
    }

    /* ========== 10. MOBILE MENU & TOAST ========== */
    function toggleMobileMenu(open) {
      const drawer = document.getElementById('mobileDrawer');
      const backdrop = document.getElementById('mobileDrawerBackdrop');
      if (open) {
        backdrop.classList.remove('hidden');
        drawer.classList.remove('-translate-x-full');
      } else {
        backdrop.classList.add('hidden');
        drawer.classList.add('-translate-x-full');
      }
    }

    function toggleMobileSubmenu(id, btn) {
      const el = document.getElementById(id);
      const icon = btn.querySelector('i');
      el.classList.toggle('hidden');
      icon.classList.toggle('rotate-180');
    }

    let toastTimer = null;
    function showToast(msg) {
      const box = document.getElementById('toastBox');
      box.textContent = msg;
      box.classList.remove('hidden');
      if (toastTimer) clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        box.classList.add('hidden');
      }, 2800);
    }

    /* ========== KHỞI TẠO KHI TRANG TẢI XONG ========== */
    document.addEventListener('DOMContentLoaded', () => {
      try {
        renderServices('all');
        renderTruckPackages();
        renderNews();
        renderCart();
        initHeaderSearch();
        initBannerTouchSwipe();
        restartBannerAutoSlide();

        document.getElementById('mobileMenuBtn').addEventListener('click', () => toggleMobileMenu(true));
      } catch (err) {
        console.error('Lỗi khởi tạo giao diện ĐÀ NẴNG Moving:', err);
      }
    });
  </script>
</body>
</html>
