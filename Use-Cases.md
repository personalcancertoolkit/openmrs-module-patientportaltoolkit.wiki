#Actors/Participants
**Patients** - Participants in the portal for which the portal is designed for. 

**Doctors** - Participants who are Doctors to the patients in the portal invited by the patients.

**Others** - Participants in the portal who are neither Doctors nor Patients. They should also be invited by the Patients.

**Reseracher** - The setup the initial account for the patients and complete the initial data entry for them before handing off the accounts to the users.

**System Admins** - They should be having access to all the user accounts and the ability to "manage" them

#Relationships/Connections

##Creating a Relationship

* Only a Patient can create/Invite a connection.
* If it is the first time for the invited user is being invited/added as relationship in the system, he will be sent an email with the username and password to enter into the system. He will be asked to change the password for the first time.
* If it is not the first time for the invited user to being invited/added as relationship in the system, he will be sent an email to log into the server to accept pending connection requests in the system.
* The patient is shown a pending on the connection to indicate the invited person is yet to accept his invitation.
* The invited person is shown the connection request of the patient with the options to either accept or ignore the request.
* If the invited person accepts the request, the connection is considered alive and is visible to both the patient and the invited person.
* If the invited person rejects the request, the connection is considered retired and the connection is not visible to either the patient or the invited person.  


<a href="http://www.plantuml.com/plantuml/svg/3SlR3G9128NXLhI07Tujmmv6bhX41WYN6Bjt7i-VxznPKVga3hbTLPuFW9ZVyUQw-jL9WQP5MWDjmPeTlmdcf2loM7QsqE6pU0ktg2bb9X-kJRCemBQ13DoR5OBIEf0IUWbWq2nwako_QLximtV_0m00.svg" target="_blank">![creating a relationship](http://www.plantuml.com/plantuml/svg/3SlR3G9128NXLhI07Tujmmv6bhX41WYN6Bjt7i-VxznPKVga3hbTLPuFW9ZVyUQw-jL9WQP5MWDjmPeTlmdcf2loM7QsqE6pU0ktg2bb9X-kJRCemBQ13DoR5OBIEf0IUWbWq2nwako_QLximtV_0m00.svg)</a>

##Use Case No.1 - Patient to Doctor Relationship
Dr edit Patient Profile
Dr can supplement to add follow up care
Bi-directional Sharing

##Use Case No.2 - Patient to Others

##Use Case No.3 - Patient to Patient

#Healthy Behaviour 
##Use Case No.4 - Requirements & Design
##Use Case No.6 - Available Farmers Markets and other Healthy Places
##Use Case No.7 - Feedback Form


#Social Networking
##Use Case No.5 - Patients like me
Messaging without Relationship

#Treatments
##Use Case No.8
Dr needs to be able to edit
Admin edits

#Appointments
##Use Case No.9 - Appt
Reminders
Timelines

#Symptom Management
##Use Case No.10 - Integrate into Portal



#Profiles
## Document Use Case 11 - Researcher 
## Document Use Case 12 - System Admin

#Communities
## Use Case No.13 - Content Management of Communities

##Messages

Patient - 
Doctor - 
Outsider - 

##Followup Care

Patient - 
Doctor - 
Outsider - 

## Medical Profile

Patient - 