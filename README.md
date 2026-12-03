# Movie Seat Booking

Server-rendered web app for booking cinema seats: customers register, log in, pick seats on a seat map and see
their order history.

**Stack:** Java 11 · Spring Boot 2.5 · Spring MVC + Thymeleaf · Spring Data JPA · MySQL

## Features

- Customer registration and session-based login
- Seat map per show with booked and available seats, and seat reset
- Booking flow and order history per customer
- Account settings to update the customer's name and email
- Pages listing customer and seat records

## Run locally

Requires Java 11+ and MySQL.

```bash
cd Moive-Seat-Booking
export DB_PASSWORD=your-mysql-password
./mvnw spring-boot:run
```

The app connects to `jdbc:mysql://localhost:3306/filim_seat_booking_project` as `root` by default; change it in
`src/main/resources/application.properties`. Then open <http://localhost:8080>.
