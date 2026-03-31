# 🖊️ Tablet — Logo-Style Drawing Application

A graphical, instruction-based drawing tablet built in C++ using the **SFML** library. Inspired by Logo turtle graphics, it lets users draw on a canvas by typing commands to move a cursor, change colors, draw shapes, and more — all in real time.

---

## 📖 About the Project

Tablet is a children's instruction-based drawing application developed as the **Final Project for Introduction to Computing (Fall 2023)**. A green triangular cursor sits at the center of a 700×700 window and responds to typed commands — moving, turning, drawing lines and circles, and saving/loading sessions to file.

---

## 🕹️ Commands

| Command | Example | Description |
|---|---|---|
| `fd` / `forward` | `fd 60` | Move forward and draw a line |
| `bk` / `backward` | `bk 60` | Move backward |
| `rt` | `rt 90` | Turn right (multiples of 30 or 45°) |
| `lt` | `lt 90` | Turn left (multiples of 30 or 45°) |
| `pu` | `pu` | Pen up — stop drawing |
| `pd` | `pd` | Pen down — resume drawing |
| `color` | `color RED` | Change pen color |
| `width` | `width 5` | Change pen width |
| `circle` | `circle 30` | Draw a circle of given radius |
| `cs` | `cs` | Clear screen and reset cursor |
| `repeat` | `repeat 4[fd 50 rt 90]` | Repeat commands N times |
| `save` | `save abc.txt` | Save last 100 commands to file |
| `load` | `load abc.txt` | Load and execute commands from file |

### 🎨 Supported Colors
`BLACK`, `WHITE`, `RED`, `GREEN`, `BLUE`, `YELLOW`, `MAGENTA`, `CYAN`, `ORANGE`, `PURPLE`

---

## ✨ Features

- 🖱️ **Real-time command input** — type commands directly into the window
- 🔺 **Graphical cursor** — green triangle that moves and rotates on the canvas
- ✏️ **Line drawing** — thickness-aware lines rendered as rectangles for clean edges
- ⭕ **Circle drawing** — outline circles drawn at cursor position
- 🔁 **Repeat loops** — execute multiple commands N times with `repeat N[...]`
- 🎨 **10 pen colors** and adjustable pen width
- 🖊️ **Pen up/down** — toggle drawing on or off
- 💾 **Save/Load** — persist and restore drawing sessions via text files
- 📜 **Command history** — last 10 commands displayed on screen
- ❌ **Error handling** — "Unknown command" and "Incomplete command" messages

---

## 🏗️ Implementation Details

| Component | Description |
|---|---|
| **Cursor** | `sf::ConvexShape` triangle, centered and rotated per turn |
| **Lines** | `sf::RectangleShape` with rotation for precise thickness |
| **Circles** | `sf::CircleShape` with transparent fill and colored outline |
| **Commands** | Stored in a 2D `char` array (`char commands[100][256]`) |
| **Repeat** | Parsed using `istringstream`, commands split and executed iteratively |
| **Save/Load** | File I/O via `ofstream`/`ifstream`, skips `save`/`load` on reload |

---

## 📁 Project Structure

```
Tablet/
├── main.cpp          # Full source code
├── arial.ttf         # Font file (required at runtime)
└── README.md
```

---

## ⚙️ Tech Stack

- **Language:** C++
- **Graphics Library:** SFML (Simple and Fast Multimedia Library)
- **Window Size:** 700 × 700 px
- **Font:** Arial (loaded at runtime)

---

## 🚀 Setup & Build

### Prerequisites
- [SFML](https://www.sfml-dev.org/download.php) installed
- `arial.ttf` in the same directory as the executable
- C++ compiler (g++, MSVC, etc.)

### Compile (Linux/Mac)

```bash
g++ -o tablet main.cpp -lsfml-graphics -lsfml-window -lsfml-system -std=c++11
```

### Compile (Windows with MinGW)

```bash
g++ -o tablet main.cpp -lsfml-graphics -lsfml-window -lsfml-system -std=c++11 -DSFML_STATIC
```

### Run

```bash
./tablet
```

---

## 👤 Author

**Abdul Moiz Khan**
**Roll No:** 23L-0527
**Course:** Introduction to Computing — Fall 2023
