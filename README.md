# Todo List (React + Material UI)

A task manager built with React and Material UI, with filters, inline editing, and toast notifications.

**Live demo:** <https://todo-list-app-reactjs-zeta.vercel.app>

## Features

- Add tasks with a title
- Edit a task in a dialog
- Delete a task after confirmation
- Filter by all, completed, or not completed
- Snackbar toasts for actions
- Material UI theme with a custom font

## Tech stack

- React 19
- Material UI 7
- uuid
- React Context for state and toasts
- Create React App

## Getting started

```bash
npm install
npm start
```

Open <http://localhost:3000>.

## Available scripts

| Script          | Description                     |
| --------------- | ------------------------------- |
| `npm start`     | Development server              |
| `npm run build` | Production build in `build/`    |
| `npm test`      | Test runner                     |

## Project structure

```
src/
  App.js                    Theme and providers
  components/TodoList.js    List, filters, add/edit/delete
  components/Todo.js        Single task card
  components/MySnackBar.js  Toast UI
  contexts/todosContext.js  Todos context
  contexts/ToastContext.js  Toast context
```

## Notes

- Tasks live in memory only; reloading the page clears the list.
- Demo project, not production-ready.
