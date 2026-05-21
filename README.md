# Corporate Expense Tracker using ESP32

## Project Overview
Corporate Expense Tracker is a PC-based C++ application that manages employee expense records using a CSV database. The ESP32 microcontroller acts as an office terminal and sends Employee IDs through serial communication for searching and managing expense records.

## Features
- Employee expense record management
- CSV/Excel database handling
- ESP32 serial communication
- Search employee records using unique ID
- Simple console-based interface in C++

## Technologies Used
- C++
- ESP32
- Serial Communication
- CSV Database
- Dev C++

## Files Included
- `main.cpp` → Main source code
- `expenses.csv` / Excel file → Employee expense database

## How It Works
1. ESP32 sends Employee ID to the PC application.
2. The C++ program receives the ID through serial communication.
3. The application searches employee expense data from the CSV database.
4. Records can be viewed and managed through the program.

## Author
Muhammad Ali Raza
