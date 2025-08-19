<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mobile Shopping Website</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f8f9fa;
            color: #333;
            line-height: 1.6;
            padding: 0;
            margin: 0;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 15px;
        }

        /* Header Styles */
        header {
            background: linear-gradient(135deg, #6a11cb 0%, #2575fc 100%);
            color: white;
            padding: 15px 0;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
        }

        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 22px;
            font-weight: 700;
            display: flex;
            align-items: center;
        }

        .logo i {
            margin-right: 10px;
        }

        .mobile-menu-btn {
            display: none;
            background: none;
            border: none;
            color: white;
            font-size: 24px;
            cursor: pointer;
        }

        nav ul {
            display: flex;
            list-style: none;
        }

        nav ul li {
            margin-left: 15px;
        }

        nav ul li a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            transition: all 0.3s ease;
            font-size: 15px;
        }

        nav ul li a:hover {
            color: #ffde59;
        }

        .header-actions {
            display: flex;
            align-items: center;
        }

        .search-box {
            display: flex;
            background: rgba(255, 255, 255, 0.2);
            border-radius: 25px;
            padding: 8px 15px;
            margin-right: 15px;
        }

        .search-box input {
            border: none;
            background: transparent;
            color: white;
            outline: none;
            width: 130px;
        }

        .search-box input::placeholder {
            color: rgba(255, 255, 255, 0.7);
        }

        .search-box button {
            background: transparent;
            border: none;
            color: white;
            cursor: pointer;
        }

        .cart-btn {
            background: rgba(255, 255, 255, 0.2);
            border: none;
            color: white;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: all 0.3s ease;
            position: relative;
        }

        .cart-btn:hover {
            background: rgba(255, 255, 255, 0.3);
        }

        .cart-count {
            position: absolute;
            top: -5px;
            right: -5px;
            background: #ff4081;
            color: white;
            font-size: 12px;
            width: 20px;
            height: 20px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(0, 0, 0, 0.6), rgba(0, 0, 0, 0.6)), url('https://images.unsplash.com/photo-1483985988355-763728e1935b?ixlib=rb-4.0.3') no-repeat center center/cover;
            height: 400px;
            display: flex;
            align-items: center;
            color: white;
            text-align: center;
        }

        .hero-content {
            max-width: 800px;
            margin: 0 auto;
            padding: 0 20px;
        }

        .hero h1 {
            font-size: 32px;
            margin-bottom: 15px;
            text-shadow: 2px 2px 5px rgba(0, 0, 0, 0.5);
        }

        .hero p {
            font-size: 18px;
            margin-bottom: 25px;
        }

        .btn {
            display: inline-block;
            background: #ff4081;
            color: white;
            padding: 12px 25px;
            border-radius: 30px;
            text-decoration: none;
            font-weight: 600;
            transition: all 0.3s ease;
        }

        .btn:hover {
            background: #e91e63;
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
        }

        /* Products Section */
        .section-title {
            text-align: center;
            margin: 40px 0 25px;
            font-size: 28px;
            color: #2c3e50;
        }

        .products {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
            gap: 20px;
            margin-bottom: 40px;
        }

        .product {
            background: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            transition: transform 0.3s ease;
        }

        .product:hover {
            transform: translateY(-5px);
        }

        .product-img {
            height: 180px;
            width: 100%;
            background-color: #f5f5f5;
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
        }

        .product-img i {
            font-size: 70px;
            color: #6a11cb;
        }

        .product-info {
            padding: 15px;
        }

        .product-title {
            font-size: 16px;
            margin-bottom: 8px;
        }

        .product-price {
            font-size: 18px;
            font-weight: 700;
            color: #6a11cb;
            margin-bottom: 12px;
        }

        .add-to-cart {
            width: 100%;
            padding: 10px;
            background: #6a11cb;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            transition: background 0.3s ease;
            font-size: 14px;
        }

        .add-to-cart:hover {
            background: #2575fc;
        }

        /* Categories */
        .categories {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 15px;
            margin-bottom: 40px;
        }

        .category {
            position: relative;
            height: 180px;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }

        .category img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s ease;
        }

        .category:hover img {
            transform: scale(1.1);
        }

        .category-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: linear-gradient(transparent, rgba(0, 0, 0, 0.7));
            padding: 15px;
            color: white;
        }

        .category-title {
            font-size: 18px;
            font-weight: 600;
        }

        /* Footer */
        footer {
            background: #2c3e50;
            color: white;
            padding: 40px 0 20px;
        }

        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 25px;
            margin-bottom: 25px;
        }

        .footer-column h3 {
            font-size: 18px;
            margin-bottom: 15px;
            position: relative;
        }

        .footer-column h3::after {
            content: '';
            position: absolute;
            left: 0;
            bottom: -8px;
            width: 30px;
            height: 2px;
            background: #ff4081;
        }

        .footer-column p {
            margin-bottom: 15px;
            font-size: 14px;
        }

        .footer-links {
            list-style: none;
        }

        .footer-links li {
            margin-bottom: 8px;
        }

        .footer-links a {
            color: #ddd;
            text-decoration: none;
            transition: color 0.3s ease;
            font-size: 14px;
        }

        .footer-links a:hover {
            color: #ff4081;
        }

        .social-icons {
            display: flex;
            gap: 12px;
            margin-top: 15px;
        }

        .social-icons a {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 35px;
            height: 35px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
            color: white;
            transition: all 0.3s ease;
        }

        .social-icons a:hover {
            background: #ff4081;
            transform: translateY(-3px);
        }

        .copyright {
            text-align: center;
            padding-top: 20px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            font-size: 14px;
        }

        /* Cart Modal */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.5);
            z-index: 1000;
            justify-content: center;
            align-items: center;
        }

        .modal-content {
            background: white;
            width: 90%;
            max-width: 500px;
            border-radius: 10px;
            padding: 20px;
            max-height: 80vh;
            overflow-y: auto;
        }

        .close-btn {
            float: right;
            font-size: 24px;
            cursor: pointer;
        }

        .cart-items {
            margin: 20px 0;
        }

        .cart-item {
            display: flex;
            justify-content: space-between;
            padding: 10px 0;
            border-bottom: 1px solid #eee;
        }

        .cart-total {
            font-size: 20px;
            font-weight: 700;
            text-align: right;
            margin: 20px 0;
        }

        .checkout-btn {
            width: 100%;
            padding: 15px;
            background: #6a11cb;
            color: white;
            border: none;
            border-radius: 5px;
            font-size: 18px;
            cursor: pointer;
            transition: background 0.3s ease;
        }

        .checkout-btn:hover {
            background: #2575fc;
        }

        /* Mobile Instructions */
        .mobile-instructions {
            background: #e9f5ff;
            padding: 20px;
            border-radius: 10px;
            margin: 20px 0;
            display: none;
        }

        .mobile-instructions h3 {
            color: #2575fc;
            margin-bottom: 15px;
        }

        .instruction-steps {
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        .step {
            display: flex;
            align-items: flex-start;
            gap: 10px;
        }

        .step-number {
            background: #6a11cb;
            color: white;
            width: 25px;
            height: 25px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            flex-shrink: 0;
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .header-content {
                flex-direction: row;
            }

            .mobile-menu-btn {
                display: block;
            }

            nav {
                display: none;
                position: absolute;
                top: 70px;
                left: 0;
                right: 0;
                background: linear-gradient(135deg, #6a11cb 0%, #2575fc 100%);
                padding: 15px;
                box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
            }

            nav.active {
                display: block;
            }

            nav ul {
                flex-direction: column;
            }

            nav ul li {
                margin: 10px 0;
            }

            .search-box {
                display: none;
            }

            .hero {
                height: 350px;
            }

            .hero h1 {
                font-size: 28px;
            }

            .hero p {
                font-size: 16px;
            }

            .products {
                grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
                gap: 15px;
            }

            .product-img {
                height: 150px;
            }

            .product-img i {
                font-size: 60px;
            }

            .categories {
                grid-template-columns: 1fr;
            }

            .mobile-instructions {
                display: block;
            }
        }

        @media (max-width: 480px) {
            .logo {
                font-size: 18px;
            flex: 1;
            justify-content: center;
            margin-right: 10px;
            text-align: center;
            display: flex;
                align-items: center;
                justify-content: center;
            }

            .header-actions {
                margin-left: auto;
            }

            .hero {
                height: 300px;
            }

            .hero h1 {
                font-size: 24px;
            }

            .section-title {
                font-size: 24px;
            }

            .products {
                grid-template-columns: 1fr 1fr;
            }

            .footer-content {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container">
            <div class="header-content">
                <button class="mobile-menu-btn" onclick="toggleMenu()">
                    <i class="fas fa-bars"></i>
                </button>
                <div class="logo">
                    <i class="fas fa-store"></i>
                    StyleHub
                </div>
                <nav id="mobileNav">
                    <ul>
                        <li><a href="#">Home</a></li>
                        <li><a href="#">Women</a></li>
                        <li><a href="#">Men</a></li>
                        <li><a href="#">Kids</a></li>
                        <li><a href="#">Accessories</a></li>
                        <li><a href="#">Sale</a></li>
                    </ul>
                </nav>
                <div class="header-actions">
                    <div class="search-box">
                        <input type="text" placeholder="Search...">
                        <button><i class="fas fa-search"></i></button>
                    </div>
                    <button class="cart-btn" onclick="openCart()">
                        <i class="fas fa-shopping-cart"></i>
                        <span class="cart-count">0</span>
                    </button>
                </div>
            </div>
        </div>
    </header>

    <!-- Mobile Instructions -->
    <div class="container">
        <div class="mobile-instructions">
            <h3>How to Use on Mobile</h3>
            <div class="instruction-steps">
                <div class="step">
                    <div class="step-number">1</div>
                    <div>Tap the menu icon (<i class="fas fa-bars"></i>) to navigate</div>
                </div>
                <div class="step">
                    <div class="step-number">2</div>
                    <div>Tap "Add to Cart" to add items to your cart</div>
                </div>
                <div class="step">
                    <div class="step-number">3</div>
                    <div>Tap the cart icon (<i class="fas fa-shopping-cart"></i>) to view your cart</div>
                </div>
            </div>
        </div>
    </div>

    <!-- Hero Section -->
    <section class="hero">
        <div class="container">
            <div class="hero-content">
                <h1>Summer Collection 2023</h1>
                <p>Discover the latest trends and styles for the season</p>
                <a href="#" class="btn">Shop Now</a>
            </div>
        </div>
    </section>

    <!-- Featured Products -->
    <section class="container">
        <h2 class="section-title">Featured Products</h2>
        <div class="products">
            <div class="product">
                <div class="product-img">
                    <i class="fas fa-tshirt"></i>
                </div>
                <div class="product-info">
                    <h3 class="product-title">Casual T-Shirt</h3>
                    <p class="product-price">$29.99</p>
                    <button class="add-to-cart" onclick="addToCart('Casual T-Shirt', 29.99)">Add to Cart</button>
                </div>
            </div>
            <div class="product">
                <div class="product-img">
                    <i class="fas fa-vest"></i>
                </div>
                <div class="product-info">
                    <h3 class="product-title">Denim Jacket</h3>
                    <p class="product-price">$59.99</p>
                    <button class="add-to-cart" onclick="addToCart('Denim Jacket', 59.99)">Add to Cart</button>
                </div>
            </div>
            <div class="product">
                <div class="product-img">
                    <i class="fas fa-female"></i>
                </div>
                <div class="product-info">
                    <h3 class="product-title">Summer Dress</h3>
                    <p class="product-price">$49.99</p>
                    <button class="add-to-cart" onclick="addToCart('Summer Dress', 49.99)">Add to Cart</button>
                </div>
            </div>
            <div class="product">
                <div class="product-img">
                    <i class="fas fa-shoe-prints"></i>
                </div>
                <div class="product-info">
                    <h3 class="product-title">Sports Shoes</h3>
                    <p class="product-price">$79.99</p>
                    <button class="add-to-cart" onclick="addToCart('Sports Shoes', 79.99)">Add to Cart</button>
                </div>
            </div>
        </div>
    </section>

    <!-- Categories -->
    <section class="container">
        <h2 class="section-title">Shop by Category</h2>
        <div class="categories">
            <div class="category">
                <div style="background-color: #6a11cb; height: 100%; display: flex; align-items: center; justify-content: center;">
                    <i class="fas fa-female" style="font-size: 70px; color: white;"></i>
                </div>
                <div class="category-overlay">
                    <h3 class="category-title">Women</h3>
                </div>
            </div>
            <div class="category">
                <div style="background-color: #2575fc; height: 100%; display: flex; align-items: center; justify-content: center;">
                    <i class="fas fa-male" style="font-size: 70px; color: white;"></i>
                </div>
                <div class="category-overlay">
                    <h3 class="category-title">Men</h3>
                </div>
            </div>
            <div class="category">
                <div style="background-color: #ff4081; height: 100%; display: flex; align-items: center; justify-content: center;">
                    <i class="fas fa-child" style="font-size: 70px; color: white;"></i>
                </div>
                <div class="category-overlay">
                    <h3 class="category-title">Kids</h3>
                </div>
            </div>
        </div>
    </section>

    <!-- New Arrivals -->
    <section class="container">
        <h2 class="section-title">New Arrivals</h2>
        <div class="products">
            <div class="product">
                <div class="product-img">
                    <i class="fas fa-glasses"></i>
                </div>
                <div class="product-info">
                    <h3 class="product-title">Designer Sunglasses</h3>
                    <p class="product-price">$89.99</p>
                    <button class="add-to-cart" onclick="addToCart('Designer Sunglasses', 89.99)">Add to Cart</button>
                </div>
            </div>
            <div class="product">
                <div class="product-img">
                    <i class="fas fa-ring"></i>
                </div>
                <div class="product-info">
                    <h3 class="product-title">Gold Ring</h3>
                    <p class="product-price">$129.99</p>
                    <button class="add-to-cart" onclick="addToCart('Gold Ring', 129.99)">Add to Cart</button>
                </div>
            </div>
            <div class="product">
                <div class="product-img">
                    <i class="fas fa-hat-cowboy"></i>
                </div>
                <div class="product-info">
                    <h3 class="product-title">Summer Hat</h3>
                    <p class="product-price">$34.99</p>
                    <button class="add-to-cart" onclick="addToCart('Summer Hat', 34.99)">Add to Cart</button>
                </div>
            </div>
            <div class="product">
                <div class="product-img">
                    <i class="fas fa-watch"></i>
                </div>
                <div class="product-info">
                    <h3 class="product-title">Luxury Watch</h3>
                    <p class="product-price">$199.99</p>
                    <button class="add-to-cart" onclick="addToCart('Luxury Watch', 199.99)">Add to Cart</button>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-column">
                    <h3>StyleHub</h3>
                    <p>We offer the latest fashion trends for everyone. Quality products at affordable prices.</p>
                    <div class="social-icons">
                        <a href="#"><i class="fab fa-facebook-f"></i></a>
                        <a href="#"><i class="fab fa-twitter"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                        <a href="#"><i class="fab fa-pinterest"></i></a>
                    </div>
                </div>
                <div class="footer-column">
                    <h3>Quick Links</h3>
                    <ul class="footer-links">
                        <li><a href="#">Home</a></li>
                        <li><a href="#">Shop</a></li>
                        <li><a href="#">About Us</a></li>
                        <li><a href="#">Contact</a></li>
                        <li><a href="#">FAQ</a></li>
                    </ul>
                </div>
                <div class="footer-column">
                    <h3>Customer Service</h3>
                    <ul class="footer-links">
                        <li><a href="#">Track Order</a></li>
                        <li><a href="#">Return Policy</a></li>
                        <li><a href="#">Shipping Info</a></li>
                        <li><a href="#">Size Guide</a></li>
                        <li><a href="#">Privacy Policy</a></li>
                    </ul>
                </div>
                <div class="footer-column">
                    <h3>Newsletter</h3>
                    <p>Subscribe to our newsletter for updates</p>
                    <form>
                        <input type="email" placeholder="Your Email" style="padding: 10px; width: 100%; margin-bottom: 10px; border-radius: 5px; border: none;">
                        <button type="submit" class="btn" style="width: 100%; padding: 10px;">Subscribe</button>
                    </form>
                </div>
            </div>
            <div class="copyright">
                <p>&copy; 2023 StyleHub. All rights reserved.</p>
            </div>
        </div>
    </footer>

    <!-- Cart Modal -->
    <div class="modal" id="cartModal">
        <div class="modal-content">
            <span class="close-btn" onclick="closeCart()">&times;</span>
            <h2>Your Shopping Cart</h2>
            <div class="cart-items" id="cartItems">
                <!-- Cart items will be added here dynamically -->
                <p>Your cart is empty</p>
            </div>
            <div class="cart-total" id="cartTotal">
                Total: $0.00
            </div>
            <button class="checkout-btn">Proceed to Checkout</button>
        </div>
    </div>

    <script>
        // Cart functionality
        let cart = [];
        let total = 0;

        function addToCart(name, price) {
            cart.push({name, price});
            total += price;
            updateCart();
            
            // Show confirmation
            alert(`${name} added to cart!`);
        }

        function updateCart() {
            const cartCount = document.querySelector('.cart-count');
            const cartItems = document.getElementById('cartItems');
            const cartTotal = document.getElementById('cartTotal');
            
            // Update cart count
            cartCount.textContent = cart.length;
            
            // Update cart items
            if (cart.length === 0) {
                cartItems.innerHTML = '<p>Your cart is empty</p>';
            } else {
                cartItems.innerHTML = '';
                cart.forEach(item => {
                    const cartItem = document.createElement('div');
                    cartItem.className = 'cart-item';
                    cartItem.innerHTML = `
                        <span>${item.name}</span>
                        <span>$${item.price.toFixed(2)}</span>
                    `;
                    cartItems.appendChild(cartItem);
                });
            }
            
            // Update total
            cartTotal.textContent = `Total: $${total.toFixed(2)}`;
        }

        function openCart() {
            document.getElementById('cartModal').style.display = 'flex';
        }

        function closeCart() {
            document.getElementById('cartModal').style.display = 'none';
        }

        function toggleMenu() {
            const nav = document.getElementById('mobileNav');
            nav.classList.toggle('active');
        }

        // Close modal when clicking outside
        window.onclick = function(event) {
            const modal = document.getElementById('cartModal');
            if (event.target === modal) {
                closeCart();
            }
            
            // Close mobile menu when clicking outside
            const nav = document.getElementById('mobileNav');
            if (event.target !== document.querySelector('.mobile-menu-btn') && 
                !nav.contains(event.target)) {
                nav.classList.remove('active');
            }
        };
        
        // Touch event for mobile
        document.addEventListener('touchstart', function() {
            const nav = document.getElementById('mobileNav');
            nav.classList.remove('active');
        });
    </script>
</body>
</html>
