# Release Notes

### Update November 26, 2019

Initial Release. 

#### Components included:

- Website for creating Webex meeting and invite attendees, as well as registering audio profile.  
- Automatic invitation of attendees and invitation to register audio profiles.  
- Scheduling via auto-generated Windows Task Scheduler. 
- Auto initiation of bot for calling in and recording meetings. 
- Transcription components.
- Voice detection components.
- Auto email system: auto invitation emails for Webex meeting and voice profile registration, auto summary email with minutes attached. 
- Meeting database. 
- Documentations. 
- Supporting Schedule from within outlook. 
- Handle Time Zone. 

### Update December 16, 2019

Release V2

#### New Components included:

- Complete the implementation for Meeting archive database. 
- Automated process in scheduling from outlook. 
- Website updates: More intuitive interfaces and instructions, countdown for audio recording, etc. 
- Optimized task scheduling: thread changed from synchronous to asynchronous. Dedicated thread changed to shared thread. 
- Auto-start meeting url emails. 
- Auto generation of folders to automate deployment process. 
- More comprehensive documentation. 
- Bug fixes.

### Website location:
[https://discribe-cs319.azurewebsites.net/]([https://discribe-cs319.azurewebsites.net/)

### Possible planned future steps:

- Provide option for Voice recognition via Google API (User can choose google or Azure).
- Deploy application to Azure WebJobs.
- Automated test, automated deployment. 

## Course Goal Achievements

List below is Created Based on the Original CS 319 HSBC Project Briefing
(Ticks means acheived - We acheived all goals). 
(Text in brackets is comments and explanation of our actual implementation). 

### Component 1

* [x]    A dialer/recorder agent that is invited to meetings via the regular outlook calendar meeting invitation.
* [x]   Once the meeting time occurs, the scheduler will launch a program (Twillio) that dials into the audio-based call and starts the recording of the audio blob meeting.
* [x]   Upon the meeting completion, the voice blob recording is stored in a common folder for transcribing. 
(We use a stream approach instead, but acheived the same feature). 
* [x]   This component can schedule meeting invites that need transcription within ½ hour of the originating invite.  
(our time is almost instant, much less than 1/2 hour). 
* [x]   When meetings are called, the system will pre-check that all participants are registered in the voice print system (component 3).   Those users not registered will be notified via email with an registration URL.   

### Component 2

* [x]    A Transcribe Agent backend job that may run in a batch mode whereby, it opens each recorded file and transcribes the contents into text.    The files are saved in another directory for future distribution. 
(We actually use stream to process) 
* [x]    The service will leverage the Microsoft Cognitive Services library and transcribe the English language meeting and distinguishing the various participants.
* [x]    The service will be tuned and adjusted to accommodate the various accents of participants.
* [x]    After transcription, the text file is emailed to the chair person of the meeting.

### Component 3

* [x]    A voice print user registration that identifies each potential participant. This module will record a sample voice for the user that can be used by the transcribing agent to identify the user.
* [x]    Each registered user will have an entry in the Voice recognition database.


### Stretch Goals

* [x]    Create a third module that will deliver the transcribed file back to the meeting chair (the owner of the Outlook calendar invite).
* [x]    The transcribe agent can manage invites from multiple timezone and the scheduler can accommodate accordingly.
* [x]    Repeating invites can be addressed by the system.
* [x]    Maintenance module for the voice recognition component.

