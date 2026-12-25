# TripNest – Travel Booking System

TripNest is a web-based travel booking application built with **Python Flask**, **MySQL**, HTML, CSS, and JavaScript. Users can explore travel destinations and packages, create an account, sign in, book trips, select a payment method, view booking confirmations, manage their bookings, cancel reservations, and view booking reports.

## Features

- Browse travel packages and destinations.
- Search packages by location.
- User registration and login.
- Book a package for a selected travel date and number of travellers.
- Calculate the booking total based on package price and traveller count.
- Select a payment method (Card or UPI) and view a booking confirmation.
- View upcoming, completed, and cancelled bookings.
- Cancel an existing booking.
- View a report of the user's bookings.

## Tech Stack

- **Backend:** Python, Flask
- **Database:** MySQL
- **Database connector:** `mysql-connector-python`
- **Frontend:** HTML, CSS, JavaScript, Jinja2 templates

## Project Structure

```text
travel_booking_project/
├── app.py
├── templates/
│   ├── booking.html
│   ├── confirmation.html
│   ├── dashboard.html
│   ├── index.html
│   ├── login.html
│   ├── my_bookings.html
│   ├── packages.html
│   ├── package_details.html
│   ├── payment.html
│   ├── register.html
│   └── reports.html
└── static/
    ├── images/
    ├── script.js
    └── style.css
```

## Requirements

- Python 3
- MySQL Server
- pip (Python package installer)

## Setup and Run

1. **Clone the repository**

   ```bash
   git clone <your-repository-url>
   cd travel_booking_project
   ```

2. **Create and activate a virtual environment (recommended)**

   ```bash
   python -m venv venv
   ```

   Windows:

   ```bash
   venv\Scripts\activate
   ```

   macOS/Linux:

   ```bash
   source venv/bin/activate
   ```

3. **Install the Python dependencies**

   ```bash
   pip install Flask mysql-connector-python
   ```

4. **Create the MySQL database**

   Create a database named `travel_booking` in MySQL. The application expects the following tables and fields (the exact SQL schema is not included in the supplied project ZIP):

   - `users`: `id`, `name`, `email`, `password`
   - `packages`: `id`, `title`, `location`, `price`, `image`
   - `bookings`: `id`, `user_id`, `package_id`, `travel_date`, `people_count`, `booking_date`, `status`, `cancelled_date`
   - `payments`: `booking_id`, `user_id`, `amount`, `payment_method`, `payment_status`

   Add travel package records to the `packages` table before using the package listing and booking features.

5. **Configure your MySQL connection**

   In `app.py`, update the database connection settings to match your local MySQL setup:

   ```python
   db = mysql.connector.connect(
       host="localhost",
       user="YOUR_MYSQL_USERNAME",
       password="YOUR_MYSQL_PASSWORD",
       database="travel_booking"
   )
   ```

6. **Start the application**

   ```bash
   python app.py
   ```

   Open the local URL printed by Flask in your browser (normally `http://127.0.0.1:5000/`).

## Important Notes

- The supplied ZIP contains the Flask application and frontend files, but it does **not** include a database export or SQL schema file. You must create and populate the MySQL tables before running the application.
- The payment page records the selected payment method and payment status in the database. The supplied code does not show integration with a real payment gateway; do not enter real card or banking details.
- Before publishing or deploying the project, move database credentials and the Flask secret key out of `app.py` into environment variables. Do not commit real passwords or personal data.
- The current application code enables Flask debug mode. Turn debug mode off for deployment.
