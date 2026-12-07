# Luna — Appointment Booking System

A responsive, mobile-first appointment booking application
developed under the Digital Nest brand.

Luna is designed for small businesses and beauty salons
looking to simplify appointment scheduling and daily
booking management.

## Live Demo

- [Customer Booking App](https://sasaaleksic.com/demos/luna/index.html)
- [Administration Dashboard](https://sasaaleksic.com/demos/luna/admin.html)
- [Developer Portfolio](https://sasaaleksic.com/)

## Key Features

### Customer Application

- Online appointment booking
- Service selection
- Available appointment slots
- Booking confirmation
- Appointment management and cancellation
- Mobile-first user interface
- Prevention of unavailable and already booked slots

### Administration Dashboard

- Appointment management
- Daily and monthly calendar views
- Manual appointment creation
- Appointment status management
- Blocked day management
- Cross-tab booking updates

## Technologies Used

- HTML5
- CSS3
- Vanilla JavaScript (ES6+)
- LocalStorage
- DOM Manipulation
- Asynchronous JavaScript
- Service Workers
- Web App Manifests
- Git & GitHub
- Netlify

## Application Architecture

This portfolio edition uses a local data layer to simulate
backend functionality.

Customer bookings and administrator changes are stored
in the browser using LocalStorage.

The customer and administration interfaces share demo
data when opened in the same browser and origin.

Cross-tab updates are handled using browser storage events.

The original commercial application uses Supabase
and PostgreSQL. Its production backend is not included
in this repository.

## Project Structure

| File / Directory | Purpose |
|---|---|
| `index.html` | Customer booking application |
| `admin.html` | Administration dashboard |
| `privacy.html` | Demo privacy notice |
| `css/` | Application styling |
| `js/app.js` | Customer application logic |
| `js/admin.js` | Administration logic |
| `js/config.js` | Application configuration |
| `js/services.js` | Service-related logic |
| `js/supabase-client.js` | Local database simulation |
| `sw.js` | Service worker |
| `images/` | Branding and application icons |

## Running Locally

1. Clone or download this repository.
2. Open the project folder in Visual Studio Code.
3. Start a local server using Live Server.
4. Open `index.html` for the customer application.
5. Open `admin.html` in another browser tab.

No API keys, database credentials or backend
configuration are required.

## Demo Limitations

- All customer records are fictional.
- Authentication is simulated.
- Data is stored locally in the browser.
- No production database is connected.
- Data is not shared across different browsers or devices.
- Clearing local storage removes saved demo records.

## Developer

**Sasa Aleksic — Frontend Developer**

- [Portfolio](https://sasaaleksic.com/)
- [LinkedIn](https://www.linkedin.com/in/sasa-aleksic-247660345/)
- [GitHub](https://github.com/aleksic1983)

## Copyright

Copyright © 2026 Sasa Aleksic — Digital Nest.

This repository is published for portfolio and evaluation
purposes. All rights reserved.

The original commercial application remains private.
