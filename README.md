# Ex.07 Restaurant Website
## Date:02/12/2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in the given URL.

## PROGRAM:
~~~
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Green Fork Bistro</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Georgia, serif;
    background: #f5f3e9;
    padding: 30px 5%;
    color: #243b32;
}

/* Header */
header {
    text-align: center;
    padding: 25px;
}

.logo {
    font-size: 55px;
    color: #315c49;
}

header h1 {
    font-size: 38px;
    letter-spacing: 5px;
    color: #315c49;
}

header p {
    margin-top: 8px;
    letter-spacing: 3px;
}

/* Navigation */
nav {
    display: flex;
    justify-content: space-around;
    background: #315c49;
    padding: 18px;
    border-radius: 15px;
    margin: 20px 0 30px;
}

nav a {
    color: white;
    text-decoration: none;
    font-size: 18px;
    font-weight: bold;
}

nav a:hover {
    color: #f4d27a;
}

/* Banner */
.banner {
    background:
    linear-gradient(rgba(0,0,0,.45), rgba(0,0,0,.45)),
    url("https://images.unsplash.com/photo-1547592180-85f173990554?auto=format&fit=crop&w=1400&q=80")
    center/cover;

    padding: 60px 25px;
    color: white;
    border-radius: 18px;
    margin-bottom: 25px;
}

.banner h2 {
    font-size: 36px;
    margin-bottom: 18px;
}

.banner p {
    line-height: 1.7;
}

/* Content Cards */
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 22px;
}

.card {
    background: #e9dfcc;
    padding: 22px;
    border-radius: 18px;
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-5px);
    box-shadow: 0 8px 18px #0002;
}

.card h2 {
    color: #315c49;
    font-size: 25px;
    margin-bottom: 22px;
}

.card img {
    width: 100%;
    height: 200px;
    object-fit: cover;
    border-radius: 10px;
    margin-bottom: 18px;
}

.card p {
    line-height: 1.7;
    font-size: 15px;
    margin-bottom: 18px;
}

.card a {
    color: #315c49;
    font-weight: bold;
}

.card ul {
    padding-left: 25px;
    line-height: 2;
}

/* Footer */
footer {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-top: 35px;
    padding: 20px;
    border-top: 2px solid #315c49;
}

footer h2 {
    color: #315c49;
}

.copyright {
    text-align: center;
    margin-top: 30px;
    color: #315c49;
}

.copyright span {
    color: #c0392b;
    font-weight: bold;
}

/* Responsive */
@media(max-width: 768px) {
    .container {
        grid-template-columns: 1fr;
    }

    nav {
        flex-wrap: wrap;
        gap: 15px;
    }

    header h1 {
        font-size: 27px;
    }

    footer {
        flex-direction: column;
        gap: 15px;
    }
}
</style>
</head>

<body>

<!-- Header -->
<header>
    <div class="logo">🌿</div>
    <h1>GREEN FORK BISTRO</h1>
    <p>GOOD FOOD • GOOD LIFE</p>
</header>

<!-- Navigation -->
<nav>
    <a href="#home">Home</a>
    <a href="#menu">Menu</a>
    <a href="#booking">Administration</a>
    <a href="#contact">Contact Us</a>
</nav>

<!-- Banner -->
<section class="banner" id="home">
    <h2>Fresh Flavours, Special Moments!</h2>
    <p>
        Enjoy delicious meals prepared with fresh ingredients.
        Visit Green Fork Bistro and experience wonderful food
        with your family and friends.
    </p>
</section>

<!-- Three Cards -->
<section class="container">

    <!-- Menu -->
    <div class="card" id="menu">
        <h2>Our Special Menu</h2>

        <img src="https://images.unsplash.com/photo-1555939594-58d7cb561ad1?auto=format&fit=crop&w=700&q=80"
        alt="Grilled food">

        <p>
            Explore our special menu with delicious dishes
            prepared using fresh ingredients. Enjoy a variety
            of tasty meals made for every food lover.
        </p>

        <a href="#menu">Explore Our Menu</a>
    </div>

    <!-- Booking -->
    <div class="card" id="booking">
        <h2>Book Your Table</h2>

        <img src="https://images.unsplash.com/photo-1512621776951-a57141f2eefd?auto=format&fit=crop&w=700&q=80"
        alt="Healthy food">

        <p>
            Make your dining experience memorable.
            Reserve your table and enjoy delicious food
            in a peaceful and comfortable atmosphere.
        </p>

        <a href="#contact">Book Your Table Now</a>
    </div>

    <!-- Opening Hours -->
    <div class="card">
        <h2>Opening Hours</h2>

        <img src="https://images.unsplash.com/photo-1577219491135-ce391730fb2c?auto=format&fit=crop&w=700&q=80"
        alt="Chef preparing food">

        <p>
            We welcome you throughout the week.
            Visit us to enjoy freshly prepared meals
            and excellent customer service.
        </p>

        <ul>
            <li>Mon - Fri: 2pm - 10pm</li>
            <li>Saturday: 2pm - 11pm</li>
            <li>Sunday: 2pm - 9pm</li>
        </ul>
    </div>

</section>

<!-- Footer -->
<footer id="contact">
    <h2>🌿 Green Fork Bistro</h2>
    <p>Fresh Food, Happy Moments!</p>
</footer>

<div class="copyright">
    Designed and Developed by
    <span>Praveen V D</span>
</div>

</body>
</html>
~~~

## OUTPUT:
![alt text](<praveen/Screenshot 2026-12-02 133828.png>)
![alt text](<praveen/Screenshot 2026-12-02 133902.png>)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
