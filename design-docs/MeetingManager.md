<a name="emailsender"></a>
## `DiScribe.MeetingManager.EmailSender` 
**Enables the bot to send the email to attendees of the meeting**

*  `OFFICIAL_EMAIL` in appsettings is an email address of the bot that will send the Voice Registration and Meeting Minute emails 
    *  `EmailAddress` should be in the following format (`email address`, `name`) 
    *  e.g. ("workplace-futurists@hotmail.com", "BOT Workplace Futurists")

&nbsp;
*  `sendGridClient` is a client that uses SendGrid API
    * Must be initialized to send email via SendGrid using `Initialize( ) `

&nbsp;
*  `LoadAppSettings( )` loads appsettings.json to retrieve credentials needed
    * e.g. `SENDGRID_API_KEY`  

&nbsp;
*  `Initialize( )` initializes the SendGrid client


*  `SendEmail(recipient: EmailAddress, subject: string, htmlContent: string , file: FileInfo = null)` sends an email to single recipient


*  `SendEmail(recipient: List<EmailAddress>, subject: string, htmlContent: string, file:FileInfo  = null)` sends an email to multiple recipient


*  `SendMinutes(recipients: List<EmailAddress>, file: FileInfo,  meeting_info:string = "your recent meeting")` sends Meeting Minutes to multiple recipients


*  `SendEmailForVoiceRegistration(emails: List<EmailAddress>)` sends the voice registration email with the link to the registration URL to all recipients


*  `SendEmailHelper(from: EmailAddress, recipients: List<EmailAddress>,
            subject: string, htmlContent: string , file: FileInfo)` sends email in the desired structure with file attached if any exists


*  `FromEmailAddressListToStringList(emails: List<EmailAddress>)` converts list of EmailAddresses into List<string> format


*  `FromStringListToEmailAddressList(emails: List<string>)` converts list of email addresses in string format to List<Addresses>


&nbsp;

<a name="meetingcontroller"></a>
## `DiScribe.MeetingManager.MeetingController` 
**Class enables functionalities related to the meeting and building up environments before the meeting e.g. registering voices**

&nbsp;
*  `CreateWebExMeeting(meetingSubject: string, names: List<string> , emails: List<string>, startDate: string, duration: string)` generates WebEx meeting by sending XML post request to WebEx API
    * Able to set the start time and date of the meeting along with the duration
    * Add all given list of attendees to the meeting
    * Send invitation email to every attendees upon creation of the meeting

&nbsp;
*  `SendEmailsToAnyUnregisteredUsers(attendees: List<EmailAddress> )` send voice registration email to attendees of the meeting if they are not yet registered in the system using SendGrid

&nbsp;
*  `GetMeetingInfo(accessCode: string)` retrieve the meeting information (start date and time zone) by sending XML post request to WebEx API
    * `startDate` is in the form DD/MM/YYYY Hour/Minute/Second
    * `timeZone` indicates which time zone the startDate is written in

&nbsp;
*  `GetEmails(myXML: string)` retrieves list of email addresses and list of names of the attendees of the meeting from the response XML from WebEx API and return list of EmailAddress in the format SendGrid uses
    *  `EmailAddress` should be in the form `email address, name`


&nbsp;
*  `RetrieveEmails(myXML: string)` retrieves list of email addresses of the attendees of the meeting from the response XML from WebEx API

*  `RetrieveNames(myXML: string)` retrieves list of names of the attendees of the meeting from the response XML from WebEx API

&nbsp;
<a name="xmlhelper"></a>
## `DiScribe.MeetingManager.XMLHelper` 

**Class helps to create XML string to send XML post request to WebEx API and to retrieve attributes from response XML**

*  `GenerateMeetingXML( meetingSubject: string,  names, List<string> emails: List<string>, startDate: string , duration: string)` generates XML string needed to create meeting


*  `GenerateAttendeeElement(names: List<string>, emails: List<string>)` generates multiple attendee XML string used to create meeting
    * For each of the person's name and corresponding email, create an attendee attribute of the XML string


*  `GenerateAttendeeSingleElement(name: string, email: string)` generates single attendee XML string used to create meeting


*  `GenerateXML(accessCode:string)` generates XML string that will be used to retrieve attendee list of the meeting given the access code to the meeting


*  `GenerateInfoXML(accessCode: string)` generates XML string that will be used to retrieve meeting information such as startDate and time zone


*  `RetrieveStartDate(myXML: string )` parses the response XML from WebEx API and retrieve the start date of the meeting


*  `RetrieveTimeZone(myXML: string)` parses the response XML from WebEx API and retrieve the time zone used for the start date of the meeting


*  `RetrieveAccessCode(myXML:string)` parses the response XML from WebEx API and retrieve the accessCode of the meeting upon the creation of the meeting
