This page contains the User Stories for Snail Mail as requested by the customer. The following are the main functionalities that must be implemented upon delivery.

>  * As a User, I should be able to login to my account to access my email
>  * As a User, I should be able to compose, edit, and send email to other users
>  * As a User, I should be able to search and forward emails to other users
>  * As a User, I should be able to send attachments such as images and files along with an email


# User Story I
## User Authentication
### Priority : High
### Size : Large 
### Description: User is able to navigate to the application, enter their credentials, and access their email
     * Scenario #1
       - User navigates to site
       - User enters login credentials ( username and password)
       - User is brought to homepage displaying their emails 
     * Scenario #2 
       - Unauthorized user navigates to site
       - Unauthorized user enters invalid login credentials
       - Unauthorized user notified of failed login asked to verify credentials or to create new account
     *  Scenario #3
       - New User navigates to site
       - New User clicks on create account 
       - New User redirected to registration 
       - New user is registered within database
       - New User is redirected to login screen
       - New User enters login credentials
       - New User is brought to homepage displaying their 

# User Story II
## Email Composition, Editing, and Sending
### Priority: High
### Size: Large
### Description: User should be able to compose and send emails using the client
    * Scenario #1
      - User redirected to homepage after successful login
      - User clicks "Compose Email" or "New Email"
      - User has access to edit window or edit email sub-screen is displayed
      - User composes email
      - User clicks send email
      - User's composed email is sent to the intended recipient

# User Story III
## Searching and Forwarding
### Priority: High
### Size: Large
### Description: User should be able to search and forward email
    * Scenario #1
     - User is redirected to homepage after successful login 
     - User clicks on search bar
     - User types keywords into search bar
     - User clicks search 
     - User's search results are displayed with emails that match the keywords
    * Scenario #2
     - User is redirected to homepage after successful login 
     - User clicks on search bar
     - User types keywords into search bar
     - User clicks search 
     - User's search results are displayed with emails that match the keywords
     - User selects an email
     - User forwards the selected email
     
# User Story IV
## Send Attachments
### Priority: High 
### Size: Large 
### Description: User should be able to send attachments along with emails
    * Scenario #1
      - User is redirected to homepage after successful login 
      - User clicks on "compose email" or "new email"
      - User composes email
      - User clicks "add attachment"
      - User browses through local disk for attachment 
      - User confirms attachment to add
      - User's attachment is added to email being edited
      - User sends email to recipient with attachments included
