# 📱 2D Array Numpad in C

A beginner-friendly C program that demonstrates the concept of **2D arrays** by simulating a classic phone numpad layout using a character array.

---

## 📁 Project Structure

```
├── main.c       # Source code
├── main.exe     # Compiled executable (Windows)
└── README.md    # Project documentation
```

---

## 💡 What It Does

Declares a 2D character array representing a phone numpad and prints it row by row using nested `for` loops.

**Output:**
```
1 2 3
4 5 6
7 8 9
* 0 #
```

---

## 🧠 Concepts Covered

| Concept | Description |
|---|---|
| 2D Arrays | `char array[][cols] = {{...}, {...}}` syntax |
| Nested Loops | Outer loop for rows, inner loop for columns |
| `printf()` | Formatted character output using `%c` |
| Array Indexing | Accessing elements via `array[i][j]` |

---

## ⚙️ How to Compile & Run

### Windows
```bash
gcc main.c -o main.exe
main.exe
```

### Linux / macOS
```bash
gcc main.c -o main
./main
```

---

## 👩‍💻 Author

**Makkena Vennela**  
PACE Institute of Technology & Sciences
B.Tech – Artificial Intelligence & Data Science (2024–2028)
