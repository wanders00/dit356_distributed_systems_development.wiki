# Planning

## High Level Goals

##### Integration between artifacts/services

* Put high emphasis on making artifacts/services work together as a system rather than individual components. 

##### Booking-request handling

* Add full support for all the different booking requests to the booking service.

##### Dentist API endpoints

* Add full coverage for all different API requests on the Dentist UI.

##### Flutter Pages

* Keep on working on the current pages and develop new ones the project require, i.e. settings, etc.

# Meetings

### **Wednesday - November 29th**

We started off the Sprint 3 planning meeting with discussing what needs to be done to finish and close Sprint 2. The conclusion being that the issues are mostly done, they just need to be merged. To get to the point where they can be merged, we discussed how each implementation works so they are more easily reviewed and can get to the stage where they are merged.

Secondly, the topic of new requirements where brought up. We discussed high level architecture and actual implementation. We looked up what tools exist for monitoring current load for Spring Boot projects and found promising returns already built into Spring, which we most likely will end up using.

The final note of the meeting was what the goals of this sprint should be and what to prioritize. The realized goals can be read on-top of this Wiki-page, and the first priority should be to finish of anything to do with milestone 2. Afterwards, we should look into creating issues to achieve our goals.

### **Friday - December 1st**

This meeting was cancelled as most members were busy.

### **Monday - December 4th**

In this meeting we brought up the further need to complete the existing merge requests. Unfortunately, due to many team members being busy during Friday-Sunday, not much work on this front had been done. Getting the merge requests closed was assed to be of utmost importance. Therefore, there was a solution for all of the existing merge request discussed during the meet.

For !18, it was discussed that the issue #21 should be tackled inside #24 instead. As they are so coupled together. Therefore, the merge request was closed and will be handled in Sprint 3.

For !19, it was reviewed and merged during the meeting by all members attending except the assignee.

Furthermore, we discussed the usage of `.env` files instead of setting environment variables manually each time a service is ran under the middleware layer. As Spring Boot does not support this natively, we found a library called "dotenv" that will solve this for us. We will look into implementation of this the coming week.

### **Friday - December 8th**

Cancelled as team member were pre-occupied working on the assignment in the parallel course.

### **Monday - December 11th**

In this stand-up meet we discussed the database setup, especially whether we should change up the idea of each service having an independent database. We assessed the possibility of sharing one between the bookings, notifications, and dental record services, as this would ease the development as you do not have to duplicate data everywhere. 

Currently, as an example, whenever a dental record is created, it is also in need of the patient and booking data. However, it does not have it stored so we would have to pass around the same data all the time to the different services.

Therefore, we realized the improvements of having a shared database between these services and we decided to implement this change to the architecture. Since we have yet to make any big steps toward the development of integration between these services, we assessed that this will not bring any drawbacks of having to redo any actual implementations.

Secondly, we mention the creation of a todo-list having entries with all the tasks and possible issues left to do. This will work as a internal backlog of things left to do for the project.

# **Review & Retrospective**

##### Architecture & Design:

Continuing the discussion regarding the database change under Architecture.
We initially discussed the reasoning behind this change in the meeting notes for Monday December 11th. To summarize the reasoning behind the change was that we addressed that all services mostly required the same amount of information. Whenever the Notifications or Dental Record needed to handle a received request over MQTT, we would need to send necessary information regarding the booking, office, dentist, etc. which is all stored inside the Booking service. Meaning that we would have to either duplicate all the data for the services or send all information for each request.

Therefore, we realized the improvements of having a shared database between these services and we decided to implement this change to the architecture.

##### Process

While we mostly followed the process to the tee, we had a minor deviation. We did not conduct the weekly stand-up meeting on both Fridays as we were preoccupied in working on the parallel course. While we do believe that weekly stand-up meetings are essential in preventing communication breakdowns,  these 2 meetings did not regress the overall development of the project as we still managed to finish the majority of the technical tasks.

### Outcomes of Retrospectives

Despite our initial concerns regarding potential communication breakdowns if we do not have the stand up meetings, our team proved to have excellent communication irregardless of be it minor or major process deviations.

# **Deviations**

A deviation noticed for this week being that according to the process, we are supposed to have stand-up meeting each Monday & Friday. However, as most members being preoccupied the Friday Dec. 1st, it was decided that it should be cancelled.