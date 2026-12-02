# Where Did I Keep That?

CS467 Capstone Project (Oregon State University, Fall 2026) - a home and office inventory tracking app.

Take a photo of an item, let AI fill in a name, description, and tags, and save it to a storage location. Each storage location gets a QR code you can print and stick on a bin, drawer, or shelf. Scanning it with your phone shows everything stored there.

## Features

- **User accounts:** register, log in, and log out. Each user only sees their own items and locations.
- **Add items from a photo:** Google Gemini suggests a name, description, and tags, which you can edit before saving. If the AI isn't available, the photo is still saved and you can type the details in.
- **Storage locations:** create, edit, and delete locations like "Garage Shelf" or "Desk Drawer."
- **Item management:** add items by photo or manually, edit them, move them between locations, and delete them.
- **Search and filter:** search by name, description, or tag, and filter by storage location.
- **QR codes:** download a QR code for each location. Scanning it with a phone on the same Wi-Fi opens a page listing that location's items.
- **Item status:** mark items as removed when you take them out and returned when you put them back.
- **Phone friendly:** pages are sized to fit phone screens.

## Tech Stack

- Python, Flask, and Jinja2 templates
- SQLite
- Google Gemini API (`gemini-3.5-flash-lite`) with Pydantic for structured responses
- Pillow for photo resizing and rotation
- qrcode for generating QR codes
- pytest for testing

## Getting Started

You need Python 3.11 or newer.
The commands below assume the virtual environment from SETUP.md is activated (`.venv\Scripts\activate` on Windows, `source .venv/bin/activate` on macOS/Linux).

### 1. Install the dependencies

Follow [SETUP.md](SETUP.md) to create a virtual environment and install the packages in `requirements.txt`.

### 2. Create a `.env` file

Copy `.env.example` to `.env` and fill in both values:

```
GEMINI_API_KEY=your-gemini-api-key
SECRET_KEY=any-random-string
```

- Get a free Gemini API key from [Google AI Studio](https://aistudio.google.com/). The free tier allows about 20 photo uploads per day.
- Generate a secret key with `python -c "import secrets; print(secrets.token_hex(16))"`. The app won't start without one.

### 3. Create the database

From the main project folder, run:

```
python -c "import sqlite3; c = sqlite3.connect('database/where_did_i_keep_that.db'); c.executescript(open('database/schema.sql').read()); c.close()"
```

See [database/README.md](database/README.md) for other ways to set it up.

### 4. Run the app

```
python app.py
```

Go to http://127.0.0.1:5000, create an account, add a storage location, and start adding items. If Windows Firewall asks about Python, click Allow so phones can connect.

### Scanning QR codes with a phone

Make sure your phone is on the same Wi-Fi network as the computer running the app. Click **Get QR Code** next to a location and scan the image with your phone's camera. The app automatically puts your computer's network address in the QR code, so no extra setup is needed.
