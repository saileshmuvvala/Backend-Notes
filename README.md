# Notes API (Backend)

This is a backend RESTful API built using **Node.js, Express.js, and MongoDB** for a Notes Management Application.
It provides APIs to create, read, update, and delete notes stored in a MongoDB database.

---

## Getting Started

### Installation

Clone the repository

git clone https://github.com/saileshmuvvala/Backend-Notes.git

Navigate to the project folder and install dependencies

npm install

---

## Environment Variables

Create a `.env` file and add the following:

DATABASE=your_mongodb_connection_string
PORT=5000

---

## Run the Server

Start the backend server

npm start

The API will run at:

http://localhost:5000

---

## API Endpoints

GET /api/notes
Fetch all notes from the database.

POST /api/notes
Create a new note.

PUT /api/notes/:id
Update an existing note.

DELETE /api/notes/:id
Delete a note by ID.

---

## Features

* RESTful API for Notes Management
* Create, Read, Update, Delete (CRUD) operations
* MongoDB database integration using Mongoose
* Error handling with appropriate status codes
* CORS enabled for frontend integration

---

## Tech Stack

* Node.js
* Express.js
* MongoDB (Mongoose)
* JavaScript

---

## Author

**Sailesh Muvvala**
