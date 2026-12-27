<html lang="vi" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>Quảng Cáo Chí Ngọc Đà Nẵng | Thiết Kế & Thi Công Bảng Hiệu Chuyên Nghiệp</title>
  <meta name="description" content="CÔNG TY TNHH MTV TM VÀ DV QUẢNG CÁO CHÍ NGỌC - Chuyên thiết kế, thi công bảng hiệu chữ nổi Mica, Inox, hộp đèn hút nổi, LED ma trận, Neon Sign, mặt dựng Alu tại 134 Lê Độ, Thanh Khê, Đà Nẵng. Hotline: 0903.318.354." />
  <meta name="keywords" content="quangcaochingoc.com, Quảng Cáo Chí Ngọc, làm bảng hiệu Đà Nẵng, chữ nổi mica, chữ nổi inox, hộp đèn hút nổi, mặt dựng Alu, 134 Lê Độ Thanh Khê Đà Nẵng" />

  <!-- Meta Open Graph & Thumbnail Chia Sẻ Link (Sử dụng Logo Công Ty) -->
  <meta property="og:type" content="website" />
  <meta property="og:url" content="https://quangcaochingoc.com/" />
  <meta property="og:title" content="CÔNG TY TNHH MTV TM VÀ DV QUẢNG CÁO CHÍ NGỌC - quangcaochingoc.com" />
  <meta property="og:description" content="Thiết kế & thi công bảng hiệu quảng cáo, chữ nổi Mica - Inox, hộp đèn, LED, mặt dựng Alu uy tín tại 134 Lê Độ, Thanh Khê, Đà Nẵng. Hotline: 0903.318.354." />
  <meta property="og:image" content="https://drive.google.com/thumbnail?id=1ajmB87Dh4JZ07mbIamv_3h6O2YIcLAXZ&sz=w1000" />
  <meta property="og:image:width" content="1000" />
  <meta property="og:image:height" content="1000" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="CÔNG TY TNHH MTV TM VÀ DV QUẢNG CÁO CHÍ NGỌC" />
  <meta name="twitter:description" content="Thi công bảng hiệu quảng cáo chuyên nghiệp tại Đà Nẵng - Hotline: 0903.318.354" />
  <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1ajmB87Dh4JZ07mbIamv_3h6O2YIcLAXZ&sz=w1000" />
  <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1ajmB87Dh4JZ07mbIamv_3h6O2YIcLAXZ&sz=w256" />

  <!-- Google Fonts: Inter chuẩn giao diện hiện đại Flatsome -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet" />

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
              primary: '#C8102E',     /* Đỏ thương hiệu quảng cáo nổi bật theo logo */
              dark: '#9E0B23',        /* Đỏ đậm hover */
              navy: '#122649',        /* Xanh navy chuyên nghiệp */
              navyLight: '#1E3A6E',
              gold: '#F59E0B',        /* Vàng kim loại điểm nhấn */
              surface: '#F8FAFC',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Đảm bảo tuyệt đối không tràn viền ngang, không lệch sang phải */
    *, *::before, *::after {
      box-sizing: border-box;
    }
    html, body {
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      margin: 0;
      padding: 0;
      font-family: 'Inter', sans-serif;
      background-color: #ffffff;
      color: #1f2937;
    }

    /* Chiều ngang giao diện máy tính đúng 98% màn hình, điện thoại full chuẩn gọn */
    .flatsome-container {
      width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 10px;
      padding-right: 10px;
    }
    @media (min-width: 1024px) {
      .flatsome-container {
        width: 98%;
        max-width: 98%;
        padding-left: 0;
        padding-right: 0;
      }
    }

    /* Tỷ lệ Banner chính xác theo yêu cầu:
       - Điện thoại: 300 x 250 px (aspect-ratio: 300 / 250)
       - Máy tính: 1920 x 1000 px (aspect-ratio: 1920 / 1000) */
    .hero-banner-stage {
      position: relative;
      width: 100%;
      aspect-ratio: 300 / 250;
      overflow: hidden;
    }
    @media (min-width: 768px) {
      .hero-banner-stage {
        aspect-ratio: 1920 / 1000;
      }
    }

    /* Hiệu ứng chuyển slide mượt mà */
    .banner-slide {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      opacity: 0;
      visibility: hidden;
      transition: opacity 0.65s ease-in-out, visibility 0.65s ease-in-out;
      z-index: 1;
    }
    .banner-slide.active {
      opacity: 1;
      visibility: visible;
      z-index: 2;
    }

    /* Tiêu đề Section chuẩn Flatsome (Section Title) */
    .flatsome-section-title {
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid #e5e7eb;
      margin-bottom: 1rem;
      padding-bottom: 0.45rem;
    }
    .flatsome-section-title h2 {
      position: relative;
      display: inline-block;
      margin: 0;
    }
    .flatsome-section-title h2::after {
      content: "";
      position: absolute;
      left: 0;
      bottom: -0.58rem;
      width: 100%;
      height: 2px;
      background-color: #C8102E;
    }

    /* Dropdown Menu chuẩn Flatsome */
    .nav-dropdown {
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: all 0.2s ease;
    }
    .nav-item:hover .nav-dropdown,
    .nav-item:focus-within .nav-dropdown {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    /* Hiệu ứng rung nhẹ cho nút Hotline nổi bật */
    @keyframes pulseRing {
      0% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(200, 16, 46, 0.55); }
      70% { transform: scale(1); box-shadow: 0 0 0 12px rgba(200, 16, 46, 0); }
      100% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(200, 16, 46, 0); }
    }
    .hotline-pulse {
      animation: pulseRing 2s infinite;
    }

    /* Ẩn scrollbar ngang thanh lọc danh mục trên mobile */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body class="bg-white text-gray-800 antialiased">

  <!-- ==================== HEADER CHUẨN FLATSOME (2 HÀNG: TRÊN LOGO-TÌM KIẾM-GIỎ HÀNG | DƯỚI DANH MỤC) ==================== -->
  <header id="top" class="sticky top-0 z-40 bg-white shadow-sm border-b border-gray-200 w-full">

    <!-- HÀNG TRÊN: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng (Không có nút gọi ngay để tránh tràn viền) -->
    <div class="bg-white py-2 sm:py-2.5 border-b border-gray-100">
      <div class="flatsome-container flex items-center justify-between gap-2 sm:gap-4">

        <!-- Nút mở menu trên điện thoại -->
        <button
          id="mobileMenuBtn"
          type="button"
          aria-label="Mở danh mục"
          class="lg:hidden flex items-center justify-center w-9 h-9 rounded-lg border border-gray-200 text-brand-navy hover:bg-gray-50 shrink-0"
        >
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
        </button>

        <!-- Logo Công Ty (Chỉnh gọn nhỏ lại) -->
        <a href="#top" class="flex items-center gap-2 shrink-0 min-w-0">
          <img
            src="https://drive.google.com/thumbnail?id=1ajmB87Dh4JZ07mbIamv_3h6O2YIcLAXZ&sz=w400"
            data-drive-id="1ajmB87Dh4JZ07mbIamv_3h6O2YIcLAXZ"
            data-label="Logo Chí Ngọc"
            onerror="imgFallback(this)"
            alt="Logo Quảng Cáo Chí Ngọc"
            class="h-9 sm:h-11 w-auto max-w-[125px] sm:max-w-[165px] object-contain rounded"
          />
          <div class="hidden xl:flex flex-col leading-tight">
            <span class="text-[13px] font-extrabold text-brand-primary tracking-tight uppercase">QUẢNG CÁO CHÍ NGỌC</span>
            <span class="text-[10.5px] font-medium text-gray-500">quangcaochingoc.com</span>
          </div>
        </a>

        <!-- Ô Tìm Kiếm Sản Phẩm (Chuẩn Flatsome Live Search) -->
        <div class="relative flex-1 max-w-2xl mx-1 sm:mx-4">
          <div class="flex items-center w-full bg-gray-50 border border-gray-300 rounded-full overflow-hidden focus-within:border-brand-primary focus-within:ring-2 focus-within:ring-brand-primary/15 transition">
            <input
              id="headerSearchInput"
              type="text"
              placeholder="Tìm bảng hiệu chữ nổi, hộp đèn, LED, Alu..."
              autocomplete="off"
              class="w-full bg-transparent px-3 sm:px-4 py-1.5 sm:py-2 text-xs sm:text-sm text-gray-800 placeholder-gray-400 focus:outline-none"
            />
            <button
              id="headerSearchBtn"
              type="button"
              aria-label="Tìm kiếm"
              class="bg-brand-primary hover:bg-brand-dark text-white px-3 sm:px-4 py-1.5 sm:py-2 flex items-center justify-center shrink-0 transition"
            >
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 1010.5 18a7.5 7.5 0 006.15-3.35z" />
              </svg>
            </button>
          </div>

          <!-- Kết quả tìm kiếm nhanh -->
          <div
            id="searchDropdown"
            class="hidden absolute left-0 right-0 top-full mt-1.5 bg-white rounded-xl shadow-xl border border-gray-200 max-h-80 overflow-y-auto z-50 divide-y divide-gray-100"
          ></div>
        </div>

        <!-- Nút Giỏ Hàng (Báo giá) Chuẩn Flatsome -->
        <button
          id="openCartBtn"
          type="button"
          aria-label="Giỏ hàng báo giá"
          class="relative flex items-center gap-1.5 sm:gap-2 px-2.5 sm:px-3.5 py-1.5 sm:py-2 rounded-full border border-gray-200 hover:border-brand-primary text-brand-navy hover:text-brand-primary bg-white transition shrink-0"
        >
          <span class="hidden sm:inline text-xs font-semibold uppercase tracking-wide">Giỏ hàng</span>
          <div class="relative">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z" />
            </svg>
            <span
              id="cartBadgeCount"
              class="absolute -top-2 -right-2 min-w-[18px] h-[18px] px-1 rounded-full bg-brand-primary text-white text-[10px] font-bold flex items-center justify-center"
            >0</span>
          </div>
        </button>

      </div>
    </div>

    <!-- HÀNG DƯỚI: Thanh Danh Mục Trên Máy Tính (Chữ nhỏ gọn, viết liền trên 1 hàng, không xuống dòng từng danh mục) -->
    <nav class="hidden lg:block bg-brand-navy text-white">
      <div class="flatsome-container">
        <ul class="flex items-center justify-center flex-wrap xl:flex-nowrap gap-x-1 xl:gap-x-3 py-0 m-0 list-none">
          <li>
            <a href="#top" class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-primary transition">
              TRANG CHỦ
            </a>
          </li>
          <li>
            <a href="#gioi-thieu" class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-primary transition">
              GIỚI THIỆU
            </a>
          </li>

          <!-- Dropdown DỊCH VỤ / LOẠI BẢNG HIỆU -->
          <li class="relative nav-item">
            <a href="#dich-vu" class="flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-primary transition">
              <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
              <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
              </svg>
            </a>
            <!-- Menu xổ xuống chuẩn Flatsome -->
            <div class="nav-dropdown absolute left-0 top-full w-72 bg-white text-gray-800 shadow-xl rounded-b-xl border border-gray-200 py-1.5 z-50">
              <a href="#cat-chu-noi" class="block px-4 py-2 text-xs font-semibold hover:bg-red-50 hover:text-brand-primary border-b border-gray-100">Bảng hiệu chữ nổi</a>
              <a href="#cat-hop-den" class="block px-4 py-2 text-xs font-semibold hover:bg-red-50 hover:text-brand-primary border-b border-gray-100">Bảng hiệu hộp đèn</a>
              <a href="#cat-den-led" class="block px-4 py-2 text-xs font-semibold hover:bg-red-50 hover:text-brand-primary border-b border-gray-100">Bảng hiệu đèn LED &amp; Điện tử</a>
              <a href="#cat-mat-dung" class="block px-4 py-2 text-xs font-semibold hover:bg-red-50 hover:text-brand-primary border-b border-gray-100">Mặt dựng &amp; Trang trí nội ngoại thất</a>
              <a href="#cat-nganh-nghe" class="block px-4 py-2 text-xs font-semibold hover:bg-red-50 hover:text-brand-primary">Dịch vụ theo ngành nghề</a>
            </div>
          </li>

          <li>
            <a href="#du-an" class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-primary transition">
              DỰ ÁN ĐÃ LÀM
            </a>
          </li>
          <li>
            <a href="#bang-gia" class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-primary transition">
              BẢNG GIÁ
            </a>
          </li>
          <li>
            <a href="#tin-tuc" class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-primary transition">
              TIN TỨC
            </a>
          </li>
          <li>
            <a href="#lien-he" class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-primary transition">
              LIÊN HỆ
            </a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- Thanh Danh Mục Trượt Ngang Gọn Đẹp Trên Điện Thoại -->
    <div class="lg:hidden bg-brand-navy text-white border-t border-white/10">
      <div class="flex items-center overflow-x-auto no-scrollbar px-2 py-1.5 gap-1">
        <a href="#top" class="px-2.5 py-1 rounded text-[11px] font-semibold uppercase whitespace-nowrap hover:bg-brand-primary">Trang chủ</a>
        <a href="#gioi-thieu" class="px-2.5 py-1 rounded text-[11px] font-semibold uppercase whitespace-nowrap hover:bg-brand-primary">Giới thiệu</a>
        <a href="#dich-vu" class="px-2.5 py-1 rounded text-[11px] font-semibold uppercase whitespace-nowrap hover:bg-brand-primary">Loại bảng hiệu</a>
        <a href="#du-an" class="px-2.5 py-1 rounded text-[11px] font-semibold uppercase whitespace-nowrap hover:bg-brand-primary">Dự án</a>
        <a href="#bang-gia" class="px-2.5 py-1 rounded text-[11px] font-semibold uppercase whitespace-nowrap hover:bg-brand-primary">Bảng giá</a>
        <a href="#tin-tuc" class="px-2.5 py-1 rounded text-[11px] font-semibold uppercase whitespace-nowrap hover:bg-brand-primary">Tin tức</a>
        <a href="#lien-he" class="px-2.5 py-1 rounded text-[11px] font-semibold uppercase whitespace-nowrap hover:bg-brand-primary">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- ==================== MOBILE DRAWER MENU ==================== -->
  <div id="mobileDrawerOverlay" class="fixed inset-0 bg-black/50 z-50 hidden opacity-0 transition-opacity duration-200"></div>
  <aside id="mobileDrawer" class="fixed top-0 left-0 h-full w-72 max-w-[85vw] bg-white z-50 shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col">
    <div class="flex items-center justify-between p-4 border-b border-gray-200 bg-brand-navy text-white">
      <div class="flex items-center gap-2">
        <img
          src="https://drive.google.com/thumbnail?id=1ajmB87Dh4JZ07mbIamv_3h6O2YIcLAXZ&sz=w256"
          data-drive-id="1ajmB87Dh4JZ07mbIamv_3h6O2YIcLAXZ"
          data-label="Chí Ngọc"
          onerror="imgFallback(this)"
          alt="Logo"
          class="h-8 w-auto bg-white rounded p-0.5 object-contain"
        />
        <span class="text-xs font-bold uppercase tracking-wide">Quảng Cáo Chí Ngọc</span>
      </div>
      <button id="closeMobileMenuBtn" type="button" aria-label="Đóng menu" class="p-1.5 rounded-lg hover:bg-white/10">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>

    <div class="flex-1 overflow-y-auto py-2">
      <a href="#top" class="mobile-nav-link block px-4 py-2.5 text-xs font-bold uppercase text-gray-800 border-b border-gray-100 hover:text-brand-primary">TRANG CHỦ</a>
      <a href="#gioi-thieu" class="mobile-nav-link block px-4 py-2.5 text-xs font-bold uppercase text-gray-800 border-b border-gray-100 hover:text-brand-primary">GIỚI THIỆU</a>

      <!-- Danh mục con dịch vụ -->
      <div class="border-b border-gray-100">
        <button id="mobileSubToggle" type="button" class="w-full flex items-center justify-between px-4 py-2.5 text-xs font-bold uppercase text-brand-primary">
          <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
          <svg id="mobileSubArrow" class="w-4 h-4 transition-transform rotate-180" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
          </svg>
        </button>
        <div id="mobileSubList" class="bg-gray-50 pl-6 pr-4 py-1 space-y-1">
          <a href="#cat-chu-noi" class="mobile-nav-link block py-1.5 text-xs text-gray-700 hover:text-brand-primary">• Bảng hiệu chữ nổi</a>
          <a href="#cat-hop-den" class="mobile-nav-link block py-1.5 text-xs text-gray-700 hover:text-brand-primary">• Bảng hiệu hộp đèn</a>
          <a href="#cat-den-led" class="mobile-nav-link block py-1.5 text-xs text-gray-700 hover:text-brand-primary">• Bảng hiệu đèn LED &amp; Điện tử</a>
          <a href="#cat-mat-dung" class="mobile-nav-link block py-1.5 text-xs text-gray-700 hover:text-brand-primary">• Mặt dựng &amp; Trang trí nội ngoại thất</a>
          <a href="#cat-nganh-nghe" class="mobile-nav-link block py-1.5 text-xs text-gray-700 hover:text-brand-primary">• Dịch vụ theo ngành nghề</a>
        </div>
      </div>

      <a href="#du-an" class="mobile-nav-link block px-4 py-2.5 text-xs font-bold uppercase text-gray-800 border-b border-gray-100 hover:text-brand-primary">DỰ ÁN ĐÃ LÀM</a>
      <a href="#bang-gia" class="mobile-nav-link block px-4 py-2.5 text-xs font-bold uppercase text-gray-800 border-b border-gray-100 hover:text-brand-primary">BẢNG GIÁ</a>
      <a href="#tin-tuc" class="mobile-nav-link block px-4 py-2.5 text-xs font-bold uppercase text-gray-800 border-b border-gray-100 hover:text-brand-primary">TIN TỨC</a>
      <a href="#lien-he" class="mobile-nav-link block px-4 py-2.5 text-xs font-bold uppercase text-gray-800 border-b border-gray-100 hover:text-brand-primary">LIÊN HỆ</a>
    </div>

    <div class="p-4 bg-gray-50 border-t border-gray-200 text-xs text-gray-600 space-y-1">
      <p class="font-bold text-brand-navy">134 Lê Độ, Thanh Khê, Đà Nẵng</p>
      <p>Hotline / Zalo: <a href="tel:0903318354" class="font-bold text-brand-primary">0903.318.354</a></p>
    </div>
  </aside>

  <!-- ==================== 2 BANNER TỰ TRƯỢT 3 GIÂY (PC: 1920x1000 | MOBILE: 300x250) ==================== -->
  <section class="w-full bg-gray-100 py-2 sm:py-3">
    <div class="flatsome-container">
      <div class="hero-banner-stage rounded-xl shadow-md bg-brand-navy select-none" id="heroSlider">

        <!-- BANNER 1 -->
        <div class="banner-slide active">
          <!-- Nền gradient + hình ảnh công trình thật nằm gọn trong banner -->
          <img
            src="https://drive.google.com/thumbnail?id=1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN&sz=w1600"
            data-drive-id="1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN"
            data-label="Quảng Cáo Chí Ngọc"
            onerror="imgFallback(this)"
            alt="Thi công bảng hiệu quảng cáo Chí Ngọc Đà Nẵng"
            class="absolute inset-0 w-full h-full object-cover object-center opacity-35"
          />
          <div class="absolute inset-0 bg-gradient-to-r from-[#0e1e3d]/95 via-[#122649]/85 to-[#C8102E]/75"></div>

          <!-- Nội dung Banner 1: Padding an toàn rộng, chữ nổi bật và cách xa viền cả PC & Mobile -->
          <div class="relative z-10 w-full h-full flex items-center justify-between px-7 py-6 sm:px-14 sm:py-10 md:px-20 md:py-14 lg:px-28 lg:py-16 gap-6">
            <div class="w-full md:w-7/12 flex flex-col justify-center space-y-2 sm:space-y-3 md:space-y-5">
              <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-amber-300">
                QUẢNG CÁO CHÍ NGỌC • ĐÀ NẴNG
              </p>
              <h1 class="text-[17px] leading-snug sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white drop-shadow">
                THIẾT KẾ &amp; THI CÔNG <span class="text-amber-400">BẢNG HIỆU QUẢNG CÁO</span> CHUYÊN NGHIỆP
              </h1>
              <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-gray-100 leading-relaxed max-w-xl">
                Chữ nổi Mica - Inox 304, Ốp mặt dựng Alu, Hộp đèn hút nổi &amp; Màn hình LED. Gia công trực tiếp tại xưởng — bảo hành dài hạn.
              </p>
              <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                <a href="#form-bao-gia" class="inline-flex items-center px-3.5 py-1.5 sm:px-6 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-[11px] sm:text-xs md:text-sm font-bold uppercase tracking-wide shadow-lg transition">
                  Nhận Báo Giá Ngay
                </a>
                <a href="#dich-vu" class="inline-flex items-center px-3.5 py-1.5 sm:px-6 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] sm:text-xs md:text-sm font-semibold uppercase tracking-wide transition">
                  Xem Sản Phẩm
                </a>
              </div>
            </div>

            <!-- Khung ảnh minh họa thực tế nằm gọn bên phải trên màn hình máy tính -->
            <div class="hidden md:flex md:w-5/12 justify-end items-center">
              <div class="w-full max-w-md aspect-[4/3] rounded-2xl overflow-hidden border-4 border-white/25 shadow-2xl bg-white/10">
                <img
                  src="https://drive.google.com/thumbnail?id=1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut&sz=w1000"
                  data-drive-id="1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut"
                  data-label="Chữ nổi Mica Inox"
                  onerror="imgFallback(this)"
                  alt="Chữ nổi mica vàng viền inox vàng gương"
                  class="w-full h-full object-cover"
                />
              </div>
            </div>
          </div>
        </div>

        <!-- BANNER 2 -->
        <div class="banner-slide">
          <img
            src="https://drive.google.com/thumbnail?id=1USMMiH87hI6eHzomjhOg3mscwjYdpV3t&sz=w1600"
            data-drive-id="1USMMiH87hI6eHzomjhOg3mscwjYdpV3t"
            data-label="Thi công LED & Hộp đèn"
            onerror="imgFallback(this)"
            alt="Màn hình LED và Hộp đèn quảng cáo Chí Ngọc"
            class="absolute inset-0 w-full h-full object-cover object-center opacity-30"
          />
          <div class="absolute inset-0 bg-gradient-to-r from-[#8b0b20]/95 via-[#122649]/90 to-[#0d1c36]/85"></div>

          <!-- Nội dung Banner 2: Padding rộng cách xa viền, không mất chữ trên mọi kích thước -->
          <div class="relative z-10 w-full h-full flex items-center justify-between px-7 py-6 sm:px-14 sm:py-10 md:px-20 md:py-14 lg:px-28 lg:py-16 gap-6">
            <div class="w-full md:w-7/12 flex flex-col justify-center space-y-2 sm:space-y-3 md:space-y-5">
              <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-amber-300">
                ƯU ĐÃI THI CÔNG TRỌN GÓI TẬN XƯỞNG
              </p>
              <h2 class="text-[17px] leading-snug sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white drop-shadow">
                HỘP ĐÈN HÚT NỔI, <span class="text-amber-400">ĐÈN LED NEON SIGN</span> &amp; BACKDROP VĂN PHÒNG
              </h2>
              <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-gray-100 leading-relaxed max-w-xl">
                Khảo sát tận nơi — Thiết kế 3D sắc nét cho Spa, Quán Cafe, Showroom, Công ty tại Đà Nẵng. Hotline: 0903.318.354.
              </p>
              <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                <a href="#du-an" class="inline-flex items-center px-3.5 py-1.5 sm:px-6 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-amber-500 hover:bg-amber-600 text-brand-navy text-[11px] sm:text-xs md:text-sm font-extrabold uppercase tracking-wide shadow-lg transition">
                  Xem Dự Án Thực Tế
                </a>
                <a href="#bang-gia" class="inline-flex items-center px-3.5 py-1.5 sm:px-6 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] sm:text-xs md:text-sm font-semibold uppercase tracking-wide transition">
                  Bảng Giá 2026
                </a>
              </div>
            </div>

            <!-- Khung ảnh minh họa thực tế trên màn hình máy tính -->
            <div class="hidden md:flex md:w-5/12 justify-end items-center">
              <div class="w-full max-w-md aspect-[4/3] rounded-2xl overflow-hidden border-4 border-white/25 shadow-2xl bg-white/10">
                <img
                  src="https://drive.google.com/thumbnail?id=1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z&sz=w1000"
                  data-drive-id="1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z"
                  data-label="Neon Sign LED"
                  onerror="imgFallback(this)"
                  alt="Thi công đèn Neon Sign LED"
                  class="w-full h-full object-cover"
                />
              </div>
            </div>
          </div>
        </div>

        <!-- Nút điều hướng Slide Trái / Phải (Nhỏ gọn sát mép, không che chữ) -->
        <button id="prevBannerBtn" type="button" aria-label="Banner trước" class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/30 hover:bg-brand-primary text-white flex items-center justify-center transition">
          <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
          </svg>
        </button>
        <button id="nextBannerBtn" type="button" aria-label="Banner kế tiếp" class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/30 hover:bg-brand-primary text-white flex items-center justify-center transition">
          <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
          </svg>
        </button>

        <!-- Dấu chấm chỉ báo Banner -->
        <div class="absolute bottom-2 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
          <button type="button" data-slide="0" aria-label="Banner 1" class="banner-dot w-6 h-1.5 rounded-full bg-amber-400 transition-all"></button>
          <button type="button" data-slide="1" aria-label="Banner 2" class="banner-dot w-2.5 h-1.5 rounded-full bg-white/50 hover:bg-white transition-all"></button>
        </div>

      </div>
    </div>
  </section>

  <!-- ==================== NỘI DUNG CHÍNH TRANG CHỦ ==================== -->
  <main class="w-full py-6 sm:py-8 space-y-10 sm:space-y-12">

    <!-- ==================== 1. GIỚI THIỆU CÔNG TY ==================== -->
    <section id="gioi-thieu" class="scroll-mt-28">
      <div class="flatsome-container">
        <div class="flatsome-section-title">
          <h2 class="text-sm sm:text-base md:text-lg font-extrabold uppercase text-brand-navy">
            GIỚI THIỆU QUẢNG CÁO CHÍ NGỌC
          </h2>
          <a href="#lien-he" class="text-[11px] sm:text-xs font-semibold text-brand-primary hover:underline whitespace-nowrap">
            Liên hệ xưởng →
          </a>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-12 gap-5 sm:gap-7 items-center bg-gray-50 border border-gray-200 rounded-xl p-4 sm:p-6">
          <!-- Ảnh công ty -->
          <div class="md:col-span-5">
            <div class="aspect-[16/10] w-full rounded-xl overflow-hidden shadow-sm border border-gray-200 bg-white">
              <img
                src="https://drive.google.com/thumbnail?id=1rV15xBF-4c8G5QBAfhc-niNqrf4Xg_Vz&sz=w1000"
                data-drive-id="1rV15xBF-4c8G5QBAfhc-niNqrf4Xg_Vz"
                data-label="Công Ty Quảng Cáo Chí Ngọc"
                onerror="imgFallback(this)"
                alt="CÔNG TY TNHH MTV TM VÀ DV QUẢNG CÁO CHÍ NGỌC"
                class="w-full h-full object-cover"
              />
            </div>
          </div>

          <!-- Thông tin giới thiệu ngắn gọn chuẩn UX Builder -->
          <div class="md:col-span-7 space-y-3">
            <h3 class="text-base sm:text-xl font-extrabold text-brand-primary leading-snug">
              CÔNG TY TNHH MTV TM VÀ DV QUẢNG CÁO CHÍ NGỌC
            </h3>
            <p class="text-xs sm:text-sm text-gray-700 leading-relaxed">
              Với nhiều năm kinh nghiệm trong lĩnh vực thiết kế và thi công bảng hiệu quảng cáo tại Đà Nẵng, <strong>Quảng Cáo Chí Ngọc</strong> trực tiếp gia công tại xưởng với hệ thống máy cắt CNC, Laser hiện đại, đảm bảo độ sắc nét, thẩm mỹ cao và giá thành tối ưu nhất cho khách hàng.
            </p>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 pt-1 text-xs sm:text-sm text-gray-700">
              <div class="bg-white p-3 rounded-lg border border-gray-200">
                <span class="font-bold text-brand-navy block">Địa chỉ xưởng &amp; VP:</span>
                <span>134 Lê Độ, Thanh Khê, Đà Nẵng</span>
              </div>
              <div class="bg-white p-3 rounded-lg border border-gray-200">
                <span class="font-bold text-brand-navy block">Hotline / Zalo tư vấn:</span>
                <a href="tel:0903318354" class="font-bold text-brand-primary">0903.318.354</a> — <span class="text-gray-500">quangcaochingoc.com</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== 2. DỊCH VỤ / LOẠI BẢNG HIỆU (CHUẨN THEME FLATSOME) ==================== -->
    <section id="dich-vu" class="scroll-mt-28">
      <div class="flatsome-container space-y-9">

        <!-- Thanh Chọn Nhanh Danh Mục (Chữ nhỏ gọn, không xuống dòng từng danh mục) -->
        <div class="bg-gray-50 border border-gray-200 rounded-xl p-2.5 sm:p-3">
          <div class="flex items-center gap-1.5 sm:gap-2 overflow-x-auto no-scrollbar">
            <button type="button" data-filter="all" class="cat-filter-btn active px-3 py-1.5 rounded-lg text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-brand-primary text-white transition">
              Tất cả dịch vụ
            </button>
            <button type="button" data-filter="chu-noi" class="cat-filter-btn px-3 py-1.5 rounded-lg text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-white text-gray-700 border border-gray-200 hover:border-brand-primary hover:text-brand-primary transition">
              Bảng hiệu chữ nổi
            </button>
            <button type="button" data-filter="hop-den" class="cat-filter-btn px-3 py-1.5 rounded-lg text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-white text-gray-700 border border-gray-200 hover:border-brand-primary hover:text-brand-primary transition">
              Bảng hiệu hộp đèn
            </button>
            <button type="button" data-filter="den-led" class="cat-filter-btn px-3 py-1.5 rounded-lg text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-white text-gray-700 border border-gray-200 hover:border-brand-primary hover:text-brand-primary transition">
              Bảng hiệu đèn LED &amp; Điện tử
            </button>
            <button type="button" data-filter="mat-dung" class="cat-filter-btn px-3 py-1.5 rounded-lg text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-white text-gray-700 border border-gray-200 hover:border-brand-primary hover:text-brand-primary transition">
              Mặt dựng &amp; Trang trí nội ngoại thất
            </button>
            <button type="button" data-filter="nganh-nghe" class="cat-filter-btn px-3 py-1.5 rounded-lg text-[11px] sm:text-xs font-semibold whitespace-nowrap bg-white text-gray-700 border border-gray-200 hover:border-brand-primary hover:text-brand-primary transition">
              Dịch vụ theo ngành nghề
            </button>
          </div>
        </div>

        <!-- Vùng Render Toàn Bộ 5 Danh Mục Sản Phẩm Chuẩn Flatsome (2 cột trên điện thoại, 4 cột trên máy tính) -->
        <div id="productSectionsContainer" class="space-y-10"></div>

      </div>
    </section>

    <!-- ==================== 3. DỰ ÁN ĐÃ LÀM ==================== -->
    <section id="du-an" class="scroll-mt-28">
      <div class="flatsome-container">
        <div class="flatsome-section-title">
          <h2 class="text-sm sm:text-base md:text-lg font-extrabold uppercase text-brand-navy">
            DỰ ÁN ĐÃ LÀM
          </h2>
          <span class="text-[11px] sm:text-xs text-gray-500 whitespace-nowrap">Công trình tiêu biểu</span>
        </div>

        <div id="projectsGrid" class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4 md:gap-5"></div>
      </div>
    </section>

    <!-- ==================== 4. BẢNG GIÁ THAM KHẢO ==================== -->
    <section id="bang-gia" class="scroll-mt-28">
      <div class="flatsome-container">
        <div class="flatsome-section-title">
          <h2 class="text-sm sm:text-base md:text-lg font-extrabold uppercase text-brand-navy">
            BẢNG GIÁ THI CÔNG THAM KHẢO
          </h2>
          <a href="#form-bao-gia" class="text-[11px] sm:text-xs font-semibold text-brand-primary hover:underline whitespace-nowrap">
            Yêu cầu báo giá chi tiết →
          </a>
        </div>

        <div class="overflow-x-auto bg-white border border-gray-200 rounded-xl shadow-sm">
          <table class="w-full text-left border-collapse">
            <thead>
              <tr class="bg-brand-navy text-white text-[11px] sm:text-xs uppercase">
                <th class="py-3 px-3 sm:px-4 font-bold">Hạng mục thi công</th>
                <th class="py-3 px-3 sm:px-4 font-bold">Quy cách / Vật tư</th>
                <th class="py-3 px-3 sm:px-4 font-bold whitespace-nowrap">Đơn vị</th>
                <th class="py-3 px-3 sm:px-4 font-bold text-right whitespace-nowrap">Đơn giá ưu đãi</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-gray-100 text-xs sm:text-sm">
              <tr class="hover:bg-gray-50">
                <td class="py-3 px-3 sm:px-4 font-semibold text-gray-800">Bảng hiệu chữ nổi Mica</td>
                <td class="py-3 px-3 sm:px-4 text-gray-600">Mica Đài Loan 2-3mm, uốn nổi chân, có đèn LED hoặc không đèn</td>
                <td class="py-3 px-3 sm:px-4 text-gray-600">m²</td>
                <td class="py-3 px-3 sm:px-4 text-right font-bold text-brand-primary whitespace-nowrap">1.150.000đ – 1.850.000đ</td>
              </tr>
              <tr class="hover:bg-gray-50">
                <td class="py-3 px-3 sm:px-4 font-semibold text-gray-800">Chữ nổi Inox 304 (Vàng gương / Xước)</td>
                <td class="py-3 px-3 sm:px-4 text-gray-600">Inox 304 chống gỉ, cắt CNC sắc nét, hàn chân nổi sang trọng</td>
                <td class="py-3 px-3 sm:px-4 text-gray-600">m²</td>
                <td class="py-3 px-3 sm:px-4 text-right font-bold text-brand-primary whitespace-nowrap">2.800.000đ – 4.200.000đ</td>
              </tr>
              <tr class="hover:bg-gray-50">
                <td class="py-3 px-3 sm:px-4 font-semibold text-gray-800">Hộp đèn Mica hút nổi</td>
                <td class="py-3 px-3 sm:px-4 text-gray-600">Khung nhôm định hình, 2 mặt mica hút nổi, nguồn LED chống nước</td>
                <td class="py-3 px-3 sm:px-4 text-gray-600">Cái</td>
                <td class="py-3 px-3 sm:px-4 text-right font-bold text-brand-primary whitespace-nowrap">850.000đ – 1.650.000đ</td>
              </tr>
              <tr class="hover:bg-gray-50">
                <td class="py-3 px-3 sm:px-4 font-semibold text-gray-800">Ốp mặt dựng Aluminium (Alu)</td>
                <td class="py-3 px-3 sm:px-4 text-gray-600">Khung sắt hộp mạ kẽm, tấm Alu Alcorest / Triều Chen ngoài trời</td>
                <td class="py-3 px-3 sm:px-4 text-gray-600">m²</td>
                <td class="py-3 px-3 sm:px-4 text-right font-bold text-brand-primary whitespace-nowrap">580.000đ – 890.000đ</td>
              </tr>
              <tr class="hover:bg-gray-50">
                <td class="py-3 px-3 sm:px-4 font-semibold text-gray-800">Biển LED ma trận / Neon Sign LED</td>
                <td class="py-3 px-3 sm:px-4 text-gray-600">Module P10/P5 siêu sáng hoặc dây Neon LED Silicon 12V uốn chữ</td>
                <td class="py-3 px-3 sm:px-4 text-gray-600">m² / Bộ</td>
                <td class="py-3 px-3 sm:px-4 text-right font-bold text-brand-primary whitespace-nowrap">Liên hệ: 0903.318.354</td>
              </tr>
            </tbody>
          </table>
        </div>
        <p class="mt-2 text-[11px] sm:text-xs text-gray-500 italic">
          * Giá trên mang tính chất tham khảo, có thể thay đổi tùy kích thước thực tế, vị trí lắp đặt và vật tư khách hàng lựa chọn. Miễn phí khảo sát tại Đà Nẵng.
        </p>
      </div>
    </section>

    <!-- ==================== 5. DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ ==================== -->
    <section id="tin-tuc" class="scroll-mt-28">
      <div class="flatsome-container">
        <div class="flatsome-section-title">
          <h2 class="text-sm sm:text-base md:text-lg font-extrabold uppercase text-brand-navy">
            TIN TỨC &amp; KINH NGHIỆM LÀM BẢNG HIỆU
          </h2>
          <span class="text-[11px] sm:text-xs text-gray-500 whitespace-nowrap">Cập nhật mới nhất</span>
        </div>

        <div id="newsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 sm:gap-5"></div>
      </div>
    </section>

    <!-- ==================== 6. FORM YÊU CẦU BÁO GIÁ + GOOGLE MAP + FANPAGE TRÊN TRANG CHỦ ==================== -->
    <section id="lien-he" class="scroll-mt-28">
      <div class="flatsome-container">
        <div class="flatsome-section-title">
          <h2 class="text-sm sm:text-base md:text-lg font-extrabold uppercase text-brand-navy">
            LIÊN HỆ, BÁO GIÁ &amp; KẾT NỐI QUẢNG CÁO CHÍ NGỌC
          </h2>
          <span class="text-[11px] sm:text-xs font-semibold text-brand-primary whitespace-nowrap">134 Lê Độ, Thanh Khê, Đà Nẵng</span>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 sm:gap-6 items-stretch">

          <!-- CỘT 1: FORM YÊU CẦU VÀ BÁO GIÁ TRANG CHỦ -->
          <div id="form-bao-gia" class="lg:col-span-5 bg-gray-50 border border-gray-200 rounded-xl p-4 sm:p-6 flex flex-col justify-between">
            <div>
              <h3 class="text-sm sm:text-base font-extrabold uppercase text-brand-navy mb-1">
                FORM YÊU CẦU TƯ VẤN &amp; BÁO GIÁ
              </h3>
              <p class="text-xs text-gray-600 mb-4">
                Để lại thông tin bên dưới, Quảng Cáo Chí Ngọc sẽ gọi tư vấn &amp; báo giá nhanh trong 15 phút.
              </p>

              <form id="quoteForm" class="space-y-3">
                <div>
                  <label for="qName" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên *</label>
                  <input id="qName" type="text" required placeholder="Nhập họ tên của bạn" class="w-full px-3 py-2 text-xs sm:text-sm bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary focus:ring-2 focus:ring-brand-primary/15" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                  <div>
                    <label for="qPhone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                    <input id="qPhone" type="tel" required placeholder="VD: 0903.xxx.xxx" class="w-full px-3 py-2 text-xs sm:text-sm bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary focus:ring-2 focus:ring-brand-primary/15" />
                  </div>
                  <div>
                    <label for="qCategory" class="block text-xs font-semibold text-gray-700 mb-1">Loại bảng hiệu cần làm</label>
                    <select id="qCategory" class="w-full px-3 py-2 text-xs sm:text-sm bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary">
                      <option value="Bảng hiệu chữ nổi">Bảng hiệu chữ nổi (Mica / Inox / Alu)</option>
                      <option value="Bảng hiệu hộp đèn">Bảng hiệu hộp đèn (Hút nổi / Hiflex / LED vẫy)</option>
                      <option value="Bảng hiệu đèn LED & Điện tử">Bảng hiệu đèn LED / Neon Sign / Màn hình LED</option>
                      <option value="Mặt dựng & Trang trí nội ngoại thất">Ốp mặt dựng Alu / Vách ngăn CNC / Decal</option>
                      <option value="Dịch vụ theo ngành nghề">Trọn gói Spa / Cafe / Shop / Công ty</option>
                    </select>
                  </div>
                </div>

                <div>
                  <label for="qNote" class="block text-xs font-semibold text-gray-700 mb-1">Kích thước dự kiến / Ghi chú yêu cầu</label>
                  <textarea id="qNote" rows="3" placeholder="Nhập kích thước ngang x cao, địa chỉ lắp đặt hoặc sản phẩm bạn quan tâm..." class="w-full px-3 py-2 text-xs sm:text-sm bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary focus:ring-2 focus:ring-brand-primary/15"></textarea>
                </div>

                <button type="submit" class="w-full py-2.5 px-4 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-xs sm:text-sm font-bold uppercase tracking-wide shadow transition">
                  Gửi Yêu Cầu Báo Giá Ngay
                </button>
              </form>
            </div>
          </div>

          <!-- CỘT 2: GOOGLE MAP ĐƯA RA NGOÀI TRANG CHỦ -->
          <div class="lg:col-span-4 bg-white border border-gray-200 rounded-xl overflow-hidden flex flex-col">
            <div class="px-4 py-3 bg-brand-navy text-white flex items-center justify-between">
              <span class="text-xs font-bold uppercase">Bản đồ chỉ đường (Google Map)</span>
              <a href="https://maps.google.com/?q=134+Lê+Độ,+Thanh+Khê,+Đà+Nẵng" target="_blank" rel="noopener noreferrer" class="text-[11px] text-amber-300 hover:underline">
                Mở rộng ↗
              </a>
            </div>
            <div class="flex-1 min-h-[270px] w-full bg-gray-100">
              <iframe
                title="Bản đồ 134 Lê Độ, Thanh Khê, Đà Nẵng - Quảng Cáo Chí Ngọc"
                src="https://maps.google.com/maps?q=134%20L%C3%AA%20%C4%90%E1%BB%99,%20Thanh%20Kh%C3%AA,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                class="w-full h-full min-h-[270px] border-0 block"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                allowfullscreen
              ></iframe>
            </div>
            <div class="p-3 bg-gray-50 border-t border-gray-200 text-xs text-gray-700">
              <strong>Địa chỉ:</strong> 134 Lê Độ, Thanh Khê, Đà Nẵng
            </div>
          </div>

          <!-- CỘT 3: FANPAGE FACEBOOK ĐƯA RA NGOÀI TRANG CHỦ -->
          <div class="lg:col-span-3 bg-white border border-gray-200 rounded-xl overflow-hidden flex flex-col">
            <div class="px-4 py-3 bg-[#1877F2] text-white flex items-center justify-between">
              <span class="text-xs font-bold uppercase flex items-center gap-1.5">
                <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24"><path d="M22.675 0H1.325C.593 0 0 .593 0 1.325v21.351C0 23.407.593 24 1.325 24H12.82v-9.294H9.692v-3.622h3.128V8.413c0-3.1 1.893-4.788 4.659-4.788 1.325 0 2.463.099 2.795.143v3.24l-1.918.001c-1.504 0-1.795.715-1.795 1.763v2.313h3.587l-.467 3.622h-3.12V24h6.116c.73 0 1.323-.593 1.323-1.325V1.325C24 .593 23.407 0 22.675 0z"/></svg>
                Fanpage Facebook
              </span>
            </div>

            <!-- Giao diện Box Fanpage Facebook chuẩn thực tế, không bị lỗi chặn iframe -->
            <div class="p-3.5 flex-1 flex flex-col justify-between space-y-3">
              <div class="relative rounded-lg overflow-hidden border border-gray-200">
                <img
                  src="https://drive.google.com/thumbnail?id=1rV15xBF-4c8G5QBAfhc-niNqrf4Xg_Vz&sz=w600"
                  data-drive-id="1rV15xBF-4c8G5QBAfhc-niNqrf4Xg_Vz"
                  data-label="Fanpage Quảng Cáo Chí Ngọc"
                  onerror="imgFallback(this)"
                  alt="Ảnh bìa Fanpage Quảng Cáo Chí Ngọc"
                  class="w-full h-28 object-cover"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-black/75 via-black/25 to-transparent"></div>
                <div class="absolute bottom-2 left-2.5 right-2.5 flex items-center gap-2.5">
                  <img
                    src="https://drive.google.com/thumbnail?id=1ajmB87Dh4JZ07mbIamv_3h6O2YIcLAXZ&sz=w200"
                    data-drive-id="1ajmB87Dh4JZ07mbIamv_3h6O2YIcLAXZ"
                    data-label="Logo"
                    onerror="imgFallback(this)"
                    alt="Avatar Fanpage"
                    class="w-11 h-11 rounded-md border-2 border-white bg-white object-contain shrink-0"
                  />
                  <div class="min-w-0 text-white">
                    <p class="text-xs font-bold leading-tight truncate">Quảng Cáo Chí Ngọc</p>
                    <p class="text-[10.5px] text-gray-200">Thi công bảng hiệu Đà Nẵng</p>
                  </div>
                </div>
              </div>

              <div class="bg-gray-50 rounded-lg p-2.5 border border-gray-100 text-[11.5px] text-gray-600 space-y-1">
                <p class="font-semibold text-gray-800">Cập nhật công trình mới mỗi ngày:</p>
                <p>• Nhận thiết kế &amp; thi công bảng hiệu Mica, Inox, Alu, LED tận xưởng.</p>
                <p>• Hotline: <strong class="text-brand-primary">0903.318.354</strong></p>
              </div>

              <div class="grid grid-cols-2 gap-2">
                <a
                  href="https://www.facebook.com/search/top?q=Qu%E1%BA%A3ng%20C%C3%A1o%20Ch%C3%AD%20Ng%E1%BB%8Dc"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="flex items-center justify-center gap-1 py-2 px-2 rounded-lg bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-bold transition"
                >
                  Thích Trang
                </a>
                <a
                  href="https://zalo.me/0903318354"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="flex items-center justify-center gap-1 py-2 px-2 rounded-lg bg-gray-100 hover:bg-gray-200 text-gray-800 text-xs font-bold border border-gray-200 transition"
                >
                  Nhắn Tin
                </a>
              </div>
            </div>
          </div>

        </div>
      </div>
    </section>

  </main>

  <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
  <footer class="bg-brand-navy text-gray-200 mt-10 border-t-4 border-brand-primary">
    <div class="flatsome-container py-8 sm:py-10">
      <div class="grid grid-cols-1 md:grid-cols-12 gap-6 sm:gap-8">

        <!-- Cột 1: Thông tin công ty -->
        <div class="md:col-span-5 space-y-3">
          <div class="flex items-center gap-2.5">
            <img
              src="https://drive.google.com/thumbnail?id=1ajmB87Dh4JZ07mbIamv_3h6O2YIcLAXZ&sz=w300"
              data-drive-id="1ajmB87Dh4JZ07mbIamv_3h6O2YIcLAXZ"
              data-label="Chí Ngọc"
              onerror="imgFallback(this)"
              alt="Logo Quảng Cáo Chí Ngọc"
              class="h-10 w-auto bg-white rounded p-1 object-contain"
            />
            <div>
              <h4 class="text-xs sm:text-sm font-extrabold text-white uppercase leading-snug">
                CÔNG TY TNHH MTV TM VÀ DV QUẢNG CÁO CHÍ NGỌC
              </h4>
              <p class="text-[11px] text-amber-300">quangcaochingoc.com</p>
            </div>
          </div>
          <ul class="text-xs text-gray-300 space-y-1.5 leading-relaxed">
            <li><strong>Địa chỉ:</strong> 134 Lê Độ, Thanh Khê, Đà Nẵng</li>
            <li><strong>Hotline / Zalo:</strong> <a href="tel:0903318354" class="text-amber-300 font-bold hover:underline">0903.318.354</a></li>
            <li><strong>Mã số thuế:</strong> 0401786743</li>
            <li><strong>Giờ làm việc:</strong> Thứ 2 – Thứ 7 (07:30 – 17:30)</li>
          </ul>
        </div>

        <!-- Cột 2: Danh mục dịch vụ -->
        <div class="md:col-span-4 space-y-2.5">
          <h4 class="text-xs sm:text-sm font-bold uppercase text-white border-b border-white/15 pb-2">
            DỊCH VỤ / LOẠI BẢNG HIỆU
          </h4>
          <ul class="text-xs text-gray-300 space-y-1.5">
            <li><a href="#cat-chu-noi" class="hover:text-amber-300 transition">• Bảng hiệu chữ nổi (Mica, Inox, Tôn, Alu)</a></li>
            <li><a href="#cat-hop-den" class="hover:text-amber-300 transition">• Bảng hiệu hộp đèn (Hiflex, Hút nổi, Siêu mỏng, LED vẫy)</a></li>
            <li><a href="#cat-den-led" class="hover:text-amber-300 transition">• Bảng hiệu đèn LED &amp; Điện tử (Ma trận, Neon Sign)</a></li>
            <li><a href="#cat-mat-dung" class="hover:text-amber-300 transition">• Mặt dựng Alu &amp; Trang trí nội ngoại thất</a></li>
            <li><a href="#cat-nganh-nghe" class="hover:text-amber-300 transition">• Bảng hiệu theo ngành nghề (Spa, Cafe, Shop, Công ty)</a></li>
          </ul>
        </div>

        <!-- Cột 3: Liên kết nhanh -->
        <div class="md:col-span-3 space-y-2.5">
          <h4 class="text-xs sm:text-sm font-bold uppercase text-white border-b border-white/15 pb-2">
            LIÊN KẾT NHANH
          </h4>
          <ul class="text-xs text-gray-300 space-y-1.5">
            <li><a href="#gioi-thieu" class="hover:text-amber-300 transition">• Giới thiệu công ty</a></li>
            <li><a href="#du-an" class="hover:text-amber-300 transition">• Dự án đã thi công</a></li>
            <li><a href="#bang-gia" class="hover:text-amber-300 transition">• Bảng giá tham khảo</a></li>
            <li><a href="#tin-tuc" class="hover:text-amber-300 transition">• Tin tức &amp; Tư vấn</a></li>
            <li><a href="#form-bao-gia" class="hover:text-amber-300 transition">• Yêu cầu báo giá nhanh</a></li>
          </ul>
        </div>

      </div>
    </div>

    <!-- Thanh bản quyền -->
    <div class="bg-[#0c1a33] py-3 border-t border-white/10">
      <div class="flatsome-container flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] text-gray-400 text-center sm:text-left">
        <p>© 2026 CÔNG TY TNHH MTV TM VÀ DV QUẢNG CÁO CHÍ NGỌC — quangcaochingoc.com</p>
        <p>134 Lê Độ, Thanh Khê, Đà Nẵng • Hotline: 0903.318.354</p>
      </div>
    </div>
  </footer>

  <!-- ==================== CỤM NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE (TƯƠNG THÍCH PC & MOBILE) ==================== -->
  <div class="fixed right-3 bottom-4 sm:right-5 sm:bottom-6 z-40 flex flex-col items-end gap-2.5">

    <!-- Nút Zalo -->
    <a
      href="https://zalo.me/0903318354"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Chat Zalo Quảng Cáo Chí Ngọc"
      class="group flex items-center gap-2 bg-[#0068FF] hover:bg-blue-700 text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition"
    >
      <span class="hidden sm:inline text-xs font-bold tracking-wide">Chat Zalo</span>
      <span class="w-6 h-6 flex items-center justify-center font-black text-[11px] bg-white text-[#0068FF] rounded-full">Zalo</span>
    </a>

    <!-- Nút Facebook -->
    <a
      href="https://www.facebook.com/search/top?q=Qu%E1%BA%A3ng%20C%C3%A1o%20Ch%C3%AD%20Ng%E1%BB%8Dc"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Facebook Quảng Cáo Chí Ngọc"
      class="group flex items-center gap-2 bg-[#1877F2] hover:bg-blue-700 text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition"
    >
      <span class="hidden sm:inline text-xs font-bold tracking-wide">Facebook</span>
      <svg class="w-6 h-6 fill-current" viewBox="0 0 24 24">
        <path d="M22.675 0H1.325C.593 0 0 .593 0 1.325v21.351C0 23.407.593 24 1.325 24H12.82v-9.294H9.692v-3.622h3.128V8.413c0-3.1 1.893-4.788 4.659-4.788 1.325 0 2.463.099 2.795.143v3.24l-1.918.001c-1.504 0-1.795.715-1.795 1.763v2.313h3.587l-.467 3.622h-3.12V24h6.116c.73 0 1.323-.593 1.323-1.325V1.325C24 .593 23.407 0 22.675 0z"/>
      </svg>
    </a>

    <!-- Nút Hotline -->
    <a
      href="tel:0903318354"
      aria-label="Gọi Hotline 0903.318.354"
      class="hotline-pulse flex items-center gap-2 bg-brand-primary hover:bg-brand-dark text-white rounded-full shadow-xl p-2.5 sm:px-4 sm:py-2.5 transition"
    >
      <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
      </svg>
      <span class="hidden sm:inline text-xs font-extrabold tracking-wide">0903.318.354</span>
    </a>

  </div>

  <!-- ==================== DRAWER GIỎ HÀNG BÁO GIÁ (FLATSOME CART) ==================== -->
  <div id="cartOverlay" class="fixed inset-0 bg-black/50 z-50 hidden"></div>
  <aside id="cartDrawer" class="fixed top-0 right-0 h-full w-80 sm:w-96 max-w-[92vw] bg-white z-50 shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
    <div class="flex items-center justify-between p-4 border-b border-gray-200 bg-brand-navy text-white">
      <h3 class="text-xs sm:text-sm font-bold uppercase tracking-wide">Giỏ Hàng / Danh Sách Báo Giá</h3>
      <button id="closeCartBtn" type="button" aria-label="Đóng giỏ hàng" class="p-1 rounded hover:bg-white/10">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>

    <div id="cartItemsList" class="flex-1 overflow-y-auto p-4 space-y-3"></div>

    <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
      <div class="flex items-center justify-between text-sm">
        <span class="font-semibold text-gray-600">Tạm tính:</span>
        <span id="cartTotalPrice" class="text-base font-extrabold text-brand-primary">0đ</span>
      </div>
      <button id="checkoutToQuoteBtn" type="button" class="w-full py-2.5 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-xs sm:text-sm font-bold uppercase tracking-wide transition">
        Gửi Yêu Cầu Báo Giá Ngay
      </button>
    </div>
  </aside>

  <!-- ==================== MODAL XEM NHANH SẢN PHẨM / DỰ ÁN / BÀI VIẾT ==================== -->
  <div id="detailModal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-5 bg-black/60">
    <div class="bg-white rounded-2xl shadow-2xl w-full max-w-2xl max-h-[90vh] overflow-y-auto relative">
      <button id="closeDetailModalBtn" type="button" aria-label="Đóng cửa sổ" class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-brand-primary hover:text-white flex items-center justify-center transition">
        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
      <div id="detailModalContent" class="p-4 sm:p-6"></div>
    </div>
  </div>

  <!-- ==================== THÔNG BÁO TOAST (KHÔNG DÙNG ALERT) ==================== -->
  <div id="toastBox" class="fixed top-20 left-1/2 -translate-x-1/2 z-50 hidden max-w-[92vw] px-4 py-2.5 rounded-xl bg-brand-navy text-white text-xs sm:text-sm font-semibold shadow-2xl border border-white/15"></div>

  <!-- ==================== JAVASCRIPT LOGIC HOÀN CHỈNH ==================== -->
  <script>
    /**
     * Hàm dự phòng khi tải ảnh Google Drive:
     * Bước 1: Thử thumbnail Google Drive
     * Bước 2: Chuyển sang lh3.googleusercontent.com
     * Bước 3: Ảnh dự phòng placehold.co nếu file bị giới hạn quyền
     */
    function imgFallback(img) {
      const id = img.getAttribute('data-drive-id');
      const label = img.getAttribute('data-label') || 'Quảng Cáo Chí Ngọc';
      const step = parseInt(img.getAttribute('data-retry') || '0', 10);

      if (step === 0 && id) {
        img.setAttribute('data-retry', '1');
        img.src = `https://lh3.googleusercontent.com/d/${id}=w1000`;
      } else {
        img.onerror = null;
        img.src = `https://placehold.co/600x600/f1f5f9/122649?text=${encodeURIComponent(label)}`;
      }
    }

    function driveUrl(id) {
      return `https://drive.google.com/thumbnail?id=${id}&sz=w800`;
    }

    function formatVND(amount) {
      return amount.toLocaleString('vi-VN') + 'đ';
    }

    /**
     * DỮ LIỆU ĐẦY ĐỦ 5 DANH MỤC DỊCH VỤ / LOẠI BẢNG HIỆU (ĐÚNG TÊN & ẢNH GOOGLE DRIVE NGƯỜI DÙNG CUNG CẤP)
     */
    const PRODUCT_CATEGORIES = [
      {
        id: 'chu-noi',
        anchor: 'cat-chu-noi',
        title: 'Bảng hiệu chữ nổi',
        items: [
          {
            id: 'sp-1',
            subType: 'Chữ nổi Mica (có đèn / không đèn)',
            name: 'Chữ nổi mica vàng, viền inox vàng gương',
            driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
            originalPrice: 1650000,
            salePrice: 1350000,
            unit: '/m²',
            desc: 'Mặt mica vàng Đài Loan sáng bóng kết hợp viền inox 304 vàng gương sang trọng, có tùy chọn gắn LED âm bản siêu sáng, chống nước ngoài trời.'
          },
          {
            id: 'sp-2',
            subType: 'Chữ nổi Inox (vàng gương, trắng xước, đồng...)',
            name: 'Chữ nổi inox vàng đồng 304',
            driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
            originalPrice: 3600000,
            salePrice: 2950000,
            unit: '/m²',
            desc: 'Gia công từ inox 304 cao cấp chống oxy hóa, uốn chân nổi sắc nét bằng công nghệ laser CNC, bền màu trên 10 năm cho mặt tiền công ty, showroom.'
          },
          {
            id: 'sp-3',
            subType: 'Chữ nổi Tôn sơn tĩnh điện',
            name: 'Chữ Tôn Sơn Tĩnh Điện',
            driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
            originalPrice: 1950000,
            salePrice: 1600000,
            unit: '/m²',
            desc: 'Chữ tôn kẽm dày dặn, sơn tĩnh điện ngoài trời màu sắc theo nhận diện thương hiệu, chịu gió bão cực tốt, phù hợp lắp đặt tòa nhà, nhà xưởng cỡ lớn.'
          },
          {
            id: 'sp-4',
            subType: 'Chữ nổi Alu',
            name: 'Chữ nổi Alu',
            driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
            originalPrice: 1400000,
            salePrice: 1150000,
            unit: '/m²',
            desc: 'Chữ nổi Aluminium trọng lượng nhẹ, độ bền cao, chống ăn mòn tốt, màu sắc đa dạng (vàng gương, đen bóng, đỏ, xanh), chi phí tiết kiệm.'
          }
        ]
      },
      {
        id: 'hop-den',
        anchor: 'cat-hop-den',
        title: 'Bảng hiệu hộp đèn',
        items: [
          {
            id: 'sp-5',
            subType: 'Hộp đèn bạt Hiflex / bạt 3M',
            name: 'Hộp đèn in bạt Hiflex',
            driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
            originalPrice: 850000,
            salePrice: 680000,
            unit: '/m²',
            desc: 'Khung sắt hộp mạ kẽm chắc chắn, căng bạt Hiflex xuyên sáng hoặc bạt 3M in UV sắc nét, đèn LED chiếu sáng đều nổi bật cả ban đêm.'
          },
          {
            id: 'sp-6',
            subType: 'Hộp đèn Mica hút nổi (tròn, vuông, elip)',
            name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
            driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
            originalPrice: 1250000,
            salePrice: 980000,
            unit: '/cái',
            desc: 'Hộp đèn hút nổi 2 mặt kích thước 40x60cm, khung nhôm định hình sơn tĩnh điện, in UV trực tiếp hoặc dán decal cao cấp, đèn LED siêu tiết kiệm điện.'
          },
          {
            id: 'sp-7',
            subType: 'Hộp đèn siêu mỏng (tranh điện)',
            name: 'Hộp đèn siêu mỏng',
            driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
            originalPrice: 1550000,
            salePrice: 1290000,
            unit: '/bộ',
            desc: 'Tranh điện mica siêu mỏng nắp bật hoặc nắp hít nam châm, dễ dàng thay thế nội dung poster menu, ánh sáng mịn sang trọng cho quán trà sữa, spa, rạp chiếu.'
          },
          {
            id: 'sp-8',
            subType: 'Hộp đèn LED vẫy',
            name: 'Hộp Đèn LED Vẫy',
            driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
            originalPrice: 1800000,
            salePrice: 1450000,
            unit: '/bộ',
            desc: 'Biển LED vẫy 2 mặt nhấp nháy thu hút người đi đường từ xa, sử dụng bóng LED ruồi siêu sáng chống thấm nước, hiệu quả quảng cáo ban đêm vượt trội.'
          }
        ]
      },
      {
        id: 'den-led',
        anchor: 'cat-den-led',
        title: 'Bảng hiệu đèn LED & Điện tử',
        items: [
          {
            id: 'sp-9',
            subType: 'Bảng hiệu LED ma trận (chạy chữ)',
            name: 'Biển LED ma trận',
            driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
            originalPrice: 7200000,
            salePrice: 5900000,
            unit: '/m²',
            desc: 'Biển LED ma trận P10/P5 một màu hoặc Full Color, dễ dàng đổi nội dung chạy chữ quảng cáo trực tiếp qua điện thoại Wifi, siêu sáng ngoài trời.'
          },
          {
            id: 'sp-10',
            subType: 'Đèn LED Neon Sign (uốn chữ nghệ thuật)',
            name: 'Thi công đèn Neon Sign LED',
            driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
            originalPrice: 1850000,
            salePrice: 1490000,
            unit: '/bộ',
            desc: 'Uốn chữ nghệ thuật bằng dây LED Neon Silicon 12V an toàn, không tỏa nhiệt, nền mica trong suốt cắt CNC theo hình dáng logo trang trí cực đẹp.'
          },
          {
            id: 'sp-11',
            subType: 'Màn hình LED quảng cáo',
            name: 'Màn hình LED quảng cáo',
            driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
            originalPrice: 16500000,
            salePrice: 13900000,
            unit: '/m²',
            desc: 'Thi công màn hình LED quảng cáo trong nhà và ngoài trời độ phân giải cao, trình chiếu video sắc nét, vận hành bền bỉ 24/7.'
          }
        ]
      },
      {
        id: 'mat-dung',
        anchor: 'cat-mat-dung',
        title: 'Mặt dựng & Trang trí nội ngoại thất',
        items: [
          {
            id: 'sp-12',
            subType: 'Ốp mặt dựng Alu (Aluminium)',
            name: 'Thi công tấm Alu',
            driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
            originalPrice: 780000,
            salePrice: 620000,
            unit: '/m²',
            desc: 'Ốp mặt dựng Alu Alcorest/Triều Chen phẳng đẹp, đường ron sắc nét, kết cấu khung sắt mạ kẽm chịu lực tốt, bảo hành màu sắc và chống thấm.'
          },
          {
            id: 'sp-13',
            subType: 'Vách ngăn CNC / Cắt khắc Laser',
            name: 'Vách ngăn CNC',
            driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
            originalPrice: 1450000,
            salePrice: 1180000,
            unit: '/m²',
            desc: 'Cắt CNC hoa văn tinh xảo trên chất liệu gỗ MDF, nhựa Pima, Alu hoặc kim loại cho phòng khách, spa, showroom và văn phòng hiện đại.'
          },
          {
            id: 'sp-14',
            subType: 'Tranh dán tường, decal kính văn phòng',
            name: 'Tranh Dán Tường 3D',
            driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
            originalPrice: 350000,
            salePrice: 280000,
            unit: '/m²',
            desc: 'In UV tranh dán tường 3D khổ lớn sắc nét, vải lụa cao cấp chống ẩm mốc, kết hợp thi công decal mờ cắt logo dán kính văn phòng chuyên nghiệp.'
          }
        ]
      },
      {
        id: 'nganh-nghe',
        anchor: 'cat-nganh-nghe',
        title: 'Dịch vụ theo ngành nghề',
        items: [
          {
            id: 'sp-15',
            subType: 'Bảng hiệu Spa / Thẩm mỹ viện',
            name: 'Bảng Quảng Cáo Spa',
            driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
            originalPrice: 9500000,
            salePrice: 7900000,
            unit: '/gói',
            desc: 'Thiết kế sang trọng, tinh tế chuẩn nhận diện thương hiệu làm đẹp: nền Alu/lam sóng kết hợp chữ nổi Inox vàng gương hoặc Mica sáng chân.'
          },
          {
            id: 'sp-16',
            subType: 'Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng',
            name: 'Bảng hiệu Quán Cafe',
            driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
            originalPrice: 6800000,
            salePrice: 5500000,
            unit: '/gói',
            desc: 'Phong cách trẻ trung, thu hút giới trẻ check-in: bảng hiệu chữ nổi đèn LED, hộp đèn hút nổi, Neon Sign trang trí không gian quán.'
          },
          {
            id: 'sp-17',
            subType: 'Bảng hiệu Shop thời trang / Showroom',
            name: 'Bảng hiệu Shop thời trang',
            driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
            originalPrice: 8200000,
            salePrice: 6800000,
            unit: '/gói',
            desc: 'Thiết kế nổi bật mặt tiền shop thời trang, mỹ phẩm, phụ kiện với ánh sáng hài hòa, chữ nổi sắc nét giúp tăng nhận diện và thu hút khách ghé mua.'
          },
          {
            id: 'sp-18',
            subType: 'Bảng hiệu Công ty / Văn phòng / Nhà xưởng',
            name: 'Bảng hiệu Công ty',
            driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
            originalPrice: 5200000,
            salePrice: 4300000,
            unit: '/gói',
            desc: 'Thi công bảng hiệu mặt tiền công ty, biển tên công ty inox ăn mòn, backdrop quầy lễ tân và hệ thống bảng chỉ dẫn văn phòng, nhà xưởng.'
          }
        ]
      }
    ];

    /**
     * DỮ LIỆU 4 DỰ ÁN ĐÃ LÀM THỰC TẾ
     */
    const PROJECTS = [
      {
        id: 'da-1',
        category: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
        name: 'Quán sữa chua cô Tây',
        driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
        location: 'Đà Nẵng',
        desc: 'Thiết kế và thi công trọn gói mặt dựng Alu kết hợp chữ nổi nổi bật, ánh sáng bắt mắt giúp mặt tiền Quán sữa chua cô Tây thu hút khách hàng từ xa.'
      },
      {
        id: 'da-2',
        category: 'Hộp đèn / LED vẫy',
        name: 'Văn phòng bảo hiểm nhân thọ Hàn Quốc',
        driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
        location: 'Đà Nẵng',
        desc: 'Thi công hệ thống hộp đèn quảng cáo và biển LED vẫy chuẩn nhận diện thương hiệu doanh nghiệp Hàn Quốc, đảm bảo thẩm mỹ và độ bền cao.'
      },
      {
        id: 'da-3',
        category: 'Backdrop lễ tân / Văn phòng',
        name: 'Backdrop Quầy Lễ Tân',
        driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
        location: 'Đà Nẵng',
        desc: 'Thi công vách backdrop quầy lễ tân sang trọng, logo chữ nổi kết hợp đèn hắt sáng tinh tế nâng tầm đẳng cấp không gian đón tiếp đối tác.'
      },
      {
        id: 'da-4',
        category: 'Chữ nổi nghệ thuật / Neon Sign',
        name: 'Chữ nổi nghệ thuật',
        driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
        location: 'Đà Nẵng',
        desc: 'Gia công và lắp đặt chữ nổi nghệ thuật uốn lượn sắc nét kết hợp hiệu ứng đèn LED hiện đại, tạo điểm nhấn ấn tượng cho không gian kinh doanh.'
      }
    ];

    /**
     * DỮ LIỆU DANH MỤC CÁC BÀI VIẾT TRANG CHỦ
     */
    const NEWS_ARTICLES = [
      {
        id: 'news-1',
        date: '15/12/2026',
        tag: 'Tư vấn bảng hiệu',
        title: 'Kinh nghiệm chọn bảng hiệu chữ nổi Mica và Inox 304 bền đẹp tại Đà Nẵng',
        driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
        excerpt: 'So sánh ưu nhược điểm giữa chữ nổi Mica đèn LED và Inox 304 giúp chủ shop chọn đúng chất liệu chịu nắng gió miền Trung.',
        content: 'Với điều kiện thời tiết nắng nóng và gió biển tại Đà Nẵng, việc lựa chọn vật liệu làm bảng hiệu quyết định trực tiếp đến tuổi thọ công trình. Chữ nổi Mica Đài Loan kết hợp viền Inox 304 vàng gương đang là giải pháp được ưa chuộng nhất vì giữ độ bóng lâu dài, không gỉ sét và xuyên sáng cực đẹp vào ban đêm. Tại xưởng Quảng Cáo Chí Ngọc (134 Lê Độ, Thanh Khê), toàn bộ chữ đều được cắt CNC chuẩn xác và sử dụng nguồn LED chống nước bảo hành dài hạn.'
      },
      {
        id: 'news-2',
        date: '08/12/2026',
        tag: 'Báo giá thi công',
        title: 'Quy trình ốp mặt dựng Alu chuyên nghiệp và bảng giá mới nhất tại xưởng',
        driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
        excerpt: 'Tìm hiểu kết cấu khung sắt mạ kẽm, độ dày tấm Alu ngoài trời và cách tính chi phí tối ưu cho mặt tiền showroom, cửa hàng.',
        content: 'Mặt dựng Aluminium giúp che khuyết điểm mặt tiền cũ, cách nhiệt tốt và tạo nền phẳng sang trọng để gắn chữ nổi quảng cáo. Khi thi công, cần chú ý sử dụng khung sắt hộp mạ kẽm chống rỉ, tấm Alu ngoài trời PVDF có lớp phủ chống phai màu và đi keo silicone chống thấm kỹ ở các đường ron. Liên hệ 0903.318.354 để được khảo sát đo đạc và lên thiết kế 3D miễn phí.'
      },
      {
        id: 'news-3',
        date: '29/11/2026',
        tag: 'Xu hướng quảng cáo',
        title: 'Vì sao quán Cafe & Spa nên đầu tư hộp đèn hút nổi và đèn LED Neon Sign?',
        driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
        excerpt: 'Tăng gấp đôi lượng khách vãng lai buổi tối nhờ hộp đèn mica hút nổi 2 mặt và góc check-in đèn Neon Sign LED bắt mắt.',
        content: 'Khách hàng di chuyển trên đường thường dễ bị thu hút bởi bảng hiệu vẫy đặt vuông góc với tầm nhìn. Hộp đèn mica hút nổi (tròn, vuông, chữ nhật 40x60cm) kết hợp cùng đèn Neon Sign LED trang trí bên trong giúp quán Cafe, Trà sữa hay Spa trở nên nổi bật và chuyên nghiệp hơn hẳn với mức chi phí đầu tư vô cùng hợp lý.'
      },
      {
        id: 'news-4',
        date: '18/11/2026',
        tag: 'Thiết kế văn phòng',
        title: '5 mẫu Backdrop quầy lễ tân giúp doanh nghiệp ghi điểm ngay lần gặp đầu',
        driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
        excerpt: 'Gợi ý phối hợp nền ốp vân đá, lam sóng, vách CNC và logo chữ nổi hắt sáng cho văn phòng công ty chuyên nghiệp.',
        content: 'Quầy lễ tân là bộ mặt của doanh nghiệp. Một mẫu backdrop hài hòa giữa màu sắc thương hiệu, ánh sáng hắt chân dịu mắt và chữ nổi Inox hoặc Mica sáng bóng sẽ tạo ấn tượng tin cậy mạnh mẽ với khách hàng và đối tác. Quảng Cáo Chí Ngọc nhận thiết kế và thi công trọn gói backdrop lễ tân nhanh gọn trong 2–3 ngày.'
      }
    ];

    // Trạng thái ứng dụng
    const allProducts = PRODUCT_CATEGORIES.flatMap(cat => cat.items.map(item => ({ ...item, catId: cat.id, catTitle: cat.title })));
    let cart = [];

    // ==================== 1. RENDER CÁC DANH MỤC SẢN PHẨM CHUẨN FLATSOME ====================
    function renderProductSections(filterCat = 'all') {
      const container = document.getElementById('productSectionsContainer');
      const categoriesToRender = filterCat === 'all'
        ? PRODUCT_CATEGORIES
        : PRODUCT_CATEGORIES.filter(c => c.id === filterCat);

      container.innerHTML = categoriesToRender.map(cat => {
        const cardsHtml = cat.items.map(item => {
          const discountPercent = Math.round(((item.originalPrice - item.salePrice) / item.originalPrice) * 100);
          return `
            <article class="group bg-white border border-gray-200 rounded-xl overflow-hidden hover:shadow-md hover:border-brand-primary/40 transition flex flex-col">
              <!-- Khung ảnh vuông chuẩn Flatsome + % Giảm giá ở góc trái bên trên -->
              <div class="relative aspect-square w-full overflow-hidden bg-gray-100 cursor-pointer" onclick="openProductModal('${item.id}')">
                <img
                  src="${driveUrl(item.driveId)}"
                  data-drive-id="${item.driveId}"
                  data-label="${item.name}"
                  onerror="imgFallback(this)"
                  alt="${item.name}"
                  loading="lazy"
                  class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
                />
                <!-- % Giảm giá chuẩn Flatsome ở góc trái trên -->
                <span class="absolute top-2 left-2 z-10 min-w-[38px] h-[38px] sm:min-w-[42px] sm:h-[42px] px-1 rounded-full bg-brand-primary text-white text-[11px] sm:text-xs font-extrabold flex items-center justify-center shadow">
                  -${discountPercent}%
                </span>
              </div>

              <!-- Nội dung thẻ sản phẩm: Chữ nhỏ chuẩn Flatsome, không tràn viền, không mất chữ -->
              <div class="p-2.5 sm:p-3 flex-1 flex flex-col justify-between gap-2">
                <div class="space-y-1">
                  <p class="text-[10px] sm:text-[11px] text-gray-400 leading-tight break-words">
                    ${item.subType}
                  </p>
                  <h3
                    onclick="openProductModal('${item.id}')"
                    class="text-[12px] sm:text-[13px] font-medium text-gray-800 group-hover:text-brand-primary leading-snug break-words cursor-pointer"
                  >
                    ${item.name}
                  </h3>
                </div>

                <!-- Giá gốc gạch ngang + Giá khuyến mãi chuẩn Flatsome -->
                <div class="space-y-2 pt-1">
                  <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5 leading-tight">
                    <span class="text-[10.5px] sm:text-[11.5px] text-gray-400 line-through">
                      ${formatVND(item.originalPrice)}
                    </span>
                    <span class="text-[12.5px] sm:text-[14px] font-bold text-brand-primary">
                      ${formatVND(item.salePrice)}<span class="text-[10px] font-medium text-gray-500">${item.unit}</span>
                    </span>
                  </div>

                  <button
                    type="button"
                    onclick="addToCart('${item.id}')"
                    class="w-full py-1.5 px-2 rounded-lg border border-brand-primary text-brand-primary hover:bg-brand-primary hover:text-white text-[11px] sm:text-xs font-semibold transition"
                  >
                    + Thêm vào giỏ
                  </button>
                </div>
              </div>
            </article>
          `;
        }).join('');

        return `
          <div id="${cat.anchor}" class="scroll-mt-28">
            <div class="flatsome-section-title">
              <h2 class="text-xs sm:text-sm md:text-base font-extrabold uppercase text-brand-navy">
                ${cat.title}
              </h2>
              <span class="text-[11px] text-gray-400 whitespace-nowrap">${cat.items.length} mẫu tiêu biểu</span>
            </div>
            <!-- 2 cột trên điện thoại, 3 cột tablet, 4 cột máy tính -->
            <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4 md:gap-5">
              ${cardsHtml}
            </div>
          </div>
        `;
      }).join('');
    }

    // ==================== 2. RENDER DỰ ÁN ĐÃ LÀM ====================
    function renderProjects() {
      const grid = document.getElementById('projectsGrid');
      grid.innerHTML = PROJECTS.map(pr => `
        <article
          onclick="openProjectModal('${pr.id}')"
          class="group bg-white border border-gray-200 rounded-xl overflow-hidden hover:shadow-md transition cursor-pointer flex flex-col"
        >
          <div class="aspect-[4/3] w-full overflow-hidden bg-gray-100">
            <img
              src="${driveUrl(pr.driveId)}"
              data-drive-id="${pr.driveId}"
              data-label="${pr.name}"
              onerror="imgFallback(this)"
              alt="${pr.name}"
              loading="lazy"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
            />
          </div>
          <div class="p-2.5 sm:p-3.5 space-y-1 flex-1">
            <p class="text-[10px] sm:text-[11px] font-semibold text-brand-primary leading-tight break-words">
              ${pr.category}
            </p>
            <h3 class="text-[12px] sm:text-[13.5px] font-bold text-gray-800 group-hover:text-brand-primary leading-snug break-words">
              ${pr.name}
            </h3>
          </div>
        </article>
      `).join('');
    }

    // ==================== 3. RENDER DANH MỤC BÀI VIẾT TRANG CHỦ ====================
    function renderNews() {
      const grid = document.getElementById('newsGrid');
      grid.innerHTML = NEWS_ARTICLES.map(post => `
        <article
          onclick="openNewsModal('${post.id}')"
          class="group bg-white border border-gray-200 rounded-xl overflow-hidden hover:shadow-md transition cursor-pointer flex flex-col"
        >
          <div class="aspect-[16/10] w-full overflow-hidden bg-gray-100">
            <img
              src="${driveUrl(post.driveId)}"
              data-drive-id="${post.driveId}"
              data-label="${post.title}"
              onerror="imgFallback(this)"
              alt="${post.title}"
              loading="lazy"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
            />
          </div>
          <div class="p-3.5 flex-1 flex flex-col justify-between space-y-2">
            <div class="space-y-1.5">
              <div class="flex items-center justify-between text-[10.5px] text-gray-400">
                <span class="font-semibold text-brand-primary">${post.tag}</span>
                <span>${post.date}</span>
              </div>
              <h3 class="text-xs sm:text-[13.5px] font-bold text-gray-800 group-hover:text-brand-primary leading-snug">
                ${post.title}
              </h3>
              <p class="text-[11.5px] text-gray-600 leading-relaxed line-clamp-2">
                ${post.excerpt}
              </p>
            </div>
            <span class="text-[11px] font-semibold text-brand-navy group-hover:text-brand-primary">Đọc tiếp →</span>
          </div>
        </article>
      `).join('');
    }

    // ==================== 4. BANNER SLIDER TỰ TRƯỢT 3 GIÂY ====================
    let currentBanner = 0;
    let bannerTimer = null;
    const slides = document.querySelectorAll('.banner-slide');
    const dots = document.querySelectorAll('.banner-dot');

    function showBanner(index) {
      currentBanner = (index + slides.length) % slides.length;
      slides.forEach((s, i) => s.classList.toggle('active', i === currentBanner));
      dots.forEach((d, i) => {
        if (i === currentBanner) {
          d.classList.add('w-6', 'bg-amber-400');
          d.classList.remove('w-2.5', 'bg-white/50');
        } else {
          d.classList.remove('w-6', 'bg-amber-400');
          d.classList.add('w-2.5', 'bg-white/50');
        }
      });
    }

    function startBannerAutoSlide() {
      stopBannerAutoSlide();
      bannerTimer = setInterval(() => {
        showBanner(currentBanner + 1);
      }, 3000); // Tự trượt đúng 3 giây
    }

    function stopBannerAutoSlide() {
      if (bannerTimer) clearInterval(bannerTimer);
    }

    document.getElementById('prevBannerBtn').addEventListener('click', () => {
      showBanner(currentBanner - 1);
      startBannerAutoSlide();
    });
    document.getElementById('nextBannerBtn').addEventListener('click', () => {
      showBanner(currentBanner + 1);
      startBannerAutoSlide();
    });
    dots.forEach(dot => {
      dot.addEventListener('click', () => {
        showBanner(parseInt(dot.getAttribute('data-slide'), 10));
        startBannerAutoSlide();
      });
    });

    // Hỗ trợ vuốt cảm ứng trên điện thoại cho Banner
    let touchStartX = 0;
    const heroSlider = document.getElementById('heroSlider');
    heroSlider.addEventListener('touchstart', (e) => {
      touchStartX = e.changedTouches[0].screenX;
    }, { passive: true });
    heroSlider.addEventListener('touchend', (e) => {
      const diff = e.changedTouches[0].screenX - touchStartX;
      if (Math.abs(diff) > 40) {
        showBanner(diff < 0 ? currentBanner + 1 : currentBanner - 1);
        startBannerAutoSlide();
      }
    }, { passive: true });

    // ==================== 5. LỌC DANH MỤC TRANG CHỦ ====================
    document.querySelectorAll('.cat-filter-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.cat-filter-btn').forEach(b => {
          b.classList.remove('bg-brand-primary', 'text-white');
          b.classList.add('bg-white', 'text-gray-700', 'border', 'border-gray-200');
        });
        btn.classList.add('bg-brand-primary', 'text-white');
        btn.classList.remove('bg-white', 'text-gray-700', 'border', 'border-gray-200');
        renderProductSections(btn.getAttribute('data-filter'));
      });
    });

    // ==================== 6. TÌM KIẾM NHANH TRÊN HEADER ====================
    const searchInput = document.getElementById('headerSearchInput');
    const searchDropdown = document.getElementById('searchDropdown');

    function handleSearch() {
      const q = searchInput.value.trim().toLowerCase();
      if (!q) {
        searchDropdown.classList.add('hidden');
        searchDropdown.innerHTML = '';
        return;
      }

      const matches = allProducts.filter(p =>
        p.name.toLowerCase().includes(q) ||
        p.subType.toLowerCase().includes(q) ||
        p.catTitle.toLowerCase().includes(q)
      );

      if (matches.length === 0) {
        searchDropdown.innerHTML = `<div class="p-3 text-xs text-gray-500 text-center">Không tìm thấy sản phẩm phù hợp với "${searchInput.value}"</div>`;
      } else {
        searchDropdown.innerHTML = matches.slice(0, 6).map(item => `
          <div onclick="openProductModal('${item.id}'); searchDropdown.classList.add('hidden');" class="flex items-center gap-3 p-2.5 hover:bg-gray-50 cursor-pointer">
            <img
              src="${driveUrl(item.driveId)}"
              data-drive-id="${item.driveId}"
              data-label="${item.name}"
              onerror="imgFallback(this)"
              alt="${item.name}"
              class="w-11 h-11 rounded object-cover border border-gray-200 shrink-0"
            />
            <div class="min-w-0 flex-1">
              <p class="text-xs font-semibold text-gray-800 truncate">${item.name}</p>
              <p class="text-[11px] font-bold text-brand-primary">${formatVND(item.salePrice)}${item.unit}</p>
            </div>
          </div>
        `).join('');
      }
      searchDropdown.classList.remove('hidden');
    }

    searchInput.addEventListener('input', handleSearch);
    document.getElementById('headerSearchBtn').addEventListener('click', handleSearch);
    document.addEventListener('click', (e) => {
      if (!searchInput.contains(e.target) && !searchDropdown.contains(e.target)) {
        searchDropdown.classList.add('hidden');
      }
    });

    // ==================== 7. GIỎ HÀNG BÁO GIÁ ====================
    const cartDrawer = document.getElementById('cartDrawer');
    const cartOverlay = document.getElementById('cartOverlay');

    function openCart() {
      cartOverlay.classList.remove('hidden');
      cartDrawer.classList.remove('translate-x-full');
      renderCart();
    }

    function closeCart() {
      cartOverlay.classList.add('hidden');
      cartDrawer.classList.add('translate-x-full');
    }

    document.getElementById('openCartBtn').addEventListener('click', openCart);
    document.getElementById('closeCartBtn').addEventListener('click', closeCart);
    cartOverlay.addEventListener('click', closeCart);

    function addToCart(productId) {
      const product = allProducts.find(p => p.id === productId);
      if (!product) return;

      const existing = cart.find(i => i.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...product, qty: 1 });
      }
      updateCartBadge();
      renderCart();
      showToast(`Đã thêm "${product.name}" vào giỏ báo giá!`);
    }

    function updateCartQty(productId, delta) {
      const idx = cart.findIndex(i => i.id === productId);
      if (idx === -1) return;
      cart[idx].qty += delta;
      if (cart[idx].qty <= 0) {
        cart.splice(idx, 1);
      }
      updateCartBadge();
      renderCart();
    }

    function updateCartBadge() {
      const count = cart.reduce((sum, item) => sum + item.qty, 0);
      document.getElementById('cartBadgeCount').textContent = count;
    }

    function renderCart() {
      const list = document.getElementById('cartItemsList');
      const totalEl = document.getElementById('cartTotalPrice');

      if (cart.length === 0) {
        list.innerHTML = `
          <div class="text-center py-10 space-y-2">
            <p class="text-xs sm:text-sm text-gray-500">Chưa có sản phẩm nào trong giỏ báo giá.</p>
            <button type="button" onclick="closeCart()" class="px-4 py-1.5 rounded-lg bg-brand-navy text-white text-xs font-semibold">
              Xem các mẫu bảng hiệu
            </button>
          </div>
        `;
        totalEl.textContent = '0đ';
        return;
      }

      let total = 0;
      list.innerHTML = cart.map(item => {
        total += item.salePrice * item.qty;
        return `
          <div class="flex gap-3 p-2.5 rounded-xl border border-gray-200 bg-white">
            <img
              src="${driveUrl(item.driveId)}"
              data-drive-id="${item.driveId}"
              data-label="${item.name}"
              onerror="imgFallback(this)"
              alt="${item.name}"
              class="w-14 h-14 rounded-lg object-cover border border-gray-100 shrink-0"
            />
            <div class="flex-1 min-w-0">
              <p class="text-xs font-semibold text-gray-800 leading-snug break-words">${item.name}</p>
              <p class="text-xs font-bold text-brand-primary mt-0.5">${formatVND(item.salePrice)}${item.unit}</p>
              <div class="flex items-center gap-2 mt-1.5">
                <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">-</button>
                <span class="text-xs font-bold">${item.qty}</span>
                <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">+</button>
              </div>
            </div>
          </div>
        `;
      }).join('');

      totalEl.textContent = formatVND(total);
    }

    document.getElementById('checkoutToQuoteBtn').addEventListener('click', () => {
      if (cart.length > 0) {
        const summary = cart.map(i => `- ${i.name} (SL: ${i.qty})`).join('\n');
        document.getElementById('qNote').value = `Yêu cầu báo giá các mẫu đã chọn:\n${summary}`;
      }
      closeCart();
      document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
      document.getElementById('qName').focus();
    });

    // ==================== 8. MODAL XEM CHI TIẾT SẢN PHẨM / DỰ ÁN / TIN TỨC ====================
    const detailModal = document.getElementById('detailModal');
    const detailModalContent = document.getElementById('detailModalContent');

    function openDetailModal(html) {
      detailModalContent.innerHTML = html;
      detailModal.classList.remove('hidden');
      detailModal.classList.add('flex');
    }

    function closeDetailModal() {
      detailModal.classList.add('hidden');
      detailModal.classList.remove('flex');
    }

    document.getElementById('closeDetailModalBtn').addEventListener('click', closeDetailModal);
    detailModal.addEventListener('click', (e) => {
      if (e.target === detailModal) closeDetailModal();
    });

    function openProductModal(id) {
      const p = allProducts.find(item => item.id === id);
      if (!p) return;
      const discount = Math.round(((p.originalPrice - p.salePrice) / p.originalPrice) * 100);

      openDetailModal(`
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-start">
          <div class="relative aspect-square rounded-xl overflow-hidden border border-gray-200 bg-gray-100">
            <img
              src="${driveUrl(p.driveId)}"
              data-drive-id="${p.driveId}"
              data-label="${p.name}"
              onerror="imgFallback(this)"
              alt="${p.name}"
              class="w-full h-full object-cover"
            />
            <span class="absolute top-2.5 left-2.5 px-2.5 py-1 rounded-full bg-brand-primary text-white text-xs font-extrabold">
              -${discount}%
            </span>
          </div>
          <div class="space-y-3">
            <p class="text-[11px] font-semibold uppercase text-gray-400">${p.catTitle} • ${p.subType}</p>
            <h3 class="text-base sm:text-lg font-extrabold text-brand-navy leading-snug">${p.name}</h3>
            <div class="flex items-baseline gap-2.5">
              <span class="text-sm text-gray-400 line-through">${formatVND(p.originalPrice)}</span>
              <span class="text-xl font-extrabold text-brand-primary">${formatVND(p.salePrice)}<span class="text-xs font-medium text-gray-500">${p.unit}</span></span>
            </div>
            <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">${p.desc}</p>
            <div class="pt-2 flex flex-col gap-2">
              <button type="button" onclick="addToCart('${p.id}'); closeDetailModal();" class="w-full py-2.5 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-xs sm:text-sm font-bold uppercase transition">
                + Thêm Vào Giỏ Báo Giá
              </button>
              <a href="tel:0903318354" class="w-full py-2.5 rounded-lg bg-brand-navy hover:bg-brand-navyLight text-white text-center text-xs sm:text-sm font-bold uppercase transition">
                Gọi Tư Vấn: 0903.318.354
              </a>
            </div>
          </div>
        </div>
      `);
    }

    function openProjectModal(id) {
      const pr = PROJECTS.find(item => item.id === id);
      if (!pr) return;

      openDetailModal(`
        <div class="space-y-4">
          <div class="aspect-[16/10] w-full rounded-xl overflow-hidden border border-gray-200 bg-gray-100">
            <img
              src="${driveUrl(pr.driveId)}"
              data-drive-id="${pr.driveId}"
              data-label="${pr.name}"
              onerror="imgFallback(this)"
              alt="${pr.name}"
              class="w-full h-full object-cover"
            />
          </div>
          <div class="space-y-2">
            <p class="text-xs font-bold uppercase text-brand-primary">${pr.category} • ${pr.location}</p>
            <h3 class="text-lg font-extrabold text-brand-navy">${pr.name}</h3>
            <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">${pr.desc}</p>
            <div class="pt-2">
              <a href="#form-bao-gia" onclick="closeDetailModal(); document.getElementById('qNote').value='Tôi muốn làm bảng hiệu mẫu tương tự dự án: ${pr.name}';" class="inline-block px-5 py-2.5 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-xs font-bold uppercase transition">
                Nhận Báo Giá Mẫu Tương Tự
              </a>
            </div>
          </div>
        </div>
      `);
    }

    function openNewsModal(id) {
      const post = NEWS_ARTICLES.find(item => item.id === id);
      if (!post) return;

      openDetailModal(`
        <div class="space-y-4">
          <div class="aspect-[16/9] w-full rounded-xl overflow-hidden border border-gray-200 bg-gray-100">
            <img
              src="${driveUrl(post.driveId)}"
              data-drive-id="${post.driveId}"
              data-label="${post.title}"
              onerror="imgFallback(this)"
              alt="${post.title}"
              class="w-full h-full object-cover"
            />
          </div>
          <div class="space-y-2">
            <div class="flex items-center gap-3 text-xs text-gray-400">
              <span class="font-bold text-brand-primary">${post.tag}</span>
              <span>• ${post.date}</span>
            </div>
            <h3 class="text-base sm:text-xl font-extrabold text-brand-navy leading-snug">${post.title}</h3>
            <p class="text-xs sm:text-sm text-gray-700 leading-relaxed">${post.content}</p>
          </div>
        </div>
      `);
    }

    // ==================== 9. FORM YÊU CẦU BÁO GIÁ (KHÔNG DÙNG ALERT) ====================
    document.getElementById('quoteForm').addEventListener('submit', (e) => {
      e.preventDefault();
      const name = document.getElementById('qName').value.trim();
      const phone = document.getElementById('qPhone').value.trim();

      if (!name || !phone) {
        showToast('Vui lòng nhập đầy đủ họ tên và số điện thoại.');
        return;
      }

      showToast(`Cảm ơn ${name}! Quảng Cáo Chí Ngọc đã nhận yêu cầu và sẽ gọi lại số ${phone} sớm nhất.`);
      e.target.reset();
    });

    // ==================== 10. MOBILE MENU DRAWER ====================
    const mobileDrawer = document.getElementById('mobileDrawer');
    const mobileDrawerOverlay = document.getElementById('mobileDrawerOverlay');

    function openMobileMenu() {
      mobileDrawerOverlay.classList.remove('hidden');
      setTimeout(() => mobileDrawerOverlay.classList.remove('opacity-0'), 10);
      mobileDrawer.classList.remove('-translate-x-full');
    }

    function closeMobileMenu() {
      mobileDrawerOverlay.classList.add('opacity-0');
      mobileDrawer.classList.add('-translate-x-full');
      setTimeout(() => mobileDrawerOverlay.classList.add('hidden'), 200);
    }

    document.getElementById('mobileMenuBtn').addEventListener('click', openMobileMenu);
    document.getElementById('closeMobileMenuBtn').addEventListener('click', closeMobileMenu);
    mobileDrawerOverlay.addEventListener('click', closeMobileMenu);
    document.querySelectorAll('.mobile-nav-link').forEach(link => {
      link.addEventListener('click', closeMobileMenu);
    });

    document.getElementById('mobileSubToggle').addEventListener('click', () => {
      const list = document.getElementById('mobileSubList');
      const arrow = document.getElementById('mobileSubArrow');
      list.classList.toggle('hidden');
      arrow.classList.toggle('rotate-180');
    });

    // ==================== 11. TOAST THÔNG BÁO ====================
    let toastTimer = null;
    function showToast(msg) {
      const box = document.getElementById('toastBox');
      box.textContent = msg;
      box.classList.remove('hidden');
      if (toastTimer) clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        box.classList.add('hidden');
      }, 3600);
    }

    // ==================== KHỞI CHẠY KHI TẢI TRANG ====================
    window.addEventListener('DOMContentLoaded', () => {
      renderProductSections('all');
      renderProjects();
      renderNews();
      startBannerAutoSlide();
    });
  </script>
</body>
</html>
