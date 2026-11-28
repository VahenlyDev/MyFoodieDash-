```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MrFoodieDash — Crave It. Dash It. Love It.</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Plus Jakarta Sans"', 'sans-serif'],
          },
          colors: {
            brand: {
              50: '#fff5f2',
              100: '#ffe8e0',
              200: '#ffd0c2',
              300: '#ffae96',
              400: '#ff7d57',
              500: '#ff5226',
              600: '#ed3609',
              700: '#c72604',
              800: '#a4220a',
              900: '#872210',
            }
          }
        }
      }
    }
  </script>
  <style>
    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
      background-color: #fafafa;
      color: #18181b;
    }
    .hide-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .hide-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
    @keyframes pulse-ring {
      0% { transform: scale(0.85); opacity: 0.8; }
      70% { transform: scale(1.6); opacity: 0; }
      100% { transform: scale(1.6); opacity: 0; }
    }
    .animate-pulse-ring {
      animation: pulse-ring 2s cubic-bezier(0.24, 0, 0.38, 1) infinite;
    }
    @keyframes dash-move {
      to { stroke-dashoffset: -24; }
    }
    .animate-route {
      animation: dash-move 1.2s linear infinite;
    }
  </style>
</head>
<body class="antialiased selection:bg-brand-500 selection:text-white">

  <!-- Top Navigation Bar -->
  <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-zinc-200/80">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-18 py-3 flex items-center justify-between gap-4">
      <!-- Logo -->
      <a href="#" onclick="resetAllFilters(); return false;" class="flex items-center gap-2.5 shrink-0 group">
        <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-brand-500 to-amber-500 flex items-center justify-center text-white shadow-md shadow-brand-500/25 group-hover:scale-105 transition-transform">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.3" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M13 10V3L4 14h7v7l9-11h-7z" />
          </svg>
        </div>
        <div class="leading-tight">
          <span class="text-xl font-extrabold tracking-tight text-zinc-900">Mr<span class="text-brand-500">Foodie</span>Dash</span>
          <span class="hidden sm:block text-[11px] font-medium text-zinc-400 -mt-0.5">Express Local Delivery</span>
        </div>
      </a>

      <!-- Address Pill (Desktop) -->
      <div class="hidden md:flex items-center gap-2 bg-zinc-100 hover:bg-zinc-200/70 transition-colors px-3.5 py-2 rounded-full text-sm max-w-xs lg:max-w-sm cursor-pointer" onclick="focusAddressInput()">
        <svg class="w-4 h-4 text-brand-500 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
          <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
        </svg>
        <span id="header-address-text" class="truncate font-semibold text-zinc-700">742 Evergreen Terrace, Newark</span>
        <span class="text-xs font-bold text-brand-600 ml-1 shrink-0">Edit</span>
      </div>

      <!-- Search Bar -->
      <div class="flex-1 max-w-md hidden sm:block">
        <div class="relative">
          <svg class="w-4 h-4 text-zinc-400 absolute left-3.5 top-1/2 -translate-y-1/2" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
          </svg>
          <input
            id="search-input"
            type="text"
            placeholder="Search restaurants, burgers, sushi..."
            oninput="handleSearch(this.value)"
            class="w-full pl-10 pr-4 py-2 bg-zinc-100 border border-transparent focus:border-brand-400 focus:bg-white rounded-full text-sm outline-none transition-all"
          />
        </div>
      </div>

      <!-- Actions: Active Order + Cart Button -->
      <div class="flex items-center gap-2.5 shrink-0">
        <button
          id="active-order-btn"
          onclick="openTrackerModal()"
          class="hidden items-center gap-2 px-3.5 py-2 rounded-full bg-emerald-50 border border-emerald-200 text-emerald-700 text-xs font-bold hover:bg-emerald-100 transition-colors"
        >
          <span class="w-2 h-2 rounded-full bg-emerald-500 animate-ping"></span>
          <span>Live Order</span>
        </button>

        <button
          onclick="toggleCart(true)"
          class="relative flex items-center gap-2 bg-zinc-900 hover:bg-zinc-800 text-white px-4 py-2.5 rounded-full text-sm font-bold shadow-sm transition-all active:scale-95"
        >
          <svg class="w-4 h-4 text-brand-400" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M16 11V7a4 4 0 00-8 0v4M5 9h14l1 12H4L5 9z" />
          </svg>
          <span>Cart</span>
          <span id="cart-badge" class="bg-brand-500 text-white text-xs font-extrabold px-2 py-0.5 rounded-full">0</span>
        </button>
      </div>
    </div>
  </header>

  <!-- Hero Section -->
  <section class="relative overflow-hidden bg-gradient-to-br from-zinc-900 via-zinc-900 to-zinc-800 text-white">
    <!-- Decorative Blobs -->
    <div class="absolute -top-24 -right-24 w-96 h-96 bg-brand-500/20 rounded-full blur-3xl pointer-events-none"></div>
    <div class="absolute -bottom-24 -left-24 w-80 h-80 bg-amber-500/15 rounded-full blur-3xl pointer-events-none"></div>

    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12 md:py-16 relative z-10">
      <div class="grid lg:grid-cols-12 gap-10 items-center">
        <div class="lg:col-span-7 space-y-6">
          <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-white/10 border border-white/15 text-xs font-semibold text-amber-300">
            <span>🔥 Use code</span>
            <code class="bg-brand-500 text-white px-2 py-0.5 rounded font-extrabold tracking-wide">FOODIE20</code>
            <span>for 20% off your first dash!</span>
          </div>

          <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight leading-[1.1]">
            Hot meals dashed to your door in <span class="text-transparent bg-clip-text bg-gradient-to-r from-brand-400 to-amber-400">minutes.</span>
          </h1>

          <p class="text-zinc-300 text-base sm:text-lg max-w-xl leading-relaxed">
            From sizzling smash burgers to fresh hand-rolled sushi, MrFoodieDash connects you with top-rated neighborhood kitchens with real-time GPS tracking.
          </p>

          <!-- Delivery Address Input Bar -->
          <div class="bg-white p-2 rounded-2xl shadow-xl max-w-xl flex flex-col sm:flex-row gap-2">
            <div class="flex items-center gap-2.5 flex-1 px-3 py-2">
              <svg class="w-5 h-5 text-brand-500 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
              </svg>
              <input
                id="hero-address-input"
                type="text"
                value="742 Evergreen Terrace, Newark"
                placeholder="Enter your delivery address..."
                onchange="updateDeliveryAddress(this.value)"
                onkeyup="updateDeliveryAddress(this.value)"
                class="w-full text-zinc-900 text-sm font-semibold placeholder-zinc-400 outline-none bg-transparent"
              />
              <button
                type="button"
                onclick="useCurrentLocation()"
                title="Use current GPS location"
                class="text-xs font-bold text-zinc-500 hover:text-brand-600 bg-zinc-100 hover:bg-brand-50 px-2.5 py-1.5 rounded-lg transition-colors shrink-0"
              >
                📍 Locate
              </button>
            </div>
            <button
              onclick="scrollToRestaurants()"
              class="bg-brand-500 hover:bg-brand-600 text-white font-bold text-sm px-6 py-3.5 rounded-xl transition-all shadow-md shadow-brand-500/30 shrink-0"
            >
              Find Food
            </button>
          </div>

          <!-- Quick Stats -->
          <div class="flex flex-wrap items-center gap-6 pt-2 text-xs sm:text-sm text-zinc-400">
            <div class="flex items-center gap-2">
              <span class="text-amber-400 font-bold text-base">★ 4.9</span>
              <span>Average Dash Rating</span>
            </div>
            <div class="w-1 h-1 rounded-full bg-zinc-700"></div>
            <div><strong class="text-white">24 min</strong> Avg. Delivery</div>
            <div class="w-1 h-1 rounded-full bg-zinc-700"></div>
            <div><strong class="text-white">$0 Fee</strong> with <span class="text-amber-300 font-semibold">FREESHIP</span></div>
          </div>
        </div>

        <!-- Hero Visual Card -->
        <div class="lg:col-span-5 hidden lg:block">
          <div class="relative bg-zinc-800/80 border border-white/10 rounded-3xl p-5 shadow-2xl backdrop-blur-sm">
            <img
              src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?auto=format&fit=crop&w=900&q=80"
              alt="Gourmet Smash Burger"
              class="w-full h-64 object-cover rounded-2xl mb-4"
            />
            <div class="flex items-center justify-between">
              <div>
                <span class="text-xs font-bold uppercase tracking-wider text-brand-400">Trending Now</span>
                <h3 class="text-lg font-extrabold text-white">Double Truffle Smash</h3>
                <p class="text-xs text-zinc-400">Blaze Burger Co. • 15–25 min</p>
              </div>
              <button
                onclick="openRestaurantModal(1)"
                class="bg-white text-zinc-900 hover:bg-brand-500 hover:text-white font-bold text-xs px-4 py-2.5 rounded-xl transition-colors"
              >
                Order $14.99
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Mobile Search Bar -->
  <div class="sm:hidden px-4 pt-4">
    <div class="relative">
      <svg class="w-4 h-4 text-zinc-400 absolute left-3.5 top-1/2 -translate-y-1/2" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
      </svg>
      <input
        id="mobile-search-input"
        type="text"
        placeholder="Search restaurants or dishes..."
        oninput="handleSearch(this.value)"
        class="w-full pl-10 pr-4 py-2.5 bg-white border border-zinc-200 rounded-xl text-sm outline-none focus:border-brand-500"
      />
    </div>
  </div>

  <!-- Main Content -->
  <main id="restaurants-section" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 space-y-8">

    <!-- Category Pills + Sort -->
    <div class="flex flex-col md:flex-row md:items-center justify-between gap-4">
      <div id="category-bar" class="flex items-center gap-2.5 overflow-x-auto hide-scrollbar pb-1">
        <!-- Rendered by JS -->
      </div>

      <div class="flex items-center gap-2 shrink-0">
        <label for="sort-select" class="text-xs font-bold text-zinc-500 uppercase tracking-wider">Sort:</label>
        <select
          id="sort-select"
          onchange="handleSort(this.value)"
          class="bg-white border border-zinc-200 rounded-xl px-3 py-2 text-sm font-semibold text-zinc-700 outline-none focus:border-brand-500 cursor-pointer"
        >
          <option value="featured">Recommended</option>
          <option value="rating">Highest Rated</option>
          <option value="time">Fastest Delivery</option>
          <option value="fee">Lowest Delivery Fee</option>
        </select>
      </div>
    </div>

    <!-- Section Header -->
    <div class="flex items-baseline justify-between">
      <div>
        <h2 id="grid-heading" class="text-2xl font-extrabold text-zinc-900">Popular Near You</h2>
        <p id="grid-subheading" class="text-sm text-zinc-500 mt-0.5">Handpicked favorites ready for fast delivery</p>
      </div>
      <span id="results-count" class="text-xs font-bold text-zinc-400">6 restaurants</span>
    </div>

    <!-- Restaurants Grid -->
    <div id="restaurants-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
      <!-- Rendered by JS -->
    </div>

    <!-- Empty State -->
    <div id="empty-state" class="hidden text-center py-16 bg-white rounded-3xl border border-zinc-200/80">
      <div class="text-4xl mb-3">🍽️</div>
      <h3 class="text-lg font-extrabold text-zinc-900">No matching kitchens found</h3>
      <p class="text-sm text-zinc-500 mt-1 mb-5">Try clearing your search or switching food categories.</p>
      <button onclick="resetAllFilters()" class="bg-brand-500 hover:bg-brand-600 text-white text-sm font-bold px-5 py-2.5 rounded-xl transition-colors">
        Show All Restaurants
      </button>
    </div>
  </main>

  <!-- Footer -->
  <footer class="bg-white border-t border-zinc-200 mt-16">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10 flex flex-col sm:flex-row items-center justify-between gap-4 text-sm text-zinc-500">
      <div class="flex items-center gap-2">
        <span class="font-extrabold text-zinc-900">Mr<span class="text-brand-500">Foodie</span>Dash</span>
        <span>• Fresh food, zero hassle.</span>
      </div>
      <div class="flex items-center gap-6 text-xs font-semibold">
        <span>Promo Codes: <strong class="text-zinc-800">FOODIE20</strong> • <strong class="text-zinc-800">FREESHIP</strong></span>
      </div>
    </div>
  </footer>

  <!-- Restaurant Menu Modal -->
  <div id="restaurant-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-zinc-950/60 backdrop-blur-sm">
    <div class="bg-white w-full max-w-2xl max-h-[90vh] rounded-3xl shadow-2xl overflow-hidden flex flex-col animate-[fadeIn_0.2s_ease-out]">
      <!-- Modal Banner -->
      <div class="relative h-48 sm:h-56 shrink-0">
        <img id="modal-banner" src="" alt="" class="w-full h-full object-cover" />
        <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/30 to-transparent"></div>
        <button
          onclick="closeRestaurantModal()"
          class="absolute top-4 right-4 w-9 h-9 rounded-full bg-white/90 hover:bg-white text-zinc-900 flex items-center justify-center font-bold shadow-md transition-transform hover:scale-105"
        >
          ✕
        </button>
        <div class="absolute bottom-4 left-6 right-6 text-white">
          <div class="flex items-center gap-2 text-xs font-bold mb-1">
            <span id="modal-category-badge" class="bg-brand-500 px-2.5 py-0.5 rounded-full">Burgers</span>
            <span>★ <span id="modal-rating">4.9</span></span>
            <span>•</span>
            <span id="modal-time">15–25 min</span>
            <span>•</span>
            <span id="modal-fee">$1.99 delivery</span>
          </div>
          <h2 id="modal-title" class="text-2xl sm:text-3xl font-extrabold">Restaurant Name</h2>
        </div>
      </div>

      <!-- Menu List -->
      <div id="modal-menu-list" class="p-6 overflow-y-auto space-y-4 flex-1">
        <!-- Rendered by JS -->
      </div>

      <!-- Modal Footer -->
      <div class="p-4 bg-zinc-50 border-t border-zinc-200 flex items-center justify-between">
        <span class="text-xs text-zinc-500 font-medium">Tap <strong>+ Add</strong> to build your order</span>
        <button
          onclick="closeRestaurantModal(); toggleCart(true);"
          class="bg-zinc-900 hover:bg-zinc-800 text-white text-sm font-bold px-5 py-2.5 rounded-xl transition-colors"
        >
          View Cart (<span id="modal-cart-count">0</span>)
        </button>
      </div>
    </div>
  </div>

  <!-- Slide-Out Cart Drawer -->
  <div id="cart-overlay" class="fixed inset-0 z-50 hidden">
    <div onclick="toggleCart(false)" class="absolute inset-0 bg-zinc-950/50 backdrop-blur-xs"></div>
    <aside class="absolute right-0 top-0 bottom-0 w-full max-w-md bg-white shadow-2xl flex flex-col">
      <!-- Cart Header -->
      <div class="p-5 border-b border-zinc-200 flex items-center justify-between">
        <div>
          <h3 class="text-lg font-extrabold text-zinc-900">Your Foodie Cart</h3>
          <p id="cart-address-label" class="text-xs text-zinc-500 truncate max-w-[260px]">Delivering to 742 Evergreen Terrace, Newark</p>
        </div>
        <button onclick="toggleCart(false)" class="w-8 h-8 rounded-full bg-zinc-100 hover:bg-zinc-200 flex items-center justify-center text-zinc-600 font-bold">
          ✕
        </button>
      </div>

      <!-- Cart Items -->
      <div id="cart-items-container" class="flex-1 overflow-y-auto p-5 space-y-4">
        <!-- Rendered by JS -->
      </div>

      <!-- Promo & Totals -->
      <div id="cart-footer" class="border-t border-zinc-200 p-5 bg-zinc-50 space-y-4 hidden">
        <!-- Promo Code Input -->
        <div>
          <div class="flex gap-2">
            <input
              id="promo-input"
              type="text"
              placeholder="Promo code (FOODIE20 or FREESHIP)"
              class="flex-1 bg-white border border-zinc-200 rounded-xl px-3.5 py-2 text-xs font-semibold uppercase outline-none focus:border-brand-500"
            />
            <button
              onclick="applyPromoCode()"
              class="bg-zinc-900 hover:bg-zinc-800 text-white text-xs font-bold px-4 py-2 rounded-xl transition-colors"
            >
              Apply
            </button>
          </div>
          <p id="promo-feedback" class="text-xs mt-1.5 hidden"></p>
        </div>

        <!-- Price Breakdown -->
        <div class="space-y-1.5 text-sm">
          <div class="flex justify-between text-zinc-500">
            <span>Subtotal</span>
            <span id="summary-subtotal">$0.00</span>
          </div>
          <div class="flex justify-between text-zinc-500">
            <span>Delivery Fee</span>
            <span id="summary-delivery">$2.99</span>
          </div>
          <div id="discount-row" class="hidden justify-between text-emerald-600 font-semibold">
            <span id="discount-label">Promo Discount</span>
            <span id="summary-discount">-$0.00</span>
          </div>
          <div class="flex justify-between text-base font-extrabold text-zinc-900 pt-2 border-t border-zinc-200">
            <span>Total</span>
            <span id="summary-total">$0.00</span>
          </div>
        </div>

        <button
          onclick="placeOrder()"
          class="w-full bg-brand-500 hover:bg-brand-600 text-white font-extrabold py-3.5 rounded-2xl shadow-lg shadow-brand-500/25 transition-all active:scale-[0.99]"
        >
          Place Order • <span id="checkout-btn-total">$0.00</span>
        </button>
      </div>
    </aside>
  </div>

  <!-- Live Order Tracking Modal -->
  <div id="tracker-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-zinc-950/60 backdrop-blur-sm">
    <div class="bg-white w-full max-w-lg rounded-3xl shadow-2xl overflow-hidden">
      <!-- Top Bar -->
      <div class="bg-zinc-900 text-white p-6">
        <div class="flex items-center justify-between mb-2">
          <span class="text-xs font-bold uppercase tracking-wider text-brand-400">Live Order Tracker</span>
          <button onclick="closeTrackerModal()" class="w-8 h-8 rounded-full bg-white/10 hover:bg-white/20 flex items-center justify-center text-sm">✕</button>
        </div>
        <h3 id="tracker-status-title" class="text-2xl font-extrabold">Order Confirmed!</h3>
        <p id="tracker-eta" class="text-sm text-zinc-300 mt-0.5">Estimated arrival in 22 mins</p>
      </div>

      <!-- Simulated Route Map -->
      <div class="relative h-44 bg-zinc-100 overflow-hidden border-b border-zinc-200">
        <svg class="w-full h-full" viewBox="0 0 400 160" fill="none">
          <!-- Subtle City Grid -->
          <path d="M0 40H400M0 80H400M0 120H400M80 0V160M160 0V160M240 0V160M320 0V160" stroke="#e4e4e7" stroke-width="2" />
          <!-- Route Path -->
          <path d="M60 120 Q 150 30, 220 85 T 340 45" stroke="#d4d4d8" stroke-width="6" stroke-linecap="round" />
          <path id="tracker-route-active" d="M60 120 Q 150 30, 220 85 T 340 45" stroke="#ff5226" stroke-width="6" stroke-linecap="round" stroke-dasharray="6 6" class="animate-route" />
          <!-- Kitchen Pin -->
          <circle cx="60" cy="120" r="10" fill="#18181b" />
          <text x="60" y="124" text-anchor="middle" fill="#fff" font-size="10">🍳</text>
          <!-- Home Pin -->
          <circle cx="340" cy="45" r="11" fill="#10b981" />
          <text x="340" y="49" text-anchor="middle" fill="#fff" font-size="10">🏠</text>
          <!-- Courier Scooter Marker -->
          <g id="courier-marker" transform="translate(60, 120)">
            <circle r="14" fill="#ff5226" fill-opacity="0.25" class="animate-pulse-ring" />
            <circle r="11" fill="#ff5226" />
            <text y="4" text-anchor="middle" fill="#fff" font-size="11">🛵</text>
          </g>
        </svg>
        <div class="absolute bottom-2.5 left-3 bg-white/95 backdrop-blur px-3 py-1 rounded-full text-[11px] font-bold text-zinc-700 shadow-xs">
          Courier: Marcus D. ★ 4.98
        </div>
      </div>

      <!-- 4-Step Progress -->
      <div class="p-6 space-y-5">
        <div class="grid grid-cols-4 gap-2 text-center">
          <div id="step-0" class="space-y-1.5">
            <div class="h-2 rounded-full bg-brand-500"></div>
            <p class="text-[11px] font-bold text-zinc-900">Confirmed</p>
          </div>
          <div id="step-1" class="space-y-1.5">
            <div class="h-2 rounded-full bg-zinc-200"></div>
            <p class="text-[11px] font-bold text-zinc-400">Preparing</p>
          </div>
          <div id="step-2" class="space-y-1.5">
            <div class="h-2 rounded-full bg-zinc-200"></div>
            <p class="text-[11px] font-bold text-zinc-400">On the Way</p>
          </div>
          <div id="step-3" class="space-y-1.5">
            <div class="h-2 rounded-full bg-zinc-200"></div>
            <p class="text-[11px] font-bold text-zinc-400">Delivered</p>
          </div>
        </div>

        <div class="bg-zinc-50 rounded-2xl p-3.5 text-xs text-zinc-600 flex items-center justify-between">
          <div>
            <span class="font-bold text-zinc-900 block">Delivery Address</span>
            <span id="tracker-address" class="text-zinc-500">742 Evergreen Terrace, Newark</span>
          </div>
          <button
            onclick="advanceOrderStage()"
            class="bg-zinc-900 hover:bg-zinc-800 text-white font-bold px-3 py-2 rounded-xl text-xs transition-colors shrink-0"
          >
            Speed Up Demo ⏭
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- Toast Notification -->
  <div id="toast" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 bg-zinc-900 text-white text-xs font-bold px-4 py-2.5 rounded-full shadow-xl opacity-0 pointer-events-none transition-opacity duration-200">
    Added to cart!
  </div>

  <script>
    // --- DATA ---
    const CATEGORIES = [
      { id: 'All', label: 'All Cravings', icon: '🍽️' },
      { id: 'Burgers', label: 'Burgers', icon: '🍔' },
      { id: 'Pizza', label: 'Pizza', icon: '🍕' },
      { id: 'Sushi', label: 'Sushi', icon: '🍣' },
      { id: 'Tacos', label: 'Tacos', icon: '🌮' },
      { id: 'Healthy', label: 'Healthy', icon: '🥗' },
      { id: 'Desserts', label: 'Desserts', icon: '🍩' }
    ];

    const RESTAURANTS = [
      {
        id: 1,
        name: 'Blaze Burger Co.',
        category: 'Burgers',
        rating: 4.9,
        reviews: '420+',
        deliveryTime: 18,
        timeRange: '15–25 min',
        deliveryFee: 1.99,
        featured: true,
        banner: 'https://images.unsplash.com/photo-1568901346375-23c9450c58cd?auto=format&fit=crop&w=900&q=80',
        menu: [
          { id: 101, name: 'Double Truffle Smash', price: 14.99, desc: 'Two crispy-edged Wagyu patties, black truffle aioli, aged gruyere & caramelized onions.' },
          { id: 102, name: 'Spicy Jalapeño Crunch', price: 13.49, desc: 'Pepper jack cheese, pickled jalapeños, crispy shallots & chipotle honey glaze.' },
          { id: 103, name: 'Rosemary Parmesan Fries', price: 5.49, desc: 'Hand-cut Russet fries tossed in fresh rosemary, sea salt & grated parmesan.' },
          { id: 104, name: 'Salted Caramel Shake', price: 6.99, desc: 'Spun vanilla bean custard swirled with house-made burnt caramel.' }
        ]
      },
      {
        id: 2,
        name: 'Napoli Woodfire Kitchen',
        category: 'Pizza',
        rating: 4.8,
        reviews: '310+',
        deliveryTime: 25,
        timeRange: '20–30 min',
        deliveryFee: 2.49,
        featured: true,
        banner: 'https://images.unsplash.com/photo-1604382354936-07c5d9983bd3?auto=format&fit=crop&w=900&q=80',
        menu: [
          { id: 201, name: 'Hot Honey Pepperoni', price: 18.50, desc: 'Cup-and-char pepperoni, fior di latte mozzarella, San Marzano sauce & chili honey.' },
          { id: 202, name: 'Margherita Verace', price: 15.99, desc: 'Fresh buffalo mozzarella, sweet basil leaves, extra virgin olive oil & sea salt.' },
          { id: 203, name: 'Truffle Mushroom Bianca', price: 19.25, desc: 'Roasted cremini mushrooms, whipped ricotta, thyme & white truffle oil.' },
          { id: 204, name: 'Garlic Knot Trio', price: 6.50, desc: 'Wood-fired dough knots brushed with roasted garlic herb butter & marinara dip.' }
        ]
      },
      {
        id: 3,
        name: 'Koi & Wasabi Sushi Bar',
        category: 'Sushi',
        rating: 4.9,
        reviews: '510+',
        deliveryTime: 22,
        timeRange: '20–30 min',
        deliveryFee: 2.99,
        featured: true,
        banner: 'https://images.unsplash.com/photo-1579871494447-9811cf80d66c?auto=format&fit=crop&w=900&q=80',
        menu: [
          { id: 301, name: 'Dragon Fire Roll (8 pcs)', price: 16.99, desc: 'Shrimp tempura, cucumber, topped with seared spicy salmon, avocado & eel sauce.' },
          { id: 302, name: 'Salmon Lovers Combo', price: 21.50, desc: '6 pcs fresh Atlantic salmon nigiri + 8 pcs spicy salmon avocado maki.' },
          { id: 303, name: 'Crispy Rice Spicy Tuna', price: 13.99, desc: 'Golden seared sushi rice cakes topped with hand-chopped bluefin tuna & jalapeño.' },
          { id: 304, name: 'Truffle Edamame', price: 5.99, desc: 'Steamed soy pods tossed in yuzu sea salt and subtle white truffle essence.' }
        ]
      },
      {
        id: 4,
        name: 'El Camino Street Tacos',
        category: 'Tacos',
        rating: 4.7,
        reviews: '280+',
        deliveryTime: 16,
        timeRange: '12–20 min',
        deliveryFee: 0.99,
        featured: false,
        banner: 'https://images.unsplash.com/photo-1565299585323-38d6b0865b47?auto=format&fit=crop&w=900&q=80',
        menu: [
          { id: 401, name: 'Birria Quesa-Tacos (3 pcs)', price: 14.50, desc: 'Slow-braised beef short rib in crispy Oaxaca cheese tortillas with rich consommé.' },
          { id: 402, name: 'Al Pastor Pineapple Tacos', price: 12.99, desc: 'Achiote-marinated pork, charred pineapple, cilantro, white onion & salsa verde.' },
          { id: 403, name: 'Street Corn Esquites', price: 5.99, desc: 'Charred sweet corn off the cob with cotija cheese, lime crema & Tajín.' },
          { id: 404, name: 'Churros & Cajeta', price: 6.49, desc: 'Warm cinnamon-sugar churros served with Mexican goat-milk caramel sauce.' }
        ]
      },
      {
        id: 5,
        name: 'Greenhouse Bowl Co.',
        category: 'Healthy',
        rating: 4.8,
        reviews: '195+',
        deliveryTime: 20,
        timeRange: '15–25 min',
        deliveryFee: 1.49,
        featured: false,
        banner: 'https://images.unsplash.com/photo-1512621776951-a57141f2eefd?auto=format&fit=crop&w=900&q=80',
        menu: [
          { id: 501, name: 'Harvest Chimichurri Steak Bowl', price: 16.49, desc: 'Grilled flank steak, warm quinoa, roasted sweet potatoes, avocado & herb chimichurri.' },
          { id: 502, name: 'Miso Glazed Salmon Bowl', price: 17.25, desc: 'Wild salmon, brown rice, pickled ginger, edamame, cucumber & sesame dressing.' },
          { id: 503, name: 'Mediterranean Falafel Crunch', price: 13.99, desc: 'Crispy herb falafel, hummus, heirloom tomatoes, feta, kalamata olives & lemon tahini.' },
          { id: 504, name: 'Cold-Pressed Ginger Glow', price: 6.25, desc: 'Organic pineapple, green apple, lemon, turmeric & fresh ginger root.' }
        ]
      },
      {
        id: 6,
        name: 'Sugar Cloud Bakery',
        category: 'Desserts',
        rating: 4.9,
        reviews: '360+',
        deliveryTime: 15,
        timeRange: '10–20 min',
        deliveryFee: 1.99,
        featured: false,
        banner: 'https://images.unsplash.com/photo-1551024601-bec78aea704b?auto=format&fit=crop&w=900&q=80',
        menu: [
          { id: 601, name: 'Warm Brown Butter Cookie Box', price: 12.99, desc: 'Four oversized gooey sea-salt chocolate chunk cookies baked to order.' },
          { id: 602, name: 'Strawberry Brioche Donut', price: 5.50, desc: 'Pillow-soft brioche filled with fresh vanilla bean cream & strawberry compote.' },
          { id: 603, name: 'Matcha Tiramisu Cup', price: 7.99, desc: 'Ceremonial Uji matcha mascarpone layered over espresso-kissed ladyfingers.' },
          { id: 604, name: 'Iced Vanilla Bean Latte', price: 5.25, desc: 'Double-shot specialty espresso over oat milk and Madagascar vanilla.' }
        ]
      }
    ];

    // --- STATE ---
    let state = {
      selectedCategory: 'All',
      searchQuery: '',
      sortBy: 'featured',
      address: '742 Evergreen Terrace, Newark',
      cart: [], // { itemId, restaurantId, restaurantName, name, price, qty, deliveryFee }
      promoCode: null, // 'FOODIE20' | 'FREESHIP'
      activeModalRestaurantId: null,
      activeOrder: null, // { stage: 0..3, timer: null, address: string }
    };

    // --- INIT ---
    function init() {
      renderCategories();
      renderRestaurants();
      updateCartUI();
    }

    // --- RENDER CATEGORIES ---
    function renderCategories() {
      const container = document.getElementById('category-bar');
      container.innerHTML = CATEGORIES.map(cat => {
        const isActive = state.selectedCategory === cat.id;
        return `
          <button
            onclick="selectCategory('${cat.id}')"
            class="flex items-center gap-2 px-4 py-2.5 rounded-full text-sm font-bold whitespace-nowrap transition-all ${
              isActive
                ? 'bg-zinc-900 text-white shadow-md'
                : 'bg-white text-zinc-700 border border-zinc-200 hover:border-zinc-300 hover:bg-zinc-50'
            }"
          >
            <span>${cat.icon}</span>
            <span>${cat.label}</span>
          </button>
        `;
      }).join('');
    }

    // --- RENDER RESTAURANTS ---
    function renderRestaurants() {
      const grid = document.getElementById('restaurants-grid');
      const emptyState = document.getElementById('empty-state');
      const countEl = document.getElementById('results-count');
      const headingEl = document.getElementById('grid-heading');

      let filtered = RESTAURANTS.filter(r => {
        const matchesCat = state.selectedCategory === 'All' || r.category === state.selectedCategory;
        const q = state.searchQuery.trim().toLowerCase();
        const matchesSearch = !q ||
          r.name.toLowerCase().includes(q) ||
          r.category.toLowerCase().includes(q) ||
          r.menu.some(m => m.name.toLowerCase().includes(q) || m.desc.toLowerCase().includes(q));
        return matchesCat && matchesSearch;
      });

      // Sort
      filtered.sort((a, b) => {
        if (state.sortBy === 'rating') return b.rating - a.rating;
        if (state.sortBy === 'time') return a.deliveryTime - b.deliveryTime;
        if (state.sortBy === 'fee') return a.deliveryFee - b.deliveryFee;
        return (b.featured ? 1 : 0) - (a.featured ? 1 : 0);
      });

      headingEl.textContent = state.selectedCategory === 'All' ? 'Popular Near You' : `${state.selectedCategory} Near You`;
      countEl.textContent = `${filtered.length} ${filtered.length === 1 ? 'restaurant' : 'restaurants'}`;

      if (filtered.length === 0) {
        grid.innerHTML = '';
        emptyState.classList.remove('hidden');
        return;
      }

      emptyState.classList.add('hidden');
      grid.innerHTML = filtered.map(r => `
        <article
          onclick="openRestaurantModal(${r.id})"
          class="group bg-white rounded-3xl border border-zinc-200/80 overflow-hidden shadow-xs hover:shadow-xl hover:-translate-y-1 transition-all duration-200 cursor-pointer flex flex-col"
        >
          <div class="relative h-48 overflow-hidden">
            <img
              src="${r.banner}"
              alt="${r.name}"
              class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
            />
            <div class="absolute top-3 left-3 flex items-center gap-1.5">
              <span class="bg-white/95 backdrop-blur text-zinc-900 text-xs font-extrabold px-2.5 py-1 rounded-full shadow-xs">
                ${r.timeRange}
              </span>
              ${r.featured ? '<span class="bg-brand-500 text-white text-[11px] font-extrabold px-2.5 py-1 rounded-full shadow-xs">Top Pick</span>' : ''}
            </div>
            <div class="absolute bottom-3 right-3 bg-zinc-900/90 text-white text-xs font-bold px-2.5 py-1 rounded-full">
              ★ ${r.rating} <span class="text-zinc-400 font-normal">(${r.reviews})</span>
            </div>
          </div>

          <div class="p-5 flex-1 flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between gap-2">
                <h3 class="text-lg font-extrabold text-zinc-900 group-hover:text-brand-600 transition-colors">${r.name}</h3>
              </div>
              <p class="text-xs text-zinc-500 mt-1 line-clamp-1">
                ${r.category} • ${r.menu.slice(0, 2).map(m => m.name).join(', ')}
              </p>
            </div>

            <div class="mt-4 pt-3.5 border-t border-zinc-100 flex items-center justify-between text-xs">
              <span class="font-semibold text-zinc-600">
                $${r.deliveryFee.toFixed(2)} delivery fee
              </span>
              <span class="font-extrabold text-brand-600 group-hover:translate-x-0.5 transition-transform">
                View Menu →
              </span>
            </div>
          </div>
        </article>
      `).join('');
    }

    // --- FILTERS & SEARCH ---
    function selectCategory(catId) {
      state.selectedCategory = catId;
      renderCategories();
      renderRestaurants();
    }

    function handleSearch(val) {
      state.searchQuery = val;
      document.getElementById('search-input').value = val;
      document.getElementById('mobile-search-input').value = val;
      renderRestaurants();
    }

    function handleSort(val) {
      state.sortBy = val;
      renderRestaurants();
    }

    function resetAllFilters() {
      state.selectedCategory = 'All';
      state.searchQuery = '';
      state.sortBy = 'featured';
      document.getElementById('search-input').value = '';
      document.getElementById('mobile-search-input').value = '';
      document.getElementById('sort-select').value = 'featured';
      renderCategories();
      renderRestaurants();
    }

    // --- ADDRESS HANDLING ---
    function updateDeliveryAddress(val) {
      const clean = val.trim() || '742 Evergreen Terrace, Newark';
      state.address = clean;
      document.getElementById('header-address-text').textContent = clean;
      document.getElementById('cart-address-label').textContent = `Delivering to ${clean}`;
      document.getElementById('tracker-address').textContent = clean;
    }

    function focusAddressInput() {
      const input = document.getElementById('hero-address-input');
      input.scrollIntoView({ behavior: 'smooth', block: 'center' });
      setTimeout(() => input.focus(), 300);
    }

    function useCurrentLocation() {
      const sampleAddresses = [
        '120 Broad St, Downtown Newark, NJ',
        '450 Halsey St, University Heights, NJ',
        '88 Market St, Ironbound District, NJ'
      ];
      const randomAddr = sampleAddresses[Math.floor(Math.random() * sampleAddresses.length)];
      document.getElementById('hero-address-input').value = randomAddr;
      updateDeliveryAddress(randomAddr);
      showToast('📍 Location updated!');
    }

    function scrollToRestaurants() {
      document.getElementById('restaurants-section').scrollIntoView({ behavior: 'smooth' });
    }

    // --- RESTAURANT MENU MODAL ---
    function openRestaurantModal(restaurantId) {
      const r = RESTAURANTS.find(item => item.id === restaurantId);
      if (!r) return;

      state.activeModalRestaurantId = restaurantId;
      document.getElementById('modal-banner').src = r.banner;
      document.getElementById('modal-category-badge').textContent = r.category;
      document.getElementById('modal-rating').textContent = r.rating;
      document.getElementById('modal-time').textContent = r.timeRange;
      document.getElementById('modal-fee').textContent = `$${r.deliveryFee.toFixed(2)} delivery`;
      document.getElementById('modal-title').textContent = r.name;

      renderModalMenuItems(r);

      const modal = document.getElementById('restaurant-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function renderModalMenuItems(restaurant) {
      const container = document.getElementById('modal-menu-list');
      container.innerHTML = restaurant.menu.map(item => {
        const inCart = state.cart.find(c => c.itemId === item.id);
        const qty = inCart ? inCart.qty : 0;

        return `
          <div class="flex items-start justify-between gap-4 p-4 rounded-2xl border border-zinc-200/80 hover:border-brand-300 transition-colors bg-white">
            <div class="space-y-1">
              <h4 class="font-extrabold text-zinc-900 text-base">${item.name}</h4>
              <p class="text-xs text-zinc-500 leading-relaxed">${item.desc}</p>
              <p class="text-sm font-extrabold text-brand-600 pt-1">$${item.price.toFixed(2)}</p>
            </div>
            <div class="shrink-0 self-center">
              ${
                qty === 0
                  ? `<button
                      onclick="addToCart(${restaurant.id}, ${item.id})"
                      class="bg-brand-50 hover:bg-brand-500 text-brand-600 hover:text-white font-extrabold text-xs px-4 py-2.5 rounded-xl transition-colors"
                    >
                      + Add
                    </button>`
                  : `<div class="flex items-center gap-2 bg-zinc-900 text-white rounded-xl px-2 py-1.5">
                      <button onclick="changeQty(${item.id}, -1)" class="w-6 h-6 rounded-lg hover:bg-white/15 font-bold text-sm">−</button>
                      <span class="text-xs font-extrabold min-w-[16px] text-center">${qty}</span>
                      <button onclick="changeQty(${item.id}, 1)" class="w-6 h-6 rounded-lg hover:bg-white/15 font-bold text-sm">+</button>
                    </div>`
              }
            </div>
          </div>
        `;
      }).join('');

      const totalCount = state.cart.reduce((sum, i) => sum + i.qty, 0);
      document.getElementById('modal-cart-count').textContent = totalCount;
    }

    function closeRestaurantModal() {
      const modal = document.getElementById('restaurant-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      state.activeModalRestaurantId = null;
    }

    // --- CART LOGIC ---
    function addToCart(restaurantId, itemId) {
      const restaurant = RESTAURANTS.find(r => r.id === restaurantId);
      const item = restaurant.menu.find(m => m.id === itemId);

      const existing = state.cart.find(c => c.itemId === itemId);
      if (existing) {
        existing.qty += 1;
      } else {
        state.cart.push({
          itemId: item.id,
          restaurantId: restaurant.id,
          restaurantName: restaurant.name,
          name: item.name,
          price: item.price,
          deliveryFee: restaurant.deliveryFee,
          qty: 1
        });
      }

      updateCartUI();
      if (state.activeModalRestaurantId === restaurantId) {
        renderModalMenuItems(restaurant);
      }
      showToast(`Added ${item.name}`);
    }

    function changeQty(itemId, delta) {
      const idx = state.cart.findIndex(c => c.itemId === itemId);
      if (idx === -1) return;

      state.cart[idx].qty += delta;
      if (state.cart[idx].qty <= 0) {
        state.cart.splice(idx, 1);
      }

      updateCartUI();
      if (state.activeModalRestaurantId) {
        const r = RESTAURANTS.find(res => res.id === state.activeModalRestaurantId);
        if (r) renderModalMenuItems(r);
      }
    }

    function applyPromoCode() {
      const input = document.getElementById('promo-input').value.trim().toUpperCase();
      const feedback = document.getElementById('promo-feedback');
      feedback.classList.remove('hidden', 'text-emerald-600', 'text-red-500');

      if (input === 'FOODIE20' || input === 'FREESHIP') {
        state.promoCode = input;
        feedback.textContent = input === 'FOODIE20'
          ? '✓ FOODIE20 applied: 20% off subtotal!'
          : '✓ FREESHIP applied: $0.00 delivery fee!';
        feedback.classList.add('text-emerald-600', 'font-semibold');
      } else {
        state.promoCode = null;
        feedback.textContent = 'Invalid code. Try FOODIE20 or FREESHIP.';
        feedback.classList.add('text-red-500', 'font-semibold');
      }
      updateCartUI();
    }

    function updateCartUI() {
      const totalQty = state.cart.reduce((sum, i) => sum + i.qty, 0);
      document.getElementById('cart-badge').textContent = totalQty;
      document.getElementById('modal-cart-count').textContent = totalQty;

      const container = document.getElementById('cart-items-container');
      const footer = document.getElementById('cart-footer');

      if (state.cart.length === 0) {
        footer.classList.add('hidden');
        container.innerHTML = `
          <div class="h-full flex flex-col items-center justify-center text-center py-12">
            <div class="w-16 h-16 rounded-full bg-zinc-100 flex items-center justify-center text-3xl mb-3">🛍️</div>
            <h4 class="font-extrabold text-zinc-900">Your cart is empty</h4>
            <p class="text-xs text-zinc-500 mt-1 max-w-[220px]">Browse top local kitchens and add delicious dishes to get started.</p>
          </div>
        `;
        return;
      }

      footer.classList.remove('hidden');
      container.innerHTML = state.cart.map(item => `
        <div class="flex items-center justify-between gap-3 bg-zinc-50 p-3.5 rounded-2xl border border-zinc-200/60">
          <div class="min-w-0">
            <span class="text-[10px] font-bold uppercase tracking-wider text-brand-600 block">${item.restaurantName}</span>
            <h4 class="text-sm font-extrabold text-zinc-900 truncate">${item.name}</h4>
            <span class="text-xs font-bold text-zinc-500">$${(item.price * item.qty).toFixed(2)}</span>
          </div>
          <div class="flex items-center gap-2 bg-white border border-zinc-200 rounded-xl px-2 py-1 shrink-0">
            <button onclick="changeQty(${item.itemId}, -1)" class="w-6 h-6 rounded-lg hover:bg-zinc-100 font-bold text-zinc-700">−</button>
            <span class="text-xs font-extrabold min-w-[16px] text-center">${item.qty}</span>
            <button onclick="changeQty(${item.itemId}, 1)" class="w-6 h-6 rounded-lg hover:bg-zinc-100 font-bold text-zinc-700">+</button>
          </div>
        </div>
      `).join('');

      // Totals Calculation
      const subtotal = state.cart.reduce((sum, i) => sum + i.price * i.qty, 0);
      let deliveryFee = Math.max(...state.cart.map(i => i.deliveryFee));
      let discount = 0;

      const discountRow = document.getElementById('discount-row');
      if (state.promoCode === 'FOODIE20') {
        discount = subtotal * 0.20;
        discountRow.classList.remove('hidden');
        discountRow.classList.add('flex');
        document.getElementById('discount-label').textContent = 'Promo (FOODIE20 -20%)';
        document.getElementById('summary-discount').textContent = `-$${discount.toFixed(2)}`;
      } else if (state.promoCode === 'FREESHIP') {
        discount = deliveryFee;
        deliveryFee = 0;
        discountRow.classList.remove('hidden');
        discountRow.classList.add('flex');
        document.getElementById('discount-label').textContent = 'Promo (FREESHIP)';
        document.getElementById('summary-discount').textContent = `-$${discount.toFixed(2)}`;
      } else {
        discountRow.classList.add('hidden');
        discountRow.classList.remove('flex');
      }

      const total = Math.max(0, subtotal + deliveryFee - (state.promoCode === 'FOODIE20' ? discount : 0));

      document.getElementById('summary-subtotal').textContent = `$${subtotal.toFixed(2)}`;
      document.getElementById('summary-delivery').textContent = deliveryFee === 0 ? 'FREE' : `$${deliveryFee.toFixed(2)}`;
      document.getElementById('summary-total').textContent = `$${total.toFixed(2)}`;
      document.getElementById('checkout-btn-total').textContent = `$${total.toFixed(2)}`;
    }

    function toggleCart(open) {
      const overlay = document.getElementById('cart-overlay');
      if (open) {
        overlay.classList.remove('hidden');
      } else {
        overlay.classList.add('hidden');
      }
    }

    // --- CHECKOUT & LIVE TRACKING ---
    function placeOrder() {
      if (state.cart.length === 0) return;

      // Clear cart
      state.cart = [];
      state.promoCode = null;
      document.getElementById('promo-input').value = '';
      document.getElementById('promo-feedback').classList.add('hidden');
      updateCartUI();
      toggleCart(false);

      // Start live order simulation
      if (state.activeOrder && state.activeOrder.timer) {
        clearInterval(state.activeOrder.timer);
      }

      state.activeOrder = {
        stage: 0,
        address: state.address,
        timer: setInterval(() => {
          if (state.activeOrder && state.activeOrder.stage < 3) {
            state.activeOrder.stage += 1;
            renderTrackerState();
          } else if (state.activeOrder) {
            clearInterval(state.activeOrder.timer);
          }
        }, 7000)
      };

      const liveBtn = document.getElementById('active-order-btn');
      liveBtn.classList.remove('hidden');
      liveBtn.classList.add('flex');

      renderTrackerState();
      openTrackerModal();
    }

    function advanceOrderStage() {
      if (!state.activeOrder) return;
      if (state.activeOrder.stage < 3) {
        state.activeOrder.stage += 1;
        renderTrackerState();
      } else {
        showToast('Order already delivered! 🎉');
      }
    }

    function renderTrackerState() {
      if (!state.activeOrder) return;
      const stage = state.activeOrder.stage;

      const stageMeta = [
        { title: 'Order Confirmed!', eta: 'Estimated arrival in 22 mins', coords: 'translate(60, 120)' },
        { title: 'Kitchen is Cooking 🍳', eta: 'Estimated arrival in 16 mins', coords: 'translate(135, 65)' },
        { title: 'Courier is On the Way 🛵', eta: 'Arriving in 6 mins', coords: 'translate(245, 78)' },
        { title: 'Delivered! Enjoy 🎉', eta: 'Dropped off at your door', coords: 'translate(340, 45)' }
      ];

      document.getElementById('tracker-status-title').textContent = stageMeta[stage].title;
      document.getElementById('tracker-eta').textContent = stageMeta[stage].eta;
      document.getElementById('courier-marker').setAttribute('transform', stageMeta[stage].coords);

      for (let i = 0; i < 4; i++) {
        const stepEl = document.getElementById(`step-${i}`);
        const bar = stepEl.querySelector('div');
        const label = stepEl.querySelector('p');
        if (i <= stage) {
          bar.className = 'h-2 rounded-full bg-brand-500 transition-colors duration-300';
          label.className = 'text-[11px] font-bold text-zinc-900';
        } else {
          bar.className = 'h-2 rounded-full bg-zinc-200 transition-colors duration-300';
          label.className = 'text-[11px] font-bold text-zinc-400';
        }
      }
    }

    function openTrackerModal() {
      const modal = document.getElementById('tracker-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeTrackerModal() {
      const modal = document.getElementById('tracker-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    // --- TOAST ---
    let toastTimeout;
    function showToast(msg) {
      const toast = document.getElementById('toast');
      toast.textContent = msg;
      toast.classList.remove('opacity-0');
      clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => {
        toast.classList.add('opacity-0');
      }, 2000);
    }

    // Boot
    init();
  </script>
</body>
</html>
```
