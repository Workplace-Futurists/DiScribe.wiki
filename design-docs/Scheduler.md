## DiScribe.Scheduler.SchedulerController

**Provides scheduling functionality in order to run a function for dialing in to a meeting and performing transcription**

* `async Schedule(meetingFunction: Func<string, IConfigurationRoot, int>, meetingAccessCode: string, appConfig: IConfigurationRoot,  dateTime: DateTime)`    Schedules the dialer->transcribe workflow behaviour to begin at a specified time. The specified function is executed as a long-running `Task` on a new thread which is asynchronously awaited.
    * meetingFunction- The function representing the dialer->transcribe workflow which uses meetingAccessCode to dial in, at the specified time dateTime. Uses config options specified by appConfig. 
    * meetingAccessCode- The Webex meeting access code used to dial in to the Webex meeting
    * appConfig- The configuration options to be used by the scheduled function
    * dateTime- The time at which the function is to be executed 