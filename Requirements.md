# Requirements
***
## 1. Introduction
   ### 1.1 Key Factors
   The purpose of this documentation is to properly describe the outputs, inputs, arguments and workflow of SecurityMessaging, throughout formal and rigorous methods. For such, it's required to have in mind key factors to be considered into the documentation, which are:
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
The purpose of this solution is to aid guest and system users to safely send their messages, across hash generated links and privileged access keys throughout a third party solution and the sender of the message. This said, the system will be aiming towards some DevOps practices, including Behavior Driven Development (BDD) and Test Driven Development (TDD) and simple cybersecurity practices, including but not necessarily exclusive to: Cryptography, Cross Site Scripting (XSS)  and SQL Injection.
#### 2.1.2 Backend Architecture
The backend of the application will be built upon Java, alongside its famous framework, Spring Boot. The choice of the framework comes from its stability and the possibility to take it across multiple platforms. The version to be used is the new Long-Term Support (LTS) version of Java, JDK-21. Build tools include: Git, Github, Maven and IntelliJ IDEA Community Edition as Integrated Development Environment (IDE).

Another key factor is the logging system and how the system handles data. For the logging system for treatment of exceptions, we'd use Log4j logging system, which provides flexibility on the action messages, with keywords such as: **FATAL**, **ERROR**, **INFO**, **TRACE** and **SUCCESS**, and having different sources of messages, for instance: **file**, **database** and **API**
> For further reading, yet simple content: [Here](https://medium.com/@AlexanderObregon/best-practices-for-java-logging-43cbc5f1b702)
### 2.2 Functional Requirements
### 2.3 Non-Functional Requirements
***
## 3.Conclusion



