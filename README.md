# 📚 Library Management System

A lightweight, command-line Library Management System written in Python. It allows librarians to manage book inventories, issue books to members, and track returns with automatic data persistence using JSON.

## ✨ Features

* **Add New Books:** Store books with a unique Book ID, title, and author name.
* **View Inventory:** Display a formatted table of all books along with their real-time availability status.
* **Issue Books:** Assign available books to library members.
* **Return Books:** Process book returns and update availability immediately.
* **Persistent Storage:** Automatically saves all records locally in `library_data.json` so data is preserved between sessions.

## 🛠️ Tech Stack

* **Language:** Python 3.x
* **Storage:** JSON (Standard `json` and `os` modules—zero external dependencies required)

## 🚀 Getting Started

### Prerequisites
* Python 3.6 or higher installed on your system.

### Installation & Usage

1. **Clone the repository**
   ```bash
   git clone https://github.com<your-username>/library-management-system.git
   cd library-management-system
   ```

2. **Run the program**
   ```bash
   python library.py
   ```

## 📂 Project Structure

```text
library-management-system/
├── library.py          # Main application source code
├── library_data.json   # Auto-generated file storing book records
└── README.md           # Project documentation
```

## 📄 License

This project is licensed under the MIT License.
