<html>
<head>
    <title>Restaurant Website</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            background-color: #f5f5f5;
        }

        header {
            background-color: black;
            color: white;
            text-align: center;
            padding: 20px;
        }

        nav {
            background-color: blue;
            text-align: center;
            padding: 15px;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 15px;
            font-weight: bold;
        }

        nav a:hover {
            color: yellow;
        }

        section {
            background-color: white;
            margin: 15px;
            padding: 20px;
            border: 1px solid #ccc;
            border-radius: 8px;
            box-shadow: 0 2px 5px gray;
        }

        h2 {
            color: black;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            text-align: center;
        }

        th {
            background-color: blue;
            color: white;
        }

        th, td {
            border: 1px solid #ddd;
            padding: 12px;
        }

        button {
            background-color: blue;
            color: white;
            padding: 10px 20px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }

        button:hover {
            background-color: darkblue;
        }

        footer {
            background-color: black;
            color: white;
            text-align: center;
            padding: 15px;
        }
    </style>
</head>

<body>

    <header>
        <h1>Food Paradise Restaurant</h1>
        <p>Welcome to Our Restaurant</p>
    </header>

    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#menu">Menu</a>
        <a href="#offers">Offers</a>
        <a href="#contact">Contact</a>
    </nav>

    <section id="home">
        <h2>Welcome to Food Paradise</h2>
        <p>
            Enjoy delicious and fresh food at our restaurant.
            We provide tasty food with excellent service.
        </p>
        <button>Order Now</button>
    </section>

    <section id="about">
        <h2>About Our Restaurant</h2>

        <p>
            Food Paradise is a popular restaurant.
            We serve fresh, healthy and delicious food
            to our customers.
        </p>

        <p><b>Location:</b> Vijayawada</p>
        <p><b>Opening Hours:</b> 10 AM to 10 PM</p>
    </section>

    <section id="menu">
        <h2>Our Food Menu</h2>

        <table>
            <tr>
                <th>Food Item</th>
                <th>Category</th>
                <th>Price</th>
            </tr>

            <tr>
                <td>Chicken Biryani</td>
                <td>Non-Veg</td>
                <td>₹250</td>
            </tr>

            <tr>
                <td>Veg Biryani</td>
                <td>Veg</td>
                <td>₹180</td>
            </tr>

            <tr>
                <td>Pizza</td>
                <td>Fast Food</td>
                <td>₹200</td>
            </tr>

            <tr>
                <td>Burger</td>
                <td>Fast Food</td>
                <td>₹120</td>
            </tr>

            <tr>
                <td>Ice Cream</td>
                <td>Dessert</td>
                <td>₹80</td>
            </tr>
        </table>
    </section>

    <section id="offers">
        <h2>Special Offers</h2>

        <ul>
            <li>10% discount on first order.</li>
            <li>Buy 1 Pizza and Get 1 Free.</li>
            <li>Free delivery on orders above ₹500.</li>
        </ul>
    </section>

    <section id="contact">
        <h2>Contact Us</h2>

        <p><b>Phone:</b> 8500913307</p>
        <p><b>Email:</b>Manasvigujjula06@gmail.com</p>
        <p><b>Address:</b> Vijayawada, Andhra Pradesh</p>
    </section>

    <footer>
        <p>&copy; 2026 food Paradise Restaurant</p>
        <p>Thank You! Visit Again.</p>
    </footer>

</body>
</html>
