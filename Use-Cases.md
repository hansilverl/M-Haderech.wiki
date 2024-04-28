## Use Case Template

**Name:** Manage Event Popups

**Brief Description:**  
This function allows an admin to manage popups on the homepage that display images relating to events or announcements. These popups are intended to catch the user's attention for current or upcoming events.

**Actors:**  
Admin

**Preconditions:**  
The admin must be authenticated and have access to the popup management interface.

**Basic Flow:**
1. Admin navigates to the popup management page on the admin panel.
2. Admin chooses to upload, remove, or edit an event popup.
3. Admin confirms the action taken and receives appropriate confirmation.

**Alternate Flows:**  
Not applicable.

**Exception Flows:**
- If an unsupported file type is uploaded, an error message is displayed.
- If a server error occurs during upload, an error message is displayed.

**Post Conditions:**  
The popup is correctly displayed or removed from the homepage as per admin’s actions

**Special Requirements:**  
All uploaded images should be in .PNG or .JPG format and meet size and resolution criteria.

---

**Name:** Make a donation

**Brief Description:**  
Guests and users can make donations to the organization via the website.

**Actors:**  
Guest, User

**Preconditions:**  
The actor has internet access and the donation functionality is operational.

**Basic Flow:**  
Actor selects “Donate” on the website and chooses an amount.
Actor enters payment details and confirms the donation.
System processes the payment and confirms the transaction.

**Alternate Flows:**  
The actor can choose to make the donation in someone else’s honor and provide that person’s details to notify them of the donation.

**Exception Flows:**  
Invalid payment details result in an error message.
A failed transaction due to processing error is communicated to the actor.

**Post Conditions:**  
Donation is recorded in the database and a receipt is sent to the actor’s email.

**Special Requirements:**  
The donation page must be secure.


**Name:** Fill Questionnaire

**Brief Description:**  
Actors complete a questionnaire assessing the impact of symptoms (a Hebrew version of this) and can save their scores if registered.

**Actors:**  
Guest, User

**Preconditions:**  
Guests can access the questionnaire; users must be logged in to save results.

**Basic Flow:**  
Actor completes and submits the questionnaire.
System calculates and presents the score.
Users are given an option to save the results.

**Alternate Flows:**  
If a registered user is not logged in, prompt to log in/register to save results after scoring.
If a user chooses not to save their results, the results are discarded after being shown.

**Exception Flows:**  
Invalid responses prompt correction.
A technical issue during score calculation displays an error.

**Post Conditions:**  
Score is presented and optionally saved to the user's account.

**Special Requirements:**  
The questionnaire must be accessible on various devices - should properly adjust to different screen sizes, and ensure user data security.

---

**Name:** Login

**Brief Description:**  
The process needed for users, including admins, to log into the system.

**Actors:**  
User, Admin

**Preconditions:**  
Users must be successfully logged in.

**Basic Flow:**  
1. Actor submits login credentials
2. System validates and grants access.

**Alternate Flows:**  
If the actor enters an incorrect username or password, the system displays an error message, and the actor can attempt to login again.
If the actor forgets their password, they can initiate a password reset process.

**Exception Flows:**  
Incorrect credentials display an error message.
System errors during login - display an error message.

**Post Conditions:**  
Successful login redirects to the account’s homepage, failure retains the actor on the login page.

**Special Requirements:**  
Secure transmission and storage of credentials are essential.

**Name:** View Questionnaire History

**Brief Description:**  
Allow registered users to view their completed questionnaire history and scores.

**Actors:**  
User, Admin

**Preconditions:**  
User is logged in with at least one completed questionnaire.

**Basic Flow:**  
User accesses “Questionnaire History” section.
System displays a list of completed questionnaires with scores.

**Alternate Flows:**  
If the user has no saved questionnaire history, the system displays a message indicating that there are no results to view, along with a suggestion to complete a questionnaire.

**Exception Flows:**  
No saved history results in a message indicating no results.
System retrieval errors display a message suggesting to try again later.

**Post Conditions:**  
Users view their questionnaire history without changes to the data.

**Special Requirements:**  
Data privacy and security are crucial.
A simplistic visual representation of the questionnaire history data should be displayed(user friendly).

---

**Name:** Generate donation reports

**Brief Description:**  
Admins can manage donation records and generate reports.

**Actors:**  
Admin

**Preconditions:**  
Actors must be logged with admin privileges to access the donation records.

**Basic Flow:**  
Admin navigates to “View Donations” and may utilize filters to manage records.
Admin can export data for reports.

**Alternate Flows:**  
If no donations match the search criteria, the system displays a message indicating no results found, and the admin can adjust the filters or search terms.

**Exception Flows:**  
No matching donations result in a ‘no results found’ message.
System errors during data fetching advise the admin to retry or contact support.

**Post Conditions:**  
Admin accesses and reviews donation records and can take further actions like report generation.

**Special Requirements:**  
Sorting and filtering functionality and data privacy compliance are needed.

...







# UML




![UML](https://github.com/hansilverl/M-Haderech/assets/80597930/853118cb-1df5-48f8-805c-5f700bdeacb8)



# Functional Requirements:



1. **User Authentication:**
    * Ability for users and admins to register, log in, and reset passwords.
2. **Managing donations:**
    * Facilities for guests and users to make donations.
    * Admin interface to view, manage, and generate reports on donations.
3. **Content Management:**
    * Admin capabilities to manage event popups, posts, and users.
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
    * Secure password reset mechanism.
    * Proper handling of donor information in compliance with data protection laws.
    * Secure authentication mechanism for admin and users to access different functionalities based on their roles.
    * Secure processing of financial transactions through an API.
2. **Usability:**
    * Minimal interfaces for managing content, questionnaires, and viewing histories.
    * Responsive scaling on chrome on mobile and computer screens.
3. **Reliability:**
    * Error handling mechanisms to display appropriate messages for unsupported file types, server errors, and processing errors.
    * Stable website - aim for minimal downtime.
4. **Performance:**
    * 2s questionnaire loading.
    * 3s response time
5. **Maintainability:**
    * Organization will be able to independently maintain the site, once the dev team is off the project.
    * Well-documented codebase for ease of maintenance and upgrades.
6. **Compliance:**
    * Data privacy compliance for user and donor data management.
7. **Scalability:**
    * Ability to handle a growing amount of work or the potential to enlarge to accommodate that growth.







# **<span style="text-decoration:underline;">Partitioning Main tasks</span>**



1. **Database Design & Integration:** Designing the database schema that will store all the information including user data, questionnaire history, posts, donations, and more. This task would involve setting up the database, defining relationships, and ensuring proper integration with the API.

<span style="text-decoration:underline;">Time Estimate:</span> 3-4 weeks


    <span style="text-decoration:underline;">Explanation:</span> Since database design is foundational to your project, allocate a bit more time to ensure thorough planning and implementation. This will give us room to address any challenges that may arise and to integrate the database seamlessly with your application. \




2. **User Management & Authentication:** This task includes the creation of the <span style="text-decoration:underline;">system's</span> ability to handle user registrations, logins and password resets. This could involve setting up a secure authentication system, user roles, and permissions.

<span style="text-decoration:underline;">Time Estimate:</span> 2 weeks


    <span style="text-decoration:underline;">Explanation:</span> Focus on implementing essential user management functionalities first, such as user registration and login. You can refine and add additional features later if time permits. \




3. **Admin interface - Content Management System (CMS):** This task involves developing the admin functionalities such as managing event popups, managing posts, modifying user roles, viewing donations and managing the questionnaires. The CMS will enable admins to easily update and manage dynamic content on the platform.

<span style="text-decoration:underline;">Time Estimate:</span> 3-4 weeks


    <span style="text-decoration:underline;">Explanation:</span> Start with basic admin functionalities and prioritize features based on importance. Allow time for iterative development and feedback from your team to ensure the CMS meets your project requirements. \




4. **Questionnaire Management:** Creating the ability for users to fill out questionnaires, saving them, and viewing the questionnaire history.

<span style="text-decoration:underline;">Time Estimate:</span> 1 week


    <span style="text-decoration:underline;">Explanation:</span> Begin with the core functionality of allowing users to fill out questionnaires and save them. You can later enhance this feature with additional functionalities such as viewing questionnaire history. \




5. ** Front-End Development:** The visual and interactive components of the platform will need to be designed and implemented. This includes the layout for the different types of users (admins, registered users, and guests), forms for questionnaires, registration and login interfaces, and responsive design for accessibility on various devices.

    <span style="text-decoration:underline;">Time Estimate:</span> 2-3 weeks


    <span style="text-decoration:underline;">Explanation:</span> Frontend development can be time-consuming, especially when considering the various user interfaces and ensuring responsiveness across different devices. Allocate sufficient time for designing, implementing, and testing frontend components. \


6. **Donation Handling:** Implementing the functionality for guests to make donations and for admins to view those donations. This task involves setting up payment API, and integrating the donation record with the database.

	<span style="text-decoration:underline;">Time Estimate:</span> 1 week


    <span style="text-decoration:underline;">Explanation:</span> Prioritize setting up basic donation functionality first, allowing guests to make donations. You can later refine and add more features as time allows.


    Table:


<table>
  <tr>
   <td><strong>ID</strong>
   </td>
   <td><strong>Task-name</strong>
   </td>
   <td><strong>Duration</strong>
   </td>
   <td><strong>Dependency </strong>
   </td>
  </tr>
  <tr>
   <td>1
   </td>
   <td>Database Design & Integration
   </td>
   <td>3-4 weeks
   </td>
   <td>N/A
   </td>
  </tr>
  <tr>
   <td>2
   </td>
   <td>User Management & Authentication
   </td>
   <td>2 weeks
   </td>
   <td>1
   </td>
  </tr>
  <tr>
   <td>3
   </td>
   <td>Admin interface - Content Management System (CMS)
   </td>
   <td>3-4 weeks
   </td>
   <td>1,2
   </td>
  </tr>
  <tr>
   <td>4
   </td>
   <td>Questionnaire Management
   </td>
   <td>1 week
   </td>
   <td>1,2
   </td>
  </tr>
  <tr>
   <td>5
   </td>
   <td> Front-End Development
   </td>
   <td>2-3 weeks
   </td>
   <td>1,2,3
   </td>
  </tr>
  <tr>
   <td>6
   </td>
   <td>Donation Handling
   </td>
   <td>1 week
   </td>
   <td>1
   </td>
  </tr>
</table>


**Gantt chart**


![alt_text](images/image2.png "image_tooltip")
**_ \
Made on onlinegantt.com_**

**<span style="text-decoration:underline;">Database Design & Integration</span>**

As a developer, I want to design and set up a relational database so that I can ensure data integrity, security, and quick access for the application's functionalities.

**<span style="text-decoration:underline;">User Management & Authentication</span>**

As a new or returning user, I want to have a secure and reliable authentication system so that I can protect my data and securely access my account.

**<span style="text-decoration:underline;">Admin Interface - CMS</span>**

As an administrator, I want to have an interface to manage application content and users so that I can maintain the application’s content and user base effectively.

**<span style="text-decoration:underline;">Questionnaire Management</span>**

As a registered user, I want to be able to submit and review questionnaires so that I can engage with the platform and access personal insights.

**<span style="text-decoration:underline;">Front-End Development</span>**

As a user (admin, registered user, guest), I want to interact with an intuitive, responsive front-end so that I can have a good user experience across devices and roles.

**<span style="text-decoration:underline;">Donation Handling</span>**

As a guest wanting to donate, I want to have a simple way to donate so that I can support the platform financially.

As an administrator, I want to track and manage donations easily so that I can manage funds and support the platform’s financial needs.

Who: Developers.

What: Need to design a scalable, efficient database.

Why: To ensure data integrity, security, and quick access for app functionalities.

**<span style="text-decoration:underline;">User Management & Authentication</span>**

Brief Description: Implement secure user registration, login, and password management.

Who: New and returning users.

What: Need a secure and reliable authentication system.

Why: To protect user data and ensure that users can securely access their accounts.

Conversations: Discuss using existing authentication frameworks vs. custom solutions, encryption methods for passwords, and user session management.

Tests: Users can register, login, and reset passwords without issues, and unauthorized access attempts are blocked.

**<span style="text-decoration:underline;">Admin Interface - CMS</span>**

Brief Description: Develop admin controls for content and user management.

Who: Administrators.

What: Need an interface to manage application content and users.

Why: To maintain the application’s content and user base effectively.

Conversations: Prioritize essential features, discuss UI/UX for admin ease of use, and consider scalability for future functionalities.

Tests: Admins can easily perform all intended management tasks within the CMS.

**<span style="text-decoration:underline;">Questionnaire Management</span>**

Brief Description: Enable users to complete and manage questionnaires.

Who: Registered users.

What: Need functionality to submit and review questionnaires.

Why: To engage with the platform and provide or access personal insights.

Conversations: Discuss the types of questionnaires, storage of responses, and user interface for completing/viewing them.

Tests: Users can complete questionnaires and view their history without issues.

**<span style="text-decoration:underline;">Front-End Development</span>**

Brief Description: Design and implement the user interface for various roles.

Who: All platform users (admins, registered users, guests).

What: Need an intuitive, responsive front-end.

Why: To ensure a good user experience across devices and user roles.

Conversations: Layouts, design consistency, accessibility, and responsive design considerations.

Tests: The front-end is functional, responsive, and user-friendly on various devices and browsers.

**<span style="text-decoration:underline;">Donation Handling</span>**

Brief Description: Set up a system for making and managing donations.

Who: Guests and administrators.

What: Need a simple way for guests to donate and admins to track these donations.

Why: To support the platform financially and allow admins to manage funds.

Conversations: Discuss payment gateways, security of transactions, and integration with the database.

Tests: Donations can be made easily, and admins can accurately track and manage them.



**Initiative: Admin Management**

1. Epic: Manage Questionnaire

   - Story: Create New Questionnaire

     - Task: Design questionnaire creation form

       - Sub-task: Define required fields

       - Sub-task: Create form layout in UI

     - Task: Implement form data validation

       - Sub-task: Write validation rules for each field

       - Sub-task: Test validation on frontend

   - Story: Update Existing Questionnaire

     - Task: Develop functionality to retrieve and display an existing questionnaire

       - Sub-task: Create API endpoint to fetch questionnaire data

       - Sub-task: Design UI component to display questionnaire

     - Task: Enable editing of questionnaire fields

       - Sub-task: Implement editable form fields

       - Sub-task: Test update flow

2. Epic: Manage Users

   Story: User Creation

     - Task: Build user creation interface

       - Sub-task: Design UI form for new user details

       - Sub-task: Implement user role selection

     - Task: Set up user creation logic in backend

       - Sub-task: Develop API endpoint for new user creation

       - Sub-task: Handle role-based permissions

   Story: User Moderation

     - Task: Enable account suspension functionality

       - Sub-task: Add suspend button to user profile

       - Sub-task: Write logic to deactivate user login

3. Epic: Manage Posts

   - Story: Post Publishing

     - Task: Create post editor interface

       - Sub-task: Integrate WYSIWYG editor

       - Sub-task: Add image and video upload features

     - Task: Implement publish and draft saving options

       - Sub-task: Write backend service for post state management

       - Sub-task: Test draft and publish functionalities

4. Epic: Manage Event Popups

   - Story: Popup Creation

     - Task: Build a popup configuration module

       - Sub-task: Design popup template options

       - Sub-task: Code logic for displaying popups based on triggers

   - Story: Popup Scheduling

     - Task: Develop scheduling functionality for popups

       - Sub-task: Implement date and time picker in UI

       - Sub-task: Create database model for event scheduling



**Initiative: User Experience Enhancement**

Epic: Questionnaire Interaction

     Story: Access and View Questionnaire History

       Task: Develop feature for users to view their completed questionnaires

         Sub-task: Implement backend service to retrieve user's questionnaire history

         Sub-task: Design front-end component to list history

       Story: Participate in New Questionnaire

       Task: Facilitate users in filling out new questionnaires

         Sub-task: Design user interface for questionnaire interaction

         Sub-task: Ensure input validation and submission to the backend

Initiative: Community Engagement and Growth

  Epic: Information Access

       Story: Public Post Viewing

       Task: Implement view-only access to posts for guests

         Sub-task: Create a filterable list of posts

         Sub-task: Design a guest-friendly interface for post engagement

  Epic: Onboarding

       Story: User Registration Process

       Task: Simplify the registration process for new users

         Sub-task: Design a user registration form

   

  Epic: Contribution

       Story: Donation Facilitation

       Task: Create an easy-to-use donation process

         Sub-task: Design donation form with multiple payment options

         Sub-task: Secure ly integrate with payment APIs for transactions

<p dir="rtl">
</p>

