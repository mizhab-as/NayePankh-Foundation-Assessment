# NayePankh Foundation - Frontend Development Internship Task

A modern, highly interactive, and fully responsive landing page developed for **NayePankh Foundation** as part of the Front-End Development Internship selection task.

This project was built from scratch using clean, semantic markup, custom styling, and vanilla JavaScript to provide a premium user experience with features like a dark/light mode toggle, dynamic sponsorship calculator, and animated statistics.

---

## 🌟 Core Features

- **🌓 Toggleable Dark Mode**: Smooth transition between light and dark themes, with automatic user preference caching via `localStorage`.
- **🍲 Dynamic Sponsorship Calculator**: An interactive range slider and preset buttons that immediately calculate the real-world impact of a donation (meals provided, school kits funded, or sanitary hygiene packs distributed).
- **📈 Animated Statistics Counter**: A scroll-triggered counter that counts up to target values (e.g., 50,000+ meals) when the impact section enters the screen viewport.
- **📱 Responsive Layout & Mobile Drawer**: Tailored layout grids that stack on smaller viewports and a custom hamburger menu that slides open a mobile navigation panel.
- **🛡️ Custom Toast System**: Micro-interactions for form submissions (Donations and Volunteer Registration) displaying toast alerts.
- **♿ Accessibility**: Structured using semantic HTML5 elements (`<header>`, `<main>`, `<section>`, `<footer>`) with correct ARIA label attributes.

---

## 📂 Repository Structure

```text
nayepankh-webpage/
│
├── assets/
│   └── hero_banner.png    # Custom vector illustration for the hero section
│
├── index.html             # Semantic markup shell and layout sections
├── styles.css             # Theme variables, responsive layouts, and animations
├── app.js                 # Theme caching, tabs, calculator, and observers
└── README.md              # Project documentation
```

---

## 🛠️ Technologies Used

- **HTML5**: Semantic tags, custom SVG shapes, and accessibility markers.
- **CSS3**: Variables for custom themes, CSS Grid, Flexbox, Keyframes, and media queries.
- **Vanilla JavaScript (ES6)**: DOM manipulation, event triggers, Intersection Observer API, and `localStorage`.

---

## 🚀 Implementation Steps

The development of this project followed a structured frontend workflow:

1. **Research & Concept Mapping**:
   - Researched NayePankh Foundation's primary initiatives (Hunger Relief, Quality Education, Menstrual Hygiene, and Clothing Drives).
   - Designed a color palette built around a primary deep brand blue, using soft teal accents and gold highlights to evoke trust, youthfulness, and hope.

2. **Core Layout Setup (`index.html`)**:
   - Built a semantic layout division containing the Header, Hero, About Us, Initiatives, Impact Stats, Get Involved Hub (tabs for Donation & Volunteer forms), FAQs, and Footer.
   - Used custom inline SVG paths instead of external icon bundles to guarantee lightning-fast load times and consistent rendering.

3. **Design System & Themes (`styles.css`)**:
   - Configured custom CSS properties (`:root` and `[data-theme="dark"]`) to manage backgrounds, borders, shadow depths, and fonts.
   - Built responsive styles using a mobile-first philosophy, utilizing layout breakpoints to adapt elements from wide grids down to stacked layouts.

4. **Logical Handlers & Animations (`app.js`)**:
   - Handled theme switching using `documentElement.setAttribute` and cached user preferences to ensure consistency on page refresh.
   - Configured an `IntersectionObserver` to trigger statistics counter increments when the user reaches the impact grid.
   - Programmed the dynamic sponsorship calculator by mapping custom slider inputs and presets directly to unit procurement costs (₹25 per meal, ₹125 per pad pack, ₹1000 per school kit).

5. **Local Verification**:
   - Tested form inputs, layout breakpoints, and cross-browser consistency.
   - Refined the keyboard navigation structure to ensure buttons and forms are fully focusable.

---

## 💻 How to Run Locally

Since this is a client-side vanilla application, you do not need to install external packages or compile any scripts.

### Option A: Open directly in browser
1. Clone or download the repository.
2. Navigate to the project root directory.
3. Double-click the `index.html` file to launch it in your preferred web browser.

### Option B: Run a local server
If you have Python installed, you can serve the files locally:
1. Open your terminal/command line in the project folder.
2. Run the command:
   ```bash
   python -m http.server 8000
   ```
3. Open your browser and go to `http://localhost:8000`.

---

## 📄 Licensing & Affiliation
This project was created purely as a selection task submission for the NayePankh Foundation internship program. All brand names, logos, and organization initiatives belong to **NayePankh Foundation**.
