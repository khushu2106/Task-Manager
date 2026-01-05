📝 Task Manager Web App

A simple and interactive Task Manager (Todo App) built using HTML, CSS, and JavaScript.
This project helps users add, edit, complete, and delete tasks, with data stored using Local Storage so tasks remain saved even after refreshing the page.

🚀 Features
➕ Add new tasks
✏️ Edit tasks by clicking on them
✅ Mark tasks as completed using checkbox
🗑️ Delete all tasks at once
💾 Tasks stored in browser Local Storage
🔢 Live task counter
⌨️ Press Enter key to add tasks
📱 Responsive structure (CSS based)

🛠️ Technologies Used

HTML5 – Structure of the app
CSS3 – Styling and layout
JavaScript (Vanilla JS) – Logic and functionality
Local Storage – Data persistence

📂 Project Structure
Task-Manager/
│
├── index.html
├── style.css
├── script.js
└── README.md

⚙️ How It Works

Tasks are stored as an array of objects in localStorage

Each task contains:

text → task description
disabled → completion status
On page load, tasks are fetched from local storage and displayed
Any change (add, edit, toggle, delete) updates local storage automatically

🧠 JavaScript Functionalities

addTask() → Adds a new task
displayTasks() → Displays all tasks
editTask(index) → Edits an existing task
toggleTask(index) → Marks task as complete/incomplete
deleteAllTasks() → Clears all tasks
saveToLocalStorage() → Saves data persistently

👩‍💻 Author

Khushbu Gupta
BCA Student | Learning Web Development
Focused on building practical frontend projects

📌 Future Improvements

Individual task delete button
Task categories or priority levels
Dark mode
Due dates for tasks

📜 License

This project is open-source and free to use for learning purposes.
