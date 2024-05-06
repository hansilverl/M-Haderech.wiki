##  **<span style="text-decoration:underline;">Partitioning Main tasks</span>**



1. **Database Design & Integration:** Designing the database schema that will store all the information including user data, questionnaire history, posts, donations, and more. This task would involve setting up the database, defining relationships, and ensuring proper integration with the API.

<span style="text-decoration:underline;">Time Estimate:</span> 3-4 weeks




2. **User Management & Authentication:** This task includes the creation of the <span style="text-decoration:underline;">system's</span> ability to handle user registrations, logins and password resets. This could involve setting up a secure authentication system, user roles, and permissions.

<span style="text-decoration:underline;">Time Estimate:</span> 2 weeks




3. **Admin interface - Content Management System (CMS):** This task involves developing the admin functionalities such as managing event popups, managing posts, modifying user roles, viewing donations and managing the questionnaires. The CMS will enable admins to easily update and manage dynamic content on the platform.

<span style="text-decoration:underline;">Time Estimate:</span> 3-4 weeks



4. **Questionnaire Management:** Creating the ability for users to fill out questionnaires, saving them, and viewing the questionnaire history.

<span style="text-decoration:underline;">Time Estimate:</span> 1 week




5. ** Front-End Development:** The visual and interactive components of the platform will need to be designed and implemented. This includes the layout for the different types of users (admins, registered users, and guests), forms for questionnaires, registration and login interfaces, and responsive design for accessibility on various devices.

    <span style="text-decoration:underline;">Time Estimate:</span> 2-3 weeks



6. **Donation Handling:** Implementing the functionality for guests to make donations and for admins to view those donations. This task involves setting up payment API, and integrating the donation record with the database.

	<span style="text-decoration:underline;">Time Estimate:</span> 1 week


## Task Dependency Chart:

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


## **Gantt chart**
![Online Gantt 20240418](https://github.com/hansilverl/M-Haderech/assets/80597930/b4344aac-b0a3-4440-8beb-f03b51ca16c3)
_Made on onlinegantt.com_
