# 🖩 Digital Calculator (Python Tkinter)

A modern **Digital Calculator** built using **Python** and **Tkinter**. The application provides a simple graphical interface for performing basic arithmetic operations along with additional features like square, square root, percentage calculations, real-time clock, keyboard support, and calculation history.

---

## 📌 Features

- ➕ Addition
- ➖ Subtraction
- ✖ Multiplication
- ➗ Division
- 🟰 Instant calculation
- 🟦 Square (x²)
- √ Square Root
- % Percentage
- ⌫ Backspace
- 🧹 Clear Screen
- 🕒 Live Date & Time Display
- 📜 Calculation History
- 🗑 Clear History
- ⌨ Keyboard Support

---

## 🛠 Technologies Used

- Python 3
- Tkinter (GUI)
- Math Module
- Datetime Module

---

## 📂 Project Structure

```
DigitalCalculator/
│
├── calculator.py
├── history.txt
└── README.md
```

---

## ▶️ How to Run

### Step 1
Install **Python 3** from:

https://www.python.org/downloads/

### Step 2

Clone or download this repository.

### Step 3

Navigate to the project folder.

### Step 4

Run the application:

```bash
python calculator.py
```

or

```bash
py calculator.py
```

---

## ⌨ Keyboard Shortcuts

| Key | Function |
|------|----------|
| 0-9 | Numbers |
| + | Addition |
| - | Subtraction |
| * | Multiplication |
| / | Division |
| . | Decimal |
| Enter | Calculate |
| Backspace | Delete Last Character |
| Esc | Clear Screen |

---

## 📜 History

Every successful calculation is automatically saved in **history.txt** with the date and time.

Example:

```
20-06-2026 14:35:12 : 10+5 = 15
20-06-2026 14:36:40 : √(81) = 9.0
```

The application also allows users to clear the history with a single click.

---

## 📷 Application Features

- Dark-themed interface
- Real-time clock
- Easy-to-use buttons
- Keyboard support
- Persistent calculation history
- Error handling for invalid expressions

---

## 📦 Python Modules Used

```python
tkinter
datetime
math
```

No external libraries are required.

---

## 🚀 Future Improvements

- Scientific calculator functions
- Memory operations (M+, M-, MR, MC)
- Trigonometric functions
- Themes (Light/Dark Mode)
- Calculation export (PDF/CSV)
- Improved expression parser (replace eval())
- Responsive window layout

---

## ⚠ Note

This calculator currently uses Python's `eval()` function to evaluate expressions. While it is suitable for learning and local use, a safer expression parser is recommended for production applications.

---

## 👨‍💻 Author

Developed by Yedduladoddi lakshmi
B.Tech – CSE (Artificial Intelligence)
---

## 📄 License

This project is open-source and available for educational and personal use.