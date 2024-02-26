# Diagram

![architecture](uploads/ca6c5e7b9c24f6ab56e04f0411428b00/image.png)

# Rationale

We are using a Layered/Client-Server approach for the communication between the patient- and dentist-UI to the middleware layer using pub/sub with MQTT. Furthermore, within the website subsystem, we are using web-service architecture, where we have a Flutter frontend client communicating through an API to our two different backends. One is using Google Firebase to handle user authentication and the other is using Express to communicate through MQTT to the middleware layer. Moreover, within the middleware subsystem, we are using microservices to handle the different possible requests the user interfaces can make to the broker.