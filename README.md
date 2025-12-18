

# Equipment Management App

A simple web application to manage a list of equipment. Built using **React.js** for the frontend and **Node.js + Express** for the backend, with a JSON file as the database.

---

## Features

- View a list of equipment in a modern card-based UI
- Add new equipment (Name, Type, Status, Last Cleaned Date)
- Delete existing equipment
- Pre-filled sample equipment items on first load
- Responsive design and clean layout

---

## Tech Stack

- **Frontend:** React.js
- **Backend:** Node.js + Express
- **Database:** JSON file (`data/equipment.json`)
- **Styling:** CSS (Card-based layout with status colors)

---

## Getting Started

### 1. Clone the repository

```bash

1. Backend setup

cd backend
npm install
npm start

2. Frontend setup
cd ../frontend
npm install
npm start

Assumptions

No authentication/login is required
JSON file is used instead of a database for simplicity
Edit functionality and advanced search/filter can be added later

Improvements (If more time available)
Add Edit equipment functionality
Add search/filter and sorting
Make the app fully mobile-responsive
Replace JSON file with a real database (MongoDB, PostgreSQL, etc.)

git clone https://github.com/your-username/equipment-management-app.git
cd equipment-management-app
