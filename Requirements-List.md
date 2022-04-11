## 1.Document Update Log

| Date |Content | 
| --- | --- |
|01.03| Document template is created  
|20.02| First writing  
## Glossary
*  Admin: Admin is a user with more permission than a regular user such as kick out users, or delete any event with the condition of any action/ against law or community ethics.
* Credits: Credit is the sole metric to checkout while applying any offer. Users will have 6 credits after sign up.
* Service: Services are created by the user who will be the service owner. Service requires an approval mechanism. To create an event, user must have enough credits.
* Event: Events  are created by the user who will be the service owner. Service does not require an approval mechanism. If there is capacity in the event, it works with First come first serve base.
* User: Person who using the system with/without logs in the system. Most of the features requires login to the system.


## Introduction

 This document will provide the software requirement specifications with Functional Requirements and Non-Functional Requirements. 
The design details will be given in further dates. 


## Assumptions
**A.1.** The project will be developed for web browsers. Mobile and tablets will be excluded.\
**A.2** There will be no chat feature.\



### 1. Follow / Unfollow Feature

 1.1  Users should be able to follow and unfollow each other so that they can track activities of users they want.   
 1.2  Users should be able to display the follow / unfollow button on the profile page they visit so that they can follow/unfollow a user.   
 1.3  Users should be able to display Followers list on their profiles so that they can track users who follow them. 

***


### 2. Main Page

2.1  Users should be able to display main page which feds by the user friends activities ( e.g. Created, Updated, Approved for Service & Event) so that they can receive information about activities of users they followed.   
2.2  Activity stream Order By arrangement, Created/updated Date so that users can see recent activities.  
2.3  Main page design should have pagination design with the constraint of the each page will have 10 actions and pagination limit will be 10 so that main page view simple and easy to catch. 


***


### 3. Application Deadline

3.1  Service/Event owners should have a deadline for service and event update so that updating last minute should not be an option.    
3.2  Service update deadline will be parametric within in the system... 


***


### 4. Notification Feature

4.1  Users that approved attendees for a service can be notified by the system when organizer change anything on the service so that their information about services updated.  
4.2  Notification icon will increase the total notification number until the user clicks on it and display all the related notification texts so that users can see total number of notifications that come to them.


***


### 5. Admin Page

5.1  Admin should be able to view number of active users so that admin can track active user.  
5.2  Admin should be able to view number of participants for each service so that admin can track number of participants on each services.  
5.3  Admin should be able to view number of active events so that admin can track active events.  
5.4  Admin should be able to view number of active services so that admin can track active services.  
5.5  Admin should be able to view number of cancelled services so that admin can track cancelled services.  
5.6  Admin should be able to view number of cancelled events so that admin can track cancelled events.  
5.7  Admin should be able to view number of events in specified area so that admin can track events in specified areas.   
5.8  Admin should be able to view number of services in specified area so that admin can track services in specified areas.  
5.9  Admin should be able to view the number of applications made to an event so that admin can be aware of the number of attendees on specified event.  
5.10 Admin should be able to view the number of applications on a single service so that admin can be aware of number of applicants on single service.  
5.11 Admin should be able to view number of past events so that admin can track past events.   
5.12 Admin should be able to view number of past services so that admin can track past services.  
5.13 Admin should be able to display error logs so that admin can interfere error logs.  
5.14 Admin should be able to see active services, active events, past services, past events, number of attendees, number of applicants on one page seen as dashboard so that admin can see every detail on one page.    
5.15 Admin should be able to promote less attended services and these services should be visible on the screen of users so that users can access variety of options and least interact services/events can find new attendees.  


***


### 6. Search Feature 

6.1  Search feature should be provide multiple search so that users can write several words and find specified service/event. 


***


### 7. Recommendation 

7.1  Recommendations should be placed on the same screen together with promoted events and services so that users can be aware of promoted and recommended services or events.   
7.2  Success criteria for the recommended events and services should be identified and flag mechanism should be used to record success.  
7.3  There should be two types of recommendation system one of them based on content which is focusing on interest and past events and other one is friends past and recent activities so that users can access variety of options.  


***


### 8. Legacy Code Edits

8.1  An event or service should not be deleted from the database when it is canceled from the event or service owner so that cancelled events and services can be trackable.  
8.2  Event and service owner should not be able to update event or service properties after the cancellation.