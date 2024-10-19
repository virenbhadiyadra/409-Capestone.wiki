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

Multiple CSS files are used to manage styles for different sections and pages:

* style.css: Main stylesheet for general styles across the site.
* about.css: Specific styles for the about page.
* footer2.css: Styles dedicated to the footer.
* nav.css: Styles related to the navigation menu.

### JavaScript

There are two JavaScript files:

* nav.js: Handles the navigation bar's interactivity.
* script.js: General JavaScript functionality for interactivity, including animations and form validation.

# Backend Development (PHP)

The backend for this project is simple and focused on handling the contact form submission.

Contact Form Processing (process_form.php)
1. Form Submission: The form data from contact.html is sent via POST to process_form.php.
1. Validation: PHP sanitizes the inputs to ensure no malicious data is sent.
1. Database Insertion: The sanitized data is inserted into the contacts table in the MySQL database.
1. User Feedback: After submission, users are shown an alert (either success or error) and are redirected to the homepage.

Sample Code for process_form.php

```php
<?php
$servername = "localhost";
$username = "root";
$password = "";
$dbname = "portfolio_db";

$conn = new mysqli($servername, $username, $password, $dbname);

if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
}

if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $name = $conn->real_escape_string($_POST['name']);
    $email = $conn->real_escape_string($_POST['email']);
    $message = $conn->real_escape_string($_POST['message']);

    $sql = "INSERT INTO contacts (name, email, message) VALUES ('$name', '$email', '$message')";

    if ($conn->query($sql) === TRUE) {
        echo "<script>
                alert('Thank you! Your message has been sent successfully.');
                window.location.href = 'index.html';
              </script>";
    } else {
        echo "<script>
                alert('There was an error submitting your message. Please try again.');
                window.location.href = 'index.html';
              </script>";
    }

    $conn->close();
}
?>

```

# Database Integration

The database is used to store contact form submissions. Here's how you can manage the database setup and connection:

* Database Name: portfolio_db
* Table Name: contacts

Each form submission adds a new record to the contacts table, storing the user's name, email, message, and timestamp.

# Deployment

The project can be deployed on a web server using CPanel. Here's how to do it:

1. Upload Files to CPanel
* Log in to your hosting provider's CPanel.
* Navigate to File Manager and upload all project files to the public_html directory.
2. Set Up the Database on CPanel
* Go to MySQL Databases in CPanel.
* Create a new database and a user, then assign the user full permissions on the new database.
* Import the local database using PHPMyAdmin's import feature.
3. Update the PHP Database Connection
* Update the PHP database connection details in process_form.php to match your CPanel credentials:

```php
$servername = "your-cpanel-server";
$username = "your-cpanel-username";
$password = "your-cpanel-password";
$dbname = "your-cpanel-database";

```

# Testing
Thorough testing ensures that the site works across all devices and browsers.

**Functional Testing**
* Test the contact form to ensure data is submitted and stored in the database.
* Test navigation links to ensure they correctly route to all sections.

**Cross-Browser Testing**
Test the site in:

* Google Chrome
* Firefox
* Safari
* Microsoft Edge
* Responsive Testing

**Ensure the layout adjusts properly on:**

* Desktop
* Tablet
* Mobile devices



