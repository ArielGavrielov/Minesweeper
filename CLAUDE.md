# CLAUDE.md — AI Assistant Guide for Minesweeper

This file provides context for AI coding assistants working on this repository.

---

## Project Overview

A JavaFX desktop implementation of the classic Minesweeper game, written entirely in Java. The project is a simple, self-contained application with no external build system or dependency manager.

- **Author:** Ariel Gavrielov (2021)
- **License:** MIT
- **Language:** Java
- **GUI Framework:** JavaFX 11.0.1
- **Package:** `mines`

---

## Repository Structure

```
Minesweeper/
├── Main.java            # JavaFX Application entry point
├── Mines.java           # Core game logic (board, cells, mine placement)
├── MyController.java    # FXML controller (UI event handling, timer)
├── MinesTester.java     # Unit tests using a custom test framework
├── Minesweeper.fxml     # JavaFX UI layout definition
├── minesweeper.css      # Stylesheet for game buttons and cells
├── Resources/
│   ├── clock.png        # Clock icon displayed in header
│   ├── flag.png         # Flag icon for flagged cells
│   └── mine.png         # Mine icon shown on game over
├── README.md
└── LICENSE
```

There is **no Maven, Gradle, or any build configuration file**. Compilation and execution are done manually with `javac`/`java` or via an IDE (Eclipse/IntelliJ).

---

## Architecture

The codebase follows a clean separation of concerns:

### `Mines.java` — Game Logic
The core model. Has no dependency on the UI layer beyond holding `Button` references inside `Cell` (a coupling to note).

- **`CellStat` enum:** `Regular` | `Mine`
- **`Cell` (inner class):** Represents one board cell.
  - Tracks: `cellStat`, `isOpen`, `flag`, `nearMines`, and a JavaFX `Button` reference
  - Key methods: `open()`, `setFlag()`, `isMine()`, `getButton()`, `updateButtonText()`
  - `toString()` returns: `"."` (closed), `"F"` (flagged), `"X"` (mine), `" "` (empty), or digit (adjacent mine count)
- **`Mines` class (board):**
  - Constructor: `Mines(int height, int width, int numMines)` — validates dimensions (2–30) and mine count
  - `addMine(i, j)` — places a mine and increments `nearMines` on all adjacent non-mine cells
  - `addRandomMines(n)` — recursive random mine placement
  - `open(i, j)` — opens a cell; recursively floods open adjacent cells when `nearMines == 0`
  - `toggleFlag(x, y)` — toggles flag on a closed cell
  - `isDone()` — win condition: all non-mine cells open AND all mines flagged AND `flagCells == numMines`
  - `setShowAll(boolean)` — reveals entire board (used on game over and win)
  - `getBoard()` — returns the `Cell[][]` grid

### `MyController.java` — UI Controller
FXML controller bound to `Minesweeper.fxml`. Manages all user interaction and game lifecycle.

- **FXML-injected fields:** `gameBoard` (GridPane), `header` (HBox), `allBoard` (VBox), `reset` (Button), `pause` (Button), `minesInput`/`heightInput`/`widthInput` (TextFields), `counter` (Label), `minesLeft` (Label)
- **Game state flags:** `gameover`, `gamePaused`, `gameStart`
- **Timer:** `java.util.Timer` + `TimerTask` — ticks every second, updates the `counter` label; runs on the JavaFX thread via `Platform.runLater()`
- **`startGame()`** — reads input fields, creates a `Mines` instance, populates the `GridPane` with buttons from `Cell.getButton()`
- **`restartGame()`** — clears the board, resets timer and flags, calls `startGame()`
- **Mouse event handling (per button):**
  - **Primary click** — calls `m.open(row, col)`; if it returns `false` (mine hit), triggers game over alert and `setShowAll(true)`
  - **Secondary click (right-click)** — toggles flag; updates `minesLeft` counter; checks win if `minesLeft == 0`
  - First click starts the timer; pause resumes/restarts the timer

### `Main.java` — Entry Point
Standard JavaFX `Application` subclass. Loads `Minesweeper.fxml`, attaches the CSS, passes the `Stage` to the controller, and calls `startGame()`.

### `MinesTester.java` — Tests
Extends `util.Tester` (a custom utility, not JUnit). Tests are run via `main()` which calls `myTests()`.

---

## Game Rules & Constraints

| Setting        | Minimum | Maximum |
|----------------|---------|---------|
| Board height   | 2       | 30      |
| Board width    | 2       | 30      |
| Number of mines| 0       | `height * width - 1` |

**Win condition:** Every non-mine cell is opened AND every mine cell is flagged AND the flag count exactly matches the mine count.

**Lose condition:** A mine cell is opened via left-click.

---

## Key Design Notes

1. **`Cell` holds a `Button` reference** — game logic and UI are partially coupled inside `Mines.java`. The `updateButtonText()` method directly mutates JavaFX `Button` style classes and text. Be aware of this when refactoring.

2. **`open()` is recursive** — flooding open empty cells uses recursion. For very large boards with many empty cells, this could hit stack limits.

3. **`addRandomMines()` is recursive** — retries on collision. For boards with many mines, deep recursion is theoretically possible.

4. **Flag enforcement in UI** — the controller prevents flagging beyond the mine count (`minesLeft > 0` check), but `Mines.toggleFlag()` itself has no such guard.

5. **Timer threading** — the timer runs on a background thread and uses `Platform.runLater()` for UI updates. Cancelling the timer on window close is handled via `stage.setOnHiding()`.

6. **No commented-out `get()` method** — `Mines.java` contains a commented-out `get(int i, int j)` method (lines 219–227). This was an older accessor replaced by `Cell.toString()`.

7. **CSS cell coloring** — cells alternate colors using the `.btndiv` / `.btnundiv` CSS classes based on `(i+j) % 2 == 0`. Disabled (revealed) cells use tan/brown tones.

---

## Testing

Tests live in `MinesTester.java` (package `mines`) and depend on `util.Tester`.

To run tests (assuming both `mines` and `util` packages are on the classpath):

```bash
javac -cp . mines/MinesTester.java
java -cp . mines.MinesTester
```

**Published test cases:**

| Test           | Scenario                                         |
|----------------|--------------------------------------------------|
| `testMines1()` | 4×4 board, single mine at (0,0); open cascade   |
| `testMines2()` | 3×2 board, mine at (2,1); open blocked by mine  |
| `testMines3()` | 4×4 board, three mines; flags, cascade, showAll |

Test assertions use:
- `checkEqStr(object, expectedString, message)` — compares `toString()` output
- `check(condition, message)` — boolean assertion

---

## Building & Running

There is no build script. Use your IDE or compile manually with JavaFX on the module path:

```bash
# Compile (adjust JavaFX path as needed)
javac --module-path /path/to/javafx-sdk/lib \
      --add-modules javafx.controls,javafx.fxml \
      -d out \
      Main.java Mines.java MyController.java MinesTester.java

# Run
java --module-path /path/to/javafx-sdk/lib \
     --add-modules javafx.controls,javafx.fxml \
     -cp out mines.Main
```

---

## Development Conventions

- **Package:** All source files belong to the `mines` package.
- **Indentation:** Tabs used throughout.
- **Naming:** camelCase for methods and fields; PascalCase for classes.
- **No external dependencies** beyond JavaFX — keep it that way unless a build system is introduced.
- **FXML controller binding:** UI field names in `MyController.java` must match `fx:id` values in `Minesweeper.fxml`.
- **CSS class management:** Add/remove style classes via `b.getStyleClass().add()`/`.remove()` — do not replace the entire class list.

---

## Git Workflow

- **Main branch:** `master` (or `main` on the remote)
- **Feature branches:** Use the pattern `claude/<description>-<id>` for AI-assisted work
- Commit messages follow GitHub's default style (imperative, brief)

---

## Files to Avoid Modifying Carelessly

| File                  | Reason                                                      |
|-----------------------|-------------------------------------------------------------|
| `Minesweeper.fxml`    | `fx:id` attributes must stay in sync with `MyController.java` |
| `minesweeper.css`     | CSS class names are referenced by string in `Mines.java`    |
| `Mines.Cell.open()`   | Increments the shared `openCells` counter on the outer class |
| `Mines.isDone()`      | Win logic is subtle — flag count must equal mine count exactly |
