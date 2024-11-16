# Overview

The Admin Panel is a secure area of the portfolio website that allows the administrator to:

* View messages submitted via the contact form.
* Mark messages as favorites for prioritization.
* Delete unnecessary messages.

# Accessing the Admin Panel

## 1. Login
* Navigate to the Admin Login page using the shortcut (Alt + Ctrl + Shift + V) or by directly entering the URL: http://yourwebsite.com/admin_login.html.

* Enter the following credentials:

1. Username: admin
1. Password: Admin@123
If the credentials are correct, you will be redirected to the Admin Dashboard (dashboard.php).

# Features of the Admin Panel
## 1. View Messages
* Location: On the dashboard.
* Details Displayed:
1. Name: Name of the person who submitted the message.
1. Email: Email address of the sender.
1. Message: The submitted message.
1. Favorite Status: Indicates whether the message is marked as a favorite.

## 2. Mark Messages as Favorites
How to Use:
* Each message has a "Mark as Favorite" or "Unmark" button under the "Favorite" column.
* Click the button to toggle the favorite status of a message.
* Favorite messages are highlighted and prioritized on the dashboard.

## 3. Delete Messages
How to Use:
* Each message has a "Delete" button under the "Action" column.
* Click the button to delete a message.
* A confirmation prompt will appear before deletion.

## 4. Logout
* Location: A "Logout" button is located at the bottom of the dashboard.
* Functionality: Clicking the logout button will:
1. End the admin session.
1. Redirect you to the Admin Login page.

# Database Schema for Admin Panel

## 1. admin_users Table
Stores admin credentials.

```sql
CREATE TABLE admin_users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Security Features
* Password Hashing: Admin passwords are hashed using PHP's password_hash() function.
* Session Management: Admin sessions are validated before granting access to the dashboard or other admin pages.
* Input Validation: All inputs are sanitized before being stored in the database.

## Troubleshooting
### 1. Forgot Password
Use the database to manually reset the admin password:


```sql
UPDATE admin_users SET password = 'new_hashed_password' WHERE username = 'admin';
```
Replace 'new_hashed_password' with the result of a PHP password_hash() function.
### 2. Unable to Log In
* Verify that the admin username and password exist in the admin_users table.
* Ensure the database connection settings in admin_login.php are correct.

### 3. Messages or Projects Not Displaying
* Check if the database (contacts and projects tables) has entries.
* Ensure the database connection is configured correctly in dashboard.php.
