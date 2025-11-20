---

# 📚 Digital Library System — JSP CRUD Project Specification

(Revised from “Majapahit Reservation System” → Library Theme)

## 🏷 1. Project Overview

*Project Title:* Digital Library System
*Description:* A web-based library management platform designed for Informatics Engineering students.
Students can browse books, request borrowings, and track request statuses. Administrators can manage books, inventory, and approve or reject borrowing requests.

---

## 💡 2. Core Features (8 CRUD Operations)

| Role    | Feature                     | CRUD Action | Description                                                          |
| ------- | --------------------------- | ----------- | -------------------------------------------------------------------- |
| Student | View list of books          | Read        | Students can browse all available books and see their stock & status |
| Student | Submit a borrowing request  | Create      | Students can request to borrow a book                                |
| Student | View request status         | Read        | Students can track their borrowing history and approval status       |
| Student | Edit borrowing request      | Update      | Students can update their pending requests                           |
| Student | Cancel borrowing request    | Delete      | Students can delete their pending borrowing requests                 |
| Admin   | View all borrowing requests | Read        | Admins can see all pending/approved/rejected requests                |
| Admin   | Approve or reject requests  | Update      | Admins can change the status of any request                          |
| Admin   | Add a new book              | Create      | Admins can add new books to the library                              |
| Admin   | Edit book information       | Update      | Admins can update book data (title, author, stock, status)           |
| Admin   | Delete a book               | Delete      | Admins can remove a book from the catalog                            |

---

## 🧰 3. Technical Requirements

*Database:* PostgreSQL
*Server:* Apache Tomcat
*Framework:* JSP + Servlets (Jakarta EE)

*Example JSP Pages:*

* index.jsp
* login.jsp
* student_dashboard.jsp
* admin_dashboard.jsp
* book_list.jsp
* borrow_form.jsp
* admin_borrow_list.jsp
* add_book.jsp
* edit_book.jsp

*Servlets:*

* LoginServlet
* BookServlet
* BorrowServlet
* AdminServlet
* UserServlet

*Database Connection:* JDBC connection pool or DBUtil helper class

---

## 📊 Example Database Schema

### *Table: users*

* user_id (serial, primary key)
* username (varchar)
* password (varchar)
* role (varchar) — “student” or “admin”

### *Table: books*

* book_id (serial, primary key)
* title (varchar)
* author (varchar)
* category (varchar)
* stock (int)
* status (varchar) — “available”, “unavailable”

### *Table: borrow_requests*

* request_id (serial, primary key)
* user_id (int, foreign key → users.user_id)
* book_id (int, foreign key → books.book_id)
* borrow_date (date)
* return_date (date)
* status (varchar) — “pending”, “approved”, “rejected”

---

## 🎨 4. Design & UI Preferences

*Design Style:* Clean, modern, academic
*CSS Framework:* TailwindCSS

*Theme:*

* White background
* Navy blue accents
* Soft gray highlights

*UI Guidelines:*

* Sidebar navigation for both Students and Admins
* Card layout for book lists
* Table layout for request lists
* Mobile-friendly responsive design
* Use icons (Lucide / Heroicons) for clarity

---

## 👤 5. User Roles

### *Student*

* Log in
* View all books
* Create, edit, and delete borrowing requests
* Track approval status

### *Admin*

* Log in
* View all pending/approved/rejected requests
* Approve or decline borrowing requests
* Add, edit, or delete books

---

## 🚀 6. Deployment Goal

Environment:

* Local testing via Apache Tomcat (localhost)
* Deployment target: Render, school server, or any JSP-compatible hosting

Database configuration should be adjustable through *context.xml* or *config.properties*.

---

## 🪄 7. Output Requested

You want the following generated:

✔ Full project folder structure (Tomcat-ready)
✔ PostgreSQL SQL schema + sample seed data
✔ Complete JSP pages
✔ Servlet logic for all CRUD operations + authentication
✔ TailwindCSS integrated UI
✔ Deployment and testing guide

---
