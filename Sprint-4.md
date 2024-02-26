# Planning

## High Level Goals

##### Complete integration of all services

* Ensure the system work as a whole with full functionality.

##### New Requirements

* Put mechanisms to evaluate the current stress of the system and ways to stress test it.

##### Load Balancing

* Given the results from the stress tests, discuss and implement solution to improve the performance of the system given a large load.

### **Wednesday - December 13th**

This meeting was the sprint planning of this sprint. We discussed what steps we have left to take to have the system complete, so that we can focus on the new requirements instead. The identified steps left to take are:

1. Finish all work on each separate artifact.
2. Implement and test that they work together as a system.

So far, for the first step, we have assessed there are work left to be done with:

- Finalizing the "settings" & "my bookings" pages and implement the backend endpoints for them.
- Add the missing request handling for the booking service.
- Add the missing endpoints for the dentist user interface.

After these artifacts has been finished, we can move onto the second step.

Therefore, the prioritized tasks for this sprint is to 1. complete the artifacts, and 2. integrate them. Only after this is done shall work be conducted on the new requirements. Lastly, regarding tasks for the system, we created and distributed work between the team.

For the process, we discussed the necessity of having two stand-up meeting a week during the holidays. We came to the conclusion that it will be easier to schedule if there were only to be one a week. This to respect that team members might want to take time off for certain days. Therefore, for this milestone we will only have one stand-up meeting per week, so far determined to be on Wednesdays, but this can be changed on a week by week basis.

### **Thursday - December 21st**

On this meeting we discussed and tested various implementations for stress testing the system. We decided to use a service called "Locust" to send a specified amount of requests / second to our backend and will report a percentage of how many fails (non-status 200s).

Moreover, we looked into our schema and how we could combine it. As we had earlier decided to have a combined database for most of our services to lower the load over MQTT needed to provide data. Instead each service will have direct access to it from the database. This task was very straightforward as we just had to combine our different .sql files we had created.

Furthermore, we decided to extend the meet and just generally work so we could support each other with some minor issues that some member were having.

### **Wednesday - December 27th**

Cancelled due to members being busy during the holidays.

### **Tuesday - January 2nd**

This meeting was mostly to have a space where we could ensure our system still work as a whole and attempt to stress test it and see what issues would arise.

When we tried out stress testing our system on the spot, we quickly realized that the middleware layers gives out a lot of errors from the Paho Java Client, especially regarding "maximum of in flight messages reached". We tried to find work arounds for this issue, like setting a queue for publishes, etc. However, all attempts failed and as version 5 of the Paho Java Client does not support increasing the maximum inflight messages, only version 3 does, we were forced to make the decision of changing version, see #54.

Lastly, we discussed how we would distribute the work regarding stress handling and decided that each group member should research a separate topic. One looks into stress visualization, one into handling, etc.

It was also assessed that most likely we will need more meeting to complete the aspect of stress handling, as it was deemed easier to work with this in person.

### **Sunday- January 7th**

This would be the last meeting for the sprint and the project. Here we discussed what was needed to finalize the project, the only last parts to implement was mostly repository structure and information like README and folder setup. Examples of this can be seen in !55 & !58.

Only code contribution other than bugfixes discussed during the meet was how to finally implement tests for our Express servers onto the GitLab CI, as previously we had only manually been testing them. We found a solution of instantiating a mock MQTT service that would reply to the response topic of each publish message automatically with `success`. We deemed this as acceptable as technically, the only job for the Express servers are to 1. make sure the necessary information is provided body, and 2. publish it to MQTT. If both these points have been achieved, it has succeeded in its part. Unfortunately, the drawback here is we cannot add more assertion test than status code, as only a mock body is sent as response to the Postman tests. See #18.

Two code contributions in the form of bugfixes are !56 & !57. These bugs / issues with the code was identified and fixed during the meeting. We found them as we were testing and analysing our system for the report. However, as there was quite easy fixes, not a substantial time or effort were needed to be put into them.

Lastly, we tested and analysed our system for the fault-tolerance / resilience report. The final report can be seen under the [System Analysis](system-analysis) wiki page.

# **Review & Retrospective**

##### Architecture & Design:

During the final milestone, we stress-tested our system in order to identify architectural bottlenecks that could potentially lead to intolerance to heavy load on our system. Therefore we used locust and wrote a script that swarms the services with hundreds and upwards to thousands of users. Initially, it went very poorly as our system could not handle more than 100 requests at a time. However, we addressed this issue by rewriting sections of the code in order to allow the nodejs server to handle multiple requests at once and downgraded the PAHO client to increase the publish limit. Thereafter we could handle hundreds to thousands of requests smoothly. Therefore we concluded that our architecture was suitable for the use case and required no further refining.

Our architectural design effectively manages the balance between code complexity and the autonomous scalability of individual services, as that's the biggest advantage of a service-oriented architecture that utilizes MQTT. This modular design enables loose coupling between the independent services enabling flexibility for updates or replacements without causing a ripple effect throughout the entire system. Moreover, it proved capable of handling load that would otherwise be catastrophic to for example a monolithic architecture. However, the asynchronous communication between the clients and the services facilitated by a broker introduced the risk of message loss as this became extremely evident in our stress test, where multiple users would either not get a reply or the services wouldn't receive their requests. 
In conclusion, the benefits of scalability, loose coupling, and real-time communication outweigh the complexities, making our architectural choices justifiable.

##### Process

In our SCRUM process, we had a few quality assurance procedures that we followed and found to be quite useful to the overall state and health of the project. The CI pipeline effectively prevented code-breaking changes from reaching the main branch, ensuring early identification and resolution of issues. Code reviews proved valuable for maintaining a high code standard. 

We did not deviate from meeting weekly as we had weekly meetings on Monday which were quite useful to catch up and reflect on the state and progress of the overall project, promoting regularity. 

Lastly, despite the acknowledged benefits of traceability from commits to issues, it was deemed rather tedious to tag the issue every single time in every commit as we did not reap any benefits from this SCRUM ritual. 

##### Technologies

Reflecting on our technology choices, we are content with most technologies that we used—with Flutter being the only exception. This is mostly due to our previous experience in using these technologies and frameworks. However, using Flutter proved challenging for some team members with no prior experience. In hindsight, it would have been more efficient to utilize the knowledge of Vue.js and Bootstrap that all of us gained during our Web Development course. Additionally, Spring Boot initially posed a learning curve but became manageable with time. Looking ahead, we will prioritize leveraging our collective expertise for smoother project outcomes.

### Outcomes of Retrospectives

In conclusion, our architecture was a solid choice for application as it proved that it could handle sufficient load if the system were to be recognized by a population that is as large as the Swedish population for example. However, deploying the system to a larger market would have significant consequences as the current architecture is not suitable for hundreds of thousands of requests. Therefore alternative solutions should be used such as scaling the architecture horizontally. 

Horizontal scaling involves adding more machines or nodes to the existing infrastructure to distribute the load and improve performance. This approach can be particularly effective in handling a large number of concurrent requests.

Additionally, optimizing the current architecture for performance and resource utilization should be considered. This will involve fine-tuning algorithms, optimizing database queries, and implementing caching mechanisms to reduce the overall load on the system.

Throughout our SCRUM process, our quality assurance procedures, including the robust Continuous Integration (CI) pipeline and code reviews, played a pivotal role in maintaining code integrity and a high standard of quality. Weekly meetings on Mondays provided a consistent platform for team members to catch up, reflect on project progress, and foster regular communication. Therefore we overall view that following and adhering to a process was beneficial in establishing a common standard for work ethic and fosters a collaborative and cohesive working environment.

# **Deviations**

We decided to allow all members to take a break from the 23rd of December until the 1st of December, since most members would end up being pre-occupied with the holidays anyways, and we did not want to force anyone to work. Even though some amount of work were conducted, it was not emphasized that it needed to be. 