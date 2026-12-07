# Ex09 Event Registration Web Application
# Date:
# AIM:
To design, develop and deploy a web application for event registration.

# DESIGN STEPS:
## Step 1:
Create a new frame.

## Step 2:
Select any one preset size of your choice.

## Step 3:
Select the shapes you need.

## Step 4:
Import images as needed.

## Step 5:
Create pages based on your need and link them.

## Step 6:
Validate the HTML and CSS code.

## Step 6:
Publish the website in the given URL.

# DESIGN TOOL:
Figma

# CODE:
```
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>TechSpark 2026</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: rgb(237, 239, 250);
    color: rgb(29, 31, 65);
    padding: 25px;
}

.main-title {
    text-align: center;
    margin-bottom: 30px;
}

.main-title h1 {
    font-size: 32px;
    color: rgb(66, 52, 150);
}

.main-title p {
    margin-top: 8px;
    color: rgb(92, 96, 130);
}

.container {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 20px;
    max-width: 1250px;
    margin: auto;
}

.mobile {
    width: 100%;
    height: 650px;
    min-height: 650px;
    max-height: 650px;
    background: white;
    border: 5px solid rgb(40, 39, 70);
    border-radius: 25px;
    overflow: hidden;
    position: relative;
    box-shadow: 0 5px 18px rgb(190, 190, 215);
}

.top {
    text-align: center;
    padding: 20px 8px;
    background: rgb(66, 52, 150);
    color: white;
}

.top h2 {
    font-size: 20px;
}

.top p {
    font-size: 9px;
    margin-top: 7px;
    color: white;
}

.decoration {
    text-align: center;
    font-size: 36px;
    margin: 18px 0;
}

.content {
    padding: 13px;
    text-align: center;
}

.content h2 {
    color: rgb(66, 52, 150);
    font-size: 21px;
    margin-bottom: 10px;
}

.content h3 {
    font-size: 14px;
    margin: 12px 0;
}

.content p {
    font-size: 11px;
    line-height: 1.5;
    margin-bottom: 10px;
    color: rgb(90, 91, 115);
}

label {
    display: block;
    text-align: left;
    font-size: 10px;
    font-weight: bold;
    margin-top: 8px;
}

input, select {
    width: 100%;
    padding: 8px;
    margin-top: 4px;
    border: 1px solid rgb(202, 199, 230);
    background: rgb(247, 247, 255);
    border-radius: 6px;
    font-size: 10px;
}

button {
    width: 100%;
    padding: 10px;
    margin-top: 10px;
    background: rgb(66, 52, 150);
    color: white;
    border: none;
    border-radius: 7px;
    font-size: 11px;
    cursor: pointer;
}

button:hover {
    background: rgb(95, 75, 190);
}

.light-btn {
    background: white;
    color: rgb(66, 52, 150);
    border: 1px solid rgb(66, 52, 150);
}

.details {
    background: rgb(239, 237, 255);
    padding: 10px;
    text-align: left;
    margin: 12px 0;
    border-radius: 8px;
}

.details p {
    margin: 5px 0;
}

.category {
    background: rgb(239, 237, 255);
    text-align: left;
    padding: 9px;
    margin: 6px 0;
    border-radius: 6px;
    font-size: 11px;
}

.footer {
    position: absolute;
    bottom: 10px;
    left: 0;
    width: 100%;
    text-align: center;
    color: rgb(100, 95, 140);
    font-size: 10px;
}

.success {
    background: rgb(218, 247, 237);
    padding: 20px 8px;
    margin: 20px 0;
    border-radius: 10px;
}

.success h2 {
    color: rgb(31, 125, 91);
}

@media(max-width: 1100px) {
    .container {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media(max-width: 650px) {
    body {
        padding: 12px;
    }

    .container {
        grid-template-columns: 1fr;
    }

    .main-title h1 {
        font-size: 25px;
    }

    .mobile {
        max-width: 320px;
        margin: auto;
    }
}
</style>
</head>

<body>

<div class="main-title">
    <h1>TECHSPARK 2026</h1>
    <p>Explore Technology, Create the Future!</p>
</div>

<div class="container">

<!-- PAGE 1 LOGIN -->

<section class="mobile" id="login">

    <div class="top">
        <h2>TECHSPARK 2026</h2>
        <p>INNOVATION STARTS HERE</p>
    </div>

    <div class="decoration">💻 ⚡ 🚀</div>

    <div class="content">
        <h2>LOGIN</h2>
        <p>Welcome to TechSpark 2026. Login to explore the event.</p>

        <form id="loginForm">
            <label>EMAIL ID</label>
            <input type="email" placeholder="Enter your email" required>

            <label>PASSWORD</label>
            <input type="password" placeholder="Enter password" required>

            <button type="submit">LOGIN</button>
        </form>

        <p style="margin-top:18px">New to TechSpark?</p>

        <button class="light-btn"
            onclick="goTo('registration')">
            REGISTER NOW
        </button>
    </div>

    <div class="footer">TECHSPARK 2026</div>

</section>


<!-- PAGE 2 WELCOME -->

<section class="mobile" id="welcome">

    <div class="top">
        <h2>TECHSPARK 2026</h2>
        <p>INNOVATION STARTS HERE</p>
    </div>

    <div class="content">

        <p>WELCOME TO THE FUTURE</p>

        <h2>TECHNOLOGY FEST</h2>

        <div class="decoration">🤖 💡 💻</div>

        <h3>BE PART OF THE INNOVATION</h3>

        <div class="details">
            <p><b>DATE:</b> 20 December 2026</p>
            <p><b>TIME:</b> 9:00 AM - 4:00 PM</p>
            <p><b>VENUE:</b> Saveetha Engineering College</p>
        </div>

        <h3>EVENT CATEGORIES</h3>

        <div class="category">01. Coding Challenge</div>
        <div class="category">02. Robotics</div>
        <div class="category">03. Web Designing</div>
        <div class="category">04. Paper Presentation</div>

        <p>Learn, Connect and Innovate!</p>

        <button onclick="goTo('registration')">
            REGISTER NOW
        </button>

    </div>

    <div class="footer">TECHSPARK 2026</div>

</section>


<!-- PAGE 3 REGISTRATION -->

<section class="mobile" id="registration">

    <div class="top">
        <h2>TECHSPARK 2026</h2>
        <p>INNOVATION STARTS HERE</p>
    </div>

    <div class="content">

        <h2>REGISTRATION</h2>

        <p>Enter your details to participate in the event.</p>

        <form method="POST">
            {% csrf_token %}

            <label>FULL NAME</label>
            <input type="text" name="name"
                placeholder="Enter your name" required>

            <label>REGISTER NUMBER</label>
            <input type="text" name="register_number"
                placeholder="Enter register number" required>

            <label>DEPARTMENT</label>
            <select name="department" required>
                <option value="">Select Department</option>
                <option>CSE</option>
                <option>IT</option>
                <option>ECE</option>
                <option>EEE</option>
                <option>Mechanical</option>
                <option>Other</option>
            </select>

            <label>EMAIL</label>
            <input type="email" name="email"
                placeholder="Enter email" required>

            <label>PHONE NUMBER</label>
            <input type="tel" name="phone"
                placeholder="Enter 10 digit number"
                pattern="[0-9]{10}" required>

            <label>EVENT CATEGORY</label>
            <select name="category" required>
                <option value="">Select Category</option>
                <option>Coding Challenge</option>
                <option>Robotics</option>
                <option>Web Designing</option>
                <option>Paper Presentation</option>
            </select>

            <label>WOULD YOU LIKE TO ATTEND?</label>
            <select name="attending" required>
                <option value="">Select Answer</option>
                <option>Yes</option>
                <option>No</option>
            </select>

            <button type="submit">SUBMIT</button>

        </form>

    </div>

    <div class="footer">TECHSPARK 2026</div>

</section>


<!-- PAGE 4 THANK YOU -->

<section class="mobile" id="thank">

    <div class="top">
        <h2>TECHSPARK 2026</h2>
        <p>INNOVATION STARTS HERE</p>
    </div>

    <div class="decoration">🎉 💻 ✨</div>

    <div class="content">

        <h2>THANK YOU!</h2>

        <div class="success">
            <h2>REGISTRATION</h2>
            <h3>SUCCESSFUL!</h3>
        </div>

        <h3>YOUR RESPONSE HAS BEEN RECORDED</h3>

        <p>
            Thank you for registering for TechSpark 2026.
            We are excited to have you as a part of our
            technology event.
        </p>

        <div class="decoration">🚀 💡 🤖</div>

        <button onclick="goTo('welcome')">
            BACK TO HOME
        </button>

    </div>

    <div class="footer">SEE YOU AT TECHSPARK 2026!</div>

</section>

</div>

<script>

function goTo(id) {
    document.getElementById(id).scrollIntoView({
        behavior: "smooth",
        block: "center"
    });
}

document.getElementById("loginForm").addEventListener(
    "submit", function(e) {
        e.preventDefault();
        goTo("welcome");
    }
);

const currentPage = "{{ page|default:'login' }}";

if (currentPage === "thank") {
    goTo("thank");
}

</script>

</body>
</html>

```
# OUTPUT:

![alt text](WEB.EXP-9.png)

# RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
