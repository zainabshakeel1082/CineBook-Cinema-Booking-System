# CineBook-Cinema-Booking-System
Cinema booking &amp; management system in Python (Tkinter) with seat selection, priority waitlist, admin analytics dashboard and QR tickets. Data structures (BST, heap, hash table, graph, etc.) implemented from scratch.
# 🎬 CineBook - Cinema Booking & Management System

A desktop cinema booking app built with Python and Tkinter for my Data Structures & Algorithms course.
Every data structure in the core logic is **implemented from scratch** (no `sorted()`, `heapq` or `deque`).

## Features
- Login / registration with hashed passwords (admin and customer roles)
- Movie browsing with live search, filters and sorting
- Interactive seat map (Standard, VIP and wheelchair seats) with undo
- Snacks and combos, instant booking and a ticket with a QR code
- Priority waitlist for sold-out shows (Platinum > Gold > Silver > Regular) with automatic promotion on cancellation
- Customer loyalty tiers based on spending
- Admin dashboard with revenue, top movies, occupancy and peak-hour charts
- Admin tools to manage movies, shows, pricing and users
- Dark / light theme

## Data Structures & Algorithms Used
| Concept | Where it is used |
|---|---|
| Linked List | Each user's booking history (newest first) |
| Stack | Undo for seat selection, booking and cancellation |
| Circular Queue | BFS and FIFO processing |
| Min-Heap | Priority waitlist per show |
| Hash Table (chaining) | O(1) lookup of users and bookings, ticket validation |
| Binary Search Tree | Shows ordered by start time, with range queries |
| Graph (BFS / DFS) | Theatre layout: shortest route to a seat and evacuation routes |
| Merge, Quick, Insertion, Bubble Sort | Sorting movies by rating, time, price or title |
| Binary Search | Movie lookup by ID |
| KMP | Live search by title, genre or cast |
| Rabin-Karp | Implemented string-matching algorithm |

## Tech Stack
Python, Tkinter, Pillow, Matplotlib, qrcode. Data is saved in a local JSON file.

## How to Run
```bash
pip install -r requirements.txt
python cinema_system.py
```
Run the engine tests without the GUI:
```bash
python cinema_system.py --selftest
```

## Demo Logins
- Admin: `admin` / `admin123`
- Customer: `aisha` / `pass123`

## Screenshots

### Login
![Login](<img width="1286" height="648" alt="login_page" src="https://github.com/user-attachments/assets/b0c22ccf-10ab-418c-8477-61610a4fecd2" />)

### Customer Dashboard
![Dashboard](<img width="1366" height="707" alt="Dashboard" src="https://github.com/user-attachments/assets/176a5a38-808e-407b-b474-2ba2f1a7065b" />
)

### Priority Waitlist (Min-Heap)
Waiters are ordered by tier (Platinum > Gold > Silver > Regular), then by join time.
![Waitlist](<img width="1366" height="704" alt="sets_arrangemnt" src="https://github.com/user-attachments/assets/b2f20746-fb3c-480a-84ed-d2e5df06b101" />
)
## Author
Zainab Shakeel - BS Computer Science, Jinnah University for Women
