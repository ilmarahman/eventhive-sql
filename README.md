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
- `password` (required, hashed)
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
- `price` (required, `0` or more, two decimal places using `NUMERIC(10, 2)`)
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

<a href="https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&viewer-ui=modern&highlight=0000ff&edit=_blank&layers=1&nav=1&title=EventHive.drawio&dark=auto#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">
	<img src="https://img.shields.io/badge/View-EventHive%20ERD%20on%20draw.io-2563EB?style=for-the-badge" alt="View ERD on Draw.io">
</a>
<a href="https://drawsql.app/teams/ilma-rahman/diagrams/event-hive">
	<img src="https://img.shields.io/badge/View-EventHive%20ERD%20on%20drawsql.app-2563EB?style=for-the-badge" alt="View ERD on Drawsql.app">
</a>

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
