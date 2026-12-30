
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AJS Cellphone Repair</title>
<style>
* { box-sizing:border-box; }
body {
  margin:0;
  font-family:Arial,sans-serif;
  background:#f3f6fb;
  color:#17243a;
}
header {
  background:#102744;
  color:white;
  padding:22px;
  text-align:center;
}
header h1 { margin:0; }
nav {
  background:#173c63;
  padding:14px;
  text-align:center;
}
nav a {
  color:white;
  text-decoration:none;
  margin:10px;
  font-size:14px;
}
.hero {
  text-align:center;
  padding:65px 20px;
  background:linear-gradient(135deg,#102744,#0878b9);
  color:white;
}
.hero h2 { font-size:32px; }
.hero p { line-height:1.7; }
.btn {
  display:inline-block;
  padding:13px 22px;
  background:#13a5e5;
  color:white;
  text-decoration:none;
  border-radius:7px;
  margin:8px;
}
.container {
  max-width:950px;
  margin:30px auto;
  padding:15px;
}
.cards {
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(210px,1fr));
  gap:18px;
}
.card {
  background:white;
  padding:25px;
  border-radius:12px;
  text-align:center;
  box-shadow:0 3px 12px #0001;
}
.card h3 { color:#0878b9; }
footer {
  background:#102744;
  color:white;
  text-align:center;
  padding:25px;
  margin-top:40px;
}
</style>
</head>
<body>

<header>
<h1>📱 AJS CELLPHONE REPAIR</h1>
<p>Professional Mobile Phone Repair Services</p>
</header>

<nav>
<a href="#home">Home</a>
<a href="#services">Services</a>
<a href="#booking">Booking</a>
<a href="#account">My Account</a>
</nav>

<section class="hero" id="home">
<h2>Your Trusted Cellphone Repair Partner</h2>
<p>Fast, Reliable and Affordable Cellphone Repair Services.</p>
<a class="btn" href="#booking">Book a Repair</a>
<a class="btn" href="#account">Customer Login</a>
</section>

<section class="container" id="services">
<h2 style="text-align:center">Our Services</h2>
<div class="cards">
<div class="card">
<h3>LCD Replacement</h3>
<p>Professional screen repair.</p>
</div>
<div class="card">
<h3>Battery Replacement</h3>
<p>Battery diagnosis and replacement.</p>
</div>
<div class="card">
<h3>Charging Port</h3>
<p>Charging and connector repair.</p>
</div>
<div class="card">
<h3>Software Repair</h3>
<p>Software troubleshooting.</p>
</div>
</div>
</section>

<section class="container" id="booking">
<div class="card">
<h2>Online Repair Booking</h2>
<p>Book Home Service or Walk-in Repair.</p>
<p>Register or log in to continue.</p>
<a class="btn" href="#account">Book Now</a>
</div>
</section>

<section class="container" id="account">
<div class="card">
<h2>Customer Portal</h2>
<p>Customer registration and login will be connected to Firebase in the next development step.</p>
<a class="btn" href="javascript:void(0)">Coming Soon</a>
</div>
</section>

<footer>
<h3>AJS Cellphone Repair</h3>
<p>Reliable Service. Quality Repair. Customer Satisfaction.</p>
<p>© 2026 AJS Cellphone Repair</p>
</footer>

</body>
</html>
