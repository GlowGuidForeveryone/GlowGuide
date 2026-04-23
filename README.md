‎<!DOCTYPE html>
‎<html lang="en">
‎<head>
‎  <meta charset="UTF-8" />
‎  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
‎  <meta name="description" content="Honest skincare reviews and the best skincare products on Amazon. Expert-curated picks for every skin type — acne, dry, oily, sensitive, and combination." />
‎  <meta name="keywords" content="best skincare products, skincare reviews, Amazon skincare, face wash for acne, moisturizer, sunscreen, anti-aging" />
‎  <meta property="og:title" content="GlowGuide — Honest Skincare Reviews & Amazon's Best" />
‎  <meta property="og:description" content="Trusted skincare reviews and editor-curated Amazon picks for healthy, radiant skin." />
‎  <title>GlowGuide — Honest Skincare Reviews & Amazon's Best</title>
‎  <link rel="preconnect" href="https://fonts.googleapis.com" />
‎  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
‎  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet" />
‎  <style>
‎    /* =========================================
‎       CSS VARIABLES & RESET
‎    ========================================= */
‎    :root {
‎      --cream: #FAF7F2;
‎      --warm-white: #FDFBF8;
‎      --blush: #F2D9D0;
‎      --dusty-rose: #D4A59A;
‎      --terracotta: #C17B6C;
‎      --deep-rose: #9B5A4E;
‎      --sage: #C4CBB8;
‎      --soft-green: #8FA68A;
‎      --charcoal: #2C2523;
‎      --warm-gray: #7A6E6A;
‎      --light-border: #EDE8E3;
‎      --shadow-soft: 0 4px 24px rgba(44,37,35,0.07);
‎      --shadow-card: 0 2px 16px rgba(44,37,35,0.09);
‎      --radius: 16px;
‎      --radius-sm: 8px;
‎      --transition: all 0.3s cubic-bezier(0.4,0,0.2,1);
‎    }
‎
‎    [data-theme="dark"] {
‎      --cream: #1A1715;
‎      --warm-white: #211E1C;
‎      --blush: #3A2A26;
‎      --dusty-rose: #8A5A52;
‎      --terracotta: #C17B6C;
‎      --deep-rose: #D4947A;
‎      --sage: #3A4038;
‎      --soft-green: #6B8A6A;
‎      --charcoal: #F0EBE6;
‎      --warm-gray: #B0A8A3;
‎      --light-border: #3A3330;
‎      --shadow-soft: 0 4px 24px rgba(0,0,0,0.3);
‎      --shadow-card: 0 2px 16px rgba(0,0,0,0.3);
‎    }
‎
‎    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
‎
‎    html { scroll-behavior: smooth; font-size: 16px; }
‎
‎    body {
‎      font-family: 'DM Sans', sans-serif;
‎      background: var(--cream);
‎      color: var(--charcoal);
‎      line-height: 1.6;
‎      transition: background 0.3s, color 0.3s;
‎      overflow-x: hidden;
‎    }
‎
‎    img { max-width: 100%; display: block; }
‎    a { color: inherit; text-decoration: none; }
‎    button { cursor: pointer; font-family: inherit; border: none; }
‎
‎    /* =========================================
‎       TYPOGRAPHY
‎    ========================================= */
‎    h1, h2, h3, h4 {
‎      font-family: 'Cormorant Garamond', serif;
‎      line-height: 1.15;
‎      font-weight: 600;
‎    }
‎
‎    h1 { font-size: clamp(2.6rem, 5vw, 4.2rem); }
‎    h2 { font-size: clamp(1.9rem, 3vw, 2.8rem); }
‎    h3 { font-size: clamp(1.4rem, 2vw, 1.9rem); }
‎    h4 { font-size: 1.1rem; }
‎
‎    .serif-italic { font-style: italic; font-weight: 300; }
‎
‎    /* =========================================
‎       LAYOUT UTILITIES
‎    ========================================= */
‎    .container { max-width: 1200px; margin: 0 auto; padding: 0 24px; }
‎    .section { padding: 80px 0; }
‎    .section--sm { padding: 48px 0; }
‎    .grid-2 { display: grid; grid-template-columns: repeat(2,1fr); gap: 32px; }
‎    .grid-3 { display: grid; grid-template-columns: repeat(3,1fr); gap: 28px; }
‎    .grid-4 { display: grid; grid-template-columns: repeat(4,1fr); gap: 24px; }
‎    .flex { display: flex; }
‎    .flex-center { display: flex; align-items: center; justify-content: center; }
‎    .flex-between { display: flex; align-items: center; justify-content: space-between; }
‎    .gap-12 { gap: 12px; }
‎    .gap-16 { gap: 16px; }
‎    .mt-8 { margin-top: 8px; }
‎    .mt-16 { margin-top: 16px; }
‎    .mt-24 { margin-top: 24px; }
‎    .mt-40 { margin-top: 40px; }
‎    .text-center { text-align: center; }
‎
‎    /* =========================================
‎       DECORATIVE ELEMENTS
‎    ========================================= */
‎    .section-label {
‎      display: inline-flex;
‎      align-items: center;
‎      gap: 8px;
‎      font-size: 0.72rem;
‎      font-weight: 600;
‎      letter-spacing: 0.18em;
‎      text-transform: uppercase;
‎      color: var(--terracotta);
‎      margin-bottom: 16px;
‎    }
‎
‎    .section-label::before {
‎      content: '';
‎      width: 24px; height: 1px;
‎      background: var(--terracotta);
‎    }
‎
‎    .divider {
‎      width: 48px; height: 2px;
‎      background: linear-gradient(90deg, var(--dusty-rose), var(--terracotta));
‎      margin: 20px 0;
‎    }
‎
‎    .divider--center { margin: 20px auto; }
‎
‎    /* =========================================
‎       BADGES
‎    ========================================= */
‎    .badge {
‎      display: inline-flex;
‎      align-items: center;
‎      gap: 4px;
‎      font-size: 0.68rem;
‎      font-weight: 600;
‎      letter-spacing: 0.08em;
‎      text-transform: uppercase;
‎      padding: 4px 10px;
‎      border-radius: 20px;
‎    }
‎
‎    .badge--editors {
‎      background: linear-gradient(135deg, var(--terracotta), var(--deep-rose));
‎      color: white;
‎    }
‎
‎    .badge--trending {
‎      background: var(--blush);
‎      color: var(--deep-rose);
‎    }
‎
‎    .badge--new {
‎      background: var(--sage);
‎      color: #3A4A35;
‎    }
‎
‎    .badge--sale {
‎      background: #F5E6C8;
‎      color: #8A6020;
‎    }
‎
‎    /* =========================================
‎       STAR RATINGS
‎    ========================================= */
‎    .stars {
‎      display: flex;
‎      gap: 2px;
‎      align-items: center;
‎    }
‎
‎    .star {
‎      width: 14px; height: 14px;
‎      color: #F5B732;
‎    }
‎
‎    .star--half { color: #F5B732; opacity: 0.5; }
‎
‎    .rating-text {
‎      font-size: 0.8rem;
‎      color: var(--warm-gray);
‎      margin-left: 4px;
‎    }
‎
‎    /* =========================================
‎       BUTTONS
‎    ========================================= */
‎    .btn {
‎      display: inline-flex;
‎      align-items: center;
‎      justify-content: center;
‎      gap: 8px;
‎      padding: 14px 28px;
‎      border-radius: 50px;
‎      font-size: 0.85rem;
‎      font-weight: 600;
‎      letter-spacing: 0.04em;
‎      transition: var(--transition);
‎      white-space: nowrap;
‎    }
‎
‎    .btn--primary {
‎      background: linear-gradient(135deg, var(--terracotta) 0%, var(--deep-rose) 100%);
‎      color: white;
‎      box-shadow: 0 4px 20px rgba(155,90,78,0.35);
‎    }
‎
‎    .btn--primary:hover {
‎      transform: translateY(-2px);
‎      box-shadow: 0 8px 28px rgba(155,90,78,0.45);
‎    }
‎
‎    .btn--secondary {
‎      background: var(--warm-white);
‎      color: var(--charcoal);
‎      border: 1.5px solid var(--light-border);
‎    }
‎
‎    .btn--secondary:hover {
‎      border-color: var(--dusty-rose);
‎      background: var(--blush);
‎      transform: translateY(-1px);
‎    }
‎
‎    .btn--amazon {
‎      background: linear-gradient(135deg, #FF9900, #E88800);
‎      color: white;
‎      width: 100%;
‎      font-size: 0.82rem;
‎      padding: 12px 20px;
‎      box-shadow: 0 3px 12px rgba(232,136,0,0.3);
‎    }
‎
‎    .btn--amazon:hover {
‎      transform: translateY(-2px);
‎      box-shadow: 0 6px 20px rgba(232,136,0,0.4);
‎    }
‎
‎    .btn--amazon .amazon-icon {
‎      font-size: 1rem;
‎    }
‎
‎    .btn--outline {
‎      background: transparent;
‎      border: 1.5px solid var(--dusty-rose);
‎      color: var(--deep-rose);
‎    }
‎
‎    .btn--outline:hover {
‎      background: var(--blush);
‎    }
‎
‎    /* =========================================
‎       TOP BAR
‎    ========================================= */
‎    .topbar {
‎      background: var(--charcoal);
‎      color: var(--cream);
‎      padding: 8px 0;
‎      font-size: 0.75rem;
‎      text-align: center;
‎      letter-spacing: 0.04em;
‎    }
‎
‎    .topbar a { color: var(--dusty-rose); text-decoration: underline; }
‎
‎    /* =========================================
‎       NAVIGATION
‎    ========================================= */
‎    .nav {
‎      background: var(--warm-white);
‎      border-bottom: 1px solid var(--light-border);
‎      position: sticky;
‎      top: 0;
‎      z-index: 1000;
‎      box-shadow: 0 2px 20px rgba(44,37,35,0.05);
‎      transition: background 0.3s;
‎    }
‎
‎    .nav__inner {
‎      display: flex;
‎      align-items: center;
‎      justify-content: space-between;
‎      height: 70px;
‎    }
‎
‎    .nav__logo {
‎      font-family: 'Cormorant Garamond', serif;
‎      font-size: 1.65rem;
‎      font-weight: 600;
‎      color: var(--charcoal);
‎      display: flex;
‎      align-items: center;
‎      gap: 8px;
‎    }
‎
‎    .nav__logo-icon {
‎      width: 32px; height: 32px;
‎      background: linear-gradient(135deg, var(--dusty-rose), var(--terracotta));
‎      border-radius: 50%;
‎      display: flex; align-items: center; justify-content: center;
‎      font-size: 0.9rem;
‎    }
‎
‎    .nav__links {
‎      display: flex;
‎      align-items: center;
‎      gap: 32px;
‎      list-style: none;
‎    }
‎
‎    .nav__links a {
‎      font-size: 0.85rem;
‎      font-weight: 500;
‎      color: var(--warm-gray);
‎      transition: var(--transition);
‎      position: relative;
‎    }
‎
‎    .nav__links a:hover { color: var(--terracotta); }
‎
‎    .nav__links a.active {
‎      color: var(--charcoal);
‎      font-weight: 600;
‎    }
‎
‎    .nav__links a.active::after {
‎      content: '';
‎      position: absolute;
‎      bottom: -4px; left: 0; right: 0;
‎      height: 2px;
‎      background: var(--terracotta);
‎      border-radius: 2px;
‎    }
‎
‎    .nav__actions {
‎      display: flex;
‎      align-items: center;
‎      gap: 16px;
‎    }
‎
‎    .search-bar {
‎      display: flex;
‎      align-items: center;
‎      background: var(--cream);
‎      border: 1.5px solid var(--light-border);
‎      border-radius: 50px;
‎      padding: 8px 16px;
‎      gap: 8px;
‎      transition: var(--transition);
‎    }
‎
‎    .search-bar:focus-within {
‎      border-color: var(--dusty-rose);
‎      box-shadow: 0 0 0 3px rgba(212,165,154,0.15);
‎    }
‎
‎    .search-bar input {
‎      background: none;
‎      border: none;
‎      outline: none;
‎      font-size: 0.82rem;
‎      color: var(--charcoal);
‎      width: 160px;
‎      font-family: inherit;
‎    }
‎
‎    .search-bar input::placeholder { color: var(--warm-gray); }
‎
‎    .search-bar svg { color: var(--warm-gray); flex-shrink: 0; }
‎
‎    .theme-toggle {
‎      width: 38px; height: 38px;
‎      border-radius: 50%;
‎      background: var(--cream);
‎      border: 1.5px solid var(--light-border);
‎      display: flex; align-items: center; justify-content: center;
‎      font-size: 1rem;
‎      transition: var(--transition);
‎    }
‎
‎    .theme-toggle:hover { border-color: var(--dusty-rose); background: var(--blush); }
‎
‎    .hamburger {
‎      display: none;
‎      flex-direction: column;
‎      gap: 5px;
‎      padding: 4px;
‎      background: none;
‎    }
‎
‎    .hamburger span {
‎      display: block;
‎      width: 22px; height: 2px;
‎      background: var(--charcoal);
‎      border-radius: 2px;
‎      transition: var(--transition);
‎    }
‎
‎    /* =========================================
‎       HERO
‎    ========================================= */
‎    .hero {
‎      background: var(--warm-white);
‎      padding: 80px 0 60px;
‎      overflow: hidden;
‎      position: relative;
‎    }
‎
‎    .hero::before {
‎      content: '';
‎      position: absolute;
‎      top: -100px; right: -100px;
‎      width: 500px; height: 500px;
‎      background: radial-gradient(circle, rgba(242,217,208,0.5) 0%, transparent 70%);
‎      pointer-events: none;
‎    }
‎
‎    .hero::after {
‎      content: '';
‎      position: absolute;
‎      bottom: -80px; left: -80px;
‎      width: 400px; height: 400px;
‎      background: radial-gradient(circle, rgba(196,203,184,0.3) 0%, transparent 70%);
‎      pointer-events: none;
‎    }
‎
‎    .hero__inner {
‎      display: grid;
‎      grid-template-columns: 1fr 1fr;
‎      gap: 60px;
‎      align-items: center;
‎      position: relative;
‎      z-index: 1;
‎    }
‎
‎    .hero__eyebrow {
‎      display: inline-flex;
‎      align-items: center;
‎      gap: 8px;
‎      background: var(--blush);
‎      color: var(--deep-rose);
‎      font-size: 0.75rem;
‎      font-weight: 600;
‎      letter-spacing: 0.1em;
‎      text-transform: uppercase;
‎      padding: 6px 16px;
‎      border-radius: 20px;
‎      margin-bottom: 20px;
‎    }
‎
‎    .hero__title {
‎      color: var(--charcoal);
‎      margin-bottom: 20px;
‎      letter-spacing: -0.02em;
‎    }
‎
‎    .hero__title em {
‎      font-style: italic;
‎      color: var(--terracotta);
‎      font-weight: 300;
‎    }
‎
‎    .hero__desc {
‎      font-size: 1rem;
‎      color: var(--warm-gray);
‎      line-height: 1.75;
‎      margin-bottom: 32px;
‎      max-width: 440px;
‎    }
‎
‎    .hero__actions { display: flex; gap: 14px; flex-wrap: wrap; }
‎
‎    .hero__trust {
‎      display: flex;
‎      align-items: center;
‎      gap: 24px;
‎      margin-top: 36px;
‎      padding-top: 28px;
‎      border-top: 1px solid var(--light-border);
‎    }
‎
‎    .hero__trust-item {
‎      display: flex;
‎      flex-direction: column;
‎    }
‎
‎    .hero__trust-num {
‎      font-family: 'Cormorant Garamond', serif;
‎      font-size: 1.6rem;
‎      font-weight: 600;
‎      color: var(--terracotta);
‎    }
‎
‎    .hero__trust-label {
‎      font-size: 0.75rem;
‎      color: var(--warm-gray);
‎    }
‎
‎    .hero__trust-divider {
‎      width: 1px; height: 36px;
‎      background: var(--light-border);
‎    }
‎
‎    .hero__visual {
‎      position: relative;
‎      display: flex;
‎      justify-content: center;
‎    }
‎
‎    .hero__card-stack {
‎      position: relative;
‎      width: 360px;
‎      height: 400px;
‎    }
‎
‎    .hero__card {
‎      position: absolute;
‎      background: var(--warm-white);
‎      border-radius: var(--radius);
‎      box-shadow: var(--shadow-card);
‎      border: 1px solid var(--light-border);
‎      padding: 20px;
‎      width: 280px;
‎    }
‎
‎    .hero__card--main {
‎      top: 0; left: 40px;
‎      z-index: 3;
‎    }
‎
‎    .hero__card--back1 {
‎      top: 30px; left: 0;
‎      z-index: 1;
‎      opacity: 0.7;
‎      transform: rotate(-4deg);
‎    }
‎
‎    .hero__card--back2 {
‎      top: 20px; left: 80px;
‎      z-index: 2;
‎      opacity: 0.85;
‎      transform: rotate(3deg);
‎    }
‎
‎    .product-img-placeholder {
‎      border-radius: var(--radius-sm);
‎      margin-bottom: 12px;
‎      overflow: hidden;
‎      display: flex;
‎      align-items: center;
‎      justify-content: center;
‎      font-size: 3rem;
‎    }
‎
‎    .product-img-placeholder--lg { height: 160px; background: var(--blush); }
‎    .product-img-placeholder--sm { height: 100px; background: var(--sage); }
‎
‎    /* =========================================
‎       CATEGORY PILLS
‎    ========================================= */
‎    .categories {
‎      background: var(--cream);
‎      border-bottom: 1px solid var(--light-border);
‎      padding: 0;
‎      overflow-x: auto;
‎      scrollbar-width: none;
‎    }
‎
‎    .categories::-webkit-scrollbar { display: none; }
‎
‎    .categories__inner {
‎      display: flex;
‎      gap: 8px;
‎      padding: 16px 24px;
‎      white-space: nowrap;
‎      max-width: 1200px;
‎      margin: 0 auto;
‎    }
‎
‎    .cat-pill {
‎      display: inline-flex;
‎      align-items: center;
‎      gap: 6px;
‎      padding: 8px 18px;
‎      background: var(--warm-white);
‎      border: 1.5px solid var(--light-border);
‎      border-radius: 50px;
‎      font-size: 0.8rem;
‎      font-weight: 500;
‎      color: var(--warm-gray);
‎      cursor: pointer;
‎      transition: var(--transition);
‎      white-space: nowrap;
‎    }
‎
‎    .cat-pill:hover, .cat-pill.active {
‎      background: var(--blush);
‎      border-color: var(--dusty-rose);
‎      color: var(--deep-rose);
‎    }
‎
‎    .cat-pill.active { font-weight: 600; }
‎
‎    /* =========================================
‎       PRODUCT CARDS
‎    ========================================= */
‎    .product-card {
‎      background: var(--warm-white);
‎      border-radius: var(--radius);
‎      border: 1px solid var(--light-border);
‎      overflow: hidden;
‎      transition: var(--transition);
‎      display: flex;
‎      flex-direction: column;
‎      position: relative;
‎    }
‎
‎    .product-card:hover {
‎      transform: translateY(-4px);
‎      box-shadow: 0 16px 40px rgba(44,37,35,0.12);
‎      border-color: var(--blush);
‎    }
‎
‎    .product-card__badge-area {
‎      position: absolute;
‎      top: 14px; left: 14px;
‎      display: flex;
‎      flex-direction: column;
‎      gap: 6px;
‎      z-index: 2;
‎    }
‎
‎    .product-card__wishlist {
‎      position: absolute;
‎      top: 14px; right: 14px;
‎      width: 32px; height: 32px;
‎      background: var(--warm-white);
‎      border-radius: 50%;
‎      display: flex; align-items: center; justify-content: center;
‎      border: 1px solid var(--light-border);
‎      font-size: 0.9rem;
‎      cursor: pointer;
‎      transition: var(--transition);
‎      z-index: 2;
‎    }
‎
‎    .product-card__wishlist:hover { border-color: var(--terracotta); }
‎
‎    .product-card__img {
‎      height: 200px;
‎      display: flex;
‎      align-items: center;
‎      justify-content: center;
‎      font-size: 4.5rem;
‎    }
‎
‎    .product-card__body {
‎      padding: 18px;
‎      flex: 1;
‎      display: flex;
‎      flex-direction: column;
‎    }
‎
‎    .product-card__brand {
‎      font-size: 0.7rem;
‎      font-weight: 600;
‎      letter-spacing: 0.1em;
‎      text-transform: uppercase;
‎      color: var(--warm-gray);
‎      margin-bottom: 4px;
‎    }
‎
‎    .product-card__name {
‎      font-family: 'Cormorant Garamond', serif;
‎      font-size: 1.15rem;
‎      font-weight: 600;
‎      color: var(--charcoal);
‎      margin-bottom: 8px;
‎      line-height: 1.3;
‎    }
‎
‎    .product-card__desc {
‎      font-size: 0.8rem;
‎      color: var(--warm-gray);
‎      line-height: 1.5;
‎      margin-bottom: 12px;
‎      flex: 1;
‎    }
‎
‎    .product-card__skin-types {
‎      display: flex;
‎      flex-wrap: wrap;
‎      gap: 4px;
‎      margin-bottom: 12px;
‎    }
‎
‎    .skin-tag {
‎      font-size: 0.65rem;
‎      font-weight: 500;
‎      padding: 3px 8px;
‎      border-radius: 20px;
‎      background: var(--cream);
‎      color: var(--warm-gray);
‎      border: 1px solid var(--light-border);
‎    }
‎
‎    .product-card__footer {
‎      padding: 16px 18px;
‎      border-top: 1px solid var(--light-border);
‎      display: flex;
‎      flex-direction: column;
‎      gap: 10px;
‎    }
‎
‎    .product-card__price-row {
‎      display: flex;
‎      align-items: center;
‎      justify-content: space-between;
‎    }
‎
‎    .product-card__rating { display: flex; align-items: center; gap: 6px; }
‎
‎    .price {
‎      font-family: 'Cormorant Garamond', serif;
‎      font-size: 1.3rem;
‎      font-weight: 600;
‎      color: var(--charcoal);
‎    }
‎
‎    .price--from { font-size: 0.7rem; color: var(--warm-gray); font-weight: 400; margin-right: 2px; }
‎
‎    /* =========================================
‎       COMPARISON TABLE
‎    ========================================= */
‎    .comparison-table {
‎      width: 100%;
‎      border-collapse: separate;
‎      border-spacing: 0;
‎      border-radius: var(--radius);
‎      overflow: hidden;
‎      border: 1px solid var(--light-border);
‎    }
‎
‎    .comparison-table thead { background: var(--blush); }
‎
‎    .comparison-table th {
‎      padding: 16px 20px;
‎      font-family: 'Cormorant Garamond', serif;
‎      font-size: 1.05rem;
‎      font-weight: 600;
‎      text-align: left;
‎      color: var(--charcoal);
‎      border-bottom: 1px solid var(--light-border);
‎    }
‎
‎    .comparison-table th:first-child { border-radius: var(--radius) 0 0 0; }
‎    .comparison-table th:last-child { border-radius: 0 var(--radius) 0 0; }
‎
‎    .comparison-table td {
‎      padding: 14px 20px;
‎      font-size: 0.85rem;
‎      color: var(--charcoal);
‎      border-bottom: 1px solid var(--light-border);
‎      vertical-align: middle;
‎    }
‎
‎    .comparison-table tr:last-child td { border-bottom: none; }
‎    .comparison-table tr:nth-child(even) td { background: var(--cream); }
‎
‎    .comparison-table .rank { font-weight: 700; color: var(--terracotta); }
‎
‎    .check { color: #6AAF6A; font-weight: 700; }
‎    .cross { color: #CB6060; font-weight: 700; }
‎
‎    /* =========================================
‎       BLOG CARDS
‎    ========================================= */
‎    .blog-card {
‎      background: var(--warm-white);
‎      border-radius: var(--radius);
‎      border: 1px solid var(--light-border);
‎      overflow: hidden;
‎      transition: var(--transition);
‎      display: flex;
‎      flex-direction: column;
‎    }
‎
‎    .blog-card:hover {
‎      transform: translateY(-4px);
‎      box-shadow: var(--shadow-soft);
‎      border-color: var(--blush);
‎    }
‎
‎    .blog-card__img {
‎      height: 180px;
‎      display: flex;
‎      align-items: center;
‎      justify-content: center;
‎      font-size: 3.5rem;
‎    }
‎
‎    .blog-card__body { padding: 20px; flex: 1; }
‎
‎    .blog-card__category {
‎      font-size: 0.68rem;
‎      font-weight: 600;
‎      letter-spacing: 0.1em;
‎      text-transform: uppercase;
‎      color: var(--terracotta);
‎      margin-bottom: 8px;
‎    }
‎
‎    .blog-card__title {
‎      font-family: 'Cormorant Garamond', serif;
‎      font-size: 1.2rem;
‎      font-weight: 600;
‎      color: var(--charcoal);
‎      margin-bottom: 10px;
‎      line-height: 1.35;
‎    }
‎
‎    .blog-card__title a:hover { color: var(--terracotta); }
‎
‎    .blog-card__excerpt {
‎      font-size: 0.8rem;
‎      color: var(--warm-gray);
‎      line-height: 1.55;
‎      margin-bottom: 16px;
‎    }
‎
‎    .blog-card__meta {
‎      display: flex;
‎      align-items: center;
‎      gap: 12px;
‎      font-size: 0.75rem;
‎      color: var(--warm-gray);
‎    }
‎
‎    .blog-card__meta-divider { width: 3px; height: 3px; border-radius: 50%; background: var(--light-border); }
‎
‎    /* =========================================
‎       REVIEW SECTION
‎    ========================================= */
‎    .review-card {
‎      background: var(--warm-white);
‎      border-radius: var(--radius);
‎      padding: 28px;
‎      border: 1px solid var(--light-border);
‎      position: relative;
‎    }
‎
‎    .review-card::before {
‎      content: '"';
‎      position: absolute;
‎      top: 16px; left: 24px;
‎      font-family: 'Cormorant Garamond', serif;
‎      font-size: 4rem;
‎      color: var(--blush);
‎      line-height: 1;
‎    }
‎
‎    .review-card__text {
‎      font-size: 0.88rem;
‎      color: var(--warm-gray);
‎      line-height: 1.65;
‎      margin-bottom: 16px;
‎      padding-top: 28px;
‎    }
‎
‎    .reviewer {
‎      display: flex;
‎      align-items: center;
‎      gap: 12px;
‎    }
‎
‎    .reviewer__avatar {
‎      width: 40px; height: 40px;
‎      border-radius: 50%;
‎      display: flex; align-items: center; justify-content: center;
‎      font-size: 1.1rem;
‎    }
‎
‎    .reviewer__name {
‎      font-size: 0.85rem;
‎      font-weight: 600;
‎      color: var(--charcoal);
‎    }
‎
‎    .reviewer__detail { font-size: 0.75rem; color: var(--warm-gray); }
‎
‎    /* =========================================
‎       NEWSLETTER SECTION
‎    ========================================= */
‎    .newsletter {
‎      background: linear-gradient(135deg, var(--charcoal) 0%, #4A3835 100%);
‎      color: var(--cream);
‎      border-radius: var(--radius);
‎      padding: 60px;
‎      text-align: center;
‎      position: relative;
‎      overflow: hidden;
‎    }
‎
‎    .newsletter::before {
‎      content: '';
‎      position: absolute;
‎      top: -50px; right: -50px;
‎      width: 250px; height: 250px;
‎      background: radial-gradient(circle, rgba(242,217,208,0.15) 0%, transparent 70%);
‎    }
‎
‎    .newsletter::after {
‎      content: '';
‎      position: absolute;
‎      bottom: -50px; left: -50px;
‎      width: 200px; height: 200px;
‎      background: radial-gradient(circle, rgba(196,203,184,0.1) 0%, transparent 70%);
‎    }
‎
‎    .newsletter__title {
‎      color: var(--cream);
‎      margin-bottom: 12px;
‎    }
‎
‎    .newsletter__desc {
‎      color: rgba(250,247,242,0.7);
‎      font-size: 0.95rem;
‎      margin-bottom: 32px;
‎    }
‎
‎    .newsletter__form {
‎      display: flex;
‎      gap: 12px;
‎      max-width: 460px;
‎      margin: 0 auto;
‎      position: relative;
‎      z-index: 1;
‎    }
‎
‎    .newsletter__form input {
‎      flex: 1;
‎      padding: 14px 20px;
‎      border-radius: 50px;
‎      border: 1.5px solid rgba(242,217,208,0.3);
‎      background: rgba(255,255,255,0.08);
‎      color: var(--cream);
‎      font-size: 0.85rem;
‎      font-family: inherit;
‎      outline: none;
‎      transition: var(--transition);
‎    }
‎
‎    .newsletter__form input::placeholder { color: rgba(250,247,242,0.45); }
‎
‎    .newsletter__form input:focus { border-color: var(--dusty-rose); }
‎
‎    /* =========================================
‎       PROS & CONS
‎    ========================================= */
‎    .pros-cons {
‎      display: grid;
‎      grid-template-columns: 1fr 1fr;
‎      gap: 16px;
‎    }
‎
‎    .pros, .cons {
‎      border-radius: var(--radius-sm);
‎      padding: 20px;
‎    }
‎
‎    .pros { background: #F0F8F0; border: 1px solid #C8E6C8; }
‎    .cons { background: #FDF5F5; border: 1px solid #EFCECE; }
‎
‎    [data-theme="dark"] .pros { background: #1E2E1E; border-color: #3A5A3A; }
‎    [data-theme="dark"] .cons { background: #2E1E1E; border-color: #5A3A3A; }
‎
‎    .pros__title, .cons__title {
‎      font-size: 0.82rem;
‎      font-weight: 700;
‎      letter-spacing: 0.06em;
‎      text-transform: uppercase;
‎      margin-bottom: 12px;
‎    }
‎
‎    .pros__title { color: #4A8A4A; }
‎    .cons__title { color: #8A4A4A; }
‎
‎    [data-theme="dark"] .pros__title { color: #7ABF7A; }
‎    [data-theme="dark"] .cons__title { color: #BF7A7A; }
‎
‎    .pros__list, .cons__list {
‎      list-style: none;
‎      display: flex;
‎      flex-direction: column;
‎      gap: 8px;
‎    }
‎
‎    .pros__list li, .cons__list li {
‎      display: flex;
‎      align-items: flex-start;
‎      gap: 8px;
‎      font-size: 0.82rem;
‎      color: var(--charcoal);
‎      line-height: 1.45;
‎    }
‎
‎    .pros__list li::before { content: '✓'; color: #4A8A4A; font-weight: 700; flex-shrink: 0; }
‎    .cons__list li::before { content: '✗'; color: #8A4A4A; font-weight: 700; flex-shrink: 0; }
‎
‎    [data-theme="dark"] .pros__list li::before { color: #7ABF7A; }
‎    [data-theme="dark"] .cons__list li::before { color: #BF7A7A; }
‎
‎    /* =========================================
‎       FULL REVIEW LAYOUT
‎    ========================================= */
‎    .review-layout {
‎      display: grid;
‎      grid-template-columns: 1fr 320px;
‎      gap: 40px;
‎      align-items: start;
‎    }
‎
‎    .review-sticky {
‎      position: sticky;
‎      top: 90px;
‎    }
‎
‎    .review-buy-box {
‎      background: var(--warm-white);
‎      border-radius: var(--radius);
‎      border: 1px solid var(--light-border);
‎      padding: 24px;
‎    }
‎
‎    .review-buy-box__img {
‎      height: 200px;
‎      background: var(--blush);
‎      border-radius: var(--radius-sm);
‎      display: flex; align-items: center; justify-content: center;
‎      font-size: 5rem;
‎      margin-bottom: 16px;
‎    }
‎
‎    .review-buy-box__name {
‎      font-family: 'Cormorant Garamond', serif;
‎      font-size: 1.3rem;
‎      font-weight: 600;
‎      margin-bottom: 8px;
‎    }
‎
‎    .overall-score {
‎      background: linear-gradient(135deg, var(--blush), var(--cream));
‎      border-radius: var(--radius-sm);
‎      padding: 16px;
‎      text-align: center;
‎      margin: 16px 0;
‎    }
‎
‎    .overall-score__num {
‎      font-family: 'Cormorant Garamond', serif;
‎      font-size: 3rem;
‎      font-weight: 600;
‎      color: var(--terracotta);
‎      line-height: 1;
‎    }
‎
‎    .overall-score__label {
‎      font-size: 0.72rem;
‎      font-weight: 600;
‎      text-transform: uppercase;
‎      letter-spacing: 0.1em;
‎      color: var(--warm-gray);
‎      margin-top: 4px;
‎    }
‎
‎    .score-bars { display: flex; flex-direction: column; gap: 10px; }
‎
‎    .score-bar { display: flex; align-items: center; gap: 12px; font-size: 0.78rem; }
‎    .score-bar__label { width: 100px; color: var(--warm-gray); flex-shrink: 0; }
‎    .score-bar__track {
‎      flex: 1;
‎      height: 6px;
‎      background: var(--light-border);
‎      border-radius: 3px;
‎      overflow: hidden;
‎    }
‎
‎    .score-bar__fill {
‎      height: 100%;
‎      background: linear-gradient(90deg, var(--dusty-rose), var(--terracotta));
‎      border-radius: 3px;
‎      transition: width 1s ease;
‎    }
‎
‎    .score-bar__val { width: 28px; text-align: right; font-weight: 600; color: var(--terracotta); font-size: 0.78rem; }
‎
‎    /* =========================================
‎       INGREDIENT TAGS
‎    ========================================= */
‎    .ingredient-grid {
‎      display: flex;
‎      flex-wrap: wrap;
‎      gap: 8px;
‎      margin-top: 16px;
‎    }
‎
‎    .ingredient-tag {
‎      background: var(--cream);
‎      border: 1px solid var(--light-border);
‎      border-radius: var(--radius-sm);
‎      padding: 8px 14px;
‎      font-size: 0.8rem;
‎    }
‎
‎    .ingredient-tag__name {
‎      font-weight: 600;
‎      color: va
