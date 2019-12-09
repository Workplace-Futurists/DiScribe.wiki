For Transcriber implementation, we made use of the Azure Cognitive Services .Net SDK. 
#### Reason to Choose Azure Cognitive Services ####
- It was a recommendation by HSBC. 
- It has language specific SDKs instead of APIs. This makes calling the methods more native to whichever language we would use. 
- At the time of initializing this project, we compared multiple Intelligent API products and narrowed down to Azure narrowed down to Azure Cognitive Services and Google Speech to Text API, we found Azure Cognitive Services is more mature and more supported functionalities than Google Speech to Text API. And based on our selection, we also picked C# as our implementation language to be better supported by Microsoft. 
Mid-way during the project Google API came out with a beta release of a revamped library, but we continued with Azure because we decided only when Azure did not work out would we switch to Google. And Azure did work out fine. 

#### Method used in Transcription ####
From the Azure Cognitive Services, for transcribing, we tried out different mechanisms Microsoft supports: pull or push, and different data format Microsoft supports: Final or Stream or Binary stream, and found Pull stream is most accurate and used it.  

Also, in order for the voice identifier to determine when a new person starts talking, we tracked time offsets in milliseconds at the beginning and end of each text segment detected by the Azure Cognitive Services. 


#### Detailed Method Readme ####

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