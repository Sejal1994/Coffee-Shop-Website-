<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Coffee Shop</title>

  <style>
    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
      font-family: Arial, sans-serif;
    }

    body{
      background:#f5f5f5;
      color:#333;
    }

    header{
      background:#6f4e37;
      color:white;
      padding:15px 40px;
      display:flex;
      justify-content:space-between;
      align-items:center;
    }

    nav a{
      color:white;
      text-decoration:none;
      margin:0 10px;
      font-size:18px;
    }

    .hero{
      height:80vh;
      background:url('https://images.unsplash.com/photo-1509042239860-f550ce710b93')
      center/cover no-repeat;
      display:flex;
      justify-content:center;
      align-items:center;
      color:white;
      text-align:center;
    }

    .hero h1{
      font-size:50px;
      background:rgba(0,0,0,0.5);
      padding:20px;
      border-radius:10px;
    }

    .menu{
      padding:50px 20px;
      text-align:center;
    }

    .menu h2{
      margin-bottom:20px;
      color:#6f4e37;
    }

    .menu-items{
      display:flex;
      justify-content:center;
      gap:20px;
      flex-wrap:wrap;
    }

    .item{
      background:white;
      padding:20px;
      width:250px;
      border-radius:10px;
      box-shadow:0 2px 5px rgba(0,0,0,0.2);
    }

    .item h3{
      margin-bottom:10px;
    }

    .btn{
      margin-top:10px;
      padding:10px 15px;
      border:none;
      background:#6f4e37;
      color:white;
      cursor:pointer;
      border-radius:5px;
    }

    footer{
      background:#333;
      color:white;
      text-align:center;
      padding:15px;
      margin-top:30px;
    }

    @media(max-width:768px){
      header{
        flex-direction:column;
      }

      nav{
        margin-top:10px;
      }
    }
  </style>
</head>

<body>

  <header>
    <h2>Coffee Cafe</h2>
    <nav>
      <a href="#">Home</a>
      <a href="#menu">Menu</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <section class="hero">
    <h1>Fresh Coffee Everyday ☕</h1>
  </section>

  <section class="menu" id="menu">
    <h2>Our Menu</h2>

    <div class="menu-items">

      <div class="item">
        <h3>Espresso</h3>
        <p>$5</p>
        <button class="btn" onclick="orderCoffee('Espresso')">Order</button>
      </div>

      <div class="item">
        <h3>Cappuccino</h3>
        <p>$7</p>
        <button class="btn" onclick="orderCoffee('Cappuccino')">Order</button>
      </div>

      <div class="item">
        <h3>Latte</h3>
        <p>$6</p>
        <button class="btn" onclick="orderCoffee('Latte')">Order</button>
      </div>

    </div>
  </section>

  <footer id="contact">
    <p>📍 Coffee Cafe | ☎ +91 9876543210</p>
  </footer>

  <script>
    function orderCoffee(coffeeName){
      alert("You ordered: " + coffeeName);
    }
  </script>

</body>
</html>
