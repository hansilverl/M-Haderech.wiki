# UML

![UML](
![image](https://github.com/hansilverl/M-Haderech/assets/80597930/11beeaed-d97a-46c7-a95f-0245edbdce92)
## Use Case Templates



**Name:** Make a donation

* **Brief Description:**  
  Guests and users can make donations to the organization via the website.

* **Actors:**  
  Guest, User

* **Preconditions:**  
  The actor has internet access and the donation functionality is operational.

* **Basic Flow:**  
  Actor selects “Donate” on the website and chooses an amount.
  Actor enters payment details and confirms the donation.
  System processes the payment and confirms the transaction.

* **Alternate Flows:**  
  The actor can choose to make the donation in someone else’s honor and provide that person’s details to notify them of the donation.

* **Exception Flows:**  
  Invalid payment details result in an error message.
  A failed transaction due to processing error is communicated to the actor.

* **Post Conditions:**  
  Donation is recorded in the database and a receipt is sent to the actor’s email.

* **Special Requirements:**  
  The donation page must be secure.


***


**Name:** Fill Questionnaire

* **Brief Description:**  
  Actors complete a questionnaire assessing the impact of symptoms (a Hebrew version of this) and can save their scores if registered.

* **Actors:**  
  Guest, User

* **Preconditions:**  
  Guests can access the questionnaire; users must be logged in to save results.

* **Basic Flow:**  
  Actor completes and submits the questionnaire.
  System calculates and presents the score.
  Users are given an option to save the results.

* **Alternate Flows:**  
  If a registered user is not logged in, prompt to log in/register to save results after scoring.
  If a user chooses not to save their results, the results are discarded after being shown.

* **Exception Flows:**  
  Invalid responses prompt correction.
  A technical issue during score calculation displays an error.

* **Post Conditions:**  
  Score is presented and optionally saved to the user's account.

* **Special Requirements:**  
  The questionnaire must be accessible on various devices - should properly adjust to different screen sizes, and ensure user data security.

***

**Name:** Login

* **Brief Description:**  
  The process needed for users, including admins, to log into the system.

* **Actors:**  
  User, Admin

* **Preconditions:**  
  Users must be successfully logged in.

* **Basic Flow:**  
  1. Actor submits login credentials
  2. System validates and grants access.

* **Alternate Flows:**  
  If the actor enters an incorrect username or password, the system displays an error message, and the actor can attempt to login again.
  If the actor forgets their password, they can initiate a password reset process.

* **Exception Flows:**  
  Incorrect credentials display an error message.
  System errors during login - display an error message.

* **Post Conditions:**  
  Successful login redirects to the account’s homepage, failure retains the actor on the login page.

* **Special Requirements:**  
  Secure transmission and storage of credentials are essential.

***

**Name:** View Questionnaire History

* **Brief Description:**  
  Allow registered users to view their completed questionnaire history and scores.

* **Actors:**  
  User, Admin

* **Preconditions:**  
  User is logged in with at least one completed questionnaire.

* **Basic Flow:**  
  User accesses “Questionnaire History” section.
  System displays a list of completed questionnaires with scores.

* **Alternate Flows:**  
  If the user has no saved questionnaire history, the system displays a message indicating that there are no results to view, along with a suggestion to complete a questionnaire.

* **Exception Flows:**  
  No saved history results in a message indicating no results.
  System retrieval errors display a message suggesting to try again later.

* **Post Conditions:**  
  Users view their questionnaire history without changes to the data.

* **Special Requirements:**  
  Data privacy and security are crucial.
  A simplistic visual representation of the questionnaire history data should be displayed(user friendly).

***

**Name:** Generate donation reports

* **Brief Description:**  
  Admins can manage donation records and generate reports.

* **Actors:**  
  Admin

* **Preconditions:**  
  Actors must be logged with admin privileges to access the donation records.

* **Basic Flow:**  
  Admin navigates to “View Donations” and may utilize filters to manage records.
  Admin can export data for reports.

* **Alternate Flows:**  
  If no donations match the search criteria, the system displays a message indicating no results found, and the admin can adjust the filters or search terms.

* **Exception Flows:**  
  No matching donations result in a ‘no results found’ message.
  System errors during data fetching advise the admin to retry or contact support.

* **Post Conditions:**  
  Admin accesses and reviews donation records and can take further actions like report generation.

* **Special Requirements:**  
  Sorting and filtering functionality and data privacy compliance are needed.

