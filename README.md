# 1v1 Chess Game

A classic 1v1 Chess game built from scratch using vanilla web technologies (HTML, CSS, and JavaScript). 

This project was built to learn and practice DOM manipulation, event handling, and implementing complex game logic such as piece movement patterns and board state tracking.

## 🚀 Features

*   **Interactive Chess Board**: A fully responsive chess board with alternating light and dark squares.
*   **Piece Movement Logic**: Implements custom movement rules for different chess pieces (King, Queen, Rook, Bishop, Knight, Pawn).
*   **Move Highlighting**: Visually highlights possible valid moves when a piece is selected.
*   **Turn-based Gameplay**: Supports 1v1 local play.
*   **Custom UI**: Beautiful custom CSS styling with hover effects, shadows, and selected piece highlights.
*   **SVG Assets**: Uses crisp, scalable vector graphics for all chess pieces.

## 🛠️ Technologies Used

*   **HTML5**: Structure of the chess board and cell grid.
*   **CSS3**: Styling, grid layout, colors, piece animations, and interactive highlights (using `box-shadow` and `filter`).
*   **JavaScript (ES6)**: Game logic, coordinate mapping, DOM manipulation, movement patterns calculation, and click event handling.

## 📁 Project Structure

*   `index.html`: The main entry point containing the game board grid and initial piece layout.
*   `chess.css`: Contains all styles including board layout (CSS Grid), piece styling, and interactive state classes (like `.possibleMove`, `.selectedDark`).
*   `chess.js`: The core logic engine handling piece selection, movement validation, and board state.
*   `chessPieces/`: Directory containing the SVG files for all the chess pieces.

## 🎮 How to Play

1.  Clone or download this repository.
2.  Open `index.html` in any modern web browser.
3.  Click on any piece to select it and see its possible valid moves highlighted.
4.  Click on a highlighted cell to move the piece.
5.  Play locally with a friend!

## 🧠 Future Improvements

*   Implement special moves: Castling, En Passant, and Pawn Promotion.
*   Add check and checkmate detection.
*   Add a game over screen and restart button.
*   Implement move history/notation (PGN).
