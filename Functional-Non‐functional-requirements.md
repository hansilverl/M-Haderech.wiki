# Functional Requirements:



1. **User Authentication:**
    * Ability for users and admins to register, log in, and reset passwords.
2. **Managing donations:**
    * Facilities for guests and users to make donations.
    * Admin interface to view, manage, and generate reports on donations.
3. **Content Management:**
    * Admin capabilities to manage posts and users.
    * Creation, modification, and removal of content in real-time.
4. **Questionnaire Management:**
    * Users and guests can fill out questionnaires.
    * Admins can create, edit, and delete questionnaires.
    * Calculation and presentation of scores from questionnaire submissions.
    * Storage and retrieval of user questionnaire history and scores.
5. **Data Management:**
    * Admin functionalities to manage user accounts, including deletion or editing of user roles and access privileges.




# Non-Functional Requirements:



1. **Security:**
    * Compliance with PCI standards for donation processing.
    * Secure password reset mechanism (confirmation email).
    * Proper handling of donor information in compliance with data protection laws.
    * Secure authentication mechanism for admin and users to access different functionalities based on their roles.
    * Secure processing of financial transactions through an API.
2. **Usability:**
    * Minimal interfaces - every page should be reachable in a maximum of four clicks.
    * Responsive web page scaling on chrome on mobile and computer screens.
3. **Performance:**
    * 2s questionnaire loading.
    * 3s response time
4. **Maintainability:**
    * Organization will be able to independently edit/remove/add content to the site, once the dev team is off the project.
    * Well-documented codebase for ease of maintenance and upgrades.
5. **Compliance:**
    * Data privacy compliance for user and donor data management.
