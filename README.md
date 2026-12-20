# EventHive Event Ticketing System

## Project Overview

EventHive is a PostgreSQL database project for an event ticketing and management platform.
It stores users, events, and bookings, and answers practical questions such as which events have no booking history, which upcoming tech events still have seats available, and how much confirmed ticket revenue each popular event has generated.
The project demonstrates relational database design (primary keys, foreign keys, constraints, and triggers) together with four core SQL query concepts: joins, existence checks, filtering, and grouping.

## Design Considerations

- The database consists of three tables: `users`, `events`, and `bookings`.
- A user can book the same event more than once, and an event can have bookings from many users.
- Both `attendee` and `organizer` roles can book tickets, though organizers can only book events run by someone else.
- Roles (`attendee`, `organizer`) and booking statuses (`confirmed`, `cancelled`) use `CHECK` constraints instead of `ENUM` types, making allowed values easy to update later.
- A booking stores a snapshot of the `total_price` at the time of booking. Later changes to an event's `price_per_ticket` do not alter earlier booking totals.
- The number of `available_seats` for an event always stays between `0` and `total_seats` (inclusive).
- Cancelling a booking restores its seats and keeps the record in the booking history. Cancelled bookings are excluded from ticket sales and revenue.
- Passwords are stored as hashes (`hashed_password`), never as plain text.
- Every table has `created_at` and `updated_at` timestamps that populate automatically. A trigger refreshes `updated_at` whenever a row is updated.
- SQL keywords are written in `UPPERCASE`, and every table uses a short alias to keep queries readable.

## Database Tables

### `users` Table

Stores the accounts for people who organize or attend events.

**Attributes:**

- `id` (Primary Key, auto-generated `SERIAL`)
- `name` (required)
- `email` (Unique, required)
- `hashed_password` (required, hashed)
- `role` (`attendee` or `organizer`, default `attendee`)
- `created_at`, `updated_at`

### `events` Table

Stores all events created by organizers.

**Attributes:**

- `id` (Primary Key, auto-generated `SERIAL`)
- `title` (required, not unique because different events can share a title)
- `description` (required)
- `category` (required)
- `date` (required, `TIMESTAMPTZ` for date and time with timezone)
- `location` (required)
- `total_seats` (required, greater than `0`)
- `available_seats` (required, between `0` and `total_seats`)
- `price_per_ticket` (required, `0` or more, two decimal places using `NUMERIC(10, 2)`)
- `organizer_id` (Foreign Key referencing `users.id`)
- `created_at`, `updated_at`

### `bookings` Table

Stores every ticket reservation made by a user for an event. It links `users` and `events`.

**Attributes:**

- `id` (Primary Key, auto-generated `SERIAL`)
- `event_id` (Foreign Key referencing `events.id`)
- `attendee_id` (Foreign Key referencing `users.id`)
- `tickets_booked` (required, at least `1`)
- `total_price` (required, `0` or more, two decimal places, fixed at booking time)
- `status` (`confirmed` or `cancelled`, default `confirmed`)
- `created_at`, `updated_at`

## Table Relationships

| Relationship                | Forward | Reverse | Meaning                                                                                                                                                                      |
| :-------------------------- | :-----: | :-----: | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| User organizes events       |   1:N   |   N:1   | An organizer can run zero or more events. Each event has one organizer.                                                                                                      |
| User makes bookings         |   1:N   |   N:1   | A user can make zero or more bookings. Each booking belongs to one user.                                                                                                     |
| Event receives bookings     |   1:N   |   N:1   | An event can have zero or more bookings. Each booking is for one event.                                                                                                      |
| Users ↔ Events (Attendance) |   M:N   |   M:N   | A user can attend many events, and an event can have many attendees. The `bookings` table acts as the junction table holding ticket quantities, status, and price snapshots. |

## ERD

EventHive Event Ticketing ERD: https://drive.google.com/file/d/1O75OiCPI0Dqz0YhRPxRDlFSRzF62wmxN/view?usp=sharing

## `queries.sql` Explanation

All four queries are written in the `queries.sql` file, in order, and each one is labelled with a comment.

### Query 1: Booking history (`INNER JOIN`)

**Requirement:**  
Return the booking ID, attendee’s name, event ID, event title, ticket quantity, original booking total, and status for every booking (including cancelled ones), sorted by booking ID from lowest to highest.

**Explanation:**  
The `bookings` table is joined to `users` through `attendee_id` and to `events` through `event_id`, both using `INNER JOIN`.  
Because of the foreign keys, every booking belongs to a valid user and event, so no row is lost.  
No `WHERE` filter is applied, meaning both `confirmed` and `cancelled` bookings appear in the result, ordered by `b.id ASC`.

### Query 2: Events with no booking history (`NOT EXISTS`)

**Requirement:**  
Find events that have never received a booking. An event with only cancelled bookings still has booking history. Return the event ID, title, and category in ascending event ID order.

**Explanation:**  
For each event, the inner `SELECT` checks if any row in `bookings` references `e.id`.  
`NOT EXISTS` keeps the event only when no matching booking row is found.  
An event whose only booking was cancelled still has a row in `bookings`, so it is properly excluded from the result.

### Query 3: Available tech events (`WHERE`)

**Requirement:**  
Find events in the `tech` category that have at least one available seat and start on or after `2027-02-01 09:00:00+06` (Dhaka time). Return the event ID, title, available seats, and price, sorted by start time and then event ID (both ascending).

**Explanation:**  
Three conditions are combined using `AND`: `category = 'tech'`, `available_seats >= 1`, and `date >= TIMESTAMPTZ '2027-02-01 09:00:00+06'`.  
Using `>=` ensures events starting exactly at the cutoff time (such as event 103) are included, while sold-out events (such as event 104) are filtered out.  
Results are sorted by `e.date ASC, e.id ASC`.

### Query 4: Ticket sales and revenue (`GROUP BY` and `HAVING`)

**Requirement:**  
Report only events with more than two confirmed bookings. Show the event ID, title, number of confirmed bookings, total tickets sold, and confirmed revenue. Keep events with the same title separate. Sort by highest revenue first, then by smallest event ID on ties.

**Explanation:**  
`WHERE b.status = 'confirmed'` filters out cancelled bookings _before_ grouping takes place.  
`GROUP BY e.id, e.title` creates one group per event ID, keeping different events with identical titles (like the two _SQL Bootcamp_ events) separate.  
`HAVING COUNT(b.id) > 2` removes events with two or fewer confirmed bookings _after_ the aggregates (`COUNT` and `SUM`) are calculated.  
Results are ordered by `revenue DESC, e.id ASC`.

## Key Features

- Clean three-table relational design with primary keys, foreign keys, `UNIQUE`, `DEFAULT`, and `CHECK` constraints
- Automatic `updated_at` timestamp refresh via a PostgreSQL trigger function
- Historical price snapshot stored in `bookings.total_price` at booking time
- Practical use of `INNER JOIN`, `NOT EXISTS`, `WHERE`, `AND`, `GROUP BY`, `HAVING`, `COUNT`, `SUM`, and `ORDER BY`
- Tested in PostgreSQL against the provided sample dataset (`5` users, `7` events, `15` bookings)

## Viva Video

Video URL(This folder has 4 video): https://drive.google.com/drive/folders/1DpkcuJy79PmNoRtqfuf0GxR0tfGxdlh9?usp=sharing

## Conclusion

EventHive demonstrates how an event ticketing platform can be modelled cleanly with three related PostgreSQL tables and queried using joins, existence checks, filters, and grouped aggregate reports.
