# TaskBuddy CLI 📝

TaskBuddy is a simple, stylish task manager CLI and web app built with Python and Flask. It features task management with add, toggle, delete functions, and a customizable abstract aesthetic frontend with background image options.

<img width="1024" height="1024" alt="Taskbuddy Logo" src="https://github.com/user-attachments/assets/07343ea8-6493-49b0-8310-1b9955f52a82" />


---

## Features
- ✅ Add new tasks
- 📋 List all tasks
- 🎯 Mark tasks as done
- 🗑 Delete tasks
- 💾 Persistent storage in `tasks.json`

---

## Installation & Usage
```bash
git clone https://github.com/ToriEl-2640/TaskBuddy.git
cd TaskBuddy
pip install -r requirements.txt
python app.py
```

Then visit http://localhost:5000 in your browser (set the `PORT` environment variable to change the port).

Tests: `pip install pytest` then `pytest`.

A command-line version is available via `python taskbuddy.py`.

## Tech stack
Python, Flask, gunicorn, plain HTML/CSS templates, JSON file storage.

---

## How Kiro was used
This project uses Kiro to enhance the development process by:

* Managing specs and hooks inside the .kiro directory for streamlined testing and task management

* Implementing hooks that trigger actions during task lifecycle events (add, toggle, delete)

* Steering the project flow with Kiro’s declarative specifications, enabling clean integration of features and ensuring consistency

* Tracking progress and debugging through Kiro’s hooks during development

The .kiro directory contains the project specs and hooks configuration files which integrate directly with the Python backend, enabling a smooth developer experience and automated checks.

---

# Live Deployment
https://taskbuddy-56t5.onrender.com

---

## License
This project is licensed under the MIT License.
