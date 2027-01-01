# KE1-CC-CHECKER

KE1-CC-CHECKER is an advanced credit card validator tool designed to simulate the process of validating credit card numbers using the Luhn algorithm with BIN/IIN detection and comprehensive verification. This project is for educational purposes only and should not be used for any illegal activities.

## Features

- Check multiple credit card numbers simultaneously (format: `number|month|year|cvv`)
- Categorize results into Valid, Live, and Dead statuses
- Simulated charging amounts for each card
- Copy results to clipboard
- Responsive design for various screen sizes supporting dark and light themes
- Luhn Algorithm Implemented
- Checks Amex, Visa, MasterCard, and more

## Technologies Used

- HTML5
- CSS3
- JavaScript (ES6+)

---

## Local Setup & Installation

Since KE1-CC-CHECKER is a pure client-side static web application, no complex backend setup, database configuration, or build steps are required. You can run it locally within minutes using any of the methods below.

### Prerequisites

- A modern web browser (Google Chrome, Mozilla Firefox, Microsoft Edge, Safari, etc.)
- (Optional) Python 3.x or Node.js (if you wish to run a local static HTTP server rather than opening the file directly).

### Steps to Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/KE1-CC-CHECKER.git
   cd KE1-CC-CHECKER
   ```

2. **Open the application:**

   * **Method A: Direct Browser Opening (Easiest)**
     Simply double-click `index.html` in your file explorer, or drag and drop `index.html` into your web browser window.

   * **Method B: Using Python HTTP Server**
     If you have Python installed, you can serve the directory locally:
     ```bash
     python3 -m http.server 8000
     ```
     Then open your browser and navigate to: `http://localhost:8000`

   * **Method C: Using Node.js (`npx serve`)**
     If you have Node.js installed, you can use `serve`:
     ```bash
     npx serve .
     ```
     Then open the provided local URL in your browser.

## Disclaimer

This tool is for educational purposes only. The developers are not responsible for any misuse or damage caused by this program. Users are solely responsible for any actions taken using this software.
