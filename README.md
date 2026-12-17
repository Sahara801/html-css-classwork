# 🌐 Sahara's Web Technology Lab Project

This is a clean and simple Web Technology lab website created by **Sahara Nagarkoti**.

---

## 📁 Pages Included

1. **`home.html`** — Homepage with a top navigation bar, slider banner, a flexbox container with product boxes, and a footer.
2. **`register.html`** — An all-in-one registration page that also includes login with a quick toggle button, plus JavaScript form validation.
3. **`login.html`** — Member login page with password show/hide toggle and JavaScript form validation.
4. **`contactus.html`** — Contact page with name, email, and message inputs, plus a direct link to Gmail.
5. **`style.css`** — External stylesheet styling the navbar, slider, forms, and layout.
6. **`pomodoro.html`** — A simple Pomodoro timer built with HTML, CSS, and JavaScript in one file ([View code](https://github.com/Sahara801/html-css-classwork/blob/main/pomodoro.html) | [Live link](https://sahara801.github.io/html-css-classwork/pomodoro.html)). Has 25-minute Focus and 5-minute Break modes, Start/Pause/Reset buttons, and plays a soft chime when the timer ends.
7. **`calculator.html`** — A scientific calculator built with HTML, CSS Grid, and JavaScript in one file ([View code](https://github.com/Sahara801/html-css-classwork/blob/main/calculator.html) | [Live link](https://sahara801.github.io/html-css-classwork/calculator.html)). Supports basic arithmetic, brackets, percentages, base-10 logarithm (`log`), square root (`√`), and exponents (`^`).

---

## 🍅 Pomodoro Timer Explanation (`pomodoro.html`)

- **URL**: https://github.com/Sahara801/html-css-classwork/blob/main/pomodoro.html
- **Live Demo (if GitHub Pages is enabled)**: https://sahara801.github.io/html-css-classwork/pomodoro.html
- **How it works**:
  - Uses semantic HTML (`<main>`, `<section>`) with Flexbox for centering the timer card on any screen.
  - Uses CSS classes (`.mode-btn`, `.active`, `.controls`) for reusable styling and IDs (`#time`, `#toggle`, `#reset`) for JavaScript actions.
  - JavaScript runs a `setInterval` countdown every second, updates both the `MM:SS` display and browser tab title, and uses the Web Audio API to play a soft chime when the timer reaches `00:00` before switching between Focus (`25:00`) and Break (`05:00`).

---

## 🧮 Calculator Explanation (`calculator.html`)

- **URL**: https://github.com/Sahara801/html-css-classwork/blob/main/calculator.html
- **Live Demo (if GitHub Pages is enabled)**: https://sahara801.github.io/html-css-classwork/calculator.html
- **How it works**:
  - Uses CSS Flexbox on `body` to center the calculator and a 4-column **CSS Grid** (`grid-template-columns: repeat(4, 62px)`) inside `.calc` for the button layout, with `#screen` spanning all 4 columns (`grid-column: span 4`).
  - Uses hover transitions and green glow effects (`.calc:hover`, `button:hover`, `.equal`) for interactive styling.
  - JavaScript handles button input (`press`), single-character delete (`backspace` / `C`), full clear (`clearScreen` / `clr`), and expression evaluation (`calculate`), converting `log(`, `√(`, `^`, and `%` into JavaScript `Math` operations, rounding floating-point quirks, and displaying `Error` on invalid input.

---

## 🔐 Form Validation (`login.html` & `register.html`)

Instead of relying only on default browser popups, I added JavaScript validation to both the login and registration forms so error messages show right below each input field.

- **How I did it**:
  - Added `onsubmit="return validateLoginForm()"` (and `validateRegisterForm()` for registration) along with `novalidate` on the `<form>` tags so my JavaScript functions run on submit.
  - Added `<span id="..._error" class="error-msg"></span>` elements under each input and styled `.error-msg` in `style.css` using `--error`.
  - In `validateLoginForm()`, I read and `.trim()` the username and password values, clear old error messages, and show `"Please enter username"` or `"Please enter password"` if either is empty (returning `false` to stop submission).
  - In `validateRegisterForm()`, I check username, email (non-empty and valid format), password, whether a `gender` radio button is selected, and whether the terms checkbox (`#reg_terms`) is checked.

---

## 📖 Web Technology Theory Notes

### 1. Basic HTML Structure
- **`<!DOCTYPE html>`**: Tells the browser to render the page using the modern HTML5 standard.
- **`<html>`**: The root element of an HTML document.
- **`<head>`**: Contains metadata, page title (`<title>`), and linked stylesheets (`<link>`).
- **`<body>`**: Contains all visible content displayed on the web page.

### 2. Block vs. Inline Elements
- **Block Elements** (e.g., `<div>`, `<h1>`-`<h6>`, `<p>`, `<form>`):
  - Always start on a new line.
  - Take up the full width available by default.
- **Inline Elements** (e.g., `<span>`, `<a>`, `<label>`, `<b>`, `<i>`):
  - Do not start on a new line.
  - Only take up as much width as their content needs.

### 3. HTML Forms & Inputs
- **`<form action="process.php" method="post">`**:
  - `action`: The file or server endpoint that handles the submitted data.
  - `method="post"`: Sends data securely inside the HTTP request body (ideal for passwords and sensitive information).
  - `method="get"`: Attaches data to the URL query string (not suitable for passwords).
- **Input Types**:
  - `type="text"`: Single-line text input.
  - `type="password"`: Masked characters for security.
  - `type="email"`: Input with built-in email format checking.
  - `type="radio"`: Allows the user to select only ONE option from a group (e.g. Male, Female, Other with matching `name="gender"`).
  - `type="checkbox"`: Allows the user to select zero, one, or MULTIPLE independent options (e.g. Reading, Coding, Music, Agree to terms).
  - `type="submit"`: Button to submit the form data.

### 4. CSS Selectors & Layout
- **Element Selector** (`body`, `a`, `footer`): Styles all instances of that HTML tag.
- **ID Selector** (`#nav_bar`, `#login_form`, `#aboutus`): Styles one unique element with matching `id`. High priority.
- **Class Selector** (`.container`, `.product`, `.slider`): Reusable styling for multiple elements with matching `class`.
- **Pseudo-class (`:hover`)**: Applies styles when the mouse hovers over an element (e.g., `#nav_bar a:hover`).
- **Flexbox (`display: flex`)**:
  - `justify-content`: Centers or aligns items horizontally.
  - `align-items`: Centers items vertically.
  - `gap`: Adds clean space between flex children.

---

## 💻 How to Run Locally

Double-click `home.html` or open any `.html` file directly in your web browser (Chrome, Edge, Firefox).
