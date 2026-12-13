# Music Library System

A Python object-oriented programming (OOP) application that models a music library using a `Song` class. Whenever a new song is created, the class automatically tracks individual song details as well as library-wide statistics across all instances.

## Features

- **Song Creation:** Stores `name`, `artist`, and `genre` attributes for each song instance.
- **Total Song Tracking:** Automatically increments `Song.count` each time a new song is added.
- **Unique Artists & Genres:** Maintains deduplicated lists of all artists (`Song.artists`) and genres (`Song.genres`) in the library.
- **Frequency Counts:** Tracks the total number of songs per genre (`Song.genre_count`) and per artist (`Song.artists_count`) using dictionaries.

## Project Structure

```text
├── lib/
│   └── song.py          # Song class definition, class attributes, and class methods
├── testing/             # Pytest test suite
├── images/
│   └── tests_passing.png
└── README.md
```

## Setup & Usage

1. **Clone the repository:**
   ```bash
   git clone <your-repo-url>
   cd <your-repo-folder>
   ```

2. **Install dependencies (if applicable):**
   ```bash
   pip install pytest
   ```

3. **Run the test suite:**
   ```bash
   pytest
   ```

## Test Results

![Passing Tests](tests_passing.png)