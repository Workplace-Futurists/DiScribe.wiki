## Difficulties Encountered
Since this is a proof-of-concept project, it has been quite challenging in all aspects. But we were able to conquer major challenges and achieve our product goals. 

Difficulties encountered include but not limited to the following:

#### **Difficulty 1:** No pre-existing public accessible documentation on best practices to automate process with WebEx. 
  
**Our approach to Handle:** Plan and design by referencing similar projects that are not WebEx specific, but relate to topics such as: audio recordings, audio processing, online meetings.  

#### **Difficulty 2:** Products involved in development require licenses. 
The products used in our project: WebEx, Azure Cognitive Services, Twilio, etc. are all either not accessible or provide limited functionalities when under free trial. Hence, not only do they need profession trials, but this also made it difficult for us to understand, if something is 'not-working', whether it is really the product limitation, or the license limitation. 

**Our approach to Handle:** Identified the list of functionalities needed for the products, identify what type of licenses provide those functionalities, identify if license pricing is acceptable, identify alternative free work-around for the functionalities, and identify if the work-around is achievable within time and resource constraints. 

#### **Difficulty 3:** Choose the Technology for Transcriber and Voice Recognizer
There are many related products in the market, however mostly in the alpha or beta testing stage. Even finally narrowing down to two choices  Azure Cognitive Services or Google Cloud Speech-to-Text API, neither of them met our requirements fully(e.g. only support physical microphone, extremely expensive, only support 2 people in a chat or 10 people for detection etc). Google's new API actually came out mid-way during the semester(before that transcription and detection quality was bad), Microsoft SDK/API has minimal documentation. Once either Google or Microsoft 

**Our approach to Handle:** After evaluating multiple products in the market, we narrowed down our choice to MS Azure or Google API, and we did prototype in both, and eventually decided to use Microsoft as it seemed more mature, with not only API but also SDK provided (since Beta release of the good Google API did not come until midway our semester). We decided to use Google as a fall-back plan, and have been watching the progress of Google API. 

#### **Difficulty 4:** Ensure good audio transcription and recognition qualities. 
The transcription and recognition quality depends on many factors, such as API used, algorithm used, data stream format handling, whether the audio profile is long enough, network quality, microphone quality, background noise, and volume of the participants' voice, etc. 

**Our approach to Handle:** 
For transcribing part, we tried out different mechanisms Microsoft supports: pull or push, and different supported data formats. Final or Stream or Binary stream, and found Pull stream is most accurate and used it. Then we realized in order to have good enough speaker identification, we need to have long enough audio profile, so on DiScribe Web we made users to record audio of at least 1 minute. We also found the recognition and identification are sensitive to network quality, microphone quality, background noise, and volume of the participants' voice, so we tested mostly under those ideal conditions when there is no noise, when volume big enough, participants close-enough to microphone, and ensure good network connection. 

#### **Difficulty 5:** Difficulty in doing end to end testing because of multiple entities involved
It is required to register voice profiles through the web interface, schedule a meeting in Outlook, schedule the bot, call in to a meeting, perform transcription, and speaker recognition. This all requires calls to numerous APIs and synchronization between service components in addition to Main.exe. 

**Our approach to Handle:** 
Making sure the components are as easy as possible to test individually without involving too many external entities. Automate deployment process, and detailed installation guide and user manual. 

#### **Difficulty 6:** Deciding the begin and end of stream for speaker identification. 

**Our approach to Handle:** 
Use spoken-language syntax to determine phrase endings via the Azure Speech Recognition API. This provides a start and end offset for each segment. Then perform speaker recognition on each segment with the Azure Speaker Recognition API. 

**Suggested improvement:** Use diarization to determine when speaker changes with greater accuracy, and thus determine the start and end offsets for each segment. An added benefit of this approach is that speaker recognition is performed less frequently.

#### **Difficulty 7:** Handling audio files of different formats

**Our approach to Handle:** 
Use mixing and resampling provided by the NAudio library to achieve the required WAV audio properties and manage audio file header creation. For example, the Azure Speech Recognition API requires 16 KHz mono PCM audio, which requires downsampling the recording received from the Webex meeting call. 


#### **Difficulty 8:** Supporting meeting scheduling through Outlook

**Our approach to Handle:** 
Our initial approach was to read emails from the DiScribe bot Outlook account inbox using the MS Graph API. Webex emails are then read and parsed to obtain a meeting access code, at which point the agent calls the Webex API to get meeting metadata. However, this approach is not ideal as it requires parsing of an email with arbitrary content/unpredictable structure.

**Updated approach:**
Use the MS Graph API to detect meeting events triggered by scheduling a meeting in Outlook, Webex.com, or via DiScribe Web. This is a more robust approach which exploits the predictable structure provided by Graph Events resources. 

#### **Difficulty 9:** Getting Meeting Host user name and password

After researching deeply into many APIs we discovered: In order to automate the process of starting a meeting and getting all the participants information to send audio and meeting invitations, we need the host user name and password, there is no other alternatives. But we are not guaranteed to always able to get the meeting host account user name and password, and it would not be safe to ask meeting host users to expose their user credentials either on DiscribeWeb or email. 

**Our approach to Handle:** 
We use a delegation mechanism. Based on what we saw in some corporations, they actually share a few or less host accounts. So in our Discribe solution, we have the users to share a same account(Kay Miao account in our case). And we hide all the user credential information in API calls, so the account information are totally hidden from the end users. And after user schedule either from Outlook or DiscribeWeb, our solution automatically sends out an auto-start meeting url for the "intended host" to click on the url to start the meeting, without needing to input user name and password of the shared user account. 

#### **Difficulty 10:** Time Restraints and Project Volume

This was a novel and highly experimental project with very little groundwork for our team to start with, which meant we had a lot of legwork to do right from the start. Our team did extensive work to research APIs on speech identification services, transcription services, voice recording, online meeting hosts, emailing and Microsoft services, and server hosting, all in order to filter through the vast consortium that the Internet had to offer. In addition, many times we had to read endless documentation on how to apply these APIs, only to learn the limits of what we wanted to achieve with the available tools out there today. Between the research and development of this idea, and the actual implementation of a working application that included all its necessary components (such as multiple authentication processes, backend logic, frontend, integration, and databases) the time constraints of this project felt stifling, to say the least. In addition to the above task, we had to record our journey with multiple documentation deliverables throughout the term, which was a hefty undertaking as well, as many of us had no previous experience with creating these documents.Thus we had to research this as well before we could conceive any such documents. 

In the end, this difficulty was the sheer volume of research and manpower that this project required during the short 3.5 months of the UBC fall term. Not to mention that our group of six also had to allocate our time to an average of 3 other course-loads and other responsibilities that accompany life.

**Our approach to Handle:** To deal with this difficulty we had extensive organization of our documents and projects (good names, logical folders), and emphasized prioritizing upcoming tasks. We also had a good communication platform (Slack) to discuss and notify our team on tasks and important announcements regarding our project, that could compartmentalize all the different levels of discussion we needed to have. Most of all, the our biggest factor in handling such a difficulty was grit and sweat and tears.

**Future Recommendations:** To better help students and to promote fairness in the course, I(Oloff) believe it would be better to offer this sort of experimental concept as an optional project with a different grading scheme and criteria. In addition, students should also be informed on our past experiences before deciding if they want to take on the challenge, because though this was a rewarding and enormously interesting endeavor, it also felt that the workload felt disproportionate to some of the other projects available. (**This paragraph was written by Oloff, and Kay agrees with it too**). 

## Knowledge and Experience Gained

- Difference between different Operating systems and the challenges this presents to development and testing.
- Working with cloud databases and cloud VMs in Azure
- Different approaches and machine learning algorithms for voice recognition and speaker recognition. 
- Different APIs, permissions, restrictions, protocols, policies. 
- Research skill, team collaboration and work allocation. 
- Integrate and synchronize multiple components. 
- Long-term multi-threaded scheduling so as to keep listening for events while performing a task (i.e. transcription) 

## Lessons Learned

- Keep operating system in mind when doing testing and debugging and mitigate incompatibility using containerization (e.g. Docker) so that the environment is consistent between developer systems. 
- Try to achieve simplest implementation (MVP) first. We used quite some time to implement scheduling and schedule management through developing automatic Windows Task Scheduler items for the purpose of optimization but that was not necessary. 
     * (We did it also partially because remembering Branden suggesting something like to use a Linux cron job, but windows does not have cron job, so we used the Windows equivalent: Windows task scheduler.)
- Ensure that there is sufficient time to test features before a hard deadline; don't add features when there is not enough time for regression testing.
     