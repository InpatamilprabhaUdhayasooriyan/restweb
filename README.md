# Ex.05 Complex Problem: Restaurant Website
## Date:19.12.2026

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
Publish the website in Localhost.

## PROGRAM:
```
home.html program

<html>
<head>
    <title>TEMPLE-HOME</title>
    <link rel="stylesheet" href="home.css">
</head>
<body>
    <header>
        <h1>TEMPLE CITY</h1>
        <div class="navigation">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </div>

    </header>
    <main>
        <div class="box">

            <h2>Welcome to our Temple City home</h2>

            <h3>"Taste the Tradition ,Enjoy the Happiness."</h3>

            <p>
                A Perfect Place for Perfect Moments.
            </p>
            <p>
               Delicious Food,Unforgettable Moments.
            </p>

        </div>

    </main>

    <footer>

        <p> &copy; 2026 | Inpatamilprabha(26019434)</p>

    </footer>

</body>

</html>

home.css

body {
    margin: 0;
    padding-top: 100px;
    padding-bottom: 100px;
    background-image:url('HOMEPAGE.jpeg');
    color: saddlebrown;
    font-family: Georgia, serif;
    text-align: center;
    background-repeat:no-repeat;
    background-size:cover;
}

header {
    background-color:pink;
    color: ivory;
    padding: 10px 25px;
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 80px;
    box-sizing: border-box;
    display: flex;
    align-items: center;
    justify-content: space-between;
}

header h1 {
    font-size: 32px;
    margin: 0;
}

.navigation {
    display: flex;
    gap: 30px;
}

.navigation a {
    color: FloralWhite;
    text-decoration: none;
    font-size: 14px;
    font-weight: bold;
    letter-spacing: 1.5px;
    padding: 8px 4px;
}

.navigation a:hover {
    color: goldenrod;
    border-bottom: 2px solid;
}

main {
    padding: 40px 20px;
}

.box {
    width: 600px;
    margin: auto;
    background-color: ivory;
    padding: 25px;
    border: 2px solid goldenrod;
    border-radius: 10px;
}

.box h2 {
    color:pink;
    font-size: 30px;
    margin: 10px;
}

.box h3 {
    color: goldenrod;
    font-size: 17px;
    font-weight: normal;
    margin: 10px;
}

.box img {
    width: 400px;
    height: 220px;
    object-fit: cover;
    border: 2px solid goldenrod;
    border-radius: 8px;
    margin: 15px;
}

.box p {
    font-size: 16px;
    line-height: 1.5;
    margin: 10px;
}

footer {
    background-color: pink;
    color: ivory;
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    height: 80px;
    box-sizing: border-box;
    display: flex;
    align-items: center;
    justify-content: center;
}

footer p {
    font-size: 15px;
}

menu.html

<html>
<head>
    <title>Temple City - Menu</title>
    <link rel="stylesheet" href="menu.css">
</head>
<body>
    <header>
        <h1>Temple City</h1>
        <div class="navigation">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </div>
    </header>
    <main>
        <h1>Our Menu</h1>
        <p class="tagline">Delicious Moments, Served Fresh</p>
        <div class="menu-container">

            <div class="food">
                <img src="meals.jpeg" alt="Meals">
                <h3>Meals</h3>
                <p>Rs.350</p>
            </div>

            <div class="food">
                <img src="ghee rice.jpeg" alt="Ghee Rice">
                <h3>Ghee Rice</h3>
                <p>Rs.250</p>
            </div>

            <div class="food">
                <img src="sambar.jpeg" alt="Sambar Sadam">
                <h3>Sambar Sadam</h3>
                <p>Rs.150</p>
            </div>

            <div class="food">
                <img src="curd rice.jpeg" alt="Curd Rice">
                <h3>Curd Rice</h3>
                <p>Rs.159</p>
            </div>

            <div class="food">
                <img src="chappati.jpeg" alt="Chappati">
                <h3>Chappati</h3>
                <p>Rs.200</p>
            </div>

            <div class="food">
                <img src="veg pulao.jpeg" alt="veg Pulao">
                <h3>Veg Pulao</h3>
                <p>Rs.199</p>
            </div>
        </div>
    </main>
    <footer>
        <p> &copy; 2026  | Inpatamilprabha  (26019434)</p>
    </footer>
</body>
</html>

menu.css

body {
    margin: 0;
    padding-top: 100px;
    padding-bottom: 100px;
    background-color: ivory;
    color: saddlebrown;
    font-family: Georgia, serif;
    text-align: center;
}


header {
    background-color:pink;
    color: ivory;
    padding: 10px 25px;
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 80px;
    box-sizing: border-box;
    display: flex;
    align-items: center;
    justify-content: space-between;
}

header h1 {
    font-size: 32px;
    margin: 0;
}

.navigation {
    display: flex;
    gap: 25px;
}

.navigation a {
    color: ivory;
    text-decoration: none;
    font-size: 14px;
    font-weight: bold;
    padding: 8px;
}

.navigation a:hover {
    color: gold;
}

main {
    padding: 30px 20px;
}

main h1 {
    color:pink;
    font-size: 38px;
    margin-bottom: 5px;
}

.tagline {
    color: goldenrod;
    font-style: italic;
    margin-bottom: 30px;
}

.menu-container {
    width: 900px;
    max-width: 95%;
    margin: auto;
    display: flex;
    justify-content: center;
    gap: 20px;
    flex-wrap: wrap;
}

.food {
    background-color: white;
    border: 2px solid goldenrod;
    border-radius: 10px;
    padding: 12px;
    width: 250px;
}

.food img {
    width: 100%;
    height: 140px;
    object-fit: cover;
    border-radius: 8px;
    border: 2px;
}

.food h3 {
    color: pink;
    margin: 12px 0 5px;
    font-size: 18px;
}

.food p {
    color: goldenrod;
    font-size: 17px;
    font-weight: bold;
    margin: 5px;
}


footer {
    background-color:pink;
    color: white;
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    height: 80px;
    box-sizing: border-box;
    display: flex;
    align-items: center;
    justify-content: center;
}

footer p {
    font-size: 15px;
}

admin.html

<html>

<head>
    <title>Temple City- Our Team</title>
    <link rel="stylesheet" href="admin.css">
</head>

<body>

    <header>

        <h1>Temple City</h1>

        <div class="navigation">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </div>

    </header>

    <main>

        <h2>Meet Our Team</h2>

        <p class="tagline">the pepole under Temple City</p>

        <div class="members">

            <div class="member">
                <img src="meee.jpeg" alt="Founder">
                <h3>Inpatamilprabha</h3>
                <p>Founder</p>
            </div>

            <div class="member">
                <img src="daddy.jpeg" alt="Co-Founder">
                <h3>Udayasooriyan</h3>
                <p>Co-Founder</p>
            </div>

            <div class="member">
                <img src="jaya.jpeg" alt="CEO">
                <h3>Jayabala</h3>
                <p>CEO</p>
            </div>

        </div>

        <div class="members">

            <div class="member">
                <img src="sunita.jpeg" alt="Manager">
                <h3>Sunita</h3>
                <p>Manager</p>
            </div>

            <div class="member">
                <img src="lakshana.jpeg" alt="Marketing Manager">
                <h3>Lakshana</h3>
                <p>Marketing Manage</p>
            </div>

            <div class="member">
                <img src="mommyyyy.jpeg" alt="Head Chef">
                <h3>Jothi</h3>
                <p>Head Chef</p>
            </div>

            <div class="member">
                <img src="madhu.jpeg" alt="Assistant Chef">
                <h3>Madhubala</h3>
                <p>Assistant Chef</p>
            </div>

        </div>

    </main>

    <footer>

        <p> &copy; 2026  |Inpatamilprabha  (26019434)</p>

    </footer>

</body>

</html>

admin.css

body {
    margin: 0;
    padding-top: 100px;
    padding-bottom: 100px;
    background-color: ivory;
    color: saddlebrown;
    font-family: Georgia, serif;
    text-align: center;
}


header {
    background-color: pink;
    color: ivory;
    padding: 10px 25px;
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 80px;
    box-sizing: border-box;
    display: flex;
    align-items: center;
    justify-content: space-between;
}

header h1 {
    font-size: 32px;
    margin: 0;
}

.navigation a {
    color: ivory;
    text-decoration: none;
    margin: 12px;
    font-size: 15px;
}


main h2 {
    font-size: 30px;
    margin-bottom: 5px;
}

.tagline {
    color: darkgoldenrod;
    font-style: italic;
    margin: 25px;
}


.members {
    display: flex;
    justify-content: center;
    gap: 20px;
    margin: 15px auto;
}

.member {
    width: 180px;
    padding: 12px;
    border: 2px solid goldenrod;
    border-radius: 18px;
    background-color: ivory;
}

.member img {
    width: 120;
    height: 120px;
    border-radius: 12px;
    margin: 15px;
}

.member h3 {
    font-size: 17px;
    margin: 10px 0 5px;
}

.member p {
    font-size: 14px;
    margin: 5px;
    color: darkgoldenrod;
}


footer {
    background-color: pink;
    color: ivory;
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    height: 80px;
    box-sizing: border-box;
    display: flex;
    align-items: center;
    justify-content: center;
}

footer p {
    font-size: 15px;
}

contact.html

<html>

<head>
    <title>Temple City- Contact</title>
    <link rel="stylesheet" href="contact.css">
</head>

<body>

    <header>

        <h1>Temple City</h1>

        <div class="navigation">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </div>

    </header>

    <div class="contact">

        <h2>Contact Us</h2>

        <p>"We warmly welcome you to our hotel—relax, unwind, and enjoy yourself to the fullest!"</p>

        <h2>Visit our Temple</h2>

        <p>Address: Madurai, Tamil Nadu</p>

        <p>Phone: +91 91950070102</p>

        <p>Email: templecity@gmail.com</p>

        <p>Opening Hours: 8.00 AM TO 11.00 PM</p>

    </div>


    <footer>

        <p> &copy; 2026  |   INPATAMILPRABHA  (26019434)</p>

    </footer>

</body>

</html>

contact.css

body {
    margin: 0;
    padding-top: 100px;
    padding-bottom: 100px;
    background-color: ivory;
    color: saddlebrown;
    font-family: Georgia, serif;
    text-align: center;
    background-image:url('reception.jpeg');
    background-repeat:no-repeat;
    background-size: cover;
}



header {
    background-color: pink;
    color: ivory;
    padding: 10px 25px;
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 80px;
    box-sizing: border-box;
    display: flex;
    align-items: center;
    justify-content: space-between;
}

header h1 {
    font-size: 32px;
    margin: 0;
}

.navigation a {
    color: ivory;
    text-decoration: none;
    margin: 12px;
    font-size: 15px;
}


.contact {
    width: 55%;
    margin: 20%;
    padding: 8px;
    border: 3px solid goldenrod;
    border-radius: 20px;
    box-sizing: border-box;
    margin-left: 23%;
}

.contact h2 {
    font-size: 26px;
    margin: 15px;
}

.contact p {
    font-size: 16px;
    line-height: 1.5;
    margin: 10px;
}

.contact img {
    width: 55%;
    height: 200px;
    border-radius: 15px;
    margin: 15px;
}


footer {
    background-color:pink;
    color: ivory;
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    height: 80px;
    box-sizing: border-box;
    display: flex;
    align-items: center;
    justify-content: center;
}

footer p {
    font-size: 15px;
}
```



## OUTPUT:
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)




## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
