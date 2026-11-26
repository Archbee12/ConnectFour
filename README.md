# Connect Four Game

A browser-based Connect Four game built with **C# and Blazor** using the .NET framework. The game allows two players to take turns dropping colored pieces into a seven-column board. The first player to connect four pieces horizontally, vertically, or diagonally wins.

## Features

### Core Functionality
- Two-player gameplay.
- Interactive seven-column, six-row game board.
- Automatic detection of winning combinations.
- Tie detection when the board is full.
- Error messages for invalid moves.
- Game reset functionality.
- Customizable board and player piece colors through component parameters.

### Additional Features
- **Move History:** Records each successful move, including the player and the column where the piece was placed.
- **Consecutive Win Tracker:** Tracks consecutive wins for each player across multiple games and resets the opposing player's streak when a new winner emerges.

## Technologies Used

- C#
- Blazor
- .NET
- Razor Components
- HTML
- CSS

## Getting Started

### Prerequisites
- .NET SDK installed on your computer.
- Visual Studio Code.

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Archbee12/connectfour.git
   ```

2. Navigate into the project directory:

   ```bash
   cd connectfour
   ```

3. Restore dependencies:

   ```bash
   dotnet restore
   ```

4. Run the application:

   ```bash
   dotnet run
   ```

5. Open the local URL displayed in your terminal to play the game.

## How to Play

1. Two players take turns selecting a column.
2. Each piece drops into the lowest available position in that column.
3. The first player to connect four pieces in a row wins.
4. Select **Reset the game** to start another round.

**Deborah Sarah Okon**

GitHub: [Archbee12](https://github.com/Archbee12)
