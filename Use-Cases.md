# UML

![UML](https://github.com/hansilverl/M-Haderech/assets/80597930/d6be8ce1-4728-4324-830a-0509b7ef2dfb)

## Use Case Templates


**Name**: Donate

**Brief Description**: Guests and users can make donations to the organization via the website.

**Actors**: Guest, User

**Preconditions**:



* The actor has internet access and the donation functionality is operational.

**Basic Flow:**


1. Actor selects “Donate” on the website and chooses an amount.
2. Actor enters payment details and confirms the donation.
3. System processes the payment and confirms the transaction.

**Alternate Flows:** 
N/A

**Exception Flows:**



* Invalid payment details result in an error message.
* A failed transaction due to processing error is communicated to the user.

**Post Conditions:**



* Donation is recorded in the database and a receipt is sent to the actor’s email.

**Special Requirements:**



* The donation page must be secure and comply with PCI standards (a set of security standards for businesses that process, store or transmit credit card information).

----

**Name:** Fill Questionnaire

**Brief Description:** Actors complete a questionnaire assessing the impact of symptoms (a Hebrew version of [this](https://www.hyperemesis.org/tools/help-score/)) and can save their scores if registered.

**Actors:** Guest, User

**Preconditions:**



* Guests can access the questionnaire; Users must be logged in to save results.

**Basic Flow:**



1. Actor completes and submits the questionnaire.
2. System calculates and presents the score.
3. Users are given an option to save the results.

**Alternate Flows:**



* If a registered user is not logged in, prompt to log in/register to save results after scoring.
* If a user chooses not to save their results, the results are discarded after being shown.

**Exception Flows:**



* Invalid responses prompt correction.
* A technical issue during score calculation displays an error.

**Post Conditions:**



* Score is presented and optionally saved to the user's account.

**Special Requirements:**



* The questionnaire must be accessible on various devices - should properly adjust to different screen sizes.

----

**Name:** Login

**Brief Description:** The process needed for users, including admins, to log into the system.

**Actors:** User, Admin

**Preconditions:**



* Users must be successfully logged in.

**Basic Flow:**



1. 1. Actor submits login credentials
2. 2. System validates and grants access.

**Alternate Flows:**



* If the actor enters an incorrect username or password, the system displays an error message, and the actor can attempt to login again.

**Exception Flows:**



* Incorrect credentials display an error message.
* System errors during login - display an error message.

**Post Conditions:**



* Successful login redirects to the account’s homepage, failure retains the actor on the login page.

**Special Requirements:**



* Secure transmission and storage of credentials are essential.

----

**Name:** View Questionnaire History

**Brief Description:** Allow registered users to view their completed questionnaire history and scores .

**Actors:** User, Admin

**Preconditions:**



* User is logged in and has completed and saved at least one questionnaire.

**Basic Flow:**



1. User accesses “Questionnaire History” section.
2. System displays a list of completed questionnaires with scores.

**Alternate Flows:**



* If the user has no saved questionnaire history, the system displays a message indicating that there are no results to view, along with a suggestion to complete a questionnaire.

**Exception Flows:**



* No saved history results in a message indicating no results.
* System retrieval errors display a message suggesting to try again later.

**Post Conditions:**



* Users view their questionnaire history without changes to the data.

**Special Requirements:** 
N/A

----
**Name:** Generate donation reports

**Brief Description:** Admins can manage donation records and generate reports.

**Actors:** Admin

**Preconditions:**



* Actors must be logged with admin privileges to access the donation records.

**Basic Flow:**



1. Admin logs in to the system with administrative credentials.
2. Admin navigates to “View Donations” and may utilize filters to manage records.
3. Admin selects the option to generate reports of donation records.
4. Admin configures the parameters for the report, such as date range, response metrics, and other relevant criteria.
5. System processes the selected donation data and generates a comprehensive report.
6. Admin has the option to export the reports to excel.

**Alternate Flows:**
N/A

**Exception Flows:**



* If no donation data matches the specified criteria the system displays a message indicating no matching data found.
* System errors during data fetching advise the admin to retry..

**Post Conditions:**



* Admin accesses and reviews donation records and can take further actions like report generation.

**Special Requirements:**



* Sorting and filtering functionality.


----
**Name:** Manage Users

**Brief Description:** This use case allows an admin to manage the user accounts, including deleting accounts or changing access privileges.

**Actors:** Admin

**Preconditions:** Admin must be logged into the system with administrative privileges.

**Basic Flow:**



1. Admin accesses the user management interface.
2. Admin selects an option: edit or delete a user account.
3. Admin performs the selected action and receives a confirmation of the completion.

**Alternate Flows:** 
N/A

**Exception Flows:**



* If there is a server error during account modification or deletion, the system displays a System error' message.

**Post Conditions:**



* Upon successful edit, the user account privileges are updated.
* Upon successful deletion, the user account is removed from the system.

----

**Name:** Manage Posts

**Brief Description:** Allows an admin to create, edit, and delete posts that provide information or updates to users on the website.

**Actors:** Admin

**Preconditions:** Admin is authenticated and has access to the content management system.

**Basic Flow:**

1. Admin navigates to the post management section.

2. Admin chooses to create a new post, edit an existing post, choose a label, or delete a post.

3. Admin performs the action and receives a confirmation of completion.

**Alternate Flows:** 
N/A

**Exception Flows:**



* If there is a server error during the creation or deletion of a post, display a 'Server error' message.

**Post Conditions:**



* Upon successful creation or edit, the post is displayed on the website as intended.
* Upon successful deletion, the post is no longer visible or accessible on the website.

**Special Requirements:**



* The system should support multimedia content uploads and ensure proper display across different devices.

----

**Name:** Register (Sign Up)

**Brief Description:** Enables guests to create a new account on the website, allowing them to access additional features such as saving questionnaire results and viewing donation history.

**Actors:** Guest

**Preconditions:** Guests must have access to the website and the registration functionality must be operational.

**Basic Flow:**



1. Guess click “Sign Up” button
2. Guests fill in the registration form with personal information and desired credentials. 
3. Guest submits the form.
4. The system creates the new account and confirms account creation to the guest.

**Alternate Flows:** 
N/A

**Exception Flows:**



* If the chosen username is already taken, the system displays a 'Username not available' message.
* If there is a server or network error during registration, the system displays an appropriate error message.

**Post Conditions:**

Upon successful registration, the guest's account is active, and they can log in and use the website features.

**Special Requirements:**
N/A


----

**Name:** Reset Password

**Brief Description:** Allows actors to securely reset their password if they have forgotten it or wish to change it for security reasons.

**Actors:** User, Admin.

**Preconditions:** Users must have an existing account and access to their registered email address.

**Basic Flow:**



1. User requests a password reset from user settings.
2. User receives a password reset link via email.
3. User follows the link and sets a new password, confirming the change.

**Alternate Flows:** 


* User can request password reset on login screen if logged out:

  1. User clicks “Reset password” 
  2. User receives a password reset link via email. 
  3. User follows the link and sets a new password, confirming the change.


**Exception Flows:**



* If the reset link is invalid or expired, the system displays a 'Link invalid or expired' message and the process is restarted.
* If there is a server error during the password change, the system displays a 'Server error' message.

**Post Conditions:**

Upon successful password reset, the user can log in with the new password.

**Special Requirements:**



* The system must ensure the password reset process is secure.


----

**Name:** Manage Questionnaires

**Brief Description:** This use case enables an admin to create, modify, or remove questions from the questionnaires provided to users. These questionnaires are designed to assess and gather data regarding the user's illness status.

**Actors:** Admin

**Preconditions:** The admin must be logged in with sufficient privileges to access the questionnaire management tools.

**Basic Flow:**



1. The admin accesses the questionnaire management section from the admin panel.
2. The system displays existing questionnaires and options to create a new questionnaire, edit questions, or delete an entire questionnaire.
3. The admin selects the desired action.
4. If creating or editing, the admin inputs or modifies the necessary information for the questions and saves changes.
5. If deleting, the admin confirms the removal of the questionnaire.
6. The system updates to reflect the changes made by the admin and confirms the completion of the action.

**Alternate Flows:** 
N/A

**Exception Flows:**



* If the admin attempts to save a questionnaire with incomplete or invalid information (e.g. missing the points amount for a specific answer), the system displays an error message detailing the issue.
* If there is a technical issue that prevents the saving or deletion of questionnaire information, the system notifies the admin of the error and may suggest actions to resolve it.

**Post Conditions:**


* Upon successful creation or editing, the new or updated questionnaire is available for users to fill out.
* Upon successful deletion, the questionnaire is no longer available to users and is removed from the system.

**Special Requirements:**



* The system should validate the input to ensure that all questions are complete and meet any defined criteria (e.g., mandatory fields, character limits).

----

**Name:** Generate statistical reports

**Brief Description:** Administrators have the capability to export statistical reports for analyzing questionnaires.

**Actors:** Admin

**Preconditions:**



* The actor must be logged in with administrative privileges to generate statistical reports.
* Questionnaire data must be available for analysis.

**Basic Flow:**



1. Admin logs in to the system with administrative credentials.
2. Admin navigates to the "Statistical Analysis" section within the admin dashboard.
3. Admin selects the option to generate statistical reports for questionnaires.
4. Admin configures the parameters for the statistical analysis, such as date range, response metrics, and other relevant criteria.
5. System processes the selected data and generates comprehensive statistical reports.
6. Admin has the option to export the statistical reports to excel for further analysis or sharing.

**Alternate Flows:**
N/A

**Exception Flows:**



* If no questionnaire data matches the specified criteria the system displays a message indicating no matching data found.
* System errors during data fetching advise the admin to retry.

**Post Conditions:**



* Admin accesses and reviews the statistical reports generated for the selected questionnaires.

**Special Requirements:**



* The system must provide sorting and filtering functionality to facilitate data analysis.

