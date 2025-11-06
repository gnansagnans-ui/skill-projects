# ER Diagram for Room Booking System

```mermaid
erDiagram
    USERS {
        int user_id PK
        string name
        string email
        string password
        int age
        string role
    }

    ROOMS {
        int room_id PK
        string name
        string location
        string availability
        int created_by
    }

    BOOKINGS {
        int booking_id PK
        int user_id FK
        int room_id FK
        date check_in
        date check_out
        string status
    }

    USERS ||--o{ BOOKINGS : "one to many"
    ROOMS ||--o{ BOOKINGS : "one to many"
