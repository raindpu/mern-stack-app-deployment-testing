# MERN Stack Todo App

A full-stack todo application built with MongoDB, Express, React, and Node.js.

## Features

- Create, read, update, and delete todos
- Mark todos as completed
- Edit todos inline (double-click to edit)
- Responsive design
- Real-time updates

## Setup Instructions

### Prerequisites

- Node.js (v14 or higher)
- MongoDB (running locally or MongoDB Atlas)
- npm or yarn

### Backend Setup

1. Navigate to the backend directory:
   bash
   cd app/backend
   

2. Install dependencies:
   bash
   npm install
   

3. Update the `.env` file with your MongoDB connection string if needed.

4. Start the backend server:
   bash
   npm run dev
   
   The backend will run on http://localhost:5000

### Frontend Setup

1. Navigate to the frontend directory:
   bash
   cd app/frontend
   

2. Install dependencies:
   bash
   npm install
   

3. Start the React development server:
   bash
   npm start
   
   The frontend will run on http://localhost:3000

## Usage

- Type a todo in the input field and click "Add" or press Enter
- Click the checkbox to mark a todo as completed
- Double-click on a todo text to edit it
- Click the edit (✏️) button to enable editing mode
- Click the delete (🗑️) button to remove a todo

## Tech Stack

- **Frontend**: React, Axios
- **Backend**: Node.js, Express
- **Database**: MongoDB with Mongoose
- **Styling**: CSS3

## API Endpoints

- `GET /api/todos` - Get all todos
- `POST /api/todos` - Create a new todo
- `PATCH /api/todos/:id` - Update a todo
- `DELETE /api/todos/:id` - Delete a todo