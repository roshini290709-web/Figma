# Ex09 Event Registration Web Application
# Date:14/12/2026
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
```<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta charset="utf-8" />
    <link rel="stylesheet" href="globals.css" />
    <link rel="stylesheet" href="styleguide.css" />
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <div class="ecommerce">
      <div class="row">
        <div class="title">
          <div class="text-wrapper">Title</div>
          <div class="chevron">
            <div class="icon-chevron"><img class="chevron-right-slim" src="img/chevron-right-slim.svg" /></div>
          </div>
        </div>
      </div>
      <div class="pills">
        <div class="pill">
          <div class="icon-label">
            <img class="img" src="img/favorite.svg" />
            <div class="label">Favorites</div>
          </div>
        </div>
        <div class="pill">
          <div class="icon-label">
            <div class="img"><img class="watch-history" src="img/watch-history.svg" /></div>
            <div class="div">History</div>
          </div>
        </div>
        <div class="pill">
          <div class="icon-label">
            <img class="img" src="img/following.svg" />
            <div class="div">Following</div>
          </div>
        </div>
        <div class="pill">
          <div class="icon-label">
            <img class="img" src="img/order.svg" />
            <div class="div">Orders</div>
          </div>
        </div>
      </div>
      <div class="tab-bar">
        <div class="tabs">
          <div class="tab-bar-item">
            <div class="img-2"><img class="home-fill" src="img/home-fill.svg" /></div>
          </div>
          <div class="icon-tab-discover-wrapper"><img class="img-2" src="img/discover.svg" /></div>
          <div class="iconmonstr-shopping-wrapper">
            <div class="img-2"><img class="vector" src="img/vector.svg" /></div>
          </div>
          <div class="icon-bell-wrapper"><img class="img-2" src="img/bell.svg" /></div>
          <div class="icon-person-wrapper"><img class="img-2" src="img/person.svg" /></div>
        </div>
        <div class="home-indicator"><div class="home-indicator-2"></div></div>
      </div>
      <img class="screenshot" src="img/screenshot-2025-10-06-183548-2.png" />
      <img class="screenshot-2" src="img/screenshot-2025-10-06-183441-1.png" />
      <div class="text-wrapper-2">REGISTER:</div>
      <img class="screenshot-3" src="img/screenshot-2025-10-06-195409-1.png" />
      <div class="text-wrapper-3">LOGIN:</div>
      <img class="rectangle" src="img/rectangle-111141356.svg" />
      <img class="rectangle-2" src="img/rectangle-111141357.svg" />
      <div class="rectangle-3"></div>
    </div>
  </body>
</html>

2nd page
<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta charset="utf-8" />
    <link rel="stylesheet" href="globals.css" />
    <link rel="stylesheet" href="styleguide.css" />
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <div class="booking">
      <div class="tab-bar">
        <div class="tabs">
          <div class="tab-bar-item"><img class="img" src="img/home.svg" /></div>
          <div class="icon-calendar-wrapper">
            <div class="img"><img class="calendar" src="img/calendar.svg" /></div>
          </div>
          <img class="tab-bar-item-2" src="img/tab-bar-item.svg" />
          <div class="icon-heart-wrapper"><img class="img" src="img/heart.svg" /></div>
          <div class="icon-person-wrapper"><img class="img" src="img/person.svg" /></div>
        </div>
        <div class="home-indicator"><div class="div"></div></div>
      </div>
      <img class="screenshot" src="img/screenshot-2025-10-07-080615-1.png" />
      <div class="text"></div>
      <div class="SPORTS-DAY-EVENT">SPORTS&nbsp;&nbsp;DAY&nbsp;&nbsp;EVENT</div>
      <p class="volley-ball-foot">
        Volley Ball<br /><br />Foot Ball<br /><br />Cricket<br /><br />Badminton<br /><br />200 mts<br /><br />400 mts
      </p>
      <div class="text-wrapper"></div>
    </div>
  </body>
</html>

3rd page
<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta charset="utf-8" />
    <link rel="stylesheet" href="globals.css" />
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <div class="dashboard">
      <div class="list">
        <div class="rectangle"></div>
        <div class="text-wrapper">Title</div>
        <div class="lists">
          <div class="cell">
            <div class="avatar"><img class="img" src="img/rectangle-1-3.png" /></div>
            <div class="text">
              <div class="div">Elynn Lee</div>
              <div class="text-wrapper-2">email@fakedomain.net</div>
            </div>
          </div>
          <div class="cell">
            <div class="avatar"><img class="img" src="img/rectangle-1-4.png" /></div>
            <div class="text">
              <div class="div">Oscar Dum</div>
              <div class="text-wrapper-2">email@fakedomain.net</div>
            </div>
          </div>
          <div class="cell">
            <div class="avatar"><img class="img" src="img/rectangle-1.png" /></div>
            <div class="text">
              <div class="div">Carlo Emilion</div>
              <div class="text-wrapper-2">email@fakedomain.net</div>
            </div>
          </div>
          <div class="cell">
            <div class="avatar"><img class="rectangle-2" src="img/image.png" /></div>
            <div class="text">
              <div class="div">Daniel Jay Park</div>
              <div class="text-wrapper-2">djpark@gmail.com</div>
            </div>
          </div>
          <div class="cell">
            <div class="avatar"><img class="rectangle-3" src="img/rectangle-1-2.png" /></div>
            <div class="text">
              <div class="div">Mark Rojas</div>
              <div class="text-wrapper-2">rojasmar@skiff.com</div>
            </div>
          </div>
        </div>
      </div>
      <img class="tab-bar" src="img/tab-bar.svg" />
      <div class="text-wrapper-3">R</div>
      <div class="text-wrapper-4">BDH</div>
      <div class="text-wrapper-5">fs</div>
      <img class="screenshot" src="img/screenshot-2025-10-07-080600-1.png" />
      <div class="text-wrapper-6">REGISTER FORM</div>
      <p class="full-name-gender-age">
        Full name:<br /><br />Gender:<br /><br />Age:<br /><br />Register number:<br /><br />Email id:<br /><br />Mobile.No:<br /><br />Events
        to Register:
      </p>
      <div class="rectangle-4"></div>
      <div class="rectangle-5"></div>
      <div class="rectangle-6"></div>
      <div class="rectangle-7"></div>
      <div class="rectangle-8"></div>
      <div class="rectangle-9"></div>
      <div class="rectangle-10"></div>
    </div>
  </body>
</html>

4th page
<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta charset="utf-8" />
    <link rel="stylesheet" href="globals.css" />
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <div class="social-feed">
      <img class="tab-bar" src="img/tab-bar.svg" />
      <img class="screenshot" src="img/screenshot-2025-10-06-183548-3.png" />
      <img class="img" src="img/screenshot-2025-10-07-111902-1.png" />
      <p class="SPORTS-DO-NOT-BUILD">“SPORTS DO NOT BUILD CHARACTER.<br />THEY REVEAL IT. “</p>
      <div class="text-wrapper">THANK YOU !!</div>
    </div>
  </body>
</html>
```
# OUTPUT:
<img width="1055" height="525" alt="Screenshot 2026-12-14 101821" src="https://github.com/user-attachments/assets/775e69a1-3b1e-43da-8663-9118aaf9ce71" />

# RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
