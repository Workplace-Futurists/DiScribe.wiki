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
