# Usability testing

## 1. General Usability Testing
* Navigation: Test if all links (Home, About, Projects, Contact) are working correctly and lead to the intended pages.
* Responsiveness: Verify if the website adjusts smoothly across different screen sizes (desktop, tablet, mobile).
* Clarity of Content: Ensure the text, images, and sections are easy to read and understand.
* Visual Appeal: Test if the color scheme, animations, and overall design are engaging and professional.

## 2. Functional Testing
### Contact Form:
* Validate that form fields (name, email, message) accept valid inputs and display error messages for invalid inputs.
* Test if the form data is being saved to the MySQL database successfully.
* Ensure users receive feedback (e.g., success or error messages) after form submission.
### Admin Panel:
* Test if login functionality works with correct and incorrect credentials.
* Verify if the admin panel displays contact form messages correctly.
* Check if the "Mark as Favorite" feature toggles correctly and persists after page refresh.
* Confirm that the "Delete" button removes messages from the database.
* Test the logout button functionality.

# Direction for testing

* Find testimonials —> go through 1-2 projects —> Look for certificates I got —> visit my social handle —> fill out the contact form and send it.


* Admin panel (alt + ctrl + shift + v) —-> login (‘admin’ ‘Admin@123’) —> Read new message —> delete the message

# Review 1  

* Mobile Menu has a lot of space
* Footer (Home page) has lot of space
* Testimonials takes lots of time, not manual movement
* Contact form fonts
* contact form not working
* admin panel not working
* About page fonts
* Contact form footer on desktop

# Review 2

* Spacing
* Active state for menu
* Navigation menu changing on about page

# Key Issues and Changes from Review 1:

# Usability Testing Results and Recommended Changes

## Mobile Menu Spacing
- **Issue**: The mobile menu layout has excessive padding or margins, leading to inefficient use of space.
- **Solution**: Reduce padding and margins for the mobile menu layout to optimize space usage.

---

## Footer Spacing (Home Page)
- **Issue**: Excessive space in the footer reduces the visual balance of the page.
- **Solution**: Adjust footer margins and padding to ensure a balanced layout on the homepage.

---

## Testimonial Slider
- **Issue**: Testimonial slider takes too long to switch between testimonials and lacks manual controls.
- **Solution**: Add navigation controls (e.g., buttons/dots) and reduce automatic transition time for better user interaction.

---

## Contact Form Fonts
- **Issue**: Fonts in the contact form are inconsistent with the overall website design.
- **Solution**: Use consistent and readable fonts for the form fields and placeholders to align with the website's typography.

---

## Contact Form Not Working
- **Issue**: The contact form does not submit or store data correctly in the database.
- **Solution**: Debug the PHP script, validate form inputs, and fix database connection issues to ensure proper functionality.

---

## Admin Panel Not Working
- **Issue**: Admin panel login and functionalities (e.g., viewing messages, marking favorites) are not operational.
- **Solution**: Fix login logic, session management, and database queries for message and favorite functionalities.

---

## About Page Fonts
- **Issue**: Fonts used on the About page are inconsistent or visually unappealing.
- **Solution**: Use consistent typography and adjust font size/weight for better readability and alignment with the website design.

---

## Contact Form Footer Issue
- **Issue**: The contact form overlaps or pushes the footer, creating layout issues on desktop screens.
- **Solution**: Fix CSS layout issues to prevent the footer from overlapping with the form and ensure proper alignment.

---

## Section Spacing
- **Issue**: Inconsistent spacing between sections creates visual imbalance.
- **Solution**: Standardize spacing between sections using CSS utilities to maintain a clean and balanced layout.

---

## Active State for Menu
- **Issue**: No clear active state for the navigation menu, making it harder for users to identify the current page.
- **Solution**: Implement and style an "active" state for the current menu item to improve navigation clarity.

---

## Navigation Menu on About Page
- **Issue**: The navigation menu style or layout is inconsistent on the About page.
- **Solution**: Fix CSS inconsistencies and ensure the navigation menu design is uniform across all pages.

---





