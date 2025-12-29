# 📦 Inventory Management System

A multi-tenant inventory management web application with role-based access control.

## Features

- 🔐 **Authentication** - JWT-based login/register system
- 👥 **Multi-Tenant** - Each business has isolated inventory
- 👔 **Role-Based Access**:
  - **Owner (Admin)**: Full CRUD access, create staff accounts
  - **Staff**: View inventory, update quantities only
- 📊 **Dashboard** - Stats for total items and low stock alerts
- 🔍 **Search & Filter** - By name, SKU, or category
- 📈 **Sortable Tables** - Click column headers to sort
- 🚨 **Low Stock Alerts** - Visual indicators when stock is low
- ✨ **Premium UI** - Modern, responsive design

## Tech Stack

- **Frontend**: HTML, CSS, Vanilla JavaScript
- **Backend**: Node.js, Express.js
- **Database**: MySQL
- **Authentication**: JWT, bcrypt

---

## 🚀 Complete Setup Guide (Step-by-Step)

Follow these steps carefully to get the application running on your computer.

### Step 1: Install Prerequisites

Before starting, make sure you have the following installed:

#### 1.1 Install Node.js
- Download from: https://nodejs.org/
- Choose the **LTS** version (recommended)
- Run the installer and follow the prompts
- **Verify installation**: Open Command Prompt/Terminal and run:
  ```bash
  node --version
  ```
  You should see something like `v20.11.1`

#### 1.2 Install MySQL Server
- Download from: https://dev.mysql.com/downloads/mysql/
- During installation:
  - Choose **"Developer Default"** or **"Server Only"**
  - Set a **root password** (remember this!)
  - Keep port as **3306** (default)
- **Verify installation**: Open Command Prompt and run:
  ```bash
  mysql --version
  ```

---

### Step 2: Download/Extract the Project

If you received this as a ZIP file:
1. Extract the ZIP to a folder (e.g., `C:\Projects\Inventory_Management_Project`)
2. Open Command Prompt/Terminal
3. Navigate to the project folder:
   ```bash
   cd C:\Projects\Inventory_Management_Project
   ```

---

### Step 3: Install Dependencies

Run this command in the project folder:
```bash
npm install
```

This will install all required packages (Express, MySQL2, JWT, bcrypt, etc.)

**Wait for it to complete** - you'll see a message like "added 85 packages"

---

### Step 4: Create the `.env` File (IMPORTANT!)

The project needs a configuration file that is NOT included in the folder (for security).

#### 4.1 Create a new file named `.env` in the project root folder

**On Windows:**
1. Open the project folder in File Explorer
2. Right-click → New → Text Document
3. Name it exactly: `.env` (yes, just the dot and "env", no .txt extension)
4. If Windows asks "are you sure you want to change the extension?", click **Yes**

**Or using Command Prompt:**
```bash
notepad .env
```

#### 4.2 Paste this content into the `.env` file:

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=YOUR_MYSQL_PASSWORD_HERE
DB_NAME=inventory_db
JWT_SECRET=my_super_secret_key_12345
PORT=5000
```

#### 4.3 Replace `YOUR_MYSQL_PASSWORD_HERE` with your actual MySQL root password

For example, if your MySQL password is `password123`:
```env
DB_PASSWORD=password123
```

**Save and close the file.**

---

### Step 5: Initialize the Database

Run this command to create the database, tables, and test users:

```bash
node reset_db.js
```

You should see output like:
```
Connected to MySQL server.
Database recreated.
Created businesses table.
Created users table.
Created inventory table.
Created default business with ID: 1
Created admin user (username: admin, password: admin123)
Created staff user (username: staff, password: staff123)
Seeded inventory items.
Database reset complete!
```

**If you see an error like "Access denied"**, your MySQL password in `.env` is incorrect.

---

### Step 6: Start the Application

Run one of these commands:

**For Development (auto-restarts on file changes):**
```bash
npm run dev
```

**For Production:**
```bash
npm start
```

You should see:
```
Server running on port 5000
```

---

### Step 7: Open in Browser

Open your web browser and go to:
```
http://localhost:5000
```

---

## 🔑 Login Credentials

After running `reset_db.js`, these test accounts are available:

| Role | Username | Password | Permissions |
|------|----------|----------|-------------|
| **Admin** | `admin` | `admin123` | Full access: Add/Edit/Delete items, Create staff |
| **Staff** | `staff` | `staff123` | Limited: View items, Adjust quantities only |

---

## ⚠️ Troubleshooting Common Issues

### Error: "ECONNREFUSED" or "Cannot connect to MySQL"
**Cause**: MySQL server is not running.
**Fix**: 
- Windows: Open Services → Find "MySQL" → Start
- Or run: `net start mysql`

### Error: "Access denied for user 'root'"
**Cause**: Wrong password in `.env` file.
**Fix**: Update `DB_PASSWORD` in `.env` with your correct MySQL password.

### Error: "EADDRINUSE port 5000"
**Cause**: Port 5000 is already in use.
**Fix**: Either:
1. Close any other app using port 5000
2. Or change `PORT=5000` to `PORT=3000` in `.env` and access `http://localhost:3000`

### Login Shows "Invalid username or password"
**Cause**: Database wasn't initialized with test users.
**Fix**: Run `node reset_db.js` again.

### Page shows "403 Forbidden" errors
**Cause**: Old/invalid token stored in browser.
**Fix**: 
1. Open browser Developer Tools (F12)
2. Go to Console tab
3. Type: `localStorage.clear()` and press Enter
4. Refresh the page

---

## 📁 Project Structure

```
Inventory_Management_Project/
├── config/
│   └── db.js                  # Database connection pool
├── controllers/
│   ├── authController.js      # Login/Register/CreateStaff logic
│   └── inventoryController.js # CRUD operations for inventory
├── middleware/
│   └── authMiddleware.js      # JWT verification & role authorization
├── routes/
│   ├── authRoutes.js          # /api/auth/* endpoints
│   └── inventoryRoutes.js     # /api/inventory/* endpoints
├── public/
│   ├── css/
│   │   └── style.css          # All styling
│   ├── js/
│   │   └── app.js             # Frontend JavaScript (API calls, UI logic)
│   └── index.html             # Main HTML page
├── .env                       # Environment variables (YOU CREATE THIS)
├── .gitignore                 # Files to ignore in Git
├── package.json               # Project dependencies
├── reset_db.js                # Script to reset database with test data
├── setup_db.js                # Script to update existing database schema
├── server.js                  # Express server entry point
└── README.md                  # This file
```

---

## 📡 API Endpoints

### Authentication
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/auth/login` | User login | No |
| POST | `/api/auth/register` | Create new owner account | No |
| POST | `/api/auth/create-staff` | Create staff account | Yes (Admin only) |

### Inventory
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/inventory` | Get all items (with pagination/filters) | Yes |
| GET | `/api/inventory/:id` | Get single item | Yes |
| POST | `/api/inventory` | Create new item | Yes (Admin only) |
| PUT | `/api/inventory/:id` | Update item | Yes |
| DELETE | `/api/inventory/:id` | Delete item | Yes (Admin only) |
| GET | `/api/inventory/dashboard/stats` | Get dashboard statistics | Yes |
| GET | `/api/inventory/low-stock` | Get low stock items | Yes |

---

## Usage Guide

### For Admin Users
1. Login with admin credentials
2. Click **"+ Add New Item"** to add inventory items
3. Click **"Edit"** to modify any item details
4. Click **"Delete"** to remove items
5. Click **"👤 Create Staff"** to add team members

### For Staff Users
1. Login with staff credentials
2. View the inventory dashboard
3. Click **"Adjust Stock"** to update item quantities
4. Use search and filters to find items

---

## License

MIT License - feel free to use for learning and personal projects!

## Author

Built with ❤️ as a learning project.
