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
After Patient Invites a Doctor and Doctor Accepts the relation.

* Patient can control if the doctor can see patient's posts or patient's medical profile. Similarly, doctor can control if the patient can see doctor's posts or not (doctor will not be having a medical profile). (this can also be referred to as bidirectional sharing)

* Patient can message to doctor and doctor can message to patient.
* Dr should be able to edit a patient's followup care to add or delete followup care.
* Dr should be able to edit a patient's treatment summary

Questions:
* _Should the doctor be able to edit the relation to control the sharing? should he be able to edit the relation type?_
* _What if a doctor is a patient himself?_
* _Can the patient invite anyone as his doctor? even if the person is a relative? Wouldn't that mean the relative will have all the access a doctor will have?_

##Use Case No.2 - Patient to Others

* Patient can control if the other can see patient's posts or patient's medical profile. Similarly, other can control if the patient can see other's posts or not (other will not be having a medical profile). (this can also be referred to as bidirectional sharing)
* Patient can message to other and other can message to patient.

Questions:
* _Should the other be able to edit the relation to control the sharing? should he be able to edit the relation type?_

##Use Case No.3 - Patient to Patient  
* Both should be able to share their posts and their medical
* Both should be able to message to each other
* Both can change their relationship type and security type

Questions:
* _Should he be able to edit the relation type?_


#Healthy Behaviour 
##Use Case No.4 - Requirements & Design
* Should be able to provide good execise and diet directions/suggestions to patients

##Use Case No.6 - Available Farmers Markets and other Healthy Places
* Based on the user's location through the browser or an entered location be able to search for nearby farmer's markets and other healthy places. 
* This should filter out bad type of results (Black List).
* This should search for optimum results (White List).
* The data should be shown in a optimized format.

##Use Case No.7 - Feedback Form
* A way to track the patients diet and their exercise and tailor their diet and exercise suggestions based on this.
* This should be happening based on a defined rule set.
* The feedback form should be capturing data through a series of radio buttons.


#Social Networking (SN)
##Use Case No.5 - Patients like me 
* Should be able to sign up for SN - participating to meet other patients like him.
* Should be able to search/view other patients who joined in this SN program
* Should be able to edit the security and relationship type. 

Questions:
* _Should the patient be able to send a message to other patient in SN to interact before they become friends?_
*_Should we restrict the patient from making the other patient a doctor to them?_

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