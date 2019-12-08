<a name="dialercontroller"></a>
## `DiScribe.Dialer.DialerController`

Enables the bot to dial into a WebEx meeting using the Twilio API by calling the US call-in number supplied in the invitation meetings.

* `CallMeetingAsync(mNum: string)`  Async Task which Dials in to a Webex meeting
    * `mNum`- The Webex access code to enter when dialing in to meeting
    * `vancouverTollNum`- the call-in number given to WebEx meeting participants
    * `twilioAccNum`- an American call-from number assigned to the DiScribe Twilio account
    * This method calls the call-in number using the call-from number using the Twilio API.
    * The method proceeds to wait while the meeting is ongoing, and waits until the recording of the meeting has been uploaded to the Twilio cloud before accessing the recording id which can be used to download the meeting.

&nbsp;
* `FormatDigits(meetingNum: string)` formats the WebEx meeting number (access code) so that the dialer is able to successfully enter them during the call.
    * `meetingNum`- The Webex access code to enter when dialing in to meeting

&nbsp;
&nbsp;
<a name="recordingcontroller"></a>
## `DiScribe.Dialer.RecordingController`

Enables DiScribe to download the Recording Resource using the Twilio API using the supplied recording ID that corresponds to a finished meeting

* `RecordingController(appConfig: IConfigurationRoot)` constructor to create a Recording Controller instance. 
    * appConfig - object which contains the following Twilio authentication information:
        * `TWILIO_ACCOUNT_SID` The sid for the DiScribe Twilio Account
        * `TWILIO_AUTH_TOKEN` The unique authentication token for the DiScribe Twilio Account

&nbsp;
* `DownloadRecordingAsync(rid: string)` sends a get request to the Twilio API to download the meeting recording from the Twilio cloud, and saves the recording wav file to a local directory `Record`
    * `rid`- the recording id of a desired meeting recording in the Twilio cloud
        
&nbsp;
* `DeleteRecordingAsync(rid: string)` deletes the recording file stored in the Twilio cloud that corresponds to the given recording id. This clears room on the cloud so storage limits are not exceeded and fees are not incurred.
    * `rid`- the recording id of a desired meeting recording in the Twilio cloud