
# Database Normalization to 3NF (Airbnb‑like schema)

This document shows how I reviewed the provided schema, identified potential normalization issues, and redesigned it to satisfy **Third Normal Form (3NF)**. It also includes recommended SQL DDL and a derived view to compute totals without violating 3NF.

---

## 0) Original Entities (from the diagram)

- **User(user_id, first_name, last_name, email, password_hash, phone_number, role, created_at)**
- **Property(property_id, host_id, name, description, location, price_per_night, created_at, updated_at)**
- **Booking(booking_id, property_id, user_id, end_date, total_price, status, created_at)**  ← (note: `start_date` missing in diagram)
- **Payment(payment_id, booking_id, amount, payment_date, payment_method)**
- **Review(review_id, property_id, user_id, rating, comment, created_at)**
- **Message(message_id, sender_id, recipient_id, message_body, sent_at)**

---

## 1) Assumed Functional Dependencies (FDs)

Below are the business rules I assumed (typical for this domain):

- **User**: `user_id → first_name, last_name, email, password_hash, phone_number, created_at`
- **Property**: `property_id → host_id, name, description, location, price_per_night, created_at, updated_at`
- **Booking**: `booking_id → property_id, guest_id, start_date, end_date, status, created_at`
- **Payment**: `payment_id → booking_id, amount, payment_date, method_id`
- **Review**: `review_id → property_id, reviewer_user_id, rating, comment, created_at`
- **Message**: `message_id → sender_user_id, recipient_user_id, message_body, sent_at`

Derived/aggregate FDs that are **not stored** (to preserve 3NF):
- `booking_total_price` is derivable from `(end_date - start_date) * price_per_night` (plus fees/taxes if any). Storing it in **Booking** introduces redundancy and potential update anomalies. We will compute via a **VIEW**.
- If a user can have multiple roles, `role` in **User** would be a repeating/derivable attribute. We normalize it into **Roles** and **User_Roles**.

---

## 2) 1NF → 2NF → 3NF checks and fixes

### 1NF (Atomicity & Primary Keys)
- Ensure every table has a declared primary key and all attributes are atomic (no arrays, lists, or composite fields). ✔️
- Rename obvious typos: `pricepernight → price_per_night`. ✔️
- Add the missing `start_date` in **Booking**. ✔️

### 2NF (No partial dependency on part of a composite key)
- All primary keys are single-column surrogate keys (UUID/serial), so 2NF holds by construction. ✔️

### 3NF (No transitive dependencies)
Fix potential violations / redundancies:

1) **Booking.total_price** is functionally dependent on `property.price_per_night` and the date range; this is a **transitive, derivable value**.  
   **Action**: Remove `total_price` from **Booking** and expose a computed **VIEW**.

2) **User.role** (single ENUM) couples user data with role classification and blocks multi-role users (e.g., a host can also be a guest/admin).  
   **Action**: Move roles into a lookup table and use a junction table (**User_Roles**).

3) **Payment.payment_method** as a free-text/enumerated field repeats values and descriptions; adding metadata later is painful.  
   **Action**: Move to **Payment_Method** lookup (`method_id, code, label`).

4) **Booking.user_id** represents the **guest** (to distinguish from **host** in Property).  
   **Action**: Rename to `guest_user_id` for clarity; reference **User(user_id)**.

5) Optional: **Location** — keeping a single free‑form `location` string is 3NF-safe if it describes only the property. If we want structured reporting (city/country) without repetition, we can normalize into **Address/City** tables. For now we keep `location` atomic to avoid over‑engineering, but add an `address_id` hook if needed later.

---

## 3) Final 3NF Schema (logical)

### Users & Roles
- **users(user_id PK, first_name, last_name, email UNIQUE, password_hash, phone_number, created_at)**
- **roles(role_id PK, code UNIQUE, label)**
- **user_roles(user_id FK→users, role_id FK→roles, PRIMARY KEY(user_id, role_id))**

### Properties
- **properties(property_id PK, host_user_id FK→users, name, description, location, price_per_night, created_at, updated_at)**

### Bookings
- **bookings(booking_id PK, property_id FK→properties, guest_user_id FK→users, start_date, end_date, status, created_at)**
  - Suggested constraints:
    - `CHECK (end_date > start_date)`
    - Unique overlaps can be enforced per property with an exclusion constraint (in PostgreSQL) or validated in app logic.

### Payments
- **payment_methods(method_id PK, code UNIQUE, label)**
- **payments(payment_id PK, booking_id FK→bookings, method_id FK→payment_methods, amount, payment_date, status)**

### Reviews
- **reviews(review_id PK, property_id FK→properties, reviewer_user_id FK→users, rating CHECK (rating BETWEEN 1 AND 5), comment, created_at)**
  - `UNIQUE(property_id, reviewer_user_id)` to prevent duplicate reviews by the same user for the same property.

### Messages
- **messages(message_id PK, sender_user_id FK→users, recipient_user_id FK→users, message_body, sent_at)**

### (Optional) Addresses (if we later need structured deduped locales)
- **addresses(address_id PK, line1, line2, city, state, postal_code, country)**
- Add `address_id FK→addresses` to **properties** and drop the free‑form `location`.

---

## 4) SQL DDL (PostgreSQL‑flavored)

```sql
-- USERS & ROLES
CREATE TABLE users (
  user_id UUID PRIMARY KEY,
  first_name TEXT NOT NULL,
  last_name  TEXT NOT NULL,
  email      TEXT NOT NULL UNIQUE,
  password_hash TEXT NOT NULL,
  phone_number  TEXT,
  created_at    TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE roles (
  role_id UUID PRIMARY KEY,
  code   TEXT NOT NULL UNIQUE,   -- e.g., 'guest', 'host', 'admin'
  label  TEXT NOT NULL
);

CREATE TABLE user_roles (
  user_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
  role_id UUID NOT NULL REFERENCES roles(role_id) ON DELETE CASCADE,
  PRIMARY KEY (user_id, role_id)
);

-- PROPERTIES
CREATE TABLE properties (
  property_id UUID PRIMARY KEY,
  host_user_id UUID NOT NULL REFERENCES users(user_id),
  name        TEXT NOT NULL,
  description TEXT,
  location    TEXT NOT NULL,        -- or address_id UUID REFERENCES addresses(address_id)
  price_per_night NUMERIC(12,2) NOT NULL CHECK (price_per_night >= 0),
  created_at  TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at  TIMESTAMP NOT NULL DEFAULT NOW()
);

-- BOOKINGS
CREATE TABLE bookings (
  booking_id UUID PRIMARY KEY,
  property_id   UUID NOT NULL REFERENCES properties(property_id),
  guest_user_id UUID NOT NULL REFERENCES users(user_id),
  start_date DATE NOT NULL,
  end_date   DATE NOT NULL,
  status     TEXT NOT NULL CHECK (status IN ('pending','confirmed','canceled','completed')),
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  CHECK (end_date > start_date)
);

-- PAYMENTS
CREATE TABLE payment_methods (
  method_id UUID PRIMARY KEY,
  code  TEXT NOT NULL UNIQUE,  -- 'card','mpesa','paypal','cash', etc.
  label TEXT NOT NULL
);

CREATE TABLE payments (
  payment_id UUID PRIMARY KEY,
  booking_id UUID NOT NULL REFERENCES bookings(booking_id) ON DELETE CASCADE,
  method_id  UUID NOT NULL REFERENCES payment_methods(method_id),
  amount     NUMERIC(12,2) NOT NULL CHECK (amount >= 0),
  payment_date TIMESTAMP NOT NULL DEFAULT NOW(),
  status     TEXT NOT NULL CHECK (status IN ('initiated','succeeded','failed','refunded'))
);

-- REVIEWS
CREATE TABLE reviews (
  review_id UUID PRIMARY KEY,
  property_id   UUID NOT NULL REFERENCES properties(property_id) ON DELETE CASCADE,
  reviewer_user_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
  rating INT NOT NULL CHECK (rating BETWEEN 1 AND 5),
  comment TEXT,
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  UNIQUE (property_id, reviewer_user_id)
);

-- MESSAGES
CREATE TABLE messages (
  message_id UUID PRIMARY KEY,
  sender_user_id    UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
  recipient_user_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
  message_body TEXT NOT NULL,
  sent_at TIMESTAMP NOT NULL DEFAULT NOW()
);
```

---

## 5) Derived View for Booking Totals (keeps 3NF intact)

Instead of storing `total_price` in **bookings**, compute it when needed. If you later add fees/taxes, extend the expression or join snapshot tables.

```sql
CREATE VIEW booking_totals AS
SELECT
  b.booking_id,
  b.property_id,
  b.guest_user_id,
  b.start_date,
  b.end_date,
  (DATE_PART('day', b.end_date::timestamp - b.start_date::timestamp)) * p.price_per_night
    AS computed_total_price
FROM bookings b
JOIN properties p ON p.property_id = b.property_id;
```

> If you need immutable pricing (e.g., prices can change after booking is created), add a **price snapshot** to **bookings** (e.g., `nightly_price_snapshot NUMERIC(12,2) NOT NULL`) captured at booking time. This attribute **depends only on the booking key**, so it **does not violate 3NF**.

---

## 6) Why this is 3NF

For every table in the final schema:
- Every non‑key attribute depends on **the whole key** and on **nothing but the key** (no transitive dependencies).
- Repeating labels/codes (roles, payment methods) are factored into lookup tables.
- Aggregates and derivable totals are computed in a **VIEW** (or computed at query time) rather than stored in base tables.

This eliminates update, insert, and delete anomalies while keeping the design extensible and performant.
