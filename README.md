# NOIR: Private Car Booking App Prototype

A clickable prototype of a private black-car booking app for one chauffeur's own business. I built it for a client so he could try the whole app on his phone and decide if he wanted to move forward before paying for real development.

**Try it:** open `index.html` in a browser, or visit the GitHub Pages link for this repo. Use the **Walkthrough** button to jump between screens.

## Two apps in one
- **Rider app:** enter a pickup and stop, get one fixed price, book and pay in the app, track the driver, get a receipt, tip and rate.
- **Owner / driver app:** go online, accept or decline ride requests, see today's and weekly earnings, manage clients and schedule, and set prices.

## Pricing
Every price comes from settings the owner controls: a base fare, a per-mile rate, a per-minute rate, a minimum fare and flat airport rates. Riders always see one fixed price, with no surge.

## Screens
| Rider | | | | |
|---|---|---|---|---|
| ![Welcome](screenshots/welcome.png) | ![Home](screenshots/home.png) | ![Quote](screenshots/quote.png) | ![Driver on the way](screenshots/assigned.png) | ![Trip](screenshots/trip.png) |

| Owner | | | | |
|---|---|---|---|---|
| ![Receipt](screenshots/receipt.png) | ![Today](screenshots/d-home.png) | ![New request](screenshots/d-request.png) | ![Earnings](screenshots/d-earnings.png) | ![Pricing](screenshots/d-pricing.png) |

## How a booking flows
```
Rider:  Pickup + stop -> Fixed price quote -> Book + pay -> Track driver + trip -> Receipt, tip, rating
                              ^                    |                                      |
Owner:              Owner sets prices       Accept / decline                    Earnings + client list
```

## Built with
One self-contained HTML, CSS and JavaScript file, built with Claude. All names, trips and numbers in the prototype are sample data.

## Author
Abdulmoiz Arfan, B.S. Data Science, University of Illinois Chicago
