# Java Sudoku Engine

This project implements a Sudoku game logic using a custom Object-Oriented structure. Unlike traditional 2D array implementations, this engine uses a dynamic `List`-based approach with specific rules for cell immutability and initialization via command-line arguments.

## 🏗 Data Structure

The board is represented as a Matrix of Objects, specifically a `List<List<Space>>`.

### Column-Major Orientation
The data structure follows a **Column-First** orientation:
* The **outer** `List` represents the **Columns** (X-axis).
* The **inner** `List` represents the **Rows** (Y-axis).

**Access Pattern:**
To access a specific cell at position $(x, y)$ (Column $x$, Row $y$):
```java
// board.get(Column_Index).get(Row_Index)
Space cell = board.get(x).get(y);
```
**The Space Class**

Each cell in the grid is an instance of the Space class, containing:
- value (Integer): The number currently in the cell (1-9).

- fixed (Boolean): Determines if the value is a starter preset.

  - true: The value is part of the puzzle definition and cannot be changed.

  - false: The value is mutable (user input).

---

## ⚙️ Configuration & Setup

The game state is initialized via Command Line Arguments (args) passed to the main execution method. 
These arguments act as "presets" to populate the board before the game starts.


**Argument Format**

Each argument string must follow this strict pattern:

```
column,row;value;fixed
```


There's a model you can configure your IDE to run the game 
```
0,0;4,false 1,0;7,false 2,0;9,true 3,0;5,false 4,0;8,true 5,0;6,true 6,0;2,true 7,0;3,false 8,0;1,false 0,1;1,false 1,1;3,true 2,1;5,false 3,1;4,false 4,1;7,true 5,1;2,false 6,1;8,false 7,1;9,true 8,1;6,true 0,2;2,false 1,2;6,true 2,2;8,false 3,2;9,false 4,2;1,true 5,2;3,false 6,2;7,false 7,2;4,false 8,2;5,true 0,3;5,true 1,3;1,false 2,3;3,true 3,3;7,false 4,3;6,false 5,3;4,false 6,3;9,false 7,3;8,true 8,3;2,false 0,4;8,false 1,4;9,true 2,4;7,false 3,4;1,true 4,4;2,true 5,4;5,true 6,4;3,false 7,4;6,true 8,4;4,false 0,5;6,false 1,5;4,true 2,5;2,false 3,5;3,false 4,5;9,false 5,5;8,false 6,5;1,true 7,5;5,false 8,5;7,true 0,6;7,true 1,6;5,false 2,6;4,false 3,6;2,false 4,6;3,true 5,6;9,false 6,6;6,false 7,6;1,true 8,6;8,false 0,7;9,true 1,7;8,true 2,7;1,false 3,7;6,false 4,7;4,true 5,7;7,false 6,7;5,false 7,7;2,true 8,7;3,false 0,8;3,false 1,8;2,false 2,8;6,true 3,8;8,true 4,8;5,true 5,8;1,false 6,8;4,true 7,8;7,false 8,8;9,false
```


Then, run the application, compile and execute the `br.com.dio.UIMain` class.

