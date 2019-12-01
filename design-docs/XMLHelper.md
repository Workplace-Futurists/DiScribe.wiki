**`XMLHelper` class helps to create XML string to send XML post request to WebEx API and to retrieve attributes from response XML**

*  `GenerateMeetingXML(string meetingSubject, List<string> names, List<string> emails, string startDate, string duration)` generates XML string needed to create meeting


*  `GenerateAttendeeElement(List<string> names, List<string> emails)` generates multiple attendee XML string used to create meeting
    * For each of the person's name and corresponding email, create an attendee attribute of the XML string


*  `GenerateAttendeeSingleElement(string name, string email)` generates single attendee XML string used to create meeting


*  `GenerateXML(string accessCode)` generates XML string that will be used to retrieve attendee list of the meeting given the access code to the meeting


*  `GenerateInfoXML(string accessCode)` generates XML string that will be used to retrieve meeting information such as startDate and time zone


*  `RetrieveStartDate(string myXML)` parses the response XML from WebEx API and retrieve the start date of the meeting


*  `RetrieveTimeZone(string myXML)` parses the response XML from WebEx API and retrieve the time zone used for the start date of the meeting


*  `RetrieveAccessCode(string myXML)` parses the response XML from WebEx API and retrieve the accessCode of the meeting upon the creation of the meeting