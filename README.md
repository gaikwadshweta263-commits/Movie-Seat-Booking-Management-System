# Seat Booking Management System

## Project Overview

The Seat Booking Management System is a Python-based application that allows users to manage seat reservations. It provides options to view available seats, book seats, cancel bookings, search seat status, and check the number of available seats.

The project uses Python lists and functions to manage booking information.

## Technologies Used

- Python
- Lists
- Functions
- Conditional Statements
- Loops

## Features

### 1. Show Available Seats

- Displays all seats.
- Shows which seats are already booked.

### 2. Book a Seat

- Allows users to book an available seat.
- Prevents booking an already booked seat.
- Validates seat numbers.

### 3. Cancel Booking

- Cancels an existing seat booking.
- Removes the seat from the booked seat list.

### 4. View Booked Seats

- Displays all currently booked seats.
- Shows a message if no bookings are available.

### 5. Search Booking

- Checks whether a particular seat is booked or available.
- Validates the entered seat number.

### 6. Count Available Seats

- Displays the total number of available seats.

### 7. Exit

- Exits the application.

## Seat Structure

The system contains 15 seats divided into three rows:

| Row | Seat Numbers       |
| --- | ------------------ |
| A   | A1, A2, A3, A4, A5 |
| B   | B1, B2, B3, B4, B5 |
| C   | C1, C2, C3, C4, C5 |

**Initially Booked Seats:** A1, B1

**Total Seats:** 15

**Initially Available Seats:** 13

## Project Structure

```text
Seat-Booking-System/
│
├── seat_booking.py
└── README.md
```

## How to Run the Project

**Step 1:** Install Python on your system.

**Step 2:** Save the Python code in a file named `seat_booking.py`.

**Step 3:** Open the terminal and run:

```bash
python seat_booking.py
```

**Step 4:** Select an option from the menu to perform seat booking operations.

## Concepts Used

- Python Lists
- User Input
- If-Else Statements
- Functions
- List Methods (append, remove)
- Membership Operators (in, not in)
- Recursion through function calls

## Learning Outcomes

- Understanding Python functions.
- Working with lists and list methods.
- Implementing booking and cancellation operations.
- Using conditional statements.
- Managing data through Python programming.

## Conclusion

The Seat Booking Management System is a simple Python project that demonstrates basic reservation management. It helps understand how lists, functions, and conditional statements can be used to develop a real-world booking application.
