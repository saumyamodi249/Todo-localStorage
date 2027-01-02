<div align="center">

# 📝 Todo App (localStorage)

### **Fast tasks. Zero backend.**

*A client-side task manager with persistent localStorage state powered by Zustand, React 19, and TypeScript.*

<p>
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Zustand-443E38?style=for-the-badge&logo=react&logoColor=white" />
  <img src="https://img.shields.io/badge/Ant_Design-0170FE?style=for-the-badge&logo=antdesign&logoColor=white" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" />
</p>

</div>

---

## ✨ Features

### Task Management
- **Full CRUD** — create, edit, complete, and delete tasks with zero backend latency
- **Persistent sessions** — tasks saved directly in `localStorage` via **Zustand**; survives browser reloads

### User Interface
- **Clean responsive UI** — crafted with **Ant Design**, **Lucide Icons**, and **Tailwind CSS v4**
- **Smooth animations** — subtle motion transitions for task interactions

### Architecture
- **Lightweight state** — centralized store inside `src/state/` with clean `components`, `pages`, `styles`, and `utils`
---

## 🗂️ Project Structure

```text
└── src/
    ├── App.tsx                            # Root app component & routing
    ├── index.css                          # Tailwind CSS theme tokens & global styles
    ├── main.tsx                           # React entry point
    ├── components/
    │   ├── Main.tsx                       # React entry point
    │   ├── common/
    │   │   ├── MotionProvider.tsx         # Motion Provider component
    │   │   └── ThemeSwitcher.tsx          # Theme Switcher component
    │   ├── footer/
    │   │   ├── ClearCompletedTodos.tsx    # Clear Completed Todos component
    │   │   ├── Footer.tsx                 # Footer component
    │   │   └── TodoFilter.tsx             # Todo Filter component
    │   ├── header/
    │   │   ├── Avatar.tsx                 # Avatar component
    │   │   ├── Header.tsx                 # Header component
    │   │   └── TitleAndCount.tsx          # Title And Count component
    │   └── todos/
    │       ├── TodoInput.tsx              # Todo Input component
    │       ├── TodoItem.tsx               # Todo Item component
    │       ├── TodoItemTitle.tsx          # Todo Item Title component
    │       ├── TodoList.tsx               # Todo List component
    │       └── Todos.tsx                  # Todos component
    ├── pages/
    │   └── Home.tsx                       # Page view (Home)
    ├── state/
    │   └── useTodoStore.ts                # State store (use Todo Store)
    ├── styles/
    │   └── theme-switcher.css             # Stylesheet (theme switcher)
    └── utils/
        ├── cn.ts                          # Helper utilities (cn)
        ├── motionFeatures.ts              # Helper utilities (motion Features)
        └── theme.ts                       # Helper utilities (theme)

public/                             # Static images, icons & media assets
```

---

## 🔧 Installation & Setup

### 1️⃣ Clone Repository

``bash
git clone https://github.com/saumyamodi249/Todo-localStorage.git
cd Todo-localStorage
``

### 2️⃣ Install Dependencies

``bash
npm install
``

### 3️⃣ Run the Project

``bash
npm run dev
``

---

## License

Todo App (localStorage) is **licensed** under the [MIT License](LICENSE).
---

<div align="center">

Built by **Saumya Modi** · [@saumyamodi249](https://github.com/saumyamodi249)

</div>