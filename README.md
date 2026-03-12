# The World of DOM: Project 2
## Interactive Color Changer 🎨

This project is a simple web application that demonstrates DOM manipulation by allowing users to change the background color of a specific element dynamically using a random color generator.

---

### 🚀 Features
* **Dynamic Styling:** Changes the background color of a box in real-time.
* **Hexadecimal Generation:** Uses a custom JavaScript function to generate random hex color codes.
* **Smooth Interactivity:** Listens for user clicks and updates the DOM immediately.
* **Responsive Layout:** Centered interface with clean CSS styling.

---

### 🛠️ Technologies Used
* **HTML5:** For the page structure.
* **CSS3:** For the visual styling and layout.
* **JavaScript (ES6):** For the color logic and DOM event handling.

---

### 📂 Project Structure
1.  **`index.html`**: Sets up the container, the heading, the color-box div, and the action button.
2.  **`style.css`**: Handles the layout centering, the box dimensions ($300px \times 300px$), and button aesthetics.
3.  **`script.js`**: 
    * Waits for `DOMContentLoaded` to ensure the UI is ready.
    * Targets elements via `document.getElementById`.
    * Contains the `getRandomColor()` function logic.

---

### ⚙️ How to Run
1.  **Clone the files** or copy the code into a folder on your computer.
2.  Ensure all three files (`index.html`, `style.css`, and `script.js`) are in the same directory.
3.  Open `index.html` in any modern web browser.
4.  Click the **"Change Color"** button to see the magic happen!

---

### 🧠 Logic Overview
The core of the interactivity lies in the `getRandomColor` function, which builds a string starting with `#` and appends six random characters from the hexadecimal set: 
`0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, B, C, D, E, F`.
