## Difficulties Encountered
Since this is a proof-of-concept project, it has been quite challenging in all aspects of the project. But we were able to conquer major challengers and achieve our product goals. 

Difficulties encountered include but not limited to the following:

#### **Difficulty 1:** No pre-exist public accessible documentation on best practices to automate process with WebEx. 
  
**Our approach to Handle:** Plan and design by referencing references for similar projects that are not about WebEX specific, but that of topics such as: audio recordings, audio processings, online meetings.  

#### **Difficulty 2:** Products involved in development require licenses. 
The products used in our project: WebEx, Azure AI, Twilio etc all either not accessible or provide limited functionalities when under free trial. Hence not only they need profession trials, but also made it difficult for us to understand, if something is 'not-working', whether it is really the product limitation, or the license limitation. 

**Our approach to Handle:** Identified the list of functionalities needed for the products, identify what type of licenses provide those functionalities, identify if license price acceptable, identify alternative free walk-around for the functionalities, identify if the walk-around is achievable within time and resource constraints. 

#### **Difficulty 3:** Choose the Technology for Transcriber and Voice Recognizer
There are many related products in the market, however mostly in the initial testing stage, non mature. Even finally narrow down to two choices Windows Azure or Google API, neither of them met our requirements fully(e.g. only support physical microphone, extremely expensive, only support 2 people in a chat or 10 people for detection etc). Google new API actually came out mid-way during the semester(before that transcription and detection quality was bad), Microsoft SDK/API has minimal documentation. Once either Google or Microsoft 

**Our approach to Handle:** After evaluating multiple products in the market, we narrowed down to MS Azure or Google API, and we did prototype in both, and eventually decided to use Microsoft as it seemed more mature, with not only API but also SDK provided (since Beta release of the good Google API did not come until midway our semester). We decided to use Google as a fall-back plan, and had been watching the progress of Google API. 

#### **Difficulty 4:** Ensure good audio transcription and recognition qualities. 
The transcription and recognition quality depends on many factors, such as API used, algorithm used, data stream format handling, whether the audio profile is long enough, network quality, microphone quality, background noise, and volume of the participants' voice, etc. 

**Our approach to Handle:** 
For transcribing part, we tried out different mechanisms Microsoft supports: pull or push, and different data format Microsoft supports: Final or Stream or Binary stream, and found Pull stream is most accurate and used it. Then we realized in order to have good enough speaker identification, we need to have long enough audio profile, so on Webstie we made users to record audio of at least 1 minute. We also found the recognition and identification are sensitive to network quality, microphone quality, background noise, and volume of the participants' voice, so we tested mostly under those ideal conditions when there is no noise, when volume big enough, participants close-enough to microphone, and ensure good network connection. 

#### **Difficulty 5:** Difficulty in doing end to end testing because many entities involved
Not only have to check website, but also have to call, not only have to check both website and Main.exe, but also need to make sure they are running together well and and need to make sure good timing. 

**Our approach to Handle:** 
Making sure the components are as easy as possible that does not involve too many external entities. Automate deployment process, and detailed installation guide and user manual. 

#### **Difficulty 6:** Deciding the begin and end of stream for speaker identification. 

**Our approach to Handle:** 

#### **Difficulty 7:** Handling audio files of different formats

**Our approach to Handle:** 

## Knowledge and Experience Gained

- Difference between different Operating systems.
- Different approaches and algorithms of audio process transcribing and voice recognition. 
- Different APIs, permissions, restrictions, protocols, policies. 
- Research skill, team collaboration and work allocation. 
- Integrate and synchronize multiple components. 
- Long term multi-threaded scheduling so as to keep the application running. 

## Lessons Learned

- Keep Operating System in mind when doing testing and debugging. 
- Try to achieve simplest implementation first. We used quite some time to implement scheduling and schedule management through developing automatic Windows Task Scheduler items for the purpose of optimization but that was not necessary. (We did it also partially because remembering Branden suggesting something like to use a Linux cron job, but windows does not have cron job, so we used the Windows equivalent: Windows task scheduler. There might be some miscommunication, though, as what Branden really said passed through multiple people and might not be remembered accurately.)