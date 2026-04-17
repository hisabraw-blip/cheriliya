# cheriliya
متجر 
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>متجري الاحترافي - تسوق ذكي</title>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: linear-gradient(45deg, #667eea 0%, #764ba2 100%);
            --success: linear-gradient(45deg, #28a745, #20c997);
            --danger: linear-gradient(45deg, #dc3545, #c82333);
            --warning: linear-gradient(45deg, #ffc107, #e0a800);
            --shadow: 0 10px 40px rgba(0,0,0,0.2);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Cairo', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            color: #333;
            overflow-x: hidden;
        }

        /* Header */
        .header {
            background: rgba(255,255,255,0.98);
            backdrop-filter: blur(20px);
            padding: 1rem 2rem;
            box-shadow: var(--shadow);
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        .nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            max-width: 1400px;
            margin: 0 auto;
        }

        .logo {
            font-size: 2rem;
            font-weight: 700;
            background: var(--primary);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .nav-links {
            display: flex;
            gap: 2rem;
            list-style: none;
        }

        .nav-links a {
            text-decoration: none;
            color: #333;
            font-weight: 500;
            transition: color 0.3s;
            position: relative;
        }

        .nav-links a:hover {
            color: #667eea;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            right: 0;
            width: 0;
            height: 2px;
            background: var(--primary);
            transition: width 0.3s;
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        .search-container {
            position: relative;
            flex: 1;
            max-width: 400px;
            margin: 0 2rem;
        }

        .search-box {
            width: 100%;
            padding: 0.8rem 1rem 0.8rem 3rem;
            border: 2px solid #eee;
            border-radius: 50px;
            font-size: 1rem;
            transition: all 0.3s;
            background: rgba(255,255,255,0.9);
        }

        .search-box:focus {
            outline: none;
            border-color: #667eea;
            box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
        }

        .search-icon {
            position: absolute;
            right: 1.2rem;
            top: 50%;
            transform: translateY(-50%);
            color: #999;
        }

        .cart-info {
            display: flex;
            align-items: center;
            gap: 1rem;
            position: relative;
        }

        .cart-badge {
            background: var(--danger);
            color: white;
            border-radius: 50%;
            padding: 0.3rem 0.6rem;
            font-size: 0.8rem;
            font-weight: 600;
            min-width: 20px;
            text-align: center;
        }

        /* Filters */
        .filters {
            background: rgba(255,255,255,0.95);
            backdrop-filter: blur(10px);
            padding: 2rem;
            margin: 2rem auto;
            max-width: 1400px;
            border-radius: 20px;
            box-shadow: var(--shadow);
        }

        .filters h3 {
            margin-bottom: 1.5rem;
            color: #333;
            font-size: 1.5rem;
        }

        .filter-group {
            display: flex;
            gap: 1rem;
            flex-wrap: wrap;
            align-items: center;
        }

        .filter-btn {
            padding: 0.7rem 1.5rem;
            border: 2px solid #eee;
            background: white;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s;
            font-weight: 500;
        }

        .filter-btn.active,
        .filter-btn:hover {
            background: var(--primary);
            color: white;
            border-color: transparent;
            transform: translateY(-2px);
        }

        .price-range {
            display: flex;
            align-items: center;
            gap: 1rem;
            margin-right: auto;
        }

        .price-inputs input {
            width: 80px;
            padding: 0.5rem;
            border: 2px solid #eee;
            border-radius: 8px;
            text-align: center;
        }

        /* Products */
        .products {
            max-width: 1400px;
            margin: 2rem auto;
            padding: 0 2rem;
        }

        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
            gap: 2rem;
            margin-bottom: 2rem;
        }

        .product-card {
            background: rgba(255,255,255,0.95);
            border-radius: 20px;
            overflow: hidden;
            box-shadow: var(--shadow);
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            backdrop-filter: blur(10px);
            position: relative;
        }

        .product-card:hover {
            transform: translateY(-15px) scale(1.02);
            box-shadow: 0 25px 80px rgba(0,0,0,0.3);
        }

        .product-badge {
            position: absolute;
            top: 1rem;
            left: 1rem;
            background: var(--success);
            color: white;
            padding: 0.3rem 0.8rem;
            border-radius: 20px;
            font-size: 0.8rem;
            font-weight: 600;
        }

        .product-image {
            width: 100%;
            height: 280px;
            object-fit: cover;
            transition: transform 0.5s ease;
        }

        .product-card:hover .product-image {
            transform: scale(1.1);
        }

        .product-info {
            padding: 1.8rem;
        }

        .product-title {
            font-size: 1.3rem;
            font-weight: 600;
            margin-bottom: 0.8rem;
            color: #333;
            line-height: 1.4;
        }

        .product-rating {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            margin-bottom: 1rem;
        }

        .stars {
            color: #ffc107;
            font-size: 1.1rem;
        }

        .product-price {
            font-size: 1.6rem;
            font-weight: 700;
            color: #667eea;
            margin-bottom: 1rem;
        }

        .old-price {
            text-decoration: line-through;
            color: #999;
            font-size: 1.1rem;
            margin-right: 0.5rem;
        }

        .product-actions {
            display: flex;
            gap: 0.8rem;
            margin-bottom: 1rem;
        }

        .btn {
            flex: 1;
            padding: 0.8rem;
            border: none;
            border-radius: 12px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            font-size: 0.9rem;
        }

        .add-to-cart {
            background: var(--primary);
            color: white;
        }

        .add-to-cart:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 25px rgba(102, 126, 234, 0.4);
        }

        .wishlist {
            background: transparent;
            color: #999;
            border: 2px solid #eee;
        }

        .wishlist:hover {
            background: #ff4757;
            color: white;
            border-color: #ff4757;
        }

        /* Cart Modal */
        .cart-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.85);
            z-index: 2000;
            backdrop-filter: blur(10px);
        }

        .cart-content {
            position: absolute;
            top: 50%;
            right: 50%;
            transform: translate(50%, -50%);
            background: white;
            padding: 2.5rem;
            border-radius: 25px;
            max-width: 600px;
            width: 95%;
            max-height: 90vh;
            overflow-y: auto;
            box-shadow: 0 30px 100px rgba(0,0,0,0.5);
        }

        .cart-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 2rem;
        }

        .close-cart {
            font-size: 2.5rem;
            cursor: pointer;
            color: #999;
            transition: color 0.3s;
        }

        .close-cart:hover {
            color: #dc3545;
        }

        .cart-item {
            display: flex;
            gap: 1rem;
            padding: 1.5rem 0;
            border-bottom: 1px solid #f0f0f0;
            align-items: center;
        }

        .cart-item img {
            width: 80px;
            height: 80px;
            object-fit: cover;
            border-radius: 12px;
        }

        .cart-item-info {
            flex: 1;
        }

        .quantity-controls {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            background: #f8f9fa;
            padding: 0.5rem;
            border-radius: 25px;
        }

        .qty-btn {
            width: 32px;
            height: 32px;
            border: none;
            background: white;
            border-radius: 50%;
            cursor: pointer;
            font-size: 1.2rem;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .cart-total {
            font-size: 1.8rem;
            font-weight: 700;
            text-align: center;
            margin: 2rem 0;
            color: #667eea;
        }

        .checkout-section {
            background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%);
            padding: 2rem;
            border-radius: 20px;
            margin-top: 1rem;
        }

        /* Payment Methods */
        .payment-methods {
            display: flex;
            justify-content: space-around;
            margin-bottom: 1.5rem;
            flex-wrap: wrap;
            gap: 1rem;
        }

        .payment-option {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            cursor: pointer;
            padding: 1rem;
            border: 2px solid #eee;
            border-radius: 12px;
            transition: all 0.3s;
            flex: 1;
            min-width: 120px;
            text-align: center;
        }

        .payment-option:hover,
        .payment-option.active {
            border-color: #667eea;
            background: rgba(102, 126, 234, 0.1);
        }

        /* Responsive */
        @media (max-width: 768px) {
            .nav {
                flex-direction: column;
                gap: 1rem;
            }
            
            .search-container {
                margin: 0;
                order: -1;
            }
            
            .products-grid {
                grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            }
            
            .cart-content {
                right: 0;
                left: 0;
                margin: 0 1rem;
                transform: translateY(-50%);
            }
        }

        /* Animations */
        @keyframes slideInRight {
            from {
                opacity: 0;
                transform: translateX(100%);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        }

        .cart-modal .cart-content {
            animation: slideInRight 0.4s ease;
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }

        .pulse {
            animation: pulse 2s infinite;
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header class="header">
        <nav class="nav">
            <div class="logo">🛍️ متجري الاحترافي</div>
            <ul class="nav-links">
                <li><a href="#home">الرئيسية</a></li>
                <li><a href="#products">المنتجات</a></li>
                <li><a href="#offers">العروض</a></li>
                <li><a href="#contact">اتصل بنا</a></li>
            </ul>
            <div class="search-container">
                <i class="fas fa-search search-icon"></i>
                <input type="text" class="search-box" id="search-input" placeholder="ابحث عن منتج...">
            </div>
            <div class="cart-info">
                <span class="cart-badge" id="cart-count">0</span>
                <i class="fas fa-shopping-cart" style="font-size: 1.5rem; cursor: pointer;" onclick="toggleCart()"></i>
            </div>
        </nav>
    </header>

    <!-- Filters -->
    <section class="filters">
        <h3><i class="fas fa-filter"></i> فلاتر البحث</h3>
        <div class="filter-group">
            <div class="filter-btn active" data-category="all">الكل</div>
            <div class="filter-btn" data-category="electronics">إلكترونيات</div>
            <div class="filter-btn" data-category="fashion">أزياء</div>
            <div class="filter-btn" data-category="accessories">إكسسوارات</div>
            
            <div class="price-range">
                <span>السعر:</span>
                <div class="price-inputs">
                    <input type="number" id="min-price" placeholder="0" min="0">
                    <span>-</span>
                    <input type="number" id="max-price" placeholder="10000" min="0">
                </div>
                <button class="filter-btn" onclick="filterProducts()">فلتر</button>
            </div>
        </div>
    </section>

    <!-- Products -->
    <section class="products" id="products-section">
        <div class="products-grid" id="products-grid">
            <!-- Loading... -->
        </div>
        <div id="no-products" style="display: none; text-align: center; padding: 4rem; color: #666;">
            <i class="fas fa-search" style="font-size: 4rem; margin-bottom: 1rem; opacity: 0.5;"></i>
            <h3>لا توجد منتجات مطابقة</h3>
            <p>جرب تعديل فلاتر البحث أو كلمات البحث</p>
        </div>
    </section>

    <!-- Cart Modal -->
    <div class="cart-modal" id="cart-modal">
        <div class="cart-content">
            <div class="cart-header">
                <h2>سلة التسوق <span id="cart-items-count">0</span> منتج</h2>
                <span class="close-cart" onclick="toggleCart()">&times;</span>
            </div>
            
            <div id="cart-items-container"></div>
            
            <div class="cart-total" id="cart-total">الإجمالي: 0 ريال</div>
            
            <div class="checkout-section">
                <h4>طريقة الدفع:</h4>
                <div class="payment-methods">
                    <label class="payment-option active" data-method="apple-pay">
                        <i class="fab fa-apple-pay"></i>
                        <span>Apple Pay</span>
                    </label>
                    <label class="payment-option" data-method="paypal">
                        <i class="fab fa-paypal"></i>
                        <span>PayPal</span>
                    </label>
                    <label class="payment-option" data-method="mada">
                        <i class="fas fa-credit-card"></i>
                        <span>مدى</span>
                    </label>
                    <label class="payment-option" data-method="cash">
                        <i class="fas fa-money-bill-wave"></i>
                        <span>الدفع عند الاستلام</span>
                    </
                    
