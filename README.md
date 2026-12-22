
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ROKYM DILIGENCE ENTERPRISE | Coffee Shop — Nyeri Town</title>
  <link rel="stylesheet" href="css/style.css">
</head>
<body>

  <!-- Navigation -->
  <header>
    <div class="container nav-bar">
      <div class="logo">ROKYM DILIGENCE</div>
      <nav>
        <a href="#service">Digital Service</a>
        <a href="#menu">Menu</a>
        <a href="#order">Order &amp; Delivery</a>
        <a href="#feedback">Feedback</a>
      </nav>
    </div>
  </header>

  <!-- Hero Section -->
  <section class="hero">
    <div class="container">
      <span class="location-badge">Nyeri Town, Nyeri, Kenya</span>
      <h1>Fresh Nyeri Coffee, Brewed &amp; Ground to Order</h1>
      <p>ROKYM DILIGENCE ENTERPRISE COFFEE SHOP brings instant WhatsApp ordering, express pickup, and GPS-guided local delivery right to your doorstep.</p>
      <div class="hero-actions">
        <a href="#order" class="btn">Order Online / Delivery</a>
        <a href="tel:+254745842430" class="btn btn-outline">Call 0745 842 430</a>
      </div>
    </div>
  </section>

  <!-- Customer Service Transformation -->
  <section id="service" class="section">
    <div class="container">
      <h2>How Going Online Transforms Your Experience</h2>
      <div class="grid">
        <div class="card">
          <h3>Zero Queue Time</h3>
          <p>Order your cup or freshly ground pack ahead via WhatsApp, call, or SMS and skip the counter rush in Nyeri Town.</p>
        </div>
        <div class="card">
          <h3>Custom Grind &amp; Pack Sizes</h3>
          <p>Choose whole coffee beans or fine, medium, and coarse grinds in 250g, 500g, or 1kg packs tailored to your brewing method.</p>
        </div>
        <div class="card">
          <h3>GPS-Pin Delivery</h3>
          <p>Share your live GPS pin in one tap so our delivery rider finds your home or office in Nyeri without long phone directions.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Digital Menu -->
  <section id="menu" class="section bg-light">
    <div class="container">
      <h2>Our Menu</h2>
      <div class="grid">
        <div class="menu-item">
          <div>
            <h3>Coffee Beans (Whole)</h3>
            <p>Rich, locally sourced Nyeri whole roasted coffee beans for maximum freshness.</p>
          </div>
          <span class="price">250g: Ksh 400<br>500g: Ksh 700<br>1kg: Ksh 1,200</span>
        </div>
        <div class="menu-item">
          <div>
            <h3>Medium Grind Coffee</h3>
            <p>Balanced grind ideal for drip coffee makers and pour-over brewers.</p>
          </div>
          <span class="price">250g: Ksh 400<br>500g: Ksh 700<br>1kg: Ksh 1,200</span>
        </div>
        <div class="menu-item">
          <div>
            <h3>Fine Grind Coffee</h3>
            <p>Finely ground coffee crafted for espresso machines and moka pots.</p>
          </div>
          <span class="price">250g: Ksh 400<br>500g: Ksh 700<br>1kg: Ksh 1,200</span>
        </div>
        <div class="menu-item">
          <div>
            <h3>Coarse Grind Coffee</h3>
            <p>Even, chunky grind tailored for French press and cold brew extraction.</p>
          </div>
          <span class="price">250g: Ksh 400<br>500g: Ksh 700<br>1kg: Ksh 1,200</span>
        </div>
        <div class="menu-item">
          <div>
            <h3>Black Coffee</h3>
            <p>Bold, aromatic freshly brewed black coffee served hot to order.</p>
          </div>
          <span class="price">Ksh 200</span>
        </div>
        <div class="menu-item">
          <div>
            <h3>Latte</h3>
            <p>Smooth espresso blended with creamy steamed milk and light foam.</p>
          </div>
          <span class="price">Ksh 300</span>
        </div>
      </div>
    </div>
  </section>

  <!-- Order, Pickup & GPS Delivery -->
  <section id="order" class="section">
    <div class="container form-box">
      <h2>Order for Pickup or Delivery</h2>
      <p>Send your order straight to WhatsApp, or reach us by phone call or SMS.</p>

      <!-- Direct Call & SMS Quick Bar -->
      <div class="contact-bar">
        <a href="tel:+254745842430" class="contact-pill">📞 Call: 0745842430</a>
        <a href="sms:+254745842430?body=Hello%20ROKYM%20DILIGENCE%20Coffee%20Shop,%20I%20would%20like%20to%20place%20an%20order:" class="contact-pill">💬 Text SMS: 0745842430</a>
      </div>

      <form onsubmit="sendWhatsAppOrder(event)">
        <label for="customerName">Your Name</label>
        <input type="text" id="customerName" placeholder="e.g., David Kamau" required>

        <label for="itemSelect">Select Coffee / Grind</label>
        <select id="itemSelect" onchange="toggleSizeDropdown()" required>
          <option value="Coffee Beans (Whole)">Coffee Beans (Whole)</option>
          <option value="Medium Grind Coffee">Medium Grind Coffee</option>
          <option value="Fine Grind Coffee">Fine Grind Coffee</option>
          <option value="Coarse Grind Coffee">Coarse Grind Coffee</option>
          <option value="Black Coffee - Ksh 200">Black Coffee (Cup) — Ksh 200</option>
          <option value="Latte - Ksh 300">Latte (Cup) — Ksh 300</option>
        </select>

        <!-- Pack Size Selector (Shown for Beans & Grinds) -->
        <div id="sizeGroup">
          <label for="packSize">Select Package Size</label>
          <select id="packSize">
            <option value="250g @ Ksh 400">250g — Ksh 400</option>
            <option value="500g @ Ksh 700">500g — Ksh 700</option>
            <option value="1kg @ Ksh 1,200">1kg — Ksh 1,200</option>
          </select>
        </div>

        <label for="quantity">Quantity</label>
        <input type="number" id="quantity" value="1" min="1" max="50" required>

        <label for="orderType">Order Method</label>
        <select id="orderType" onchange="toggleDeliverySection()" required>
          <option value="Shop Pickup (Nyeri Town)">Shop Pickup (Nyeri Town)</option>
          <option value="Local Delivery (Nyeri)">Local Delivery (Nyeri)</option>
        </select>

        <!-- GPS Location Section -->
        <div id="deliveryBox" class="gps-box">
          <label for="landmark">Delivery Landmark / Building</label>
          <input type="text" id="landmark" placeholder="e.g., Near Nyeri Main Stage, 2nd Floor">

          <button type="button" class="btn btn-secondary full-width" onclick="getGPSLocation()">
            📍 Pin My Exact GPS Location
          </button>
          <p id="gpsStatus" class="gps-status">Optional: Tap above to attach your Google Maps pin for faster delivery.</p>
          <input type="hidden" id="gpsLink" value="">
        </div>

        <label for="notes">Special Instructions (Sugar, Milk, Custom Request)</label>
        <input type="text" id="notes" placeholder="e.g., Extra hot, no sugar">

        <button type="submit" class="btn btn-whatsapp full-width">
          Send Order via WhatsApp
        </button>
      </form>
    </div>
  </section>

  <!-- Instant Customer Feedback -->
  <section id="feedback" class="section bg-light">
    <div class="container form-box">
      <h2>Instant Customer Feedback</h2>
      <p>Have a question or suggestion? Send a quick message directly to our Nyeri team.</p>
      <form onsubmit="sendWhatsAppFeedback(event)">
        <label for="fbText">Your Message</label>
        <textarea id="fbText" rows="3" placeholder="Tell us how we can serve you better..." required></textarea>
        <button type="submit" class="btn full-width">Send Feedback on WhatsApp</button>
      </form>
    </div>
  </section>

  <!-- Footer -->
  <footer>
    <div class="container">
      <p><strong>ROKYM DILIGENCE ENTERPRISE COFFEE SHOP</strong></p>
      <p>Location: Nyeri Town, Nyeri, Kenya</p>
      <p>Orders (Call / WhatsApp / SMS): <a href="tel:+254745842430">0745 842 430</a></p>
    </div>
  </footer>

  <script>
    const SHOP_PHONE = "254745842430";

    function toggleSizeDropdown() {
      const item = document.getElementById("itemSelect").value;
      const sizeGroup = document.getElementById("sizeGroup");
      if (item.includes("Black Coffee") || item.includes("Latte")) {
        sizeGroup.style.display = "none";
      } else {
        sizeGroup.style.display = "block";
      }
    }

    function toggleDeliverySection() {
      const orderType = document.getElementById("orderType").value;
      const deliveryBox = document.getElementById("deliveryBox");
      if (orderType.includes("Delivery")) {
        deliveryBox.style.borderColor = "#c87d4b";
      }
    }

    function getGPSLocation() {
      const status = document.getElementById("gpsStatus");
      const gpsInput = document.getElementById("gpsLink");

      if (!navigator.geolocation) {
        status.textContent = "GPS is not supported by your browser. Please type your landmark above.";
        return;
      }

      status.textContent = "Detecting your exact location...";

      navigator.geolocation.getCurrentPosition(
        (position) => {
          const lat = position.coords.latitude;
          const lng = position.coords.longitude;
          const mapsUrl = `https://google.com{lat},${lng}`;
          gpsInput.value = mapsUrl;
          status.innerHTML = `✅ Location pinned! <a href="${mapsUrl}" target="_blank">Preview on Map</a>`;
        },
        () => {
          status.textContent = "Could not access GPS. Please ensure location permission is enabled or type your landmark.";
        },
        { enableHighAccuracy: true, timeout: 10000 }
      );
    }

    function sendWhatsAppOrder(e) {
      e.preventDefault();
      const name = document.getElementById("customerName").value.trim();
      const item = document.getElementById("itemSelect").value;
      const size = document.getElementById("packSize").value;
