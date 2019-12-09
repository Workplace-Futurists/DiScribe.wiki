<a name = "speechtranscriber"> </a>
## `DiScribe.Transcriber.SpeechTranscriber`



&nbsp;
&nbsp;
&nbsp;




<a name = "recognizer"></a>
## `DiScribe.Transcriber.Recognizer`

**Provides speaker recognition functionality via the Azure Speaker Recognition API for up to 10 speakers that are known to this instance.**

* `Recognizer(controller: TranscribeController)`   Creates a new instance of Recognizer using the specified TranscribeController 
     * controller- Provide access to `DiScribe.DatabaseManager.Data.User` objects which represent potential users to recognize
  
 

&nbsp;

* `DoSpeakerRecognition(transcriptionOutputs: SortedList<long, TranscriptionOutput>, apiDelayInterval: int = 3000)`
 Recognizes a speaker from among up to 10 speakers within each `TranscriptionOutput` instance in TranscriptionOutputs. Potential speakers are the set of `DiScribe.DatabaseManager.Data.User` instances accessed from the `TranscribeController`. For each `TranscriptionOutput` in transcriptionOutputs considers the audio segment associated with that instance. Match is by the Azure Speaker Recognition profile GUID. If a match occurs, sets the Speaker property in each `TranscriptionOutput` to represent the recognized speaker. Else, if no match is found, the `TranscriptionOutput` instance is marked as unrecognized. 
    * transcriptionOutputs- A sorted list of n transcription results with audio segments and transcribed text
    * (optional) apiDelayInterval- the time between successive API requests in ms