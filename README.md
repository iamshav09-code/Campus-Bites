<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Campus Bites</title>

<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #fff;
}

/* NAVBAR */
nav {
    background: #ff6b00;
    padding: 15px;
    display: flex;
    justify-content: space-between;
    color: white;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 0 10px;
    font-weight: bold;
}

/* HERO */
.hero {
    background: url('https://images.unsplash.com/photo-1550547660-d9450f859349') center/cover;
    color: white;
    text-align: center;
    padding: 120px 20px;
}

.hero h1 {
    font-size: 48px;
}

.btn {
    background: #ff6b00;
    padding: 12px 25px;
    border: none;
    color: white;
    cursor: pointer;
    margin-top: 10px;
}

/* SECTIONS */
.section {
    padding: 50px 20px;
    text-align: center;
}

.menu {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px,1fr));
    gap: 20px;
}

.card {
    border: 1px solid #ddd;
    padding: 15px;
}

/* FOOTER */
footer {
    background: #222;
    color: white;
    padding: 20px;
    text-align: center;
}
</style>
</head>

<body>

<nav>
    <h2>Campus Bites</h2>
    <div>
        <a href="#home">Home</a>
        <a href="#menu">Menu</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
    </div>
</nav>

<section class="hero" id="home">
    <h1>Welcome to Campus Bites</h1>
    <p>Fresh. Fast. Affordable.</p>
    <button class="btn">Order Now</button>
</section>

<section class="section" id="menu">
    <h2>Our Menu</h2>
    <div class="menu">
        <div class="card">
            <h3>Burger Combo</h3>
            <p>Juicy burger + fries + drink</p>
            <strong>$8.99</strong>
        </div>

        <div class="card">
            <h3>Chicken Wrap</h3>
            <p>Grilled chicken with fresh veggies</p>
            <strong>$6.99</strong>
        </div>

        <div class="card">
            <h3>Loaded Fries</h3>
            <p>Cheese, bacon & sauce</p>
            <strong>$5.50</strong>
        </div>

        <div class="card">
            <h3>Milkshake</h3>
            <p>Chocolate, vanilla or strawberry</p>
            <strong>$3.99</strong>
        </div>
    </div>
</section>

<section class="section" id="about">
    <h2>About Us</h2>
    <p>
        Campus Bites is your go-to spot for delicious meals on the go.
        Located right on campus, we serve students fast, affordable,
        and tasty food every day.
    </p>
</section>

<section class="section" id="contact">
    <h2>Contact Us</h2>
    <p>Email: campusbites@gmail.com</p>
    <p>Phone: (876) 000-0000</p>
    <p>Location: Near Campus Entrance</p>
</section>

<footer>
    <p>© 2026 Campus Bites. All Rights Reserved.</p>
</footer>

</body>
</html>
