# 📚 Digital Library System - JSP CRUD Project

A comprehensive web-based library management platform built with JSP, Servlets, PostgreSQL, and TailwindCSS. This system allows students to browse and borrow books, while administrators can manage the book collection and approve/reject borrowing requests.

## 🎯 Features

### Student Features
- ✅ View all available books
- ✅ Submit borrowing requests
- ✅ Track request status (pending, approved, rejected, returned)
- ✅ Edit pending requests
- ✅ Cancel pending requests

### Admin Features
- ✅ Add new books to the library
- ✅ Edit book information
- ✅ Delete books from catalog
- ✅ View all borrowing requests
- ✅ Approve or reject borrowing requests
- ✅ Mark books as returned

## 🛠️ Technology Stack

- **Backend:** JSP & Servlets (Jakarta EE)
- **Database:** PostgreSQL
- **Frontend:** TailwindCSS
- **Server:** Apache Tomcat 10.x
- **Build Tool:** Maven
- **Language:** Java 11+

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

1. **Java Development Kit (JDK) 11 or higher**
   - Download from: https://adoptium.net/
   - Verify: `java -version`

2. **Apache Tomcat 10.1.x**
   - Download from: https://tomcat.apache.org/download-10.cgi
   - Extract to a suitable location (e.g., `C:\apache-tomcat-10.1.x`)

3. **PostgreSQL 12 or higher**
   - Download from: https://www.postgresql.org/download/
   - Remember the password you set during installation

4. **Maven 3.6 or higher** (Optional but recommended)
   - Download from: https://maven.apache.org/download.cgi
   - Verify: `mvn -version`

5. **Git** (Optional)
   - Download from: https://git-scm.com/downloads

## 🚀 Installation & Setup

### Step 1: Database Setup

1. **Create the Database**
   ```sql
   CREATE DATABASE library_db;
   ```

2. **Run the Schema**
   - Open PostgreSQL command line or pgAdmin
   - Connect to `library_db`
   - Execute the SQL script: `database/schema.sql`

3. **Load Sample Data**
   - Execute the SQL script: `database/seed.sql`

4. **Update Database Configuration**
   - Edit `src/main/webapp/META-INF/context.xml`
   - Update the database credentials:
     ```xml
     <Resource name="jdbc/LibraryDB"
               ...
               username="YOUR_POSTGRES_USERNAME"
               password="YOUR_POSTGRES_PASSWORD"
               url="jdbc:postgresql://localhost:5432/library_db"/>
     ```

### Step 2: Build the Project

#### Option A: Using Maven (Recommended)

```bash
# Navigate to project directory
cd library-jsp

# Clean and build the project
mvn clean package

# This will create library-system.war in the target/ directory
```

#### Option B: Manual Build

1. Compile all Java files in `src/main/java`
2. Copy compiled `.class` files to `WEB-INF/classes`
3. Copy all dependencies to `WEB-INF/lib`
4. Package as a WAR file

### Step 3: Deploy to Tomcat

#### Method 1: Manual Deployment

1. Copy `target/library-system.war` to Tomcat's `webapps` directory
   - Windows: `C:\apache-tomcat-10.1.x\webapps\`
   - Linux/Mac: `/opt/tomcat/webapps/`

2. Start Tomcat
   - Windows: Run `bin/startup.bat`
   - Linux/Mac: Run `bin/startup.sh`

3. Access the application at: `http://localhost:8080/library-system/`

#### Method 2: Deploy via Tomcat Manager

1. Start Tomcat
2. Access Tomcat Manager: `http://localhost:8080/manager/html`
3. Use "WAR file to deploy" section
4. Select `library-system.war` and click Deploy

### Step 4: Verify Installation

1. Open browser and navigate to: `http://localhost:8080/library-system/`
2. You should see the Digital Library homepage
3. Click "Login" and use demo credentials:
   - **Admin:** `admin` / `admin123`
   - **Student:** `john_doe` / `student123`

## 📁 Project Structure

```
library-jsp/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── library/
│   │   │           ├── dao/           # Data Access Objects
│   │   │           │   ├── BookDAO.java
│   │   │           │   ├── BorrowRequestDAO.java
│   │   │           │   └── UserDAO.java
│   │   │           ├── model/         # Entity/Model classes
│   │   │           │   ├── Book.java
│   │   │           │   ├── BorrowRequest.java
│   │   │           │   └── User.java
│   │   │           ├── servlet/       # Servlet controllers
│   │   │           │   ├── AdminServlet.java
│   │   │           │   ├── BookServlet.java
│   │   │           │   ├── BorrowServlet.java
│   │   │           │   ├── LoginServlet.java
│   │   │           │   ├── LogoutServlet.java
│   │   │           │   └── UserServlet.java
│   │   │           └── util/          # Utility classes
│   │   │               ├── DBUtil.java
│   │   │               ├── DateUtil.java
│   │   │               └── PasswordUtil.java
│   │   ├── resources/
│   │   │   └── config.properties
│   │   └── webapp/
│   │       ├── WEB-INF/
│   │       │   └── web.xml
│   │       ├── META-INF/
│   │       │   └── context.xml
│   │       ├── index.jsp
│   │       ├── login.jsp
│   │       ├── student_dashboard.jsp
│   │       ├── admin_dashboard.jsp
│   │       ├── book_list.jsp
│   │       ├── add_book.jsp
│   │       ├── edit_book.jsp
│   │       ├── borrow_form.jsp
│   │       ├── student_requests.jsp
│   │       ├── admin_borrow_list.jsp
│   │       └── error.jsp
├── database/
│   ├── schema.sql                     # Database schema
│   └── seed.sql                       # Sample data
├── pom.xml                            # Maven configuration
└── README.md
```

## 🎮 Usage Guide

### For Students

1. **Login**
   - Navigate to the login page
   - Enter your username and password
   - Click "Login"

2. **Browse Books**
   - Click "Browse Books" from the dashboard
   - Search for books by title or author
   - Filter by category

3. **Borrow a Book**
   - Click "New Request" from the dashboard
   - Select a book from the dropdown
   - Choose borrow and return dates
   - Submit the request

4. **Track Requests**
   - Click "My Requests" to view all your borrowing requests
   - Check the status (Pending, Approved, Rejected, Returned)
   - Edit or cancel pending requests

### For Administrators

1. **Login**
   - Use admin credentials to access admin dashboard

2. **Manage Books**
   - **Add Book:** Click "Add Book" and fill in book details
   - **Edit Book:** Click "All Books" → Select a book → Click "Edit"
   - **Delete Book:** Click "All Books" → Select a book → Click "Delete"

3. **Manage Borrowing Requests**
   - **View Pending:** Click "Pending Requests"
   - **Approve Request:** Click "Approve" next to a request
   - **Reject Request:** Click "Reject" and provide a reason
   - **Mark as Returned:** Change status to "Returned" for approved requests

## 🗃️ Database Schema

### Users Table
- `user_id` (PK) - Auto-incrementing user ID
- `username` - Unique username
- `password` - User password
- `role` - User role (student/admin)
- `full_name` - Full name
- `email` - Email address
- `created_at` - Account creation timestamp

### Books Table
- `book_id` (PK) - Auto-incrementing book ID
- `title` - Book title
- `author` - Book author
- `category` - Book category
- `stock` - Available copies
- `status` - Availability status (available/unavailable)
- `isbn` - ISBN number
- `publisher` - Publisher name
- `publication_year` - Year of publication
- `description` - Book description
- `created_at` - Record creation timestamp
- `updated_at` - Last update timestamp

### Borrow Requests Table
- `request_id` (PK) - Auto-incrementing request ID
- `user_id` (FK) - Reference to users table
- `book_id` (FK) - Reference to books table
- `borrow_date` - Requested borrow date
- `return_date` - Expected return date
- `status` - Request status (pending/approved/rejected/returned)
- `admin_notes` - Admin comments/reasons
- `created_at` - Request creation timestamp
- `updated_at` - Last update timestamp

## 🔧 Configuration

### Database Configuration

**File:** `src/main/webapp/META-INF/context.xml`

```xml
<Resource name="jdbc/LibraryDB"
          auth="Container"
          type="javax.sql.DataSource"
          maxTotal="100"
          maxIdle="30"
          maxWaitMillis="10000"
          username="YOUR_USERNAME"
          password="YOUR_PASSWORD"
          driverClassName="org.postgresql.Driver"
          url="jdbc:postgresql://localhost:5432/library_db"/>
```

### Application Configuration

**File:** `src/main/resources/config.properties`

```properties
# Database Configuration
db.url=jdbc:postgresql://localhost:5432/library_db
db.username=postgres
db.password=postgres
db.driver=org.postgresql.Driver

# Session timeout (minutes)
app.session.timeout=30
```

## 🐛 Troubleshooting

### Common Issues

1. **Database Connection Failed**
   - Verify PostgreSQL is running
   - Check database credentials in `context.xml`
   - Ensure database `library_db` exists
   - Verify PostgreSQL JDBC driver is in `WEB-INF/lib`

2. **ClassNotFoundException: org.postgresql.Driver**
   - Download PostgreSQL JDBC driver: https://jdbc.postgresql.org/download/
   - Place `postgresql-42.x.x.jar` in `WEB-INF/lib/`

3. **404 Error - Application Not Found**
   - Verify WAR file is deployed in `tomcat/webapps/`
   - Check Tomcat logs: `tomcat/logs/catalina.out`
   - Restart Tomcat server

4. **JSP Compilation Error**
   - Ensure JDK (not just JRE) is installed
   - Set `JAVA_HOME` environment variable
   - Clear Tomcat work directory: `tomcat/work/`

5. **Login Not Working**
   - Verify seed data was loaded correctly
   - Check database connection
   - Review servlet mappings in `web.xml`

## 📝 Default Users

| Username   | Password    | Role    |
|-----------|-------------|---------|
| admin     | admin123    | Admin   |
| john_doe  | student123  | Student |
| jane_smith| student123  | Student |

## 🚢 Deployment to Production

### Deployment Checklist

- [ ] Change default passwords
- [ ] Update database credentials
- [ ] Enable password hashing (BCrypt)
- [ ] Configure HTTPS/SSL
- [ ] Set up connection pooling
- [ ] Enable logging
- [ ] Configure backup strategy
- [ ] Set proper file permissions
- [ ] Review security settings

### Recommended Production Settings

1. **Security**
   - Use BCrypt for password hashing
   - Implement HTTPS
   - Set secure session cookies
   - Add CSRF protection

2. **Performance**
   - Enable database connection pooling
   - Configure caching
   - Optimize database queries
   - Minify CSS/JS (if not using CDN)

3. **Monitoring**
   - Set up application logging
   - Monitor database performance
   - Track user activities
   - Set up error alerting

## 📚 API Endpoints

### Public Endpoints
- `GET /` - Homepage
- `GET /login.jsp` - Login page
- `POST /login` - Login action
- `GET /books?action=list` - View books (no auth required)

### Student Endpoints
- `GET /student_dashboard.jsp` - Student dashboard
- `GET /borrow?action=new` - New borrow request form
- `POST /borrow?action=create` - Create borrow request
- `GET /borrow?action=list` - View user's requests
- `GET /borrow?action=edit&id=X` - Edit request form
- `POST /borrow?action=update` - Update request
- `GET /borrow?action=delete&id=X` - Cancel request

### Admin Endpoints
- `GET /admin_dashboard.jsp` - Admin dashboard
- `GET /books?action=add` - Add book form
- `POST /books?action=create` - Create book
- `GET /books?action=edit&id=X` - Edit book form
- `POST /books?action=update` - Update book
- `GET /books?action=delete&id=X` - Delete book
- `GET /admin?action=list` - View all requests
- `GET /admin?action=pending` - View pending requests
- `GET /admin?action=approve&id=X` - Approve request
- `POST /admin?action=reject` - Reject request

## 🤝 Contributing

This is an educational project. Feel free to fork and modify for your learning purposes.

## 📄 License

This project is created for educational purposes as part of the Web Programming course at Informatics Engineering, ITS.

## 👨‍💻 Author

Created for the Web Programming Course - Informatics Engineering

## 📞 Support

For issues or questions:
1. Check the Troubleshooting section
2. Review Tomcat logs in `tomcat/logs/`
3. Verify database connection
4. Check browser console for JavaScript errors

---

**Happy Coding! 📚✨**
