.# Ex.07 Restaurant Website
## Date: 9.12.26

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

'''
home.html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Golden Spoon | Home</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <a class="logo" href="home.html">The Golden Spoon</a>
        <nav>
            <a href="home.html" class="active">Home</a>
            <a href="menu.html">Menu</a>
            <a href="administration.html">Administration</a>
            <a href="contact.html">Contact</a>
        </nav>
    </header>

    <main>
        <section class="hero">
            <div class="hero-content">
                <p class="eyebrow">GOOD FOOD. GOOD MOOD.</p>
                <h1>Welcome to<br>The Golden Spoon</h1>
                <p>Experience delicious food, wonderful flavours and unforgettable dining moments.</p>
                <a href="menu.html" class="btn">Explore Our Menu</a>
            </div>
        </section>

        <section class="about section">
            <p class="eyebrow">A PLACE TO GATHER</p>
            <h2>Made with care, served with love.</h2>
            <p>The Golden Spoon is a place where great food meets great hospitality. We serve freshly prepared dishes using quality ingredients, bringing comforting favourites and exciting flavours to your table.</p>
            <a href="contact.html" class="text-link">Come visit us →</a>
        </section>
    </main>

    <footer><p>© 2026 The Golden Spoon <span>|</span> Designed by Rithvik</p></footer>
</body>
</html>

contact.html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Golden Spoon | Contact</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <a class="logo" href="home.html">The Golden Spoon</a>
        <nav>
            <a href="home.html">Home</a>
            <a href="menu.html">Menu</a>
            <a href="administration.html">Administration</a>
            <a href="contact.html" class="active">Contact</a>
        </nav>
    </header>

    <main>
        <section class="page-heading">
            <p class="eyebrow">WE'RE HERE FOR YOU</p>
            <h1>Contact Us</h1>
            <p>Questions, feedback or just want to say hello? Get in touch.</p>
        </section>

        <section class="contact-container">
            <div class="contact-info">
                <p class="eyebrow">VISIT OR CALL</p>
                <h2>Let's talk food.</h2>
                <div class="info-item">
                    <h3>Address</h3>
                    <p>123 Food Street, Chennai, Tamil Nadu, India</p>
                </div>
                <div class="info-item">
                    <h3>Phone</h3>
                    <p>+91 98765 43210</p>
                </div>
                <div class="info-item">
                    <h3>Email</h3>
                    <p>goldenspoon@gmail.com</p>
                </div>
                <div class="info-item">
                    <h3>Opening Hours</h3>
                    <p>Monday – Sunday<br>10:00 AM – 10:00 PM</p>
                </div>
            </div>

            <div class="contact-form">
                <p class="eyebrow">SEND A MESSAGE</p>
                <h2>We'd love to hear from you.</h2>
                <form action="#" method="get">
                    <label for="name">Name</label>
                    <input type="text" id="name" name="name" placeholder="Enter your name" required>

                    <label for="email">Email</label>
                    <input type="email" id="email" name="email" placeholder="Enter your email" required>

                    <label for="subject">Subject</label>
                    <input type="text" id="subject" name="subject" placeholder="What is this about?" required>

                    <label for="message">Message</label>
                    <textarea id="message" name="message" rows="5" placeholder="Write your message..." required></textarea>

                    <button type="submit" class="btn">Send Message</button>
                </form>
                <p class="form-note">Demo form: it does not send or store messages.</p>
            </div>
        </section>
    </main>
    <footer><p>© 2026 The Golden Spoon <span>|</span> Designed by Rithvik</p></footer>
</body>
</html>

administration.html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Golden Spoon | Administration</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <header>
        <a class="logo" href="home.html">The Golden Spoon</a>

        <nav>
            <a href="home.html">Home</a>
            <a href="menu.html">Menu</a>
            <a href="administration.html" class="active">Administration</a>
            <a href="contact.html">Contact</a>
        </nav>
    </header>

    <main>

        <section class="page-heading">
            <p class="eyebrow">THE PEOPLE BEHIND THE EXPERIENCE</p>
            <h1>Meet Our Chefs</h1>
            <p>Meet the talented chefs behind our delicious food.</p>
        </section>

        <section class="card-container">

            <!-- Chef 1 - Male -->
            <article class="card team-card">
                <img src="images/chef1.png" alt="Arjun Kumar">
                <div class="card-content">
                    <h3>Arjun Kumar</h3>
                    <h4>Head Chef</h4>
                    <p>Leads our kitchen and creates delicious signature dishes.</p>
                </div>
            </article>

            <!-- Chef 2 - Female -->
            <article class="card team-card">
                <img src="images/chef2.png" alt="Priya Sharma">
                <div class="card-content">
                    <h3>Priya Sharma</h3>
                    <h4>Executive Chef</h4>
                    <p>Specializes in preparing traditional and modern cuisines.</p>
                </div>
            </article>

            <!-- Chef 3 - Male -->
            <article class="card team-card">
                <img src="images/chef3.png" alt="Rahul Verma">
                <div class="card-content">
                    <h3>Rahul Verma</h3>
                    <h4>Assistant Chef</h4>
                    <p>Helps prepare fresh meals with great care and creativity.</p>
                </div>
            </article>

        </section>

    </main>

    <footer>
        <p>© 2026 The Golden Spoon <span>|</span> Designed by Rithvik</p>
    </footer>

</body>
</html>

menu.html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Menu | The Golden Spoon</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <header>
        <nav class="navbar">
            <h2 class="logo">The Golden Spoon</h2>
            <ul class="nav-links">
                <li><a href="home.html">Home</a></li>
                <li><a href="menu.html" class="active">Menu</a></li>
                <li><a href="administration.html">Administration</a></li>
                <li><a href="contact.html">Contact Us</a></li>
            </ul>
        </nav>
    </header>

    <section class="page-header">
        <h1>Our Delicious Menu</h1>
        <p>Freshly prepared food made with love!</p>
    </section>

    <section class="menu-section">
        <div class="menu-container">

            <div class="menu-card">
                <img src="images/dosa.png" alt="Dosa">
                <h3>Dosa</h3>
            </div>

            <div class="menu-card">
                <img src="images/cb.png" alt="Chicken Biryani">
                <h3>Chicken Biryani</h3>
            </div>

            <div class="menu-card">
                <img src="images/paneer.png" alt="Paneer">
                <h3>Paneer</h3>
            </div>

            <div class="menu-card">
                <img src="images/pizza.png" alt="Pizza">
                <h3>Pizza</h3>
            </div>

            <div class="menu-card">
                <img src="images/burger.png" alt="Burger">
                <h3>Burger</h3>
            </div>

        </div>
    </section>

    <footer>
        <p>© 2026 The Golden Spoon | Designed by Rithvik</p>
    </footer>

</body>
</html>

'''

## OUTPUT:
<img width="1822" height="1037" alt="output restweb" src="https://github.com/user-attachments/assets/10dec20f-d1c8-4e60-b073-076ff7048d9a" />


## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
