# Ex.07 Restaurant Website
## Date: 91.12.26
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
```


## OUTPUT:
<img width="1192" height="782" alt="Screenshot 2026-12-02 202130" src="https://github.com/user-attachments/<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Delicious Restaurant</title>
<style>
    * { margin: 0; padding: 0; box-sizing: border-box; font-family: Arial, sans-serif; }
    body { background-color: #fff8f0; }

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
    .welcome h1 { font-size: 32px; margin-bottom: 10px; }
    .welcome p { color: #555; }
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
        background: white;
        margin: 20px;
        border-radius: 10px;
    }
</style>
</head>
<body>

<div class="navbar">
    <a href="#">Home</a>
    <a href="#menu">Menu</a>
    <a href="#cart">Cart</a>
    <a href="#">About</a>
    <a href="#">Contact</a>
</div>

<div class="welcome">
    <h1>Welcome to Delicious Restaurant 🍽️</h1>
    <p>Best food in Pondicherry - Fresh & Tasty!</p>
</div>

<div class="menu-section" id="menu">
    <h2>Our Menu</h2>
    <div class="menu-container">

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?w=400" alt="Pizza">
            <h3>Veg Pizza</h3>
            <p>₹199</p>
            <button onclick="addToCart('Veg Pizza - ₹199')">Add to Cart</button>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=400" alt="Burger">
            <h3>Cheese Burger</h3>
            <p>₹149</p>
            <button onclick="addToCart('Cheese Burger - ₹149')">Add to Cart</button>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1631452180519-c014fe946bc7?w=400" alt="Biryani">
            <h3>Chicken Biryani</h3>
            <p>₹249</p>
            <button onclick="addToCart('Chicken Biryani - ₹249')">Add to Cart</button>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1551024506-0bccd828d307?w=400" alt="Dessert">
            <h3>Chocolate Dessert</h3>
            <p>₹99</p>
            <button onclick="addToCart('Chocolate Dessert - ₹99')">Add to Cart</button>
        </div>

    </div>
</div>

<div id="cart">
    <h2>🛒 Your Cart</h2>
    <ul id="cart-list"></ul>
    <p id="empty-msg">Cart is empty. Add something tasty!</p>
</div>

<script>
function addToCart(item) {
    let list = document.getElementById('cart-list');
    let li = document.createElement('li');
    li.textContent = item;
    li.style.padding = "5px 0";
    list.appendChild(li);
    document.getElementById('empty-msg').style.display = 'none';
}
</script>

</body>
</html>assets/76be728d-cc97-4a8a-ab5a-344acc79a5a9" />
```
## OUTPUT:
![alt text](<Screenshot 2026-12-09 000517.png>)


## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
