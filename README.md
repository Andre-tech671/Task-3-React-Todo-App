# Task 3: React Todo App

## Project Overview
This is a simple React-based Todo application that allows users to create, display, and delete notes. It demonstrates the use of React components, state management, and event handling.

## Features
- Add new notes with title and content
- Display all notes in a list
- Delete individual notes
- Responsive design with basic styling

## Technologies Used
- React 17.0.2
- Vite (for build tooling)
- JavaScript (ES6+)
- CSS

## Project Structure
```
Task 3_React_todo_App/
├── public/
│   └── styles.css
├── src/
│   ├── components/
│   │   ├── App.jsx          # Main app component
│   │   ├── CreateArea.jsx   # Form to create new notes
│   │   ├── Footer.jsx       # Footer component
│   │   ├── Header.jsx       # Header component
│   │   └── Note.jsx         # Individual note component
│   └── index.jsx            # Entry point
├── index.html
├── package.json
└── vite.config.js
```

## Setup Instructions

### Prerequisites
- Node.js (version 14 or higher)
- npm or yarn

### Installation
1. Navigate to the project directory:
   ```bash
   cd "Projects For Internships/Task 3_React_todo_App"
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

4. Open your browser and go to `http://localhost:5173` (or the port shown in the terminal)

## Usage
- Enter a title and content in the input fields at the top
- Click the "+" button to add a new note
- Click the delete button (trash icon) on any note to remove it

## Available Scripts
- `npm run dev` - Start the development server
- `npm run build` - Build the project for production
- `npm run preview` - Preview the production build
- `npm run lint` - Run ESLint for code quality checks

## Components Description
- **App**: Main component that manages the state of notes
- **Header**: Displays the app title
- **CreateArea**: Form component for adding new notes
- **Note**: Displays individual notes with delete functionality
- **Footer**: Footer with copyright information

## Learning Outcomes
This project demonstrates:
- React component composition
- State management with useState hook
- Props passing between components
- Event handling in React
- Basic CRUD operations (Create, Read, Delete)

## Contributing
This is an internship project. Feel free to suggest improvements or modifications.

## License
This project is for educational purposes.
