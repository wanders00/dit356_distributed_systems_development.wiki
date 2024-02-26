## **Architecture Overview**

The architecture in question is a Service-Oriented Architecture (SOA), where the frontend client interacts with a backend server. As an intermediary, the server sends requests to a broker to route them to the appropriate service. Each service accesses the database and returns the results to the corresponding client through the backend server.

### **Components:**

1. **Frontend Client:**
   * Initiates user interactions and sends requests to the backend server.
   * Handles user interface and presentation.
2. **Backend Server:**
   * Acts as an intermediary between the frontend client and the services.
   * Receives requests from the client and forwards them to the broker.
   * Manages the flow of data between services and clients.
3. **Broker:**
   * Routes requests from the backend server to the appropriate service.
   * Acts as a middleware to decouple the backend server and services.
   * Ensures efficient and reliable communication between components.
4. **Services:**
   * Perform job-specific operations.
   * Access a database to retrieve or modify data.
   * Return results to the backend server for delivery to the client.
5. **Database:**
   * Stores and manages data accessed and manipulated by services.

   ## **Pros**
   1. **Modularity and Scalability:**
      * Services can be developed, deployed, and scaled independently, allowing for better modularity.
      * Easy to scale specific services based on demand without affecting the entire system.
   2. **Fault Isolation:**
      * If one service fails, it does not necessarily affect the entire system.
      * Isolates issues to specific services, making troubleshooting and maintenance more straightforward.
   3. **Technology Diversity:**
      * Different services can use different technologies that best suit their specific requirements.
      * Allows for flexibility in choosing the most appropriate technology stack for each service. As if a service required a language other than java, it can still be integrated seamlessly
   4. **Improved Maintenance:**
      * Easier to update and maintain individual services without disrupting the entire system.
      * Facilitates continuous integration and continuous deployment practices.

   ## **Cons**
   1. **Complexity:**
      * The architecture introduces additional complexity due to the need for communication between services, the broker, and the backend server.
   2. **Latency:**
      * The multiple layers of communication between the client, backend server, broker, services, and database introduce latency where requests would take additional time as opposed to for example a monolithic architecture.
   3. **Dependency on Network:**
      * Relies heavily on network communication, making the system vulnerable to network failures.
   4. **Consistency Challenges:**
      * Maintaining consistency across services can be challenging, especially when dealing with distributed transactions.
      * Requires careful consideration and implementation of strategies like eventual consistency.
   5. **Security Concerns:**
      * Distributed systems may introduce additional security challenges, such as securing communication channels and managing authentication and authorization across services. Moreover, messages are sent on a broker where security is a known issue within the pub-sub architecture

## Stress test

### Issues

As mentioned previously in the cons section, our architecture is extremely dependent on the broker and the network connection as it made all the difference when it came to the system load tolerance.

The first obstacle that we ran into was how our backend server handled the requests. The backend server was more or less only prepared for a few users at a time as the code was poorly optimized, and as such the backend would be waiting on a request to finish before moving on to the next one. This was addressed in this [commit](https://git.chalmers.se/courses/dit355/2023/student-teams/dit356-2023-12/toothtrek/-/commit/8a66d276e6709d941ffd7563da60fd3749123718 "#54 fix backend bottleneck to accomadte many requests by utilizing a map")

Moreover, the v5 PAHO library had a limit on how many times it could publish per second. Therefore it was necessary to address that by downgrading to v3 to set a custom limit. This issue was addressed in the following commits:

[commit 1.](https://git.chalmers.se/courses/dit355/2023/student-teams/dit356-2023-12/toothtrek/-/commit/134bd27f1f6e5bf5166cdbf1e38d18aa188d37fe "#54 changed bookings to use paho client v3")

[commit 2.](https://git.chalmers.se/courses/dit355/2023/student-teams/dit356-2023-12/toothtrek/-/commit/b1dfec86172c545a84be6121d05920c152d01a0c "#54 Changed Dental Record service to use Paho Client v3")

[commit 3.](https://git.chalmers.se/courses/dit355/2023/student-teams/dit356-2023-12/toothtrek/-/commit/ae3f89df828ca57aad0a7a4f7b334c0cabadce91 "#54 Changed Logs service to use Paho Client v3")

[commit 4.](https://git.chalmers.se/courses/dit355/2023/student-teams/dit356-2023-12/toothtrek/-/commit/64e391d97aed67bfbd25d51371dc2906b7575ecb "#54 Changed Notifications service to use Paho Client v3")

We tested our system with an online broker that's located in the USA and with a local broker. Most of the requests timed out due to internet connection as it took too long to process a request and our code returns a 500 status code if a request is not answered within 15 seconds. However, with a local broker, we could run upwards of 100s of thousands of requests with locust with no issue. Therefore, the number of requests we could run was only limited by how much RAM a given PC has. But with the online broker, we could only handle a few thousand requests before the failure rate would substantially rise.

Therefore, in conclusion, our architecture's biggest bottleneck is latency and where the broker is deployed. It is worth noting that our tests weren't extremely comprehensive, as we only tested a broker that deployed in another continent and a broker that is in the same room as us.

### Methodology

We stress-tested our system with locust, where we created a simple Python script that creates an X amount of requests to the services. The server automatically replies with a 500 status code if it takes longer than 15 seconds. We let the locust requests continue for around approximately 5 minutes.

Note: the numbers were pulled directly from the locust interface.

**Local broker results**

| Number of users | Failure rate % | 50th percentile response time | 95th percentile response time |
|-----------------|----------------|-------------------------------|-------------------------------|
| 10 | 0% | 3ms | 4ms |
| 100 | 0% | 31ms | 39ms |
| 1 000 | 0% | 330ms | 380ms |
| 10 000 | N/A | N/A | N/A |

N/A: Trying to emulate 10 000 users with 4 workers on locust took 100% CPU. Therefore, data is not applicable.

**Online broker results**

| Number of users | Failure rate % | 50th percentile response time | 95th percentile response time |
|-----------------|----------------|-------------------------------|-------------------------------|
| 10 | 0% | 410ms | 560ms |
| 100 | 0% | 6000ms | 7000ms |
| 1 000 | 100% | >15000ms (Timeout) | >15000ms (Timeout) |
| 10 000 | N/A | N/A | N/A |

N/A: Could not keep up with 1 000 users, hence, it wont with 10 000 as well.

## Possible Improvements

During our stress testing and architectural assessment for handling a large amount of patients over a larger area than just Gothenburg, we found the following possible improvements:

### Broker Gateway

The idea would be to implement a gateway before accessing the broker to be able to have multiple instances of the system running. Possibly for different geographical locations, an example would be for northern / central / southern Sweden, then depending on where the patient is either connected from or trying to book a timeslot in, they would be sending the request to the relevant instance of the system.

The gateway would only require information / header for which instance it should forward the request to. Therefore, you could theoretically split up the system as much as needed or desired.

A implication would be a required change, or at least acknowledge the issue, of how getting "your bookings" or "your dental record" for the patient. Since the data would then be split up across multiple servers. A possible solution for this would be to perform a `get` request from each instance, then combine it, and lastly send it to the patient. However, this would come at the cost of no load improvements for this type or request.

Another one would be how the dentist user interface API would connect to which instance. Easiest fix would be to have it be specified when sending the request to which instance or, alternatively, have an dentist user interface API only be connected to one instance.

### Database Overhaul

Another possible improvement, which would also fix the problems discussed with the previous improvement without any change required is, is to overlook how the database connection work. If the database could handle being shared across all the different instances, it would ease the connectivity between the middleware and database. To achieve this we would have to have a more complex setup of the databases and utilizing performance increasing methods like sharding, replication, load balancing, etc. However, this would come at the cost of increasing complexity for the databases, but we believe this would be worth the trade-off.

### Split up Bookings service

`Bookings` middleware service would then become 5 service, one for each entity it handles (bookings, timeslots, patients, dentists, & offices). As the initial reasoning to have them be included for the same service was before we made the decision to have a shared database over services. However, now there is no reason for them to co-exist on one service. 

The improvement would be to distribute the load and improve the performance of the system. In the long run, this would allow for better scalability and maintainability of the system. Furthermore, we assessed that this would infer no other problems or issues when implemented. Therefore, it would be an easily added improvement.