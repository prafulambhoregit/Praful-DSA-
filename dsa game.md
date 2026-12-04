# Cross Me — Bridge Crossing Challenge (DSA Game)

Interactive implementation of **Game 5: Cross Me (Bridge Crossing Challenge)** built with custom Java data structures (**Linked-List FIFO Queue** + **Array LIFO Stack**), full **CRUD** operations, a menu-driven console CLI, and an animated **Web UI** served on `http://localhost:8080`.

## Data Structures Implemented (From Scratch)
- **Queue (Singly Linked List, FIFO)**: `src/crossme/PersonQueue.java` — `enqueue`, `dequeue`, `peekFront`, `deleteById`, `updateById`, `findById`.
- **Stack (Fixed-Capacity Array, LIFO)**: `src/crossme/PersonStack.java` — `push`, `pop`, `peek`, `deleteById`, `updateById`, `findById`.
- **Game Engine + CRUD**: `src/crossme/CrossMeGame.java` — bridge health (`100%`), normal (`5%` damage, `+10` pts) & heavy (`50%` damage, `+20` pts) crossings, `+50` efficient stack bonus, win/collapse detection, and Create/Read/Update/Delete operations.

## How to Run

### 1. Web UI (Browser on `http://localhost:8080`)
Double-click `play.bat` or run:
```powershell
.\play.bat
```
Then open `http://localhost:8080` in your browser.

### 2. Menu-Driven Console CLI
```powershell
.\play-cli.bat
```

### 3. Automated Test Suite (72 assertions)
```powershell
.\test.bat
```
