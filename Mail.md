This module sends out Email's and notifications to members of Personal Cancer Toolkit
## Configuration
After loading the module, a couple properties are to be set to allow for the emails to be sent without any issues.

![Mail Configurations](https://github.com/maurya/openmrs-module-patientportaltoolkit/blob/master/omod/src/main/resources/images/mailConfigs.png)

**Contact Us Email** - is the email address where the the contact us form entries will be forwarded to.

**Sending Email** - is the email address from which the emails will be sent through.

**Sending Email Password** - is the password for the email address from which the emails will be sent through.

## Workflows
1. **New Connection** - When a new Connection is created by a member of Personal Cancer Toolkit, if the newly connected person is already a member of the Toolkit then, they will be informed of the request to connect by the other member, if the newly connected person is not a member of the Toolkit then, they will be sent a username and password to their email address which they can use to log into the portal and change their password on their first login (also they will see the request to connect from the other person in their connections tab).
2. **Message** -  When a message is sent in the portal an email is sent to the person notifying him of a new message in the portal
3. **Contact Us Form** - When a member submits the contact us form in the portal, the email set in the contactUsEmail will be sent the information submitted.