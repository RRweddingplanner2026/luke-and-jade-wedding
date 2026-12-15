# luke-and-jade-wedding
Luke and Jade Wedding Hub
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Luke & Jade | Wedding Hub</title>
<style>
:root {
  --pink: #f7e5e8;
  --sage: #a8b5a0;
  --dark: #53634f;
  --cream: #fffaf7;
}
* { box-sizing: border-box; }
body {
  margin: 0;
  font-family: Georgia, serif;
  background: var(--cream);
  color: #514b48;
}
header {
  background: var(--pink);
  text-align: center;
  padding: 65px 20px;
}
header p {
  letter-spacing: 4px;
  text-transform: uppercase;
  font-size: 12px;
}
h1 {
  font-size: clamp(42px, 8vw, 68px);
  font-weight: normal;
  color: var(--dark);
  margin: 20px 0;
}
.subtitle {
  font-style: italic;
  font-size: 20px;
}
nav {
  background: var(--sage);
  padding: 16px;
  text-align: center;
}
nav a {
  color: white;
  text-decoration: none;
  margin: 8px 14px;
  font-size: 14px;
}
section {
  max-width: 950px;
  margin: auto;
  padding: 45px 22px;
  text-align: center;
}
h2 {
  color: var(--dark);
  font-weight: normal;
  font-size: 30px;
}
.intro {
  line-height: 1.9;
  font-size: 17px;
}
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit,minmax(220px,1fr));
  gap: 20px;
}
.card {
  background: white;
  border: 1px solid #eadbd9;
  padding: 28px 18px;
  border-radius: 12px;
}
.card h3 {
  color: var(--dark);
  font-size: 21px;
  font-weight: normal;
}
.card p { line-height: 1.6; }
.card a {
  color: var(--dark);
  font-weight: bold;
}
footer {
  background: var(--pink);
  text-align: center;
  padding: 30px;
  color: var(--dark);
}
</style>
</head>
<body>

<header>
<p>Our Wedding Celebration</p>
<h1>Luke & Jade</h1>
<div class="subtitle">A Day to Remember • A Love to Celebrate</div>
<p>WELCOME TO OUR WEDDING HUB</p>
</header>

<nav>
<a href="#welcome">Welcome</a>
<a href="#ceremony">Ceremony</a>
<a href="#photos">Photography</a>
<a href="#decor">Decorations</a>
</nav>

<section id="welcome">
<h2>Welcome to Our Wedding Hub</h2>
<p class="intro">
Everything you need to know about Luke and Jade's special day
is gathered here in one place. Explore the plans, browse the
details, and help us make this celebration unforgettable!
</p>
</section>

<section>
<h2>Wedding Planning</h2>
<div class="cards">
<div class="card" id="ceremony">
<h3>♡ Ceremony Order</h3>
<p>Our ceremony schedule and order of events.</p>
<a href="#ceremony">View Details</a>
</div>
<div class="card" id="photos">
<h3>♡ Photography Checklist</h3>
<p>All the special moments and family photos to capture.</p>
<a href="#photos">View Checklist</a>
</div>
<div class="card" id="decor">
<h3>♡ Decorations & Layouts</h3>
<p>Ideas and layouts for the wedding decorations.</p>
<a href="#decor">View Designs</a>
</div>
<div class="card">
<h3>♡ Cake & Dessert Table</h3>
<p>Our cake table, cupcakes, and dessert display plans.</p>
</div>
<div class="card">
<h3>♡ Reception Details</h3>
<p>Reception arrangements and celebration details.</p>
</div>
<div class="card">
<h3>♡ Wedding Information</h3>
<p>Helpful information for family and friends.</p>
</div>
</div>
</section>

<footer>
<p>Luke & Jade</p>
<p>Made with love ♡</p>
</footer>

</body>
</html>

