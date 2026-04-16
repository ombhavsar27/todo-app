# 📝 Todo List App

A simple, elegant, and fully functional todo list application built with vanilla HTML, CSS, and JavaScript.

## Features

✅ **Add Tasks** - Quickly add new tasks to your list
✅ **Mark Complete** - Check off tasks as you complete them
✅ **Delete Tasks** - Remove tasks you no longer need
✅ **Filter Tasks** - View all, active, or completed tasks
✅ **Persistent Storage** - All tasks are saved to browser localStorage
✅ **Statistics** - Track total and completed tasks
✅ **Responsive Design** - Works seamlessly on desktop and mobile
✅ **Clean UI** - Modern, user-friendly interface

## Project Structure

```
todo-app/
├── index.html          # Main HTML file
├── src/
│   ├── css/
│   │   └── styles.css  # Styling
│   └── js/
│       └── app.js      # Application logic
├── assets/             # Images, icons (if needed)
├── package.json        # Project metadata
└── README.md           # Documentation
```

## Getting Started

### Option 1: Open Directly
Simply open `index.html` in your web browser.

### Option 2: Local Server (Recommended)
```bash
# Using Python 3
python3 -m http.server 8000

# Using Python 2
python -m SimpleHTTPServer 8000

# Using Node.js
npx http-server
```

Then open `http://localhost:8000` in your browser.

## How to Use

1. **Add a Task**: Type your task in the input field and click "Add Task" or press Enter
2. **Complete a Task**: Click the checkbox next to the task to mark it as completed
3. **Delete a Task**: Click the "Delete" button to remove a task
4. **Filter Tasks**: Use the filter buttons to view All, Active, or Completed tasks
5. **Clear Completed**: Click "Clear Completed" to remove all finished tasks

## Technologies Used

- **HTML5** - Structure
- **CSS3** - Styling (with gradients, flexbox, and animations)
- **JavaScript (Vanilla)** - Functionality
- **LocalStorage API** - Data persistence

## Features Breakdown

### Core Functionality
- Add/Delete todos with unique IDs
- Mark todos as complete/incomplete
- Filter todos by status (All, Active, Completed)
- Clear all completed todos at once
- Real-time statistics update

### UI/UX
- Responsive design for all screen sizes
- Smooth animations and transitions
- Modern gradient design
- Intuitive controls
- Input validation

### Data Persistence
- Saves all todos to browser's localStorage
- Automatically loads saved todos on page refresh
- Survives browser restarts

## Browser Support

Works on all modern browsers:
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Future Enhancements

- Add due dates to tasks
- Add priority levels
- Implement categories/labels
- Add task search functionality
- Keyboard shortcuts
- Dark mode toggle
- Export/Import functionality

## License

MIT License - Feel free to use this project for personal or commercial purposes.

## Author

Created as a simple yet complete todo list application.

---

**Enjoy managing your tasks! 🚀**
