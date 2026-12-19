# EventHive

> **Database design and SQL queries project.** EventHive is a PostgreSQL database for a small event and ticket-booking service. It stores users, events and bookings, and answers practical questions such as which events have never received a booking, which tech events still have seats, and how much revenue popular events have earned.

## Project Overview
EventHive is a PostgreSQL database project for a small event and ticket-booking service.  
It stores users, events and bookings, and answers practical questions such as which events are popular, which have never been booked, and how much ticket revenue each qualifying event has earned.

The project shows relational design (primary keys, foreign keys, constraints and triggers) together with the four core SQL query types: joins, existence checks, filtering and grouping.

---

## Design Considerations
- The database has three tables: `users`, `events` and `bookings`.
- One user can book the same event more than once, and one event can be booked by many users. The organizer link is separate from attendance.
- Roles and booking statuses use `CHECK` constraints instead of `ENUM` types, so the allowed values are easy to change later.
- A booking keeps its `total_price` as it was on the day of booking. A later change to an event's ticket price does not change old booking totals.
- The number of available seats always stays between zero and the total number of seats. If `available_seats` is not supplied for a new event, an `INSERT` trigger fills it from `total_seats`.
- Passwords are stored as hashes in `password_hash`, never as plain text.
- Every table has `created_at` and `updated_at` timestamps that fill in automatically. A shared trigger refreshes `updated_at` on every `UPDATE`.
- Booking rules are enforced in the database: the event row is locked while seats are checked, overbooking is rejected, organizers cannot book their own events, cancelling restores seats exactly once and keeps the row, and a cancelled booking cannot be confirmed again.
- Foreign keys use `ON DELETE RESTRICT`, so a user or event with booking history cannot be deleted by accident.
- SQL keywords are written in UPPERCASE and every table has a short alias to keep the queries readable.
- The sample rows already contain the final seat counts and booking totals.

---

## Database Tables

### Users Table
Stores the people who use EventHive: attendees and organizers.

Attributes:
- `id` (Primary Key, auto-generated identity)
- `name` (required)
- `email` (unique, required)
- `password_hash` (required, hashed password)
- `role` (`attendee` or `organizer`, default `attendee`)
- `created_at`, `updated_at` (required, automatic timestamps)

---

### Events Table
Stores the events that organizers publish.

Attributes:
- `id` (Primary Key, auto-generated identity)
- `title` (required, not unique because two events can share a title)
- `description` (required)
- `category` (required)
- `date` (required, date and time with time zone)
- `location` (required)
- `total_seats` (greater than 0)
- `available_seats` (between 0 and `total_seats`; filled from `total_seats` on insert when omitted)
- `price` (0 or more, `NUMERIC(10,2)`, price per ticket)
- `organizer_id` (Foreign Key referencing `users.id`, required, `ON DELETE RESTRICT`)
- `created_at`, `updated_at` (required, automatic timestamps)

---

### Bookings Table
Stores every ticket booking. It links users and events.

Attributes:
- `id` (Primary Key, auto-generated identity)
- `event_id` (Foreign Key referencing `events.id`, required, `ON DELETE RESTRICT`)
- `attendee_id` (Foreign Key referencing `users.id`, required, `ON DELETE RESTRICT`)
- `tickets_booked` (at least 1)
- `total_price` (0 or more, `NUMERIC(10,2)`, fixed at booking time)
- `status` (`confirmed` or `cancelled`, default `confirmed`)
- `created_at`, `updated_at` (required, automatic timestamps)

---

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|:---:|:---:|---|
| User → Events (organizes) | 1:N | N:1 | An organizer can run zero or more events. Each event has one organizer through `events.organizer_id`. |
| User → Bookings (makes) | 1:N | N:1 | A user can make zero or more bookings. Each booking belongs to one user through `bookings.attendee_id`. |
| Event → Bookings (receives) | 1:N | N:1 | An event can receive zero or more bookings. Each booking is for one event through `bookings.event_id`. |
| Users ↔ Events (attends) | M:N | M:N | A user can attend many events and an event can have many attendees. The `bookings` table sits in the middle and resolves this many-to-many relationship. The organizer relationship is separate. |

---

## ERD

![EventHive Entity Relationship Diagram](erd/eventhive-erd.png)

The diagram shows the field names, PostgreSQL types, `PK`/`FK` markers, `UNIQUE`, `NOT NULL`, defaults, `CHECK` ranges, the three labeled relationships at both ends (`1:N` and `N:1`), and the note that attendance is M:N through `bookings`.

Open or edit the diagram in diagrams.net: [EventHive ERD — Assignment 3](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&viewer-ui=modern&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Assignment-3%20ERD&dark=auto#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#%7B%22pageId%22%3A%22eventhive-erd%22%7D)

---

## queries.sql Explanation

All four queries are written in the `queries.sql` file, in order, and each one is labelled with a comment.

---

### Query 1: INNER JOIN
Requirement:  
Show every booking with the booking ID, attendee's name, event ID, event title, ticket quantity, original booking total and status. Include cancelled bookings and order by booking ID from lowest to highest.

Explanation:  
The `bookings` table is joined to `users` through `attendee_id` and to `events` through `event_id`, both with `INNER JOIN`.  
Every booking has a valid user and a valid event because of the foreign keys, so no booking is lost.  
Cancelled bookings also appear because there is no status filter, and `ORDER BY b.id` gives the required order.

![Query 1 report](assets/query-1.png)

---

### Query 2: NOT EXISTS
Requirement:  
Find events that have never received a booking. Return the event ID, title and category in ascending event ID order.

Explanation:  
For each event, the inner `SELECT` looks for any row in `bookings` that points to it.  
`NOT EXISTS` keeps the event only when that search finds nothing.  
There is no status filter because a cancelled booking still counts as booking history, so event 106 is not listed. Events 103 and 105 have no bookings at all.

![Query 2 report](assets/query-2.png)

---

### Query 3: WHERE
Requirement:  
List `tech` events that have at least one available seat and start on or after 1 February 2027 at 09:00 in Dhaka (`2027-02-01 09:00:00+06`). Return the event ID, title, available seats and price, sorted by start time and then event ID.

Explanation:  
Three conditions are combined with `AND`: the category is `tech`, `available_seats` is at least 1, and `date` is on or after the fixed Dhaka cutoff.  
Using `>=` keeps event 103, which starts exactly at 09:00. Event 104 starts later but has no seats left, so it is filtered out.  
The result is sorted by start time, then by event ID.

![Query 3 report](assets/query-3.png)

---

### Query 4: GROUP BY and HAVING
Requirement:  
Report only events with more than two confirmed bookings. Show the event ID, title, number of confirmed bookings, total tickets sold and revenue from confirmed bookings. Keep events with the same title separate, show the highest revenue first, and use the smaller event ID to break a revenue tie.

Explanation:  
`WHERE b.status = 'confirmed'` removes cancelled bookings before grouping happens, because `WHERE` filters rows.  
`GROUP BY e.id, e.title` makes one group per event, which keeps the two "SQL Bootcamp" events (101 and 104) separate.  
`COUNT(*)` counts confirmed bookings, `SUM(b.tickets_booked)` totals tickets sold, and `SUM(b.total_price)` totals revenue.  
`HAVING COUNT(*) > 2` then removes groups with two or fewer confirmed bookings, because `HAVING` filters groups after the totals are calculated.  
`ORDER BY revenue DESC, e.id ASC` puts event 101 before event 107 when both earn 3000.00.

![Query 4 report](assets/query-4.png)

---

## Key Features
- Clean three-table design with primary keys, foreign keys, `CHECK` constraints and `ON DELETE RESTRICT`.
- Price snapshot stored at booking time, so later ticket price changes leave earlier totals untouched.
- Event row locking and seat checks prevent overbooking; cancelling restores seats exactly once and keeps the booking row.
- Organizer self-booking is rejected by a trigger, and cancelled → confirmed is blocked.
- Use of `INNER JOIN`, `NOT EXISTS`, `WHERE`, `GROUP BY`, `HAVING`, `COUNT` and `SUM`.
- Queries tested in PostgreSQL against the sample dataset (5 users, 7 events, 15 bookings), with repeatable rule checks in `tests/rules_test.sql`.

---

## Viva Video
Watch the EventHive project walkthrough / viva video on Google Drive: [Viva Video](https://drive.google.com/drive/folders/1as2U2PzNkg9OD1CAtX-3TJ0RMDty-nRb?usp=sharing)

---

## Conclusion
EventHive shows how a simple event and ticket-booking service can be modelled with three related tables and queried with joins, existence checks, filters and grouped reports.
