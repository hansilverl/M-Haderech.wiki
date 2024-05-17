## **<span style="text-decoration:underline;">Partitioning Main tasks</span>**

1. **Database Design & Integration:** Designing the database schema that will store all the information including user data, questionnaire history, posts, donations, and more. This task would involve setting up the database, defining relationships, and ensuring proper integration with the API.

    <span style="text-decoration:underline;">Time Estimate:</span> 3 weeks

    <span style="text-decoration:underline;">Explanation:</span> Since database design is foundational to our project, we must allocate enough time to ensure thorough planning and implementation. This will give us room to address any challenges that may arise and to integrate the database seamlessly with the website.

2. **User Management & Authentication:** This task includes the creation of the system's ability to handle user registrations, logins, and password resets. This could involve setting up a secure authentication system, user roles, and permissions.

    <span style="text-decoration:underline;">Time Estimate:</span> 1 week

    <span style="text-decoration:underline;">Explanation:</span> Focus on implementing essential user management functionalities first, such as user registration and login.

3. **Admin interface - Content Management System (CMS):** This task involves developing the admin functionalities such as managing posts, modifying user roles, viewing donations, and managing the questionnaires. The CMS will enable admins to easily update and manage dynamic content on the platform.

    <span style="text-decoration:underline;">Time Estimate:</span> 2 weeks

    <span style="text-decoration:underline;">Explanation:</span> Start with basic admin functionalities and prioritize features based on importance. Allow time for iterative development and feedback from the team and customer to ensure the CMS meets our project requirements.

4. **Questionnaire Management:** Creating the ability for users to fill out questionnaires, saving them, and viewing the questionnaire history.

    <span style="text-decoration:underline;">Time Estimate:</span> 1 week

    <span style="text-decoration:underline;">Explanation:</span> Begin with the core functionality of allowing users to fill out questionnaires and save them. May later enhance this feature with additional functionalities such as viewing questionnaire history.

5. **Front-End Development:** The visual and interactive components of the platform will need to be designed and implemented. This includes the layout for the different types of users (admins, registered users, and guests), forms for questionnaires, registration and login interfaces, and responsive design for accessibility on various devices.

    <span style="text-decoration:underline;">Time Estimate:</span> 2-3 weeks

    <span style="text-decoration:underline;">Explanation:</span> Frontend development can be time-consuming, especially when considering the various user interfaces and ensuring responsiveness across different devices. It’s vital to allocate sufficient time for designing, implementing, and testing frontend components.

6. **Donation Handling:** Implementing the functionality for guests to make donations and for admins to view those donations. This task involves setting up a payment API, and integrating the donation record with the database.

    <span style="text-decoration:underline;">Time Estimate:</span> 1 week

    <span style="text-decoration:underline;">Explanation:</span> Prioritize setting up basic donation functionality first, allowing guests to make donations. Can later refine and upgrade to a fancier interface or paywall.

7. **Testing:** This critical phase involves rigorous testing of all the components developed. It includes unit testing, integration testing, system testing, and user acceptance testing (UAT). This phase ensures that all functionalities work as intended and meet the quality standards before the final deployment.

    <span style="text-decoration:underline;">Time Estimate:</span> 2 weeks

    <span style="text-decoration:underline;">Explanation:</span> Allocate sufficient time for comprehensive testing to identify and fix bugs or issues that may arise. This phase will involve automated and manual testing methods to cover all aspects of the application. Given the complexity of integrating various components like database interactions, user management, front-end interfaces, and payment processing, thorough testing is crucial to ensure the reliability and robustness of the platform. Testing will start during the other development phases.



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
   <td>A
   </td>
   <td>Database Design & Integration
   </td>
   <td>2-3 weeks
   </td>
   <td>N/A
   </td>
  </tr>
  <tr>
   <td>B
   </td>
   <td>User Management & Authentication
   </td>
   <td>1 weeks
   </td>
   <td>A
   </td>
  </tr>
  <tr>
   <td>C
   </td>
   <td>Admin interface - Content Management System (CMS)
   </td>
   <td>2 weeks
   </td>
   <td>A, B 
   </td>
  </tr>
  <tr>
   <td>D
   </td>
   <td>Questionnaire Management
   </td>
   <td>1 week
   </td>
   <td>A, B
   </td>
  </tr>
  <tr>
   <td>E
   </td>
   <td> Front-End Development
   </td>
   <td>2-3 weeks
   </td>
   <td>A, B, C
   </td>
  </tr>
  <tr>
   <td>F
   </td>
   <td>Donation Handling
   </td>
   <td>1 week
   </td>
   <td>A, E
   </td>
  </tr>
  <tr>
   <td>G
   </td>
   <td>Testing
   </td>
   <td>1 week
   </td>
   <td>F, D
   </td>
  </tr>
</table>



## **Dependency diagram & Critical Path**
![Dependency diagram](https://github.com/hansilverl/M-Haderech/assets/80597930/f4404bbe-4997-4112-a923-5ff72ada5082)
_The critical path is denoted by the red arrows_

## **Gantt chart**
![Online Gantt 20240418](https://github.com/hansilverl/M-Haderech/assets/80597930/b4344aac-b0a3-4440-8beb-f03b51ca16c3)
_Made on onlinegantt.com_
