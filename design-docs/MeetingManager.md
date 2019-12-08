## `DiScribe.MeetingManager.EmailSender` 
**Enables the bot to send the email to attendees of the meeting**


*  `OFFICIAL_EMAIL` is an email address of the bot that will send the Voice Registration and Meeting Minute emails 
    *  `EmailAddress` should be in the following format (`email address`, `name`) 
    *  e.g. ("workplace-futurists@hotmail.com", "BOT Workplace Futurists")


*  `sendGridClient` is a client that uses SendGrid API
    * Must be initialized to send email via SendGrid using `Initialize( ) `


*  `LoadAppSettings( )` loads appsettings.json to retrieve credentials needed
    * e.g. `SENDGRID_API_KEY`  


*  `Initialize( )` initializes the SendGrid client


*  `SendEmail(EmailAddress recipient, string subject, string htmlContent, FileInfo file = null)` sends an email to single recipient


*  `SendEmail(List<EmailAddress> recipient, string subject, string htmlContent, FileInfo file = null)` sends an email to multiple recipient


*  `SendMinutes(List<EmailAddress> recipients, FileInfo file, string meeting_info = "your recent meeting")` sends Meeting Minutes to multiple recipients


*  `SendEmailForVoiceRegistration(List<EmailAddress> emails)` sends the voice registration email with the link to the registration URL to all recipients


*  `SendEmailHelper(EmailAddress from, List<EmailAddress> recipients,
            string subject, string htmlContent, FileInfo file)` sends email in the desired structure with file attached if any exists


*  `FromEmailAddressListToStringList(List<EmailAddress> emails)` converts list of EmailAddresses into List<string> format


*  `FromStringListToEmailAddressList(List<string> emails)` converts list of email addresses in string format to List<Addresses>



