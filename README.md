# Go-victoria-falls-tours-
Offering best services for your accommodation activities and entertainment 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Go.VictoriaFalls</title>

  <style>
    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
      font-family: Arial, sans-serif;
    }

    body{
      background:#f5f5f5;
      color:#222;
      line-height:1.6;
    }

    header{
      height:100vh;
      background:
      linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)),
      url('18043.jpg') center/cover no-repeat;
      display:flex;
      justify-content:center;
      align-items:center;
      text-align:center;
      color:white;
    }

    .hero h1{
      font-size:4rem;
      margin-bottom:15px;
    }

    .hero p{
      font-size:1.3rem;
      margin-bottom:20px;
    }

    .btn{
      display:inline-block;
      padding:12px 25px;
      background:#ff9800;
      color:white;
      text-decoration:none;
      border-radius:5px;
      transition:0.3s;
    }

    .btn:hover{
      background:#e68900;
    }

    nav{
      position:fixed;
      top:0;
      width:100%;
      background:rgba(0,0,0,0.7);
      padding:15px;
      z-index:1000;
    }

    nav ul{
      display:flex;
      justify-content:center;
      list-style:none;
    }

    nav ul li{
      margin:0 20px;
    }

    nav ul li a{
      color:white;
      text-decoration:none;
      font-weight:bold;
    }

    section{
      padding:80px 10%;
    }

    h2{
      text-align:center;
      margin-bottom:40px;
      font-size:2.5rem;
      color:#222;
    }

    .services{
      display:grid;
      grid-template-columns:repeat(auto-fit, minmax(250px,1fr));
      gap:20px;
    }

    .card{
      background:white;
      border-radius:10px;
      overflow:hidden;
      box-shadow:0 4px 10px rgba(0,0,0,0.1);
    }

    .card img{
      width:100%;
      height:250px;
      object-fit:cover;
    }

    .card-content{
      padding:20px;
    }

    .booking{
      background:#222;
      color:white;
      text-align:center;
    }

    .booking form{
      max-width:500px;
      margin:auto;
    }

    .booking input,
    .booking textarea{
      width:100%;
      padding:15px;
      margin:10px 0;
      border:none;
      border-radius:5px;
    }

    footer{
      background:#111;
      color:white;
      text-align:center;
      padding:20px;
    }

    @media(max-width:768px){
      .hero h1{
        font-size:2.5rem;
      }

      nav ul{
        flex-wrap:wrap;
      }
    }
  </style>
</head>

<body>

  <nav>
    <ul>
      <li><a href="#home">Home</a></li>
      <li><a href="#services">Services</a></li>
      <li><a href="#bookings">Bookings</a></li>
      <li><a href="#about">About</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </nav>

  <header id="home">
    <div class="hero">
      <h1>Go.VictoriaFalls</h1>
      <p>
        Experience the best tourism services, accommodation,
        activities and entertainment in Victoria Falls.
      </p>

      <a href="#bookings" class="btn">Book Now</a>
    </div>
  </header>

  <section id="services">
    <h2>Our Services</h2>

    <div class="services">

      <div class="card">
        <img src="18037.jpg" alt="">
        <div class="card-content">
          <h3>Luxury Dining</h3>
          <p>
            Enjoy world-class dining experiences with scenic views,
            fine wine and unforgettable meals.
          </p>
        </div>
      </div>

      <div class="card">
        <img src="18043.jpg" alt="">
        <div class="card-content">
          <h3>Accommodation</h3>
          <p>
            Comfortable and luxurious accommodation surrounded by
            nature and breathtaking landscapes.
          </p>
        </div>
      </div>

      <div class="card">
        <img src="18038.jpg" alt="">
        <div class="card-content">
          <h3>Activities & Tours</h3>
          <p>
            Adventure activities, river experiences, tours and
            entertainment tailored for every traveler.
          </p>
        </div>
      </div>

    </div>
  </section>

  <section id="bookings" class="booking">
    <h2>Book Your Experience</h2>

    <form>
      <input type="text" placeholder="Full Name" required>
      <input type="email" placeholder="Email Address" required>
      <input type="date" required>
      <textarea rows="5" placeholder="Tell us what you would like to book"></textarea>

      <button class="btn">Submit Booking</button>
    </form>
  </section>

  <section id="about">
    <h2>About Us</h2>

    <p style="text-align:center; max-width:900px; margin:auto;">
      At Go.VictoriaFalls, we specialize in delivering unforgettable tourism
      experiences. From accommodation and dining to exciting activities and
      entertainment, we provide everything you need for a memorable stay in
      Victoria Falls.
    </p>
  </section>

  <section id="contact">
    <h2>Contact Us</h2>

    <p style="text-align:center;">
      Email: info@govictoriafalls.com
      <br><br>
      Phone: +263 77 000 0000
      <br><br>
      Victoria Falls, Zimbabwe
    </p>
  </section>

  <footer>
    <p>© 2026 Go.VictoriaFalls | All Rights Reserved</p>
  </footer>

</body>
</html>
