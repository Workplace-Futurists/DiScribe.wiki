**`DiScribe.Dialer.DialerController` enables the bot to dial into a WebEx meeting using the Twilio API by calling the US call-in number supplied in the invitation meetings.**

* `CallMeetingAsync(mNum)`  Async Task which Dials in to a Webex meeting
    * `mNum`: string- The Webex access code to enter when dialing in to meeting
    * `vancouverTollNum`- the call-in number given to WebEx meeting participants
    * `twilioAccNum`- an American call-from number assigned to the DiScribe Twilio account
    * This method calls the call-in number using the call-from number using the Twilio API.
    * The method proceeds to wait while the meeting is ongoing, and waits until the recording of the meeting has been uploaded to the Twilio cloud before accessing the recording id which can be used to download the meeting.

&nbsp;

* `FormatDigits(meetingNum)` formats the WebEx meeting number (access code) so that the dialer is able to successfully enter them during the call.