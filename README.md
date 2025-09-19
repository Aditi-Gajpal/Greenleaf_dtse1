# Greenleaf_dtse1
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GreenLeaf Organics - Your Local Source in Hyderabad</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts for 'Inter' -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
        }
        /* Custom CSS for the falling snowflakes animation */
        .snowflake {
            position: absolute;
            top: -10px;
            color: #ffffff;
            font-size: 1.2rem;
            opacity: 0.8;
            pointer-events: none;
            user-select: none;
            animation: fall linear infinite;
        }

        @keyframes fall {
            to {
                transform: translateY(100vh) rotate(360deg);
                opacity: 0;
            }
        }
    </style>
</head>
<body class="bg-gray-50 text-gray-800">

    <!-- Header & Hero Section -->
    <header class="relative bg-cover bg-center h-[500px] flex items-center justify-center p-4 rounded-b-3xl shadow-lg"
            style="background-image: url('https://i.postimg.cc/NKtkTy5Z/fresh-vegetables-food.jpg');">
        <div class="absolute inset-0 bg-black opacity-50 rounded-b-3xl"></div>
        
        <!-- Snowflakes Container and animation -->
        <div class="absolute inset-0 overflow-hidden z-20">
            <span class="snowflake" style="left: 5%; animation-duration: 25s; animation-delay: 1s;">●</span>
            <span class="snowflake" style="left: 15%; animation-duration: 18s; animation-delay: 3s;">●</span>
            <span class="snowflake" style="left: 25%; animation-duration: 22s; animation-delay: 0s;">●</span>
            <span class="snowflake" style="left: 35%; animation-duration: 20s; animation-delay: 5s;">●</span>
            <span class="snowflake" style="left: 45%; animation-duration: 26s; animation-delay: 2s;">●</span>
            <span class="snowflake" style="left: 55%; animation-duration: 21s; animation-delay: 4s;">●</span>
            <span class="snowflake" style="left: 65%; animation-duration: 19s; animation-delay: 6s;">●</span>
            <span class="snowflake" style="left: 75%; animation-duration: 24s; animation-delay: 1s;">●</span>
            <span class="snowflake" style="left: 85%; animation-duration: 23s; animation-delay: 3s;">●</span>
            <span class="snowflake" style="left: 95%; animation-duration: 20s; animation-delay: 5s;">●</span>
            <span class="snowflake" style="left: 10%; animation-duration: 28s; animation-delay: 7s;">●</span>
            <span class="snowflake" style="left: 30%; animation-duration: 25s; animation-delay: 2s;">●</span>
            <span class="snowflake" style="left: 50%; animation-duration: 15s; animation-delay: 4s;">●</span>
            <span class="snowflake" style="left: 70%; animation-duration: 20s; animation-delay: 6s;">●</span>
            <span class="snowflake" style="left: 90%; animation-duration: 17s; animation-delay: 8s;">●</span>
        </div>
        
        <div class="z-30 text-center text-white">
            <h1 class="text-4xl sm:text-5xl md:text-6xl font-bold mb-4 drop-shadow-lg">GreenLeaf Organics</h1>
            <p class="text-lg sm:text-xl md:text-2xl font-medium mb-8 drop-shadow-md">Your Local Source for Fresh, Organic Groceries in Hyderabad</p>
            <a href="#products" class="bg-green-600 hover:bg-green-700 text-white font-semibold py-3 px-8 rounded-full transition-colors shadow-xl">
                See What's Fresh This Week
            </a>
        </div>
    </header>

    <main class="container mx-auto px-4 py-16">

        <!-- About Us Section -->
        <section id="about" class="text-center mb-20">
            <h2 class="text-3xl sm:text-4xl font-bold mb-6 text-green-700">Our Commitment to Freshness & Sustainability</h2>
            <div class="max-w-3xl mx-auto text-lg leading-relaxed">
                <p class="mb-4">GreenLeaf Organics was founded with a simple mission: to bring the healthiest, freshest, and most authentic organic food to the families of Hyderabad. We are passionate about promoting wellness and believe that good health starts with good food.</p>
                <p>We work directly with local farms in and around Telangana to ensure that every item you find in our store is not only certified organic but also supports our community. We are dedicated to providing products that are good for you and good for the planet.</p>
            </div>
        </section>

        <!-- Products/Offerings Section -->
        <section id="products" class="mb-20">
            <h2 class="text-3xl sm:text-4xl font-bold text-center mb-10 text-green-700">What's in Store</h2>
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8">

                <!-- Fresh Produce Card -->
                <div class="bg-white rounded-xl shadow-md overflow-hidden transform transition-transform hover:scale-105">
                    <img src="https://pramitgupta.github.io/GreenLeaf_New/images/B1.png" alt="Fresh Organic Produce" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <h3 class="text-xl font-semibold mb-2 text-green-800">Fresh Produce</h3>
                        <p class="text-gray-600">A vibrant selection of seasonal fruits and vegetables, freshly harvested from local, organic farms in the region.</p>
                    </div>
                </div>

                <!-- Dairy & Eggs Card -->
                <div class="bg-white rounded-xl shadow-md overflow-hidden transform transition-transform hover:scale-105">
                    <img src="https://pramitgupta.github.io/GreenLeaf_New/images/B3.png" alt="Organic Dairy and Eggs" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <h3 class="text-xl font-semibold mb-2 text-green-800">Dairy & Eggs</h3>
                        <p class="text-gray-600">Discover our range of organic milk, cheeses, and free-range eggs, all sourced from trusted, ethical local suppliers.</p>
                    </div>
                </div>

                <!-- Pantry Staples Card -->
                <div class="bg-white rounded-xl shadow-md overflow-hidden transform transition-transform hover:scale-105">
                    <img src="https://pramitgupta.github.io/GreenLeaf_New/images/B2.png" alt="Organic Pantry Staples" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <h3 class="text-xl font-semibold mb-2 text-green-800">Pantry Staples</h3>
                        <p class="text-gray-600">From nutrient-rich grains and spices to healthy oils and snacks, stock your kitchen with our selection of organic staples.</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Testimonials Section -->
        <section id="testimonials" class="bg-green-50 rounded-2xl p-8 mb-20 shadow-inner">
            <h2 class="text-3xl sm:text-4xl font-bold text-center mb-10 text-green-700">What Our Customers Say</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-5xl mx-auto">
                <!-- Testimonial 1 -->
                <div class="bg-white p-6 rounded-lg shadow-md transform transition-transform hover:scale-105">
                    <p class="italic text-gray-700">"The best organic selection in Gachibowli! I love that I can get everything I need for my family's healthy diet here. The team is also incredibly helpful and friendly."</p>
                    <p class="font-semibold text-green-600 mt-4">- Priya S., Financial Analyst</p>
                </div>
                <!-- Testimonial 2 -->
                <div class="bg-white p-6 rounded-lg shadow-md transform transition-transform hover:scale-105">
                    <p class="italic text-gray-700">"GreenLeaf Organics is my go-to for fresh produce. The quality is unmatched, and I feel good knowing I'm supporting local Telangana farmers. A true gem in Hyderabad!"</p>
                    <p class="font-semibold text-green-600 mt-4">- Sameer R., Tech Entrepreneur</p>
                </div>
            </div>
        </section>
        
        <!-- Video Section (New) -->
        <section id="video" class="mb-20">
            <h2 class="text-3xl sm:text-4xl font-bold text-center mb-10 text-green-700">Learn More About Organic Farming</h2>
            <!-- This is the responsive container for the video. The 'relative' class is important. -->
            <div class="relative w-full rounded-xl overflow-hidden shadow-lg" style="padding-bottom: 56.25%;">
                <!-- The iframe is absolutely positioned to fit the container perfectly. -->
                <iframe 
                    class="absolute top-0 left-0 w-full h-full"
                    src="https://www.youtube.com/embed/Vagc5qqm1_o" 
                    title="YouTube video player" 
                    frameborder="0" 
                    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
                    allowfullscreen>
                </iframe>
            </div>
        </section>

        <!-- Contact & Location Section -->
        <section id="contact" class="text-center mb-20">
            <h2 class="text-3xl sm:text-4xl font-bold mb-6 text-green-700">Visit Us Today</h2>
            <div class="flex flex-col md:flex-row items-center justify-center space-y-8 md:space-y-0 md:space-x-12">
                <!-- Contact Info -->
                <div class="bg-white p-8 rounded-xl shadow-lg w-full md:w-1/2">
                    <p class="text-xl font-semibold mb-2 text-green-800">GreenLeaf Organics</p>
                    <p class="mb-4 text-gray-600">123, ISB Road, Gachibowli, <br> Hyderabad TG 500111</p>
                    <p class="mb-1">Phone: <a href="tel:+919488776655" class="text-green-600 hover:underline">+91 9488776655</a></p>
                    <p class="mb-4">Email: <a href="mailto:greenleaf.organics@dtse.com" class="text-green-600 hover:underline">greenleaf.organics@dtse.com</a></p>
                    <p class="font-semibold text-green-800">Store Hours:</p>
                    <ul class="list-disc list-inside text-gray-600">
                        <li>Mon - Fri: 9:00 AM - 7:00 PM</li>
                        <li>Sat: 10:00 AM - 6:00 PM</li>
                        <li>Sun: Closed</li>
                    </ul>
                </div>
                <!-- Google Map Embed -->
                <div class="rounded-xl overflow-hidden shadow-lg w-full md:w-1/2 h-80 md:h-96">
                    <iframe 
                        src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3806.917452399896!2d78.3496307208927!3d17.42065363070433!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x3bcb93540134f0d5%3A0x7d63630f5b128c7!2sGachibowli%2C%20Hyderabad%2C%20Telangana!5e0!3m2!1sen!2sin!4v1695420000000!5m2!1sen!2sin" 
                        class="w-full h-full border-0" 
                        allowfullscreen="" 
                        loading="lazy" 
                        referrerpolicy="no-referrer-when-downgrade">
                    </iframe>
                </div>
            </div>
        </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-800 text-white py-8 rounded-t-3xl shadow-inner">
        <div class="container mx-auto text-center px-4">
            <div class="mb-4">
                <p class="text-2xl font-bold">GreenLeaf Organics</p>
                <p class="text-sm text-gray-400">Your Local Source for Wholesome Living</p>
            </div>
            <div class="mb-4">
                <a href="#about" class="mx-2 hover:underline">About</a> | 
                <a href="#products" class="mx-2 hover:underline">Products</a> | 
                <a href="#contact" class="mx-2 hover:underline">Contact</a>
            </div>
            <div class="flex justify-center space-x-4 mb-4">
                <!-- Social Media Icons (placeholders) -->
                <a href="#" class="text-gray-400 hover:text-white">
                    <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24" aria-hidden="true"><path fill-rule="evenodd" d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.875v-6.987h-2.54V12h2.54V9.797c0-2.505 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.775-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z" clip-rule="evenodd" /></svg>
                </a>
                <a href="#" class="text-gray-400 hover:text-white">
                    <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24" aria-hidden="true"><path fill-rule="evenodd" d="M12.315 2c2.43 0 2.655.08 3.402.195.84.125 1.13.256 1.48.513.35.257.65.62.9.96.248.34.428.675.568 1.05.14.375.22.75.24 1.14.02.39.02.48 0 1.25s-.02.86-.02 1.25v2.4c0 .77-.01 1.04-.02 1.25s-.02.86 0 1.25c.02.39.09.76.24 1.14.14.375.32.705.568 1.05.25.34.55.703.9 1.05.35.35.65.62 1.48.96.75.26 1.04.39 1.48.51.745.115 1.02.195 3.4.195h.005c2.44 0 2.665-.08 3.412-.195.84-.125 1.13-.256 1.48-.513.35-.257.65-.62.9-.96.248-.34.428-.675.568-1.05.14-.375.22-.75.24-1.14.02-.39.02-.48 0-1.25s-.02-.86 0-1.25v-2.4c0-.77.01-1.04-.02 1.25s-.02.86 0-1.25c.02.39.09.76.24 1.14.14.375.32.705.568 1.05.25.34.55.703.9 1.05.35.35.65.62 1.48.96.75.26 1.04.39 1.48.51.745.115 1.02.195 3.4.195h-.005c-2.44 0-2.665.08-3.412.195-.84.125-1.13.256-1.48.513-.35.257-.65.62-.9.96-.248.34-.428.675-.568 1.05-.14.375-.22.75-.24 1.14-.02.39-.02.48 0-1.25s.02.86 0-1.25v-2.4c0-.77-.01-1.04-.02-1.25s-.02-.86 0-1.25c.02.39.09.76.24 1.14.14.375.32.705.568 1.05.25.34.55.703.9 1.05.35.35.65.62 1.48.96.75.26 1.04.39 1.48.51z" clip-rule="evenodd" /></svg>
                </a>
                <a href="#" class="text-gray-400 hover:text-white">
                    <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24" aria-hidden="true"><path fill-rule="evenodd" d="M12 2C6.477 2 2 6.477 2 12c0 4.417 2.865 8.165 6.839 9.489v-6.987h-2.54V12h2.54V9.797c0-2.505 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.775-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z" clip-rule="evenodd" /></svg>
                </a>
            </div>
            <p class="text-sm text-gray-400">&copy; 2024 GreenLeaf Organics. All Rights Reserved.</p>
        </div>
    </footer>

</body>
</html>
