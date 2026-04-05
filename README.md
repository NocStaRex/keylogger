# 🔑 Python Keylogger (Educational Project)

A simple Python-based keylogger that captures keyboard events and logs them into JSON and text files. Includes a minimal Tkinter GUI to start logging.

> ⚠️ For educational use only.

---

## ✨ Features

- Capture keyboard events:
  - Key Press
  - Key Hold
  - Key Release
- Save logs in:
  - `logs.json` (structured data)
  - `log.txt` (readable text)
- Simple GUI with start button
- Real-time logging

---

## 🛠️ Tech Stack

- Python 3  
- pynput (keyboard listener)  
- tkinter (GUI)  
- json (data storage)  

---

## 📁 Project Structure
keylogger/
│
├── keylogger.py # Main application
├── logs.json # JSON output
├── log.txt # Text output
└── README.md


---

## ⚙️ Installation

```bash
pip install pynput

▶️ Usage

python keylogger.py

Launch the app
Click Start Keylogger
Begin typing
Logs will be saved automatically

📝 Output Example

logs.json

{"Pressed": "a"}, {"Held": "a"}, {"Released": "a"}

log.txt

hello world

⚠️ Disclaimer

This project is intended for:

Learning purposes
Understanding event handling
Practicing file and GUI operations

Do not use it for unauthorized monitoring.
