This portfolio website is designed to showcase the My skills, projects, and experience in a structured and visually appealing manner. The project features multiple sections including a homepage, project pages, an about page, and a contact form that submits data to a MySQL database. It is built using modern web technologies and follows best practices for responsiveness and maintainability.

# Technology Stack

### Frontend:

* HTML5 for structuring content.
* CSS3 for styling and layout, with separate stylesheets for each page.
* JavaScript.

### Backend:

* PHP for handling form submissions and database interactions.

### Database:

* MySQL for storing contact form submissions.

Version Control:

* Git (for managing source code versions).

# Project Structure

![image](https://github.com/user-attachments/assets/2e91c97b-d0e0-49cc-8f70-462a69c37eee)

# Environment Setup

### 1. Set Up Local Development Environment

* Install XAMPP or MAMP to provide a local development environment.
* Place the project files in the htdocs folder of your local server (e.g., C:/xampp/htdocs/portfolio_project).
* Start Apache and MySQL servers using XAMPP.

### 2. Database Setup

* Access phpMyAdmin via http://localhost/phpmyadmin.
* Create a new database called portfolio_db.

### 3. Create the contacts Table

* To store user contact form submissions, create the following table in phpMyAdmin:

```sql
CREATE TABLE contacts (
    id INT(11) AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL,
    message TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
); 

```

### 4. Create the admin_user tabel

```sql
CREATE TABLE admin_users (
    id INT(11) AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

# Frontend Development

Each section of the site is built using HTML5, CSS3, and JavaScript for functionality and interactivity.

### HTML Pages

The project includes several HTML files, each representing a different section or project.

* index.html: This is the homepage that contains the hero section, featured projects, and other important sections.
* about.html: This page provides detailed information about the developer.
* contact.html: The contact form allows visitors to submit inquiries that are stored in the database.
* projects.html: This page lists all featured projects.
* project-[1-9].html: These are individual pages for specific projects, showcasing the project details, images, and descriptions.

### CSS Files

* style.css: General styling for all pages.
* about.css: Specific styling for the About page.
* footer.css: Footer design.
* nav.css: Styling for the navigation bar.
* admin.css: Custom styles for the admin panel.


### JavaScript

There are two JavaScript files:

* nav.js: Handles the navigation bar's interactivity.
* script.js: General JavaScript functionality for interactivity, including animations and form validation.

# Backend Development (PHP)

## Contact Form Submission
The form data is submitted to process_form.php, which:

1. Validates and sanitizes user input.
1. Stores data in the contacts table.
1. Provides user feedback via JavaScript alerts.

## Admin Panel
### Login Page:

* admin_login.html allows admin login using username and password.
* Passwords are hashed using PHP's password_hash().
### Dashboard:

* View, favorite, and delete messages.

# Database Integration

The database is used to store contact form submissions. Here's how you can manage the database setup and connection:

* Database Name: portfolio_db
* Table Name: contacts, Admin_user

Each form submission adds a new record to the contacts table, storing the user's name, email, message, and timestamp.

# Deployment
## 1. Upload Files
* Log in to cPanel.
* Upload all project files to the public_html directory.
## 2. Set Up Database
* Create a new database and user via cPanel's MySQL Databases.
* Assign the user full permissions to the database.
* Import the admin_panel.sql file via phpMyAdmin.
## 3. Update PHP Files
Update the database credentials in:

* process_form.php
* dashboard.php
* admin_login.php

**Example:**

```php
$servername = "localhost";
$username = "cpanel_username";
$password = "cpanel_password";
$dbname = "cpanel_database";
```

# Testing

## Functional Testing
* Verify the contact form stores data in the database.
* Test admin panel login and dashboard functionalities.
## Cross-Browser Testing
Ensure compatibility with:

* Google Chrome
* Mozilla Firefox
* Microsoft Edge
* Safari
## Responsive Testing
* Check layouts on mobile, tablet, and desktop screens.

# Scripts and Code Examples

## Contact Form Submission
```php
if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $name = $_POST['name'];
    $email = $_POST['email'];
    $message = $_POST['message'];
    $sql = "INSERT INTO contacts (name, email, message) VALUES ('$name', '$email', '$message')";
    if ($conn->query($sql) === TRUE) {
        echo "Message saved!";
    }
}
```
## Admin Panel: Toggle Favorite
```php
if (isset($_POST['favorite_id'])) {
    $id = $_POST['favorite_id'];
    $sql = "UPDATE contacts SET is_favorite = NOT is_favorite WHERE id = $id";
    $conn->query($sql);
}
```





