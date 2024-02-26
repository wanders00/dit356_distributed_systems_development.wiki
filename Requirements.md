# Functional Requirements

- **FR1**: The system shall allow patient(s) to register on the web-interface by providing personal credentials.
- **FR2**: The system shall allow patient(s) to log in to the system using their registered credentials, ensuring secure access to their accounts.
- **FR3**: The system shall allow patient(s) to search for available dentist appointments within specified time windows on the map.
- **FR4**: The system shall allow patients to book an appointment with a dentist of their choice. Each appointment has a date, time, and location.
- **FR5**: The system shall allow dentist(s) to either confirm or reject booked appointments by patients.
- **FR6**: The system shall send patient(s) confirmation or rejection notifications for their booking requests.
- **FR7**: The system shall send patient(s) details of the appointment (including date, time, and dentist information) when the appointment is confirmed.
- **FR8**: The system shall give patient(s)/dentist(s) the option to cancel appointments within a reasonable time frame.
- **FR9**: The system shall implement an API for dentist(s) to interact with the system.
- **FR10**: The system shall send a notification to the dentist when a patient books a time with them.
- **FR11**: The system shall allow dentists to provide what booking times are available
- **FR12**: The system shall react to simultaneous bookings by making changes in available bookings visible to the user.
- **FR13**: The system shall have a navigable map on the web interface for patients to view timeslots and offices.
- **FR14**: The system shall send a notification to remind the patient of their upcoming appointment.
- **FR15**: The system shall keep a record of all appointments a patient attends.
- **FR16**: The system shall allow patient(s) to change the theme and language of the application.
- **FR17**: The system shall allow patient(s) to view their bookings.
- **FR18**: The system shall allow patient(s) to log out from the website.

# Constraints

## Business

- **BC1**: The system must be done by 14:00 on the 9th of January 2024.
- **BC2**: The team size is limited to 5 people.
- **BC3**: The system will only support dental offices within Gothenburg.

## Technical

- **TC1**: The system must utilize MQTT.
- **TC2**: The system must implement a web-based GUI for the patient.
- **TC3**: The system must implement a scalable middleware layer that stores and manages appointment slots.