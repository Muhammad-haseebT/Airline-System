# Airline System

A console-based airline reservation system written in Java. It uses core data structures to manage customers, flights, routes, connections and ticket prices. Menu input is read from standard input.

This is a data structures course project. All data lives in memory and is lost when the program exits.

---

## Features

The main menu in `MainClass.java` supports these actions:

- Add a customer. A ticket number (`T-1`, `T-2`, ...) is generated for each customer.
- Add a flight with a seat count and status (`Rest`, `Start Flight`, `Reach Flight`). A flight ID (`F-1`, `F-2`, ...) is generated.
- Assign a flight to a customer and decrement the flight seat count.
- Cancel a flight booking. The cancel option runs the same flow as assign flight.
- Add a route destination.
- Add a connection between two destinations with a cost. A connection ID (`R-1`, `R-2`, ...) is generated.
- Assign a route connection to a flight.
- Change the status of a flight.
- Show all customers.
- Show all flights with their assigned route connection.
- Show available seats for a flight.
- Show all bookings with customer and flight details.
- Show the booking with the minimum ticket amount.
- Show the booking with the maximum ticket amount.

Customer fields: first name, last name, religion, city, nationality, email, phone number, CNIC, passport number and date of birth.

---

## OOP and data structure design

| File | Class | Role |
|---|---|---|
| `MainClass.java` | `MainClass` | Menu loop. Wires the data structures together and reads user choices |
| `customer.java` | `customer` | Customer record and ticket number generation |
| `arrc.java` | `arrc` | Customer list. Uses a circular array queue-like structure with front and count indexes |
| `flight.java` | `flight` | Flight record with seats, status and linked-list `next` pointer |
| `flightlinklist.java` | `flightlinklist` | Singly linked list of flights with add, remove, lookup, status change and seat decrement |
| `Route.java` | `Route` | Route destination record |
| `connection.java` | `connection` | Edge between two destinations with source, destination and cost |
| `GraphRoute.java` | `GraphRoute` | Route graph. Stores destinations in a fixed array and connections in a 10 x 10 adjacency matrix. Adds and displays connections |
| `ticket.java` | `ticket` | Binary search tree node with ticket number, amount and left/right child indexes |
| `bstticket.java` | `bstticket` | Binary search tree of tickets keyed by amount. Inserts tickets and finds the minimum and maximum amount |

Package: `dsaproject`.

Fixed capacities: 10 customers, 10 routes, 10 x 10 connections, 20 tickets and an unbounded count of flights (subject to memory).

---

## Tech stack

| Area | Choice |
|---|---|
| Language | Java (JDK 8 or later) |
| Interface | Console (standard input and output) |
| Dependencies | None, only the Java standard library |
| Build tool | None, compile with `javac` |

---

## Project layout

```
Airline-System
├─ MainClass.java          Main menu and program entry point
├─ arrc.java               Customer circular array
├─ customer.java           Customer model
├─ flight.java             Flight model
├─ flightlinklist.java     Linked list of flights
├─ Route.java              Route destination model
├─ connection.java         Route connection model
├─ GraphRoute.java         Route graph and adjacency matrix
├─ ticket.java             Ticket tree node
├─ bstticket.java          Binary search tree of tickets
└─ airline system.rar      Archived copy of the project
```

---

## How to run

### Requirements

- Java Development Kit 8 or later
- `javac` and `java` on your PATH

### Steps

1. Clone the repository.
   ```
   git clone https://github.com/Muhammad-haseebT/Airline-System.git
   cd Airline-System
   ```
2. Compile all source files into a package folder.
   ```
   javac -d . *.java
   ```
3. Run the main class.
   ```
   java dsaproject.MainClass
   ```
4. Enter a menu number and follow the prompts. Enter `0` to exit.

### Example order of use

1. Add a route destination or more (option 5).
2. Add a connection between two destinations (option 6).
3. Add a flight (option 2).
4. Assign a route connection to the flight (option 7).
5. Add a customer (option 1).
6. Assign the flight to the customer (option 3 or 4).
7. Show flights, bookings, and minimum or maximum ticket amount (options 10 to 14).

---

## Notes

- Input is read with `Scanner`. Enter one value per prompt.
- Menu option 3 has no `break` in the switch. It falls through into option 4 and runs the same booking flow.
- The program does not validate duplicate IDs or search misses before changing a record.
