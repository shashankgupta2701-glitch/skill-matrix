# Skill Matrix — Student Skill Assessment System

A web-based student skill assessment system developed as a BCA project by **Shashank Gupta** (Roll No. 2511775060106), Techno Institute of Higher Studies, University of Lucknow.

Students can register, log in, attempt a timed multiple-choice test and view their result immediately. The administrator manages the question bank and student records.

## Tech Stack
- Java, JavaServer Pages (JSP), Java Servlets
- MySQL database (JDBC, MySQL Connector/J)
- HTML, CSS
- Apache NetBeans / GlassFish or Tomcat

## Modules
- **Student Module** — registration, login, profile, timed exam, result, change password, delete account
- **Admin Module** — admin login, add/update/delete/view questions, view student info, view messages, change password
- **Database Module** — JDBC connection (`src/java/DB/DBCon.java`)

## Setup
1. Create the MySQL database using `skill matrix_OES.sql`.
2. Set your MySQL password in `src/java/DB/DBCon.java` (replace `your_mysql_password`).
3. Add MySQL Connector/J to the project libraries.
4. Deploy on GlassFish/Tomcat and open the home page.

## Note
Sample user/login data and database credentials are not included in this repository.
