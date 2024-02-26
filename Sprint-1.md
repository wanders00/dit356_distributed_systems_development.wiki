# Planning

## High Level Goals

##### **Setup GitLab Repo**

  Wiki, Milestones, Labels & more

##### **Diagrams**

  Entity, Component, MQTT

##### **Figma**

  Page designs, Sitemap

##### **Project scaffold**

  Website, Middleware

# Meetings

### Wednesday - November 1st

For the first sprint meeting we mostly discussed high level project plans. This involved but was not limited to: requirements, initial architecture, and high level design. Furthermore, we also discussed more down to details what technologies to use for the different segments of the system and how the work process would look like.

The different parts discussed have been documented in various different wiki-pages:

- [Process](process)
- [Design](design)
- [Architecture](architecture)
- [Requirements](requirements)

### Monday - November 6th

For the second meeting as there had been no work done independently; the stand-up part of the meeting was skipped as we had not yet been able to set up suitable tasks to be assigned yet. So far the focus has been and will continue to be on project planning.

Moreover, we setup the repository with wiki-pages, labels, milestones, and some initial issues. We assessed that this activity would be best done together in person so we could all have our say in how we prefer the repository to be structured.

Lastly, we also discussed and created an initial entity diagram for our database. This will be helpful to guide us when creating actual implementations of the systems to how they relate to data stored. We also sketched out an initial sitemap for our website.

These two features can be seen on the design wiki-page:

- [Design](design)

### Wednesday - November 8th

This meeting can be seen as the more proper sprint planning meeting for the sprint as we more in detailed laid out issues with user stories to be worked on for the rest of the duration of the sprint.

Furthermore, we also discussed what concrete MQTT topics should be used to ensure consistency across all the various parts that communicate through it. See the [design wiki page](design).

Finally, there were some more design work conducted. Examples: logo creation and login page.

## Sunday - November 12th

This is the last standup planning meeting. We have already refined the architecture and discussed some potential issues, mainly regarding #11 where our proposed solution was to have a small database that only stores user credentials and is used for authentication purposes

Moreover we rethought the middleware layer services as stats was rather not suitable for our project. Therefore we substituted it with notifications and dental records. Furthermore we created an ER diagram for the dental records.

Lastly we have assigned issues to work on for this week where we plan to finish registration, and logging in

## Tuesday - November 14th

This meeting was the 1st sprint retrospective, and everything discussed can be seen in segment under.

Moreover, the component diagram was updated which can be seen on the [architecture](architecture) wiki-page.

# Review & Retrospective

### Architecture & Design

Although we devoted one full week just to plan the system, once we started working, we realized that this had not been enough. As soon as we started getting somewhere on our assigned tasks, we felt like there were better solutions to the issue(s), which required changes to the architecture we had chosen, which affected even further issues and thus other members' tasks as well. 
In hindsight, it would have been justified to spend more effort and time to design the architecture more thoroughly so we would not have to change it on a day-by-day basis. However, as this marks the end of the first milestone, we now feel confident in our architecture and do not believe it will keep being an issue in the upcoming sprints.

### Spring boot

Team members working on the middleware layer felt like the adaptation of using Spring Boot was an annoying work process, as the framework has a steep learning curve and it is rather hard to use as a beginner. Moreover, the common Java practices and patterns are extremely prevalent, and if the developer does not conform to them, then the program will throw a large unreadable stack trace error making it awfully hard to debug and overall work with.

### Firebase
We quickly realized that Firebase was useful for more parts than just as a Google sign-in service, and it was decided to use it for all user authentication on the patient website. However, the process of setting it up was tedious as there were lacking segments in the documentation, and it took a while to figure out what was missing. Lastly, we do not believe that there will be any issues with using Firebase in the future, as the hard part was just the setup. The act of actually using it should be noticeably easier.

### Pipeline

The GitLab pipeline was easier to set up than anticipated and was very straightforward. Largely due to group members having set up similar configurations before, which were reused as inspiration. This can therefore be seen as a large success for the milestone and will be further expanded on in future sprints when more parts of the system are developed.

### Flutter

Was assessed that the group found it very enjoyable to work with, even for members without prior knowledge who felt like it was straightforward to understand and could easily review code for merge requests.

# Deviations

There were no major deviations this sprint. From a process perspective, the sprint was a success.