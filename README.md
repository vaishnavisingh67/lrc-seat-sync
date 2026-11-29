

# LRC SeatSync 📚
### A Python-Based Study Spot Occupancy Management System

LRC SeatSync is a Python-based project developed as part of our **First Semester Computational Thinking and Programming course at Bennett University**.

The project aims to make library study-space management more organised and efficient by allowing students to book study spots, manage breaks, and check out when they are finished.

It also provides staff with tools to identify unattended spots and analyse library usage.

## ✨ Features

### Student Features
- **Student Check-in:** Book an available study spot using a valid student ID.
- **Student Check-out:** Release an occupied spot when finished.
- **Group Booking:** Book Group Zone tables for groups of 2–6 people.
- **Break Management:** Step away temporarily and return within the permitted time.
- **Spot Availability:** View the current status of all study spots.
- **Input Validation:** Prevent invalid student IDs, unavailable bookings, and duplicate reservations.

### Staff Features
- **Automatic Abandoned Spot Detection:** Identify spots left unattended beyond the permitted break limit.
- **Grace Period:** Allow students additional time before a flagged spot can be released.
- **Manual Spot Release:** Release flagged spots with staff confirmation.
- **Usage Reports:** Analyse busiest hours, busiest zones, average stay duration, and occupancy events.
- **Configurable Settings:** Change break limits and grace periods.
- **Demo Clock:** Advance the program clock to test time-based features.

## 🛠️ Technologies Used

- **Python** – Core programming language.
- **CSV Module** – Reading and writing structured data.
- **File Handling** – Persistent storage of study spot information and usage records.
- **Exception Handling** – Managing file-related errors.
- **Python Data Structures** – Dictionaries and lists for managing spot information.

## 📂 Project Structure

```text
LRC-SeatSync/
│
├── seatsync.py       # Main Python program
├── spots.csv         # Current study spot information
├── usage_log.csv     # History of occupancy events
├── usage_report.txt  # Generated usage report
└── README.md         # Project documentation
```

## ▶️ How to Run

1. Clone or download this repository.
2. Make sure Python 3 is installed.
3. Open the project folder in a terminal.
4. Run the following command:

```bash
python seatsync.py
```

5. Follow the numbered menu options displayed in the terminal.

The program creates the default study spot data file automatically if `spots.csv` does not exist.

## 📚 Learning Outcomes

Through this project, we explored:

- Modular programming and functions.
- Conditional statements and loops.
- Lists and dictionaries.
- Input validation and error handling.
- File handling and CSV data storage.
- Time-based logic and automation.
- Integrating individual modules into a complete application.

## 👥 Team

Developed as a collaborative first-semester Python project at **Bennett University**.

- Vaishnavi Singh
- Aena Tariq
- Arnav Tyagi
- Siddhartha Singh

## 🎯 Future Scope

Potential improvements include:
- A graphical user interface.
- Database integration for more reliable data management.
- Student authentication.
- Real-time occupancy tracking.
- Improved analytics and usage visualisations.

---

**LRC SeatSync — Making study-space management smarter, one spot at a time.**

