# StudyFlow — Week 2 Front-End Application

A responsive student productivity web application built using **HTML5, CSS3 and Vanilla JavaScript**. It includes three connected views: Overview (landing page), My Dashboard, and Task Details.

## Features
- Responsive desktop, tablet and mobile layout.
- Three interconnected pages with sidebar navigation.
- Dashboard statistics and completion progress visualisation.
- Add, edit, delete and complete tasks.
- Search tasks and filter by All / In progress / Completed.
- Task categories, priority levels, due dates and descriptions.
- Browser `localStorage` persistence (tasks remain after refresh on the same browser).
- Light/dark theme toggle.
- Form validation, accessible labels, keyboard Escape to close modal, and status feedback.

## Technologies and design approach
- **HTML5:** semantic page structure, forms, buttons, navigation and accessible labels.
- **CSS3:** CSS variables, Grid, Flexbox, media queries, reusable utility styles and a dark theme.
- **JavaScript (ES6):** modular functions, event listeners, array methods, template rendering and localStorage.
- **Design pattern:** a simple state-driven UI. The `tasks` array is the single source of truth; `render()` updates the visible UI after every change.
- No external JavaScript framework or backend is required. Google Fonts are loaded online; the app itself runs locally.

## Project structure
```text
Week2_Frontend_Application/
├── index.html
├── README.md
├── css/
│   └── style.css
└── js/
    └── app.js
```

## Run locally
### Option 1 — Open directly
1. Extract the ZIP file.
2. Open the extracted `Week2_Frontend_Application` folder.
3. Double-click `index.html`.
4. The app opens in your default browser.

### Option 2 — VS Code (recommended)
1. Extract the ZIP.
2. Open the folder in Visual Studio Code.
3. Install the **Live Server** extension if it is not already installed.
4. Right-click `index.html` and select **Open with Live Server**.
5. The app opens in your browser. Save changes to refresh automatically.

## How to test
1. Open Overview and use **Explore dashboard** to navigate to the dashboard.
2. Click **Add new task** and create a task with a title, category, priority and due date.
3. Open **Task details** and verify that the new task appears.
4. Use the checkbox to mark it complete; check the dashboard progress.
5. Use Edit to change the task and Delete to remove it.
6. Test the All tasks, In progress and Completed filters.
7. Search for a task by title or category.
8. Refresh the browser and confirm tasks are still saved.
9. Toggle the theme and test the layout at mobile width (e.g. 375px).

## Notes / scope
This is a front-end demonstration. Task data is stored in the browser's localStorage, not a remote database, and there is no authentication or live back-end API. This is appropriate for demonstrating front-end interactions and state handling. A real deployment could connect the UI to REST API endpoints.

## Author
Prepared as a Week 2 Front-End Application Development task.
