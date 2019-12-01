**`MeetingController` class enables functionalities related to the meeting and building up environments before the meeting e.g. registering voices**

*  `CreateWebExMeeting(string meetingSubject, List<string> names, List<string> emails, string startDate, string duration)` generates WebEx meeting by sending XML post request to WebEx API
    * Able to set the start time and date of the meeting along with the duration
    * Add all given list of attendees to the meeting
    * Send invitation email to every attendees upon creation of the meeting


*  `SendEmailsToAnyUnregisteredUsers(List<EmailAddress> attendees)` send voice registration email to attendees of the meeting if they are not yet registered in the system using SendGrid


*  `GetMeetingInfo(string accessCode)` retrieve the meeting information (start date and time zone) by sending XML post request to WebEx API
    * `startDate` is in the form DD/MM/YYYY Hour/Minute/Second
    * `timeZone` indicates which time zone the startDate is written in


*  `GetEmails(string myXML)` retrieves list of email addresses and list of names of the attendees of the meeting from the response XML from WebEx API and return list of EmailAddress in the format SendGrid uses
    *  `EmailAddress` should be in the form `email address, name`



*  `RetrieveEmails(string myXML)` retrieves list of email addresses of the attendees of the meeting from the response XML from WebEx API


*  `RetrieveNames(string myXML)` retrieves list of names of the attendees of the meeting from the response XML from WebEx API

