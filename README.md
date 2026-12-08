# Task Manager 📝

A browser-based task management application built with HTML, CSS, and vanilla JavaScript. It helps users organize tasks, set priorities and due dates, track productivity, and stay focused.

## Features

- Add tasks with a title, priority, category, and optional due date.
- Mark tasks as completed or delete them.
- Search tasks by title, category, or priority.
- View total, completed, and pending task counts.
- Track completion percentage and weekly activity.
- Get a suggested task based on priority and creation time.
- Use a 25-minute Focus Mode countdown.
- See motivational messages after adding tasks.
- Save tasks in browser `localStorage`.

## Technologies Used

- HTML5
- CSS3
- Vanilla JavaScript
- Browser Local Storage

## Project Structure

```text
task-manager/
├── task-manager.html
└── README.md
```

## Getting Started

### Run locally

1. Download or clone this repository.
2. Open `task-manager.html` in a modern web browser.

No package installation or backend server is required.

### Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd <YOUR_REPOSITORY_FOLDER>
```

Then open `task-manager.html` in your browser.

## How to Use

1. Enter a task title.
2. Select a priority: Low, Medium, or High.
3. Add a category and optional due date.
4. Click **Add Task**.
5. Mark tasks complete using the checkbox.
6. Use **Focus** to start a 25-minute focus session.
7. Search tasks using the search field.
8. Delete tasks you no longer need.

## Data Storage and Limitations

Tasks are stored in the current browser's `localStorage`. They are not synchronized across devices or browsers. Clearing browser site data may delete saved tasks. The supplied project does not include a backend, user accounts, or cloud storage.

## Future Improvements

- Edit existing tasks.
- Add recurring tasks and reminders.
- Export and import task lists.
- Add cloud synchronization and user accounts.
- Add automated tests.
