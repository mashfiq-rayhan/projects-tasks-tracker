# 🚀 Project Management App 

A small, client-side React app for creating projects and managing simple task lists. Clean, focused UI for tracking project due dates and tasks — ideal for lightweight personal project organization. ✅

![Begin](./public/begin.png)
![New](./public/new.png)
![Fill](./public/fill.png)
![Project](./public/project.png)
![Task](./public/task.png)

## 🧭 Why this is useful 
- Quick way to organize projects and their associated tasks.
- Simple UX for creating projects, adding tasks, and clearing completed items.
- No backend required — great for prototyping, demos, or personal use. ⚡

## ✨ Key features 
- Create, list, and delete projects (title, description, due date). 🗂️  
- Add and remove tasks per project. ✅  
- Inline validation modal for empty project fields. ⚠️  
- Lightweight component-based structure (React + Tailwind classes). 🎛️


## 🛠 How to use (short)
- Click "Add Project" to create a new project (title, description, due date).  
- Select a project from the sidebar to view details and manage tasks.  
- Add tasks in the project view and use "Clear" to remove individual tasks.  
- Delete a project to remove it and its tasks from the current session.

## 🧩 Technical overview (brief) 
- Built with React (components under src/components).  
- App state is managed in App.jsx (in-memory arrays for projects and tasks).  
- Modal uses the native <dialog> element — ensure a div#modal-root exists in index.html for portals.  
- Styling uses Tailwind utility classes in JSX.
