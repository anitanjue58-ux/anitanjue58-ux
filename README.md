<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TravelPro Agency</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>

<header>
    <h1>TravelPro Agency</h1>
    <p>Explore the World With Us</p>
</header>

<section class="packages">
    <h2>Travel Packages</h2>

    <div class="card">
        <h3>Dubai</h3>
        <p>$1200</p>
    </div>

    <div class="card">
        <h3>Paris</h3>
        <p>$1800</p>
    </div>

    <div class="card">
        <h3>London</h3>
        <p>$2500</p>
    </div>
</section>

<section class="booking">
    <h2>Booking & Commission Calculator</h2>

    <input type="text" id="customer" placeholder="Customer Name">

    <select id="price">
        <option value="1200">Dubai - $1200</option>
        <option value="1800">Paris - $1800</option>
        <option value="2500">London - $2500</option>
    </select>

    <input type="number" id="commission" placeholder="Commission %" value="10">

    <button onclick="calculate()">Calculate</button>

    <div id="result"></div>
</section>

<script src="js/app.js"></script>
</body>
</html>
