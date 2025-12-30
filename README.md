<!DOCTYPE html>
<html lang="fa">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>لذیذ فرد ارتا | Sam Sun</title>
  <link rel="stylesheet" href="https://unpkg.com/swiper/swiper-bundle.min.css" />
  <style>
    /* ===== Reset & Base ===== */
    * { margin:0; padding:0; box-sizing:border-box; font-family: 'Arial', sans-serif; }
    body { background:#fef8f2; color:#333; }
    a { text-decoration:none; color:inherit; }

    /* ===== Header ===== */
    header {
      position: fixed;
      top:0; left:0; right:0;
      background: rgba(255,255,255,0.95);
      display:flex;
      justify-content: space-between;
      align-items: center;
      padding:15px 50px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
      z-index: 1000;
    }
    .logo { font-size: 1.8rem; font-weight:bold; color:#d2691e; }
    nav a { margin-left: 20px; font-weight:500; transition:0.3s; }
    nav a:hover { color:#f7941e; }

    /* ===== Hero Section ===== */
    .hero {
      height: 100vh;
      background: url('https://images.unsplash.com/photo-1590080879320-c8a83b0fa0e7?auto=format&fit=crop&w=1470&q=80') center/cover no-repeat;
      display:flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align:center;
      color:#fff;
      position:relative;
    }
    .hero::after {
      content:'';
      position:absolute;
      top:0; left:0; right:0; bottom:0;
      background: rgba(0,0,0,0.4);
    }
    .hero-content {
      position: relative;
      z-index:1;
      animation: fadeInUp 1.5s ease forwards;
      opacity:0;
    }
    .hero h1 { font-size:3rem; margin-bottom:20px; }
    .hero p { font-size:1.2rem; }

    @keyframes fadeInUp {
      0% { opacity:0; transform: translateY(50px);}
      100% { opacity:1; transform: translateY(0);}
    }

    /* ===== Products Slider ===== */
    .products {
      padding: 100px 50px;
      text-align:center;
    }
    .products h2 { font-size:2rem; margin-bottom:40px; color:#d2691e; }

    .swiper-container { padding-bottom:50px; }
    .swiper-slide {
      background:#fff;
      border-radius:10px;
      box-shadow: 0 5px 15px rgba(0,0,0,0.1);
      overflow:hidden;
      transition: transform 0.3s;
    }
    .swiper-slide:hover { transform: scale(1.05); }
    .product-img { width:100%; height:200px; object-fit:cover; }
    .product-name { padding:15px; font-weight:bold; }

    /* ===== Export Section ===== */
    .export {
      padding:100px 50px;
      background:#f4e8dc;
      text-align:center;
    }
    .export h2 { font-size:2rem; color:#d2691e; margin-bottom:40px; }
    .flags { display:flex; justify-content:center; flex-wrap:wrap; gap:20px; }
    .flag { width:80px; height:50px; background:#fff; display:flex; justify-content:center; align-items:center; border-radius:8px; box-shadow:0 3px 8px rgba(0,0,0,0.1); transition:0.3s; cursor:pointer; }
    .flag:hover { transform: scale(1.1); }

    /* ===== Contact Button ===== */
    .contact-btn {
      position:fixed;
      bottom:30px;
      right:30px;
      background:#f7941e;
      color:#fff;
      padding:15px 25px;
      border-radius:50px;
      font-weight:bold;
      box-shadow: 0 5px 15px rgba(0,0,0,0.2);
      transition:0.3s;
      z-index:1000;
    }
    .contact-btn:hover { background:#d2691e; }

    /* ===== Responsive ===== */
    @media(max-width:768px){
      header { padding:15px 20px; }
      .hero h1 { font-size:2.2rem; }
      .hero p { font-size:1rem; }
      .products { padding:50px 20px; }
      .export { padding:50px 20px; }
    }
  </style>
</head>
<body>

  <!-- Header -->
  <header>
    <div class="logo">Sam Sun</div>
    <nav>
      <a href="#products">محصولات</a>
      <a href="#export">صادرات</a>
      <a href="#contact">تماس</a>
    </nav>
  </header>

  <!-- Hero Section -->
  <section class="hero">
    <div class="hero-content">
      <h1>طعم‌های لذیذ Sam Sun</h1>
      <p>از لاهیجان تا جهان</p>
    </div>
  </section>

  <!-- Products Section -->
  <section class="products" id="products">
    <h2>محصولات ما</h2>
    <div class="swiper-container">
      <div class="swiper-wrapper">
        <div class="swiper-slide">
          <img src="https://images.unsplash.com/photo-1606312612674-1d2ecf107c9f?auto=format&fit=crop&w=500&q=80" class="product-img" alt="بیسکوییت کرمدار">
          <div class="product-name">بیسکوییت کرمدار</div>
        </div>
        <div class="swiper-slide">
          <img src="https://images.unsplash.com/photo-1627308595229-7830a5c91f9f?auto=format&fit=crop&w=500&q=80" class="product-img" alt="بیسکریم">
          <div class="product-name">بیسکریم</div>
        </div>
        <div class="swiper-slide">
          <img src="https://images.unsplash.com/photo-1606312685759-299fd85e0d04?auto=format&fit=crop&w=500&q=80" class="product-img" alt="کیک">
          <div class="product-name">کیک</div>
        </div>
      </div>
      <!-- Add Pagination -->
      <div class="swiper-pagination"></div>
    </div>
  </section>

  <!-- Export Section -->
  <section class="export" id="export">
    <h2>صادرات ما</h2>
    <div class="flags">
      <div class="flag">🇿🇦</div>
      <div class="flag">🇸🇴</div>
      <div class="flag">🇹🇯</div>
      <div class="flag">🇺🇿</div>
      <div class="flag">🇮🇶</div>
      <div class="flag">🇱🇧</div>
      <div class="flag">🇵🇰</div>
      <div class="flag">🇸🇾</div>
    </div>
  </section>

  <!-- Contact Button -->
  <a href="#contact" class="contact-btn">تماس با ما</a>

  <!-- Swiper JS -->
  <script src="https://unpkg.com/swiper/swiper-bundle.min.js"></script>
  <script>
    const swiper = new Swiper('.swiper-container', {
      slidesPerView: 1,
      spaceBetween: 20,
      loop:true,
      pagination: { el: '.swiper-pagination', clickable:true },
      autoplay: { delay: 3000, disableOnInteraction: false },
      breakpoints: {
        768: { slidesPerView: 2 },
        1024: { slidesPerView: 3 }
      }
    });
  </script>

</body>
</html>
