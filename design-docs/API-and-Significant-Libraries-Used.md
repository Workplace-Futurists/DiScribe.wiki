**On this page, we are only listing significant API and libraries used in this project. Standard libraries such as JSON parser, database connection and parsing libraries are conventional ones so we are not discussing here.**

**We pick the APIs or libraries below after evaluating and comparing equivalent or similar APIs or libraries, and found the below are the most cost-effective and meet most of our needs.**


## Dialer Component

* Twilio API - For Calling in WebEx Meetings, Record Meetings, and Download the Recordings. 
* WebEx XML Meeting API - For Schedule WebEx Meetings, retrieving meeting participants, start meetings. 
* Microsoft Graph API - For detecting invite events for meeting scheduled through Outlook, detecting Webex invite emails from meeting scheduled through DiScribe web, and reading event metadata.

## Transcription and Voice Recognition Component

* Azure Cognitive Services API Suite
  - Azure Speech to Text API/SDK - For converting audio recordings into text contents. 
  - Azure Speaker Recognition API/SDK - For identify the speakers of each text segment.  

* NAudio .NET library - For audio standardize audio format, convert audio to stream, slice audio. 

## Website Component

* RecordRTC JavaScript library - For audio recording on website view pages. 



