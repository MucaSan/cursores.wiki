# Requirements
***
## 1. Introduction
   ### 1.1 Key Factors
   The purpose of this documentation is to properly describe the outputs, inputs, arguments and workflow of **Cursores**, throughout formal and rigorous methods. For such, it's required to have in mind key factors to be considered into the documentation, which are:
   * What is the feature to be implemented?
   * How can the feature be implemented? 
   * Technical details of the implementation

   To properly describe these behaviors, we need to functionally understand what is a requirement under the software engineering context.
   ### 1.2 Requirements Overview
When initially considering starting up a brand new project, it's necessary to understand the limitations of the solution, abstract them and later on, specify them when the conditions are met. 

That's why, beforehand, we classify the requirements as: **Non-Functional**, **Functional** and **Domain**.
   For further reading, consider taking a look into this link: [Click here! ](https://www.geeksforgeeks.org/software-engineering-classification-of-software-requirements/)

#### 1.2.1 Non-Functional Requirement

The non-functional requirement is used to specifically describe how the implementation of the feature will go. Alongside the technical details, its main purpose is to be objective, and describe the how's-to in such an aspect which it won't leave doubts. With a low level of abstraction, it's best suitable in scenarios where detail and precision are unavoidable.
>Example: The system should be programmed in Java 17+, have MariaDB as database and be hosted in the AWS cloud service.

#### 1.2.2 Functional Requirement

The functional requirement exists to generalize the content of the feature. In such a manner, that it is often used to describe to the stakeholders the idea of the feature, or of the solution. With a high level of abstraction, it's the best fit whenever simplicity and straightforwardness are taken into account. 
>Example: The system should have a Login Page, with username and password labels and their textboxes.

#### 1.2.3 Domain Requirement

The domain requirement is often used to describe the interaction between the solution which is to be used and the law. Contrary to the other two, it can be pretty straightforward, or have a high level of abstraction, it depends of the law, and its criticality.
>Example: The system which is to be developed, won't share sensitive data of their users, accordingly to U.S. Privacy Act of 1974, HIPAA, COPPA, and the Gramm-Leach-Bliley Act.
***
## 2. Development
### 2.1 Project Overview
#### 2.1.1 Purpose

The purpose of this solution is to aid guest and system users to safely send their messages, across hash generated links and privileged access keys throughout a third party solution and the sender of the message. This said, the system will be aiming towards some DevOps practices, including Behavior Driven Development (BDD) and **Test Driven Development** (TDD) and simple cybersecurity practices, including but not necessarily exclusive to: **Cryptography**, **Cross Site Scripting** (XSS)  and **SQL Injection**.

#### 2.1.2 Backend Architecture

The backend of the application will be built upon Java, alongside its famous framework, Spring Boot. The choice of the framework comes from its stability and the possibility to take it across multiple platforms. The version to be used is the new Long-Term Support (LTS) version of Java, JDK-21. Build tools include: Git, Github, Maven and IntelliJ IDEA Community Edition as Integrated Development Environment (IDE).

Another key factor is the logging system for treatment of exceptions, which we'd use Log4j logging system, which provides flexibility on the action messages, with keywords such as: **FATAL**, **ERROR**, **INFO**, **TRACE** and **SUCCESS**, and having different sources of messages, for instance: **file**, **database** and **API**
> For further reading, yet simple content: [Here](https://medium.com/@AlexanderObregon/best-practices-for-java-logging-43cbc5f1b702)

The logging system cannot be implemented, if there isn't anything to log. And for that, we'd have the integrations of the RESTful **Application Programming Interface** (API) with the database. The **API** would be developed with Spring Boot, however, the defactor technology to be used is still under consideration, this change will be done on the ** Non-Functional Requirements** section. The choice of the technology to be undertaken  isn't clear, as there are many Spring Boot dependencies which won't work on Java 21, only on 17 or lower.

#### 2.1.3 Frontend Architecture

The application's frontend page will be built upon **Angular** framework, alongside **Typescript**, **HTML** and **CSS** (SASS if necessary). Given that's true, with Typescript as a strong statically typed programming language, it'll improve the experience of development, when integrating it with Java, as the backend. Build tools include: **Figma**, **Canva** and **Visual Studio Code** as the frontend **IDE**. 

### 2.2 Login Page 
> 2.2.1 User story: **As the system user, I want to log in the page**
#### 2.2.1.1 Functional Requirement
**Login Section**
* The system must allow the user to log in with username and password.
* The system must throw an error window or message, if any invalid operation is done.
* The system must throw a success operation window or message, if any successful operation is done (except the login).
* The system should allow the user to log in with their Google Account credentials.

#### 2.2.1.2 Non-Functional Requirement
**Login Section**
* The system must have a response less than 3 seconds to allow the user to log as a system user.
* The system should allow the insert the username as their register e-mail.
* The system's login section must have two labels, they respectively being **Username** and **Password** and their HTML ID should be "lblUsername" and "lblPassword".
* The system's login section must have two textboxes, with their HTML ID as "txtUsername" and "txtPassword", them logically positioned below their element label.
* The system must color the username textbox border as red, if the user has written a non-existent username. 
* The system must color the password textbox border as red, if the user has written a wrong password and if it exists.
* The system must color the password's and username's textboxes borders as red, if the user tries to log in with both text fields as empty.
* The system must have a button to login in with your Google credentials, its HTML ID should be "btnGoogle" and it should have a Google icon to indicate the authentication throughout it.
* The system's frontend must call a GET method whenever trying to retrieve data for the user across the API to the database to then return to the frontend. 
* The system's frontend JSON body request to check the user's existence should have 3 variables, them being: username,password, has_logged_with_google.
* The system's backend must log the request from the frontend and its text should be "Processing existence for %given_user_name and the given password...".
* The system's API must throw a success message when properly retrieving the user, with the correct username and password, it being: "Successfully retrieved the user %given_user_name from the database!".
* The system's API must throw an error message when not retrieving the user, with the given username and password. Its content being: "Unsuccessfully retrieved the user %given_user_name with the given password."
* The system's API must throw an error message more specific, after not being able to retrieve the given user, if and only if the user's existence with those username and password isn't to be found. Its content being: "Unable to find user with the username: %given_user_name"
* The system's API must return the successful status to the frontend.
* The system's frontend must receive the API successful status, and then call another GET method to login into the application. 
* The system's API must get the method, and then return the respective content to the frontend to load it up. 
* The system's frontend must return after the successful status for the entry to the login, a JSON body with only the username."



## 2.3 Create Account Page
> 2.3.1 **As the Guest User, I'd like to create an account.**
#### 2.3.1.1 Functional Requirement
* The system must have a button where the user can create their account.
* The system mut have a buttomn where the user can clear the text on the username, e-mail, password and repeat.
password.
* The system must have four textboxes, corresponding to: Username, Email, Password and Repeat Password.
* The system must have a button to clear the textboxes content. 
* The system should color any textboxes, in case anything wrong is done.
* The system's API when creating a user, must be composed by: id, username, password. 
* The system must use a hash to cryptography the password, and add a specific key string to it.
#### 2.3.1.2 Non-Functional Requirement
* The system's create button label should be "Create".
* The system's create HTML element id should be: "btnCreate".
* The system's clear button label should be "Clear".
* The system's clear HTML element id should be: "btnClear".
* The system should color the username's textbox border as red, in case the text inputed already exists in the database. 
* The system should color the password's textbox border as red, in case the repeated password input is different from the password input.
* The system should color the repeat password's textbox border as red, in case the repeated password input is different from the password input.
* The system should color all the textboxes, in case all of them are wrong. 
* The system's API must be composed by an ID, which is an integer number. 
* The system's API must be composed by an username, which is a varchar of length 20.
* The system's API must be composed by an email, which is a varchar of length 50.  
* The system's API must  be composed by a password, which is a varchar of length 30. 
* The system's API must verify if the username already exists, and return the status back to the frontend, which then, will be logged by the backend. 
* The system's frontend must verify if the password textboxes are equal, if they aren't, warn the user with the provided cases.
* If the user is able to create the user, then the system's API must return a status of the successful action, and then store the user on the users table.
* If the user isn't able to create the user, then system's API must return the status of the failure action, and then deny the storage of the user on the table.
* Before cryptographying  the password, the system must add the key string in the start of the password string. (When you're about to implement this, adjust the limit of the password the user can provide to the limit of the varchar database)
* Given the user has created their password, the system must use the  (GIVEN_ALGORITHM) to cryptography the password.

## 2.4 Forgot Account Page
> 2.4.1 User story: **As the System User, I'd like to remember my password in-case I forgot it.** 
#### 2.4.1.1 Functional Requirement
* The system should allow the user to check up if their password is correctly written.
* The system should pop-up an alert window and message if they want to check up their password. 
#### 2.4.1.2 Non-Functional Requirement
* The system must have a checkbox as the action to view the password, it should be displayed in (GIVEN_COLOR) and should have an ID named "chkViewPassword".
* The system must have a label next to the checkbox, it should be displayed in (GIVEN_COLOR) and should have an ID named "lblViewPassword".
* Whenever the user clicks on the checkbox to view the password and the password text is hidden, then the system must throw a warning message with a window, with two buttons, their texts content being: "No" and "Yes".
* The system must have the warning window's buttons to be positioned on the same line, and with a given margin. 
* The system must have the warning window's buttons with the following HTML IDs: "btnNo", when its text is "No" and "btnYes" when its text is "Yes".
* The system must have the "btnNo" button to be positioned on the left of the "btnYes" button.
* The system must have the "btnNo" button to be highlighted with a different color, to indicate that it proceeds with the action of viewing the passsword, for security reasons.
* The system must have a button to indicate whether the user forgot the password and its text should be bold and displayed in (GIVEN_COLOR).
* The system should have a forget password button or a highlighted label, any of them, colored with (GIVEN_COLOR) and bold.
* The system's forget password element content should be: "Forgot Password?"
* The system's forget password element should be below the password's textbox, with a margin of distance from it. 
* When the user clicks on the forget password element, the system should display a new window which warns the user that a password change e-mail has been sent. 
* When the window opens, the system should display the two options of "No" and "Yes".
* When the window opens, the system should display an e-mail textbox just so the user can write their e-mail to send the message.
* The system's e-mail textbox HTML id element should be named "txtSend".
* The system's e-mail button label should be named "Send".
* The system's e-mail button HTML id element should be named "btnSend".
* The system's API should try to send to the user, and create the hash with the respective link that has been sent to the user's background. 
* The system's frontend should receive the forget password hash when the user clicks it. 

> 2.4.2 User story: **As the Guest User, I'd like to see my password when creating an user.**
#### 2.4.2.1 Functional Requirement
* The system should  have two a checkboxes so the user can see their password content. 
#### 2.4.2.2 Non-Functional Requirement
* The system's checkboxes label content should be: "View password".
* The system's checkboxes HTML id element should be : "chk_password" and "chk_rpassword".
* Whenever the user clicks on any checkbox, the system should show the text of the password content to the user. 

## 2.5 Send Message Page
> 2.5.1 User Story: *As any user, I'd like to send messages*
#### 2.5.1.1 Functional Requirement
* The system must let the user privately send the message. 
* The system must create a hash when sending the link. 
* The system must have a title and a body as textboxes.
* The system must have a create message button. 
* The system must provide a warning window when the user clicks send. 
#### 2.5.1.2 Non-Functional Requirement
* The system will privately provide the hash by using a specific hash creator (which will be specified) to protect the message content.
* The system will have a textbox with its label named: "Title".
* The system's Title textbox HTML id will be "txtTitle".
* The system will have a textbox with its label named: "Body".
* The system's Body textbox HTML id will be "txtBody".
* The system's Send button label will be: "Send".
* The system's Send button HTML id element will be: "btnSend".
* The system create button must open a new window when clicked, to confirm the action. 
* The system must show two buttons, which label will be "Yes" and "No".
* The system's button HTML ids must be "btnYes" and "btnNo".
* The system's API must have the following JSON request: id, id_username, title and body. 
* The system's API must return the given JSON to MariaDB database: id, id_username, title(cryptographed), body(cryptographed),has_seen(initially false), link(hash generated of the message).

>2.5.2 User story: **As the System user, I'd like to send messages with higher security** 
#### 2.5.2.1 Functional Requirement
* The system should let the user add a password layer to the message.
* The system should let the user customize their questions to achieve more security of the message.
#### 2.5.2.2 Non-Functional Requirement
* In the option of password, the system must have a textbox solely with password and label.
* The system's label name must be "lblMessagePassword" and its content should be "Message password".
* The system's textbox HTML ID should be "txtMessagePassword". 
* The system's should only let the user add another layer of question, and it should only be one question to ensure the security and singularity of the question. 
* The system's question HTML id should be "txtCustomQuestion".
* The system's question's body should be customizable by the user, and they can insert any value they want on the creation of the message. 

## 2.6 Access Message Page
> User story: ** As the System User, I'd like to edit or delete my message in case the receiver hasn't seen.**
#### 2.6.1.1 Functional Requirement
* When logging onto the web application, the user should see the messages which he created, and they should provide info if it has been seen or not. 
* When logging, the system should allow the user to edit the message.
#### 2.6.1.2 Non-Functional Requirement
* The system's API must return to the frontend to load up the list of the messages still valid and their ids, to sort the view for the user.
* The system must have buttons to the specific message, show in a table like manner. 
* The system generated Edit and Delete actions will be numbered according to the user.
* The system's HTML ids will be "txtEdit" and "txtDelete" and will be concat'd with their number of appearence on the frontend page. 
* Whenever the user clicks on the edit button, they should be redirected to another window, which they will be able to edit the message content and later on save again. 
* Whenever the user clicks on the delete button, the buttons should be shown with a window display asking if they'd like to really do this action.
* The system should show both "Yes" and "No" content for the buttons.
* The system's HTML  ids should be "btnYes" and "btnNo".
* The system's no button should be highlighted, in-case the user does the action automatically. 

## 3.Conclusion

To properly end the requirements, the system database will be stored with the provided user password, and when the cryptography is done, a type of hash encryption and concat will be done to the password. The project will have the development laboratory and the testing laboratory, and the testing scripts will be composed by following the testing pyramid, which is: E2E > Integration > Unitary (in order of amount of tests, E2E being the least and Unitary being the most). The development of the web application should be taking into consideration the good practices of development, TDD and BDD development. Ensure SQL Injection and XSS protection. 



