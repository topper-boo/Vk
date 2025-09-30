<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Shopping App</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    body {
      background: #f4f4f4;
      padding: 20px;
    }

    header {
      text-align: center;
      padding: 20px;
      background: #1e88e5;
      color: white;
      font-size: 2rem;
      margin-bottom: 20px;
      border-radius: 10px;
    }

    .container {
      display: flex;
      flex-wrap: wrap;
      gap: 20px;
      justify-content: center;
    }

    .product {
      background: #fff;
      width: 250px;
      border-radius: 12px;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
      overflow: hidden;
      transition: 0.3s;
    }

    .product:hover {
      transform: translateY(-5px);
    }

    .product img {
      width: 100%;
      height: 200px;
      object-fit: cover;
    }

    .info {
      padding: 15px;
      text-align: center;
    }

    .info h3 {
      margin-bottom: 8px;
      font-size: 1.2rem;
    }

    .info p {
      color: #555;
      margin-bottom: 10px;
    }

    .info button {
      padding: 10px 20px;
      border: none;
      background: #1e88e5;
      color: white;
      cursor: pointer;
      border-radius: 6px;
      transition: 0.3s;
    }

    .info button:hover {
      background: #1565c0;
    }

    .cart {
      margin-top: 40px;
      background: #fff;
      padding: 20px;
      border-radius: 12px;
      max-width: 600px;
      margin: 40px auto;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
    }

    .cart h2 {
      text-align: center;
      margin-bottom: 20px;
    }

    .cart ul {
      list-style: none;
    }

    .cart ul li {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 12px;
      padding-bottom: 8px;
      border-bottom: 1px solid #ddd;
    }

    .cart ul li button {
      padding: 5px 10px;
      background: #e53935;
      color: white;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }

    .total {
      text-align: right;
      font-size: 1.2rem;
      margin-top: 20px;
      font-weight: bold;
    }

    @media (max-width: 600px) {
      .product {
        width: 90%;
      }
    }
  </style>
</head>
<body>
  <header>🛒 Simple Shopping App</header>

  <div class="container">
    <div class="product">
      <img src="https://images.unsplash.com/photo-1512436991641-6745cdb1723f?w=500" alt="T-shirt">
      <div class="info">
        <h3>Stylish T-Shirt</h3>
        <p>Price: ₹499</p>
        <button onclick="addToCart('Stylish T-Shirt', 499)">Add to Cart</button>
      </div>
    </div>

    <div class="product">
      <img src="https://images.unsplash.com/photo-1606813907291-21b4cc1d1c6f?w=500" alt="Shoes">
      <div class="info">
        <h3>Running Shoes</h3>
        <p>Price: ₹1299</p>
        <button onclick="addToCart('Running Shoes', 1299)">Add to Cart</button>
      </div>
    </div>

    <div class="product">
      <img src="https://images.unsplash.com/photo-1517336714731-489689fd1ca8?w=500" alt="Headphones">
      <div class="info">
        <h3>Wireless Headphones</h3>
        <p>Price: ₹1599</p>
        <button onclick="addToCart('Wireless Headphones', 1599)">Add to Cart</button>
      </div>
    </div>

    <div class="product">
      <img src="https://images.unsplash.com/photo-1580910051070-bd99eaa1ebc9?w=500" alt="Burger">
      <div class="info">
        <h3>Delicious Burger</h3>
        <p>Price: ₹199</p>
        <button onclick="addToCart('Delicious Burger', 199)">Add to Cart</button>
      </div>
    </div>

    <div class="product">
      <img src="https://images.unsplash.com/photo-1606813907291-21b4cc1d1c6f?w=500" alt="Toy">
      <div class="info">
        <h3>Soft Toy</h3>
        <p>Price: ₹799</p>
        <button onclick="addToCart('Soft Toy', 799)">Add to Cart</button>
      </div>
    </div>
  </div>

  <div class="cart">
    <h2>🛒 Your Cart</h2>
    <ul id="cart-items"></ul>
    <div class="total" id="total">Total: ₹0</div>
  </div>

  <script>
    let cart = [];

    function addToCart(productName, price) {
      cart.push({ name: productName, price: price });
      displayCart();
    }

    function removeFromCart(index) {
      cart.splice(index, 1);
      displayCart();
    }

    function displayCart() {
      const cartList = document.getElementById("cart-items");
      cartList.innerHTML = "";

      let total = 0;
      cart.forEach((item, index) => {
        total += item.price;
        cartList.innerHTML += `
          <li>
            ${item.name} - ₹${item.price}
            <button onclick="removeFromCart(${index})">Remove</button>
          </li>
        `;
      });

      document.getElementById("total").innerText = `Total: ₹${total}`;
    }
  </script>
</body>
</html>