For Transcriber implementation, we made use of the Azure Cognitive Services .Net SDK. 
The reason why we chose this, was because 
- It was a recommendation by HSBC. 
- It has language specific SDKs instead of APIs. This makes calling the methods more native to whichever language we would use. 
- At the time of initializing this project, we compared multiple Intelligent API products and narrowed down to Azure narrowed down to Azure Cognitive Services and Google Speech to Text API, we found Azure Cognitive Services is more mature supports more 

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