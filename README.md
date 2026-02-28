<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MarvelGraphix Studio | Creative Design Agency</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Playfair+Display:ital,wght@0,400;0,600;0,700;1,400&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: { sans: ['Inter', 'sans-serif'], serif: ['Playfair Display', 'serif'] },
                    colors: { primary: '#1e3a8a', secondary: '#3b82f6', accent: '#f59e0b', dark: '#0f172a' }
                }
            }
        }
    </script>
    <style>
        body { font-family: 'Inter', sans-serif; background-color: #ffffff; color: #1e293b; }
        .text-gradient { background: linear-gradient(135deg, #1e3a8a 0%, #3b82f6 100%); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text; }
        .service-card { transition: all 0.4s ease; }
        .service-card:hover { transform: translateY(-10px); box-shadow: 0 20px 40px -15px rgba(30, 58, 138, 0.2); }
        .payment-tab.active { background-color: #1e3a8a; color: white; }
        .blob { position: absolute; filter: blur(60px); opacity: 0.15; animation: float 10s infinite ease-in-out; }
        @keyframes float { 0%, 100% { transform: translate(0, 0) scale(1); } 33% { transform: translate(30px, -50px) scale(1.1); } 66% { transform: translate(-20px, 20px) scale(0.9); } }
        .sticky-cta { position: fixed; bottom: 20px; right: 20px; z-index: 40; animation: pulse 2s infinite; }
        @keyframes pulse { 0%, 100% { box-shadow: 0 0 0 0 rgba(30, 58, 138, 0.7); } 50% { box-shadow: 0 0 0 15px rgba(30, 58, 138, 0); } }
        .faq-answer { max-height: 0; overflow: hidden; transition: max-height 0.3s ease-out; }
    </style>
</head>
<body class="antialiased overflow-x-hidden">

    <!-- Navigation -->
    <nav class="fixed w-full z-50 transition-all duration-300 bg-white/80 backdrop-blur-md border-b border-gray-100" id="navbar">
        <div class="max-w-7xl mx-auto px-6 py-4">
            <div class="flex justify-between items-center">
                <div class="flex items-center gap-3">
                    <div class="w-10 h-10 bg-primary rounded-lg flex items-center justify-center"><span class="text-white font-bold text-xl">M</span></div>
                    <span class="font-serif text-2xl font-bold text-primary">MarvelGraphix</span>
                </div>
                <div class="hidden md:flex items-center gap-8">
                    <a href="#services" class="text-sm font-medium text-gray-600 hover:text-primary transition-colors">Services</a>
                    <a href="#about" class="text-sm font-medium text-gray-600 hover:text-primary transition-colors">About</a>
                    <a href="#payment" class="text-sm font-medium text-gray-600 hover:text-primary transition-colors">Payment</a>
                    <a href="#contact" class="px-6 py-2.5 bg-primary text-white rounded-full text-sm font-medium hover:bg-blue-800 transition-all">Book Now</a>
                </div>
                <button class="md:hidden text-primary" onclick="document.getElementById('mobileMenu').classList.toggle('translate-x-full')">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/></svg>
                </button>
            </div>
        </div>
    </nav>

    <!-- Mobile Menu -->
    <div id="mobileMenu" class="fixed inset-0 z-40 bg-white transform translate-x-full transition-transform duration-300 md:hidden pt-20">
        <div class="flex flex-col items-center gap-8 p-8">
            <a href="#services" onclick="document.getElementById('mobileMenu').classList.add('translate-x-full')" class="text-xl font-medium text-gray-800">Services</a>
            <a href="#about" onclick="document.getElementById('mobileMenu').classList.add('translate-x-full')" class="text-xl font-medium text-gray-800">About</a>
            <a href="#payment" onclick="document.getElementById('mobileMenu').classList.add('translate-x-full')" class="text-xl font-medium text-gray-800">Payment</a>
            <a href="#contact" onclick="document.getElementById('mobileMenu').classList.add('translate-x-full')" class="px-8 py-3 bg-primary text-white rounded-full text-lg font-medium">Book Now</a>
        </div>
    </div>

    <!-- Hero Section -->
    <section class="relative min-h-screen flex items-center pt-20 overflow-hidden">
        <div class="blob bg-primary w-96 h-96 rounded-full top-0 left-0"></div>
        <div class="blob bg-secondary w-80 h-80 rounded-full bottom-0 right-0"></div>
        <div class="max-w-7xl mx-auto px-6 grid lg:grid-cols-2 gap-12 items-center relative z-10">
            <div class="space-y-8">
                <div class="inline-flex items-center gap-2 px-4 py-2 bg-blue-50 rounded-full border border-blue-100">
                    <span class="w-2 h-2 bg-green-500 rounded-full animate-pulse"></span>
                    <span class="text-sm font-medium text-primary">Available for new projects</span>
                </div>
                <h1 class="font-serif text-5xl md:text-6xl lg:text-7xl font-bold leading-tight text-gray-900">Transform Your Ideas Into <span class="text-gradient italic">Stunning Visuals</span></h1>
                <p class="text-lg text-gray-600 leading-relaxed max-w-lg">We specialize in graphic design, video editing, and social media management that brings your brand to life.</p>
                <div class="flex flex-col sm:flex-row gap-4">
                    <a href="#contact" class="inline-flex items-center justify-center px-8 py-4 bg-primary text-white rounded-full font-semibold hover:bg-blue-800 transition-all shadow-xl">Get Started <svg class="w-5 h-5 ml-2" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3"/></svg></a>
                    <a href="https://instagram.com/dommarvel234" target="_blank" class="inline-flex items-center justify-center px-8 py-4 border-2 border-gray-200 text-gray-700 rounded-full font-semibold hover:border-primary hover:text-primary transition-all gap-2"><svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/></svg>View Portfolio</a>
                </div>
            </div>
            <div class="relative">
                <div class="absolute inset-0 bg-gradient-to-tr from-primary/20 to-secondary/20 rounded-3xl transform rotate-3"></div>
                <img src="https://images.unsplash.com/photo-1561070791-2526d30994b5?w=800&h=600&fit=crop" alt="Creative Workspace" class="relative rounded-3xl shadow-2xl w-full object-cover h-[500px]">
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-24 bg-gray-50">
        <div class="max-w-7xl mx-auto px-6">
            <div class="grid lg:grid-cols-2 gap-16 items-center">
                <div class="relative">
                    <img src="https://images.unsplash.com/photo-1551434678-e076c223a692?w=800&h=600&fit=crop" alt="Our Team" class="rounded-3xl shadow-xl w-full">
                    <div class="absolute -bottom-8 -right-8 bg-primary text-white p-8 rounded-2xl shadow-xl hidden md:block">
                        <div class="text-4xl font-bold mb-1">5+</div>
                        <div class="text-blue-200">Years Experience</div>
                    </div>
                </div>
                <div class="space-y-6">
                    <h2 class="font-serif text-4xl md:text-5xl font-bold text-gray-900">Our Journey in <span class="text-gradient">Creative Excellence</span></h2>
                    <p class="text-gray-600 text-lg leading-relaxed">MarvelGraphix was founded by Dominion Emmanuel with a vision to help brands express themselves through exceptional graphics and videos.</p>
                    <div class="flex gap-4 pt-4">
                        <a href="https://instagram.com/dommarvel234" target="_blank" class="flex items-center gap-2 text-primary font-semibold hover:gap-3 transition-all"><svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/></svg>@dommarvel234</a>
                        <a href="http://linkedin.com/in/dominion-emmanuel-38b080399" target="_blank" class="flex items-center gap-2 text-primary font-semibold hover:gap-3 transition-all"><svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M19 0h-14c-2.761 0-5 2.239-5 5v14c0 2.761 2.239 5 5 5h14c2.762 0 5-2.239 5-5v-14c0-2.761-2.238-5-5-5zm-11 19h-3v-11h3v11zm-1.5-12.268c-.966 0-1.75-.79-1.75-1.764s.784-1.764 1.75-1.764 1.75.79 1.75 1.764-.783 1.764-1.75 1.764zm13.5 12.268h-3v-5.604c0-3.368-4-3.113-4 0v5.604h-3v-11h3v1.765c1.396-2.586 7-2.777 7 2.476v6.759z"/></svg>LinkedIn</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section id="services" class="py-24">
        <div class="max-w-7xl mx-auto px-6">
            <div class="text-center mb-16">
                <h2 class="font-serif text-4xl md:text-5xl font-bold text-gray-900 mb-4">Our Creative <span class="text-gradient">Services</span></h2>
            </div>
            <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
                <div class="service-card bg-white p-8 rounded-3xl border border-gray-100 shadow-lg">
                    <div class="w-14 h-14 bg-blue-100 rounded-2xl flex items-center justify-center mb-6 text-primary text-2xl">🎨</div>
                    <h3 class="font-bold text-xl text-gray-900 mb-3">Graphic Design</h3>
                    <p class="text-gray-600 text-sm mb-4">Logos, branding, marketing materials, and visual assets.</p>
                    <button onclick="document.getElementById('contact').scrollIntoView({behavior: 'smooth'}); document.querySelector('select[name=service]').value='Graphic Design'" class="w-full py-3 border-2 border-primary text-primary rounded-xl font-semibold hover:bg-primary hover:text-white transition-all">Order Now</button>
                </div>
                <div class="service-card bg-white p-8 rounded-3xl border border-gray-100 shadow-lg">
                    <div class="w-14 h-14 bg-purple-100 rounded-2xl flex items-center justify-center mb-6 text-purple-600 text-2xl">🎬</div>
                    <h3 class="font-bold text-xl text-gray-900 mb-3">Video Editing</h3>
                    <p class="text-gray-600 text-sm mb-4">Professional cuts, color grading, and motion graphics.</p>
                    <button onclick="document.getElementById('contact').scrollIntoView({behavior: 'smooth'}); document.querySelector('select[name=service]').value='Video Editing'" class="w-full py-3 border-2 border-purple-600 text-purple-600 rounded-xl font-semibold hover:bg-purple-600 hover:text-white transition-all">Order Now</button>
                </div>
                <div class="service-card bg-white p-8 rounded-3xl border border-gray-100 shadow-lg">
                    <div class="w-14 h-14 bg-pink-100 rounded-2xl flex items-center justify-center mb-6 text-pink-600 text-2xl">📱</div>
                    <h3 class="font-bold text-xl text-gray-900 mb-3">Social Media</h3>
                    <p class="text-gray-600 text-sm mb-4">Content strategy, management, and growth optimization.</p>
                    <button onclick="document.getElementById('contact').scrollIntoView({behavior: 'smooth'}); document.querySelector('select[name=service]').value='Social Media Management'" class="w-full py-3 border-2 border-pink-600 text-pink-600 rounded-xl font-semibold hover:bg-pink-600 hover:text-white transition-all">Order Now</button>
                </div>
                <div class="service-card bg-white p-8 rounded-3xl border border-gray-100 shadow-lg">
                    <div class="w-14 h-14 bg-orange-100 rounded-2xl flex items-center justify-center mb-6 text-orange-600 text-2xl">💻</div>
                    <h3 class="font-bold text-xl text-gray-900 mb-3">Web Development</h3>
                    <p class="text-gray-600 text-sm mb-4">Custom websites, landing pages, and e-commerce.</p>
                    <button onclick="document.getElementById('contact').scrollIntoView({behavior: 'smooth'}); document.querySelector('select[name=service]').value='Web Development'" class="w-full py-3 border-2 border-orange-600 text-orange-600 rounded-xl font-semibold hover:bg-orange-600 hover:text-white transition-all">Order Now</button>
                </div>
            </div>
        </div>
    </section>

    <!-- Payment Section -->
    <section id="payment" class="py-24 bg-gray-50">
        <div class="max-w-7xl mx-auto px-6">
            <div class="text-center mb-16">
                <h2 class="font-serif text-4xl md:text-5xl font-bold text-gray-900 mb-4">Flexible <span class="text-gradient">Payment Options</span></h2>
            </div>
            <div class="max-w-4xl mx-auto">
                <div class="flex justify-center mb-8">
                    <div class="bg-white p-1 rounded-full shadow-lg border border-gray-200 inline-flex">
                        <button onclick="switchTab('bank')" id="tab-bank" class="payment-tab active px-8 py-3 rounded-full font-semibold transition-all">Bank Transfer</button>
                        <button onclick="switchTab('crypto')" id="tab-crypto" class="payment-tab px-8 py-3 rounded-full font-semibold transition-all text-gray-600">Cryptocurrency</button>
                    </div>
                </div>
                <div id="content-bank" class="bg-white rounded-3xl shadow-xl p-8 md:p-12">
                    <div class="grid md:grid-cols-2 gap-6">
                        <div class="space-y-4">
                            <h4 class="font-semibold text-gray-900">Nigerian Banks</h4>
                            <div class="p-4 bg-gray-50 rounded-xl border border-gray-200 cursor-pointer hover:border-primary transition-colors" onclick="copyToClipboard('0123456789')">
                                <div class="flex justify-between items-start mb-2"><span class="font-semibold text-gray-900">GTBank</span><span class="text-xs text-primary">Copy</span></div>
                                <div class="text-2xl font-mono font-bold text-primary mb-1">0123456789</div>
                                <div class="text-sm text-gray-600">Dominion Emmanuel</div>
                            </div>
                            <div class="p-4 bg-gray-50 rounded-xl border border-gray-200 cursor-pointer hover:border-primary transition-colors" onclick="copyToClipboard('0987654321')">
                                <div class="flex justify-between items-start mb-2"><span class="font-semibold text-gray-900">First Bank</span><span class="text-xs text-primary">Copy</span></div>
                                <div class="text-2xl font-mono font-bold text-primary mb-1">0987654321</div>
                                <div class="text-sm text-gray-600">Dominion Emmanuel</div>
                            </div>
                        </div>
                        <div class="space-y-4">
                            <h4 class="font-semibold text-gray-900">International</h4>
                            <div class="p-4 bg-gray-50 rounded-xl border border-gray-200">
                                <div class="text-xs font-semibold text-gray-500 uppercase mb-2">Wise/PayPal</div>
                                <div class="text-lg font-mono font-bold text-primary">dommarvel234@gmail.com</div>
                            </div>
                        </div>
                    </div>
                    <div class="mt-8 p-4 bg-yellow-50 border border-yellow-200 rounded-xl text-sm text-yellow-800">
                        Send proof to <a href="mailto:dommarvel234@gmail.com" class="underline font-semibold">dommarvel234@gmail.com</a> or WhatsApp <a href="https://wa.me/23407047378014" class="underline font-semibold">07047378014</a>
                    </div>
                </div>
                <div id="content-crypto" class="hidden bg-white rounded-3xl shadow-xl p-8 md:p-12">
                    <div class="grid md:grid-cols-2 gap-6">
                        <div class="p-6 bg-gradient-to-br from-orange-50 to-white rounded-2xl border border-orange-200 cursor-pointer" onclick="copyToClipboard('bc1qxy2kgdygjrsqtzq2n0yrf2493p83kkfjhx0wlh')">
                            <div class="flex items-center gap-3 mb-4"><div class="w-10 h-10 bg-orange-500 rounded-full flex items-center justify-center text-white font-bold text-lg">₿</div><div><div class="font-bold text-gray-900">Bitcoin</div><div class="text-xs text-gray-500">BTC</div></div></div>
                            <div class="font-mono text-sm text-gray-600 break-all bg-white p-3 rounded-lg border border-orange-100">bc1qxy2kgdygjrsqtzq2n0yrf2493p83kkfjhx0wlh</div>
                        </div>
                        <div class="p-6 bg-gradient-to-br from-blue-50 to-white rounded-2xl border border-blue-200 cursor-pointer" onclick="copyToClipboard('0x71C7656EC7ab88b098defB751B7401B5f6d8976F')">
                            <div class="flex items-center gap-3 mb-4"><div class="w-10 h-10 bg-blue-500 rounded-full flex items-center justify-center text-white font-bold text-lg">Ξ</div><div><div class="font-bold text-gray-900">Ethereum</div><div class="text-xs text-gray-500">ETH</div></div></div>
                            <div class="font-mono text-sm text-gray-600 break-all bg-white p-3 rounded-lg border border-blue-100">0x71C7656EC7ab88b098defB751B7401B5f6d8976F</div>
                        </div>
                    </div>
                    <div class="mt-8 p-4 bg-blue-50 border border-blue-200 rounded-xl text-sm text-blue-800">
                        Send TX hash to <a href="mailto:dommarvel234@gmail.com" class="underline font-semibold">dommarvel234@gmail.com</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="py-24 bg-gray-50">
        <div class="max-w-7xl mx-auto px-6">
            <div class="grid lg:grid-cols-2 gap-16">
                <div class="space-y-8">
                    <div>
                        <h2 class="font-serif text-4xl md:text-5xl font-bold text-gray-900 mb-4">Let's Create Something <span class="text-gradient">Amazing</span></h2>
                    </div>
                    <div class="space-y-6">
                        <div class="flex items-start gap-4">
                            <div class="w-12 h-12 bg-blue-100 rounded-xl flex items-center justify-center text-primary flex-shrink-0"><svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/></svg></div>
                            <div>
                                <h4 class="font-semibold text-gray-900 mb-1">Call/WhatsApp</h4>
                                <a href="tel:+23407047378014" class="text-gray-600 hover:text-primary text-lg">07047378014</a>
                                <div class="mt-1"><a href="https://wa.me/23407047378014" target="_blank" class="text-green-600 text-sm font-semibold">Chat on WhatsApp →</a></div>
                            </div>
                        </div>
                        <div class="flex items-start gap-4">
                            <div class="w-12 h-12 bg-blue-100 rounded-xl flex items-center justify-center text-primary flex-shrink-0"><svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/></svg></div>
                            <div>
                                <h4 class="font-semibold text-gray-900 mb-1">Email</h4>
                                <a href="mailto:dommarvel234@gmail.com" class="text-gray-600 hover:text-primary">dommarvel234@gmail.com</a>
                            </div>
                        </div>
                    </div>
                    <div class="flex gap-4">
                        <a href="https://instagram.com/dommarvel234" target="_blank" class="w-12 h-12 bg-white rounded-full flex items-center justify-center text-gray-600 hover:bg-pink-600 hover:text-white transition-all shadow-md"><svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/></svg></a>
                        <a href="http://linkedin.com/in/dominion-emmanuel-38b080399" target="_blank" class="w-12 h-12 bg-white rounded-full flex items-center justify-center text-gray-600 hover:bg-blue-700 hover:text-white transition-all shadow-md"><svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M19 0h-14c-2.761 0-5 2.239-5 5v14c0 2.761 2.239 5 5 5h14c2.762 0 5-2.239 5-5v-14c0-2.761-2.238-5-5-5zm-11 19h-3v-11h3v11zm-1.5-12.268c-.966 0-1.75-.79-1.75-1.764s.784-1.764 1.75-1.764 1.75.79 1.75 1.764-.783 1.764-1.75 1.764zm13.5 12.268h-3v-5.604c0-3.368-4-3.113-4 0v5.604h-3v-11h3v1.765c1.396-2.586 7-2.777 7 2.476v6.759z"/></svg></a>
                        <a href="https://wa.me/23407047378014" target="_blank" class="w-12 h-12 bg-white rounded-full flex items-center justify-center text-gray-600 hover:bg-green-500 hover:text-white transition-all shadow-md"><svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413Z"/></svg></a>
                    </div>
                </div>
                <div class="bg-white rounded-3xl shadow-xl p-8 md:p-12 border border-gray-100">
                    <form onsubmit="event.preventDefault(); window.location.href='mailto:dommarvel234@gmail.com?subject=New Project Request&body=Name: '+this.name.value+'%0D%0AEmail: '+this.email.value+'%0D%0APhone: '+this.phone.value+'%0D%0AService: '+this.service.value+'%0D%0ABudget: '+this.budget.value+'%0D%0APayment: '+this.payment.value+'%0D%0ADetails: '+this.details.value;" class="space-y-6">
                        <div class="grid md:grid-cols-2 gap-6">
                            <input type="text" name="name" required placeholder="Full Name" class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:border-primary focus:ring-2 focus:ring-primary/20 outline-none">
                            <input type="email" name="email" required placeholder="Email Address" class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:border-primary focus:ring-2 focus:ring-primary/20 outline-none">
                        </div>
                        <input type="tel" name="phone" placeholder="Phone Number" class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:border-primary focus:ring-2 focus:ring-primary/20 outline-none">
                        <select name="service" required class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:border-primary focus:ring-2 focus:ring-primary/20 outline-none bg-white">
                            <option value="">Select Service</option>
                            <option value="Graphic Design">Graphic Design</option>
                            <option value="Video Editing">Video Editing</option>
                            <option value="Social Media Management">Social Media Management</option>
                            <option value="Web Development">Web Development</option>
                        </select>
                        <select name="budget" class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:border-primary focus:ring-2 focus:ring-primary/20 outline-none bg-white">
                            <option value="">Budget Range</option>
                            <option value="₦50k-₦100k">₦50k - ₦100k</option>
                            <option value="₦100k-₦250k">₦100k - ₦250k</option>
                            <option value="₦250k-₦500k">₦250k - ₦500k</option>
                            <option value="₦500k+">₦500k+</option>
                        </select>
                        <div class="grid grid-cols-2 gap-4">
                            <label class="cursor-pointer"><input type="radio" name="payment" value="Bank Transfer" class="peer hidden" checked><div class="p-4 rounded-xl border-2 border-gray-200 peer-checked:border-primary peer-checked:bg-blue-50 text-center text-sm font-medium">Bank Transfer</div></label>
                            <label class="cursor-pointer"><input type="radio" name="payment" value="Crypto" class="peer hidden"><div class="p-4 rounded-xl border-2 border-gray-200 peer-checked:border-primary peer-checked:bg-blue-50 text-center text-sm font-medium">Cryptocurrency</div></label>
                        </div>
                        <textarea name="details" required rows="4" placeholder="Project Details" class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:border-primary focus:ring-2 focus:ring-primary/20 outline-none resize-none"></textarea>
                        <button type="submit" class="w-full py-4 bg-primary text-white rounded-xl font-bold text-lg hover:bg-blue-800 transition-all shadow-lg">Send Request</button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-dark text-white py-12 border-t border-white/10">
        <div class="max-w-7xl mx-auto px-6">
            <div class="grid md:grid-cols-4 gap-8 mb-8">
                <div>
                    <div class="flex items-center gap-3 mb-4">
                        <div class="w-10 h-10 bg-primary rounded-lg flex items-center justify-center"><span class="text-white font-bold text-xl">M</span></div>
                        <span class="font-serif text-xl font-bold">MarvelGraphix</span>
                    </div>
                    <p class="text-gray-400 text-sm">Creative design solutions by Dominion Emmanuel.</p>
                </div>
                <div>
                    <h4 class="font-semibold mb-4">Contact</h4>
                    <ul class="space-y-2 text-sm text-gray-400">
                        <li><a href="tel:07047378014" class="hover:text-white">07047378014</a></li>
                        <li><a href="mailto:dommarvel234@gmail.com" class="hover:text-white">dommarvel234@gmail.com</a></li>
                        <li>Ibadan, Nigeria</li>
                    </ul>
                </div>
                <div>
                    <h4 class="font-semibold mb-4">Socials</h4>
                    <ul class="space-y-2 text-sm text-gray-400">
                        <li><a href="https://instagram.com/dommarvel234" target="_blank" class="hover:text-white">Instagram: @dommarvel234</a></li>
                        <li><a href="http://linkedin.com/in/dominion-emmanuel-38b080399" target="_blank" class="hover:text-white">LinkedIn</a></li>
                        <li><a href="https://wa.me/23407047378014" target="_blank" class="hover:text-white">WhatsApp</a></li>
                    </ul>
                </div>
            </div>
            <div class="border-t border-white/10 pt-8 text-center text-sm text-gray-400">© 2024 MarvelGraphix Studio. All rights reserved.</div>
        </div>
    </footer>

    <!-- Sticky WhatsApp -->
    <a href="https://wa.me/23407047378014" target="_blank" class="sticky-cta w-14 h-14 bg-green-500 rounded-full flex items-center justify-center text-white shadow-2xl hover:bg-green-600 transition-all hover:scale-110">
        <svg class="w-7 h-7" fill="currentColor" viewBox="0 0 24 24"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413Z"/></svg>
    </a>

    <!-- Toast -->
    <div id="toast" class="fixed bottom-4 right-4 bg-gray-900 text-white px-6 py-3 rounded-xl shadow-2xl transform translate-y-20 opacity-0 transition-all duration-300 z-50">Copied to clipboard!</div>

    <script>
        function switchTab(tab) {
            document.getElementById('tab-bank').classList.remove('active');
            document.getElementById('tab-crypto').classList.remove('active');
            document.getElementById('tab-bank').classList.add('text-gray-600');
            document.getElementById('tab-crypto').classList.add('text-gray-600');
            document.getElementById('tab-' + tab).classList.add('active');
            document.getElementById('tab-' + tab).classList.remove('text-gray-600');
            document.getElementById('content-bank').classList.add('hidden');
            document.getElementById('content-crypto').classList.add('hidden');
            document.getElementById('content-' + tab).classList.remove('hidden');
        }
        function copyToClipboard(text) {
            navigator.clipboard.writeText(text).then(() => {
                const toast = document.getElementById('toast');
                toast.classList.remove('translate-y-20', 'opacity-0');
                setTimeout(() => toast.classList.add('translate-y-20', 'opacity-0'), 3000);
            });
        }
        window.addEventListener('scroll', () => {
            const navbar = document.getElementById('navbar');
            if (window.scrollY > 50) navbar.classList.add('shadow-md');
            else navbar.classList.remove('shadow-md');
        });
    </script>
</body>
</html>
