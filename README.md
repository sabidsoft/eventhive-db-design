# EventHive

EventHive is an event and ticket booking system. Organizers create events, and users book tickets for them. One booking can cover several tickets, and cancelling a booking releases its seats. This repository contains the PostgreSQL database design and four SQL reports for EventHive.

## Tables

1. users: stores each account with a name, unique email, hashed password and role.
2. events: stores each event with its title, description, category, date, location, total seats, available seats, price and organizer.
3. bookings: stores each booking with the event, the user who booked, number of tickets, total price and status.

## Relationships

1. A user organizes events. One user can organize many events 1:N, and each event belongs to one organizer N:1.
2. A user makes bookings. One user can make many bookings 1:N, and each booking belongs to one user N:1.
3. An event receives bookings. One event can receive many bookings 1:N, and each booking is for one event N:1.

Attendance is many to many M:N: a user can attend many events, and an event can have many attendees. This is shown through the bookings table, using the second and third relationships above. The organizer relationship is separate.

## Files

1. queries.sql: the four SQL queries (booking history, events with no booking history, available tech events, ticket sales and revenue).