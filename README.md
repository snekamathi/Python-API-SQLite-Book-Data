# Python API to SQLite – Book Data

## Project Overview

This project is developed using Python to retrieve book information from an external REST API and store the retrieved data in a local SQLite database.

The application fetches book details in JSON format, extracts the required information, stores it in a database, and displays the stored records.

## Features

- Fetch book information using a REST API.
- Process JSON responses using Python.
- Extract book title, author, and publication year.
- Store book information in an SQLite database.
- Retrieve and display stored book records.

## Technologies Used

- Python
- REST API
- JSON
- SQLite
- Requests Library

## Project Structure

```text
Python-API-SQLite-Book-Data/
│
├── README.md
├── books.db
├── data_retrieve.py
└── requirements.txt
```

## Installation

1. Install Python on your system.
2. Clone or download this repository.
3. Open the project folder in the terminal.
4. Install the required library:

```bash
pip install -r requirements.txt
```

## How to Run

Execute the following command:

```bash
python books.py
```

## Database

The application creates a local SQLite database named `books.db` and stores the retrieved book information in a table named `books`.

## Expected Output

The program displays the following information for each retrieved book:

- Title
- Author
- Publication Year

## Learning Outcomes

- Understanding REST API requests.
- Working with JSON data.
- Connecting Python with SQLite.
- Performing basic SQL operations.
- Retrieving and displaying database records.
