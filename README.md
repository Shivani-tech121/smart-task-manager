# Smart Task Manager

## Project Description
Smart Task Manager is a Python Flask web application used to manage daily tasks efficiently.

## Technologies Used
- Python
- Flask
- PostgreSQL
- HTML/CSS
- Flask-SocketIO
- REST API
- SQLAlchemy

## Features
- User Registration
- User Login & Logout
- Add Tasks
- Edit Tasks
- Delete Tasks
- Search Tasks
- Analytics Dashboard
- REST API for Tasks
- WebSocket Notifications

## Project Structure
SMART-TASK-MANAGER/
│
├── app.py
├── config.py
├── requirements.txt
├── README.md
|
├──database/
|   └──schema.sql
|
|
├── models/
│ └── models.py
│
├── routes/
│ └── routes.py
│
├── static/
│ └── style.css
│
├── templates/
│ ├── index.html
│ ├── login.html
│ ├── register.html
│ ├── dashboard.html
│ ├── add_task.html
│ ├── edit_task.html
│ └── analytics.html

## REST API
GET /api/tasks

Returns all tasks in JSON format.

## WebSocket Feature
Implemented using Flask-SocketIO for real-time notifications.

## Run Project
python app.py

Open browser
http://127.0.0.1:5000

## Requirements
-Flask
-Flask-SQLALchemy
-Flask-Login
-Flask-Socketio
-psycopg2
-eventlet
