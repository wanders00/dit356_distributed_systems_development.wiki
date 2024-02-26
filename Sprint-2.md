# **Planning**

## **High Level Goals**

##### **Middleware services**

* Start and ideally finish booking and notification services. Integration will be most likely a part of sprint 3

**Website**

* Create Home, Map and my bookings pages

# **Meetings**

### **Tuesday - November 21st**

This is the sprint planning meeting. It was delayed by 5 days as agreed upon due to 3 of the group members being abroad. 

We started by discussing the feedback we received from the milestone 1 about the structure of user stories, and ultimately decided that user stories should strictly encompass features of the system. Therefore continuing onwards, there will be no more "as a developer" stories. It will be replaced with an issue that contains a description rather than a requirement.

Moreover, we planned, prioritized and distributed the tasks for the upcoming sprint.

### **Friday - November 24th**

This meeting was the first stand up meeting of sprint 2. Along with individual progress there were also discussions regarding clarifications of some issues. Particularly, issue #11, where we assessed that the issue should be seen likewise as the template service for the middleware. It should only implement a solution for handling communication between the backend and the middleware, so that we do not have to spend time on creating a solution each time we need communication between them two.

Furthermore, a discussion was held regarding the template middleware service. It was deemed that it was outdated and should be updated to also have Spring Boot and Postgres integration with it to save time. This will be solved with #29.

Lastly, with these matters discussed and no group member requiring assistance with any of their tasks, the meeting was closed.

### **Monday - November 27th**

This meeting was the sprint 2 retrospective, and everything discussed can be seen in segment below.

# **Review & Retrospective**

### Architecture & Design

No major changes occurred to the architectural design as we feel like we have a refined architecture that suits the use case for our system. However, further specified that the dentist UI should be an Express API. We decided that this approach is better suited as an API than a Java service, and if we decide to develop a frontend for the dentist UI, we already have the backend.

### Process

Firstly mentioning the largest deviation for this sprint, which was the 5-day delay of the sprint planning and therefore also the sprint, due to 3 members being abroad. This led to overall less time available to work. Consequently, there was less progress made than what was initially anticipated. However, we allowed for this delay as we are confident that the project will be completed before the deadline.

Other than the above-mentioned deviation, we have closely followed the defined process. We had a minimum of 2 meetings weekly to discuss what needs to be done and what was done, which were held on Monday and Friday respectively. Otherwise, we still followed the rituals, traceability procedures, and quality assurance methods by conducting code reviews and having a pipeline. Although the pipeline only builds and doesn't really test the system as we still have yet to concretely finish our implementation of the features such as booking.

# **Outcomes**

As we feel confident that we have a stable architecture and design, we assess that no further major changes will be necessary.

Additionally, we evaluated that the amount of weekly scheduled meetings was sufficient. There will also not be any changes, unless something urgent arises. Moreover, we will continue conducting code reviews & improving the pipeline by adding tests, as we find these methods useful.


# **Deviations**

The sprint was delayed overall as mentioned in the meeting notes on November 21st