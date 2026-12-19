# EventHive - Database Design and SQL Queries

## About the Project

EventHive is a simple event management database where users
can organize events and book tickets. I created this database
using PostgreSQL for my Batch 8 Assignment 3.

The main purpose of this project is to understand database
design, table relationship and different types of SQL queries.

## Technologies Used

- PostgreSQL
- pgAdmin 4
- Draw.io
- VS Code

## Database Tables

There are mainly three table in this database.

- Users: Contains information about organizers and attendees.
- Events: Contains event details, location, price and available seats.
- Bookings: Contains ticket booking information and booking status.

## Table Relationships

- One user can organize many events.
- One user can make many bookings.
- One event can have many bookings.
- Users and events have a many-to-many attendance
  relationship through the bookings table.

I used primary keys, foreign keys and different constraints
to maintain valid data and relationships between the tables.

## ER Diagram

[View ER Diagram](EventHive-ERD.pdf)

## SQL Queries

In this assignment I have completed four SQL queries:

1. Show all booking history using INNER JOIN.
2. Find events that have no bookings using NOT EXISTS.
3. Find available tech events using different conditions.
4. Calculate confirmed bookings, total tickets and revenue.

## Testing

I tested all the queries in pgAdmin with the given sample
data. All four queries returned the expected results.

## What I Learned

Through this assignment, I learned about primary keys,
foreign keys, table relationships, joins, WHERE, HAVING,
GROUP BY and aggregate functions.