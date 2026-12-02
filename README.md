# Ex.07 Restaurant Website
## Date: 02-12-2026
## ref no: 26018960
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
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Foodie Restaurant</title>
    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background-color: #fffaf5;
        }
        .header {
            background-color: #e74c3c;
            color: white;
            text-align: center;
            padding: 20px;
        }
        .header h1 { margin: 0; }
        .header p { margin: 5px 0 0; font-size: 14px; }

        .navbar {
            background-color: #2c2c2c;
            text-align: center;
            padding: 10px;
        }
        .navbar a {
            color: white;
            text-decoration: none;
            margin: 0 15px;
            font-size: 14px;
        }
        .welcome {
            background-color: #fde4c8;
            text-align: center;
            padding: 30px;
        }
        .menu-section {
            text-align: center;
            padding: 20px;
        }
        .menu-container {
            display: flex;
            justify-content: center;
            gap: 20px;
            flex-wrap: wrap;
            margin-top: 20px;
        }
        .food-card {
            background: white;
            border-radius: 10px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
            width: 180px;
            padding: 15px;
            text-align: center;
        }
        .food-card img {
            width: 100%;
            height: 120px;
            object-fit: cover;
            border-radius: 8px;
        }
        .food-card h3 { margin: 10px 0 5px; font-size: 16px; }
        .food-card p { margin: 5px 0; font-size: 14px; }
        button {
            background-color: #e74c3c;
            color: white;
            border: none;
            padding: 6px 12px;
            border-radius: 5px;
            cursor: pointer;
            margin-top: 8px;
        }
        button:hover { background-color: #c0392b; }
        #cart {
            padding: 20px 40px;
        }
    </style>
</head>
<body>

    <div class="header">
        <h1>🍔 Foodie Restaurant</h1>
        <p>Delicious Food, Happy Life!</p>
    </div>

    <div class="navbar">
        <a href="#">Home</a>
        <a href="#">Menu</a>
        <a href="#">Cart</a>
    </div>

    <div class="welcome">
        <h2>Welcome to Foodie Restaurant</h2>
        <p>Enjoy delicious and fresh food with us!</p>
    </div>

    <div class="menu-section">
        <h2>Our Food Menu</h2>
        <div class="menu-container">
            <div class="food-card">
                <img src="https://images.unsplash.com/photo-1568909344668-6f14a07b56a0" alt="Burger">
                <h3>Burger</h3>
                <p>₹120</p>
                <button onclick="addToCart(120)">Add to Cart</button>
            </div>
            <div class="food-card">
                <img src="https://images.unsplash.com/photo-1513104890138-7c749659a591" alt="Pizza">
                <h3>Pizza</h3>
                <p>₹250</p>
                <button onclick="addToCart(250)">Add to Cart</button>
            </div>
            <div class="food-card">
                <img src="https://images.unsplash.com/photo-1585937421612-70a008356fbe" alt="Biryani">
                <h3>Biryani</h3>
                <p>₹180</p>
                <button onclick="addToCart(180)">Add to Cart</button>
            </div>
            <div class="food-card">
                <img src="https://images.unsplash.com/photo-1569718212165-3a8278d5f624" alt="Noodles">
                <h3>Noodles</h3>
                <p>₹150</p>
                <button onclick="addToCart(150)">Add to Cart</button>
            </div>
        </div>
    </div>

    <div id="cart">
        <h3>🛒 Your Cart</h3>
        <p><b>Total: ₹<span id="total">0</span></b></p>
        <button onclick="placeOrder()">Place Order</button>
    </div>

    <script>
        let total = 0;
        function addToCart(price) {
            total += price;
            document.getElementById("total").innerText = total;
        }
        function placeOrder() {
            if (total == 0) {
                alert("Your cart is empty!");
            } else {
                alert("Your Order Placed Successfully!");
                total = 0;
                document.getElementById("total").innerText = total;
            }
        }
    </script>

</body>
</html>

## OUTPUT:
<img width="1192" height="782" alt="Screenshot 2026-12-02 202130" src="https://github.com/user-attachments/assets/76be728d-cc97-4a8a-ab5a-344acc79a5a9" />



## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
