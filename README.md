# 📁 Folder Explorer

A modern web-based file and folder management system with built-in code editing, user authentication, access control, and activity logging.

## 🚀 Overview

**Folder Explorer** is a web application designed to provide users with a centralized environment for managing files and folders.

The application combines file management, code editing, user authentication, and permission management into a single platform, with a strong focus on usability and security.

## ✨ Features

- **File & Folder Management** – Create, view, edit, and delete files and folders.
- **User Authentication** – User registration and login functionality.
- **Built-in Code Editor** – Edit code files directly within the application.
- **Access Control** – Manage permissions for individual files and folders.
- **Permission Management** – Control operations such as Read, Write, and Delete.
- **Logging System** – Record important system activities and events.
- **Dark UI** – Modern interface featuring a black and dark red color scheme.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Next.js | Web application framework |
| React | User interface |
| TypeScript | Type-safe development |
| Prisma ORM | Database management |
| PostgreSQL | Relational database |
| Monaco Editor | Code editing |

## ⚙️ Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js
- pnpm
- PostgreSQL

### 1. Clone the repository

```bash
git clone https://github.com/Abolfazl-Taj/Folder_Explor.git
```

### 2. Navigate to the project directory

```bash
cd Folder_Explor
```

### 3. Install dependencies

```bash
pnpm install
```

### 4. Configure environment variables

Create a `.env` file in the root directory and configure your PostgreSQL database connection and other environment variables required by the application.

### 5. Generate Prisma Client

```bash
pnpm prisma generate
```

### 6. Run database migrations

```bash
pnpm prisma migrate dev
```

### 7. Start the development server

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## 🎨 Design

Folder Explorer uses a dark-themed interface with black and dark red accents, creating a modern environment inspired by developer tools and file management applications.

## 🔒 Security

Security is an important part of Folder Explorer. The application includes user authentication and permission-based access control to help protect files and folders from unauthorized operations.

## 📌 Project Goals

The main goal of Folder Explorer is to create an all-in-one platform for file management and code editing while providing flexible access permissions and activity tracking.

## 👨‍💻 Author

**Abolfazl Taj**

GitHub: [@Abolfazl-Taj](https://github.com/Abolfazl-Taj)

---

⭐ If you find this project interesting, consider giving it a star!
