# 👻 PacMan-Game-Qt-CPP

A classic Pac-Man game implementation developed using **C++17** and the **Qt Widgets** framework. This project showcases advanced features like multi-threading and a custom grid-based movement system.

---

## ✨ Key Features

* **Multi-threading:** Uses `std::thread` to handle animation, movement, and rendering in separate threads for smooth performance.
* **Grid-Based Movement:** Custom `GridPoint` structure for defined path navigation.
* **AI Implementation:** Random, yet path-aware, movement logic for ghosts.
* **OOP Design:** Modular architecture with dedicated classes for `PacMan`, `Ghost`, `Coin`, and `GamePanel`.

---

## 🛠️ Technologies Used

| Technology | Role |
| :--- | :--- |
| **C++17** | Core game logic and OOP. |
| **Qt Framework** | GUI development, graphics rendering (QPainter/QPixmap), and event management. |
| **std::thread** | Parallel processing for animation and movement loops. |

---

## 🚀 Getting Started

### Prerequisites
* C++ Compiler (GCC/MSVC)
* Qt SDK (Qt 5 or higher)

### Installation

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/YOUR_USERNAME/PacMan-Game-Qt-CPP.git](https://github.com/YOUR_USERNAME/PacMan-Game-Qt-CPP.git)
    cd PacMan-Game-Qt-CPP
    ```
2.  **Open in Qt Creator:** Load the **`FinalAP.pro`** project file.
3.  **Run:** Select the appropriate Build Kit and click **Run** (`Ctrl + R`).

---

## 📂 File Structure

| File | Description |
| :--- | :--- |
| `main.cpp` | Application entry point and `MainWindow` setup. |
| `gamepanel.cpp` | Central game logic, rendering, thread management, and key event handling. |
| `pacman.cpp` | PacMan's movement, animation state, and direction handling. |
| `ghost.cpp` | Ghost movement logic and simple random AI. |
| `FinalAP.pro` | Qt project configuration file. |
