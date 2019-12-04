# Userflow for the DiScribe System

In this section, we show how the daily work process is like using DiScribe. 
These actions can be taken while the Main.exe process is running somewhere. 

- [Userflow for the DiScribe System](#userflow-for-the-discribe-system)
  * [I. Schedule a Meeting](#i-schedule-a-meeting)
    + [1a) Schedule Meeting from our website](#1a--schedule-meeting-from-our-website)
      - [1. Go to https://discribe-cs319.westus.cloudapp.azure.com/](#1-go-to-https---discribe-cs319westuscloudappazurecom-)
      - [2. From the site, click on **Schedule a Meeting**,](#2-from-the-site--click-on---schedule-a-meeting---)
      - [3. Fill in all required fields for scheduling your meeting,](#3-fill-in-all-required-fields-for-scheduling-your-meeting-)
      - [4. Once the meeting is scheduled, participants will receive the following emails:](#4-once-the-meeting-is-scheduled--participants-will-receive-the-following-emails-)
    + [1b) Schedule Meeting from Outlook or the WebEx website](#1b--schedule-meeting-from-outlook-or-the-webex-website)
      - [1 b).1: **To Schedule meeting from outlook**,](#1-b-1----to-schedule-meeting-from-outlook---)
      - [Once you send out the invitation email from outlook, participants will receive the following emails shorly:](#once-you-send-out-the-invitation-email-from-outlook--participants-will-receive-the-following-emails-shorly-)
      - [1b).2: **To Schedule meeting from WebEx website**,](#1b-2----to-schedule-meeting-from-webex-website---)
      - [1. Head to https://www.webex.com,](#1-head-to-https---wwwwebexcom-)
      - [2. Select **Webex Meetings**, and sign in. You can use your own WebEx Account or the DiScribe WebEx account:](#2-select---webex-meetings----and-sign-in-you-can-use-your-own-webex-account-or-the-discribe-webex-account-)
      - [3. Choose **Schedule a Meeting**, and fill in all required fields. Make sure to include our bot's email in the participants list:](#3-choose---schedule-a-meeting----and-fill-in-all-required-fields-make-sure-to-include-our-bot-s-email-in-the-participants-list-)
      - [4. Press start and you should be all set.](#4-press-start-and-you-should-be-all-set)
      - [5. Once you send out the invitation email from outlook, participants will receive the following emails shorly:](#5-once-you-send-out-the-invitation-email-from-outlook--participants-will-receive-the-following-emails-shorly-)
  * [II. Registering your Unique Audio Profile.](#ii-registering-your-unique-audio-profile)
    + [1. After receiving an audio registration invitation email,](#1-after-receiving-an-audio-registration-invitation-email-)
    + [2. Click on **Record** button and start reading the text in the text box above the “Record” button.](#2-click-on---record---button-and-start-reading-the-text-in-the-text-box-above-the--record--button)
    + [3. Once you are finished reading, click on the **Stop** button, and you will see an audio box gradually loading. **Wait until it is fully loaded with audio duration length value>0** (it can take some of time). This is where the wav file is converted into a byte array before being retrieved.](#3-once-you-are-finished-reading--click-on-the---stop---button--and-you-will-see-an-audio-box-gradually-loading---wait-until-it-is-fully-loaded-with-audio-duration-length-value-0----it-can-take-some-of-time--this-is-where-the-wav-file-is-converted-into-a-byte-array-before-being-retrieved)
      - [a. Before the audio file is fully loaded:](#a-before-the-audio-file-is-fully-loaded-)
      - [b. After the audio file is fully loaded:](#b-after-the-audio-file-is-fully-loaded-)
    + [4. Click on the **Register Audio Profile** button to register your audio profile into the DiScribe database:](#4-click-on-the---register-audio-profile---button-to-register-your-audio-profile-into-the-discribe-database-)
  * [II. Start and join your meeting.](#ii-start-and-join-your-meeting)
    + [1) If you schedule through our Discribe website:](#1--if-you-schedule-through-our-discribe-website-)
    + [1) If you schedule through outlook or WebEx website,](#1--if-you-schedule-through-outlook-or-webex-website-)
    + [4) End your Meeting and receive your Meeting Minutes.](#4--end-your-meeting-and-receive-your-meeting-minutes)
        * [Happy Testing!](#happy-testing-)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

## I. Schedule a Meeting

**Note We provide two options to schedule a meeting 1a), Schedule through DiscribeWeb; 1b) Schedule through Outlook or WebEx website.**

### 1a) Schedule Meeting from our website

#### 1. Go to https://discribe-cs319.westus.cloudapp.azure.com/

Make sure to confirm that you are willing to enter the website when your browser shows security concerns. (There is a security warning because we are using a self-signed https SSL certificate). 

#### 2. From the site, click on **Schedule a Meeting**, 
either from the page hyper-link, or from the top right menu. 
This will open a form where you can schedule your meeting in a new tab:

![user_man_website_nav](uploads/dd0d077fc7850fb8a5aa683501942c3f/user_man_website_nav.PNG)

#### 3. Fill in all required fields for scheduling your meeting, 
add your meeting participants, and our **DiScribe Bot** so they can join and to record and transcribe your meeting minutes. Then click on create to submit the form:

![user_man_website_sched_meeting](uploads/aeaa7e032f034aa924fde4c73ed4bbec/user_man_website_sched_meeting.png)

#### 4. Once the meeting is scheduled, participants will receive the following emails:
- Definitely will receive (Invitation to participate in meeting from WebEx):
![5](uploads/0f8d0646ad82cf6a7d1c51886bf446e9/5.PNG)
![6](uploads/749336eee91bb4fa7b9deca5dddd021c/6.PNG)

- Definitely will receive (Email with a full link where you can click on and start the meeting as a host, without the need to register or login onto the WebEx website:
![1](uploads/0bc732f7271f94c46c0923d197c52f46/1.PNG)
![2](uploads/3d473c9994efdc76e65b75113f6be6d4/2.PNG)

- Possibly receive, if your email address isn't registered in our database with an audio profile yet (Audio profile registration invitation):
![3](uploads/1e147d93b152864fd257b007615b39e7/3.PNG)
![4](uploads/3db51d7c479e071994f602299919d6db/4.PNG)

### 1b) Schedule Meeting from Outlook or the WebEx website

#### 1 b).1: **To Schedule meeting from outlook**, 
you can do what you always do: using the outlook WebEx plugin, **but in addition, make sure to always include our bot email to the receipients list, our bot email address is: levana@workplacefupurists.onmicrosoft.com***
![outlook_img](uploads/3536a7a58317781f258886b6b341cfa1/outlook_img.png)

#### Once you send out the invitation email from outlook, participants will receive the following emails shorly:

- Definitely will receive (Invitation to participate in meeting from WebEx):
![5](uploads/0f8d0646ad82cf6a7d1c51886bf446e9/5.PNG)
![6](uploads/749336eee91bb4fa7b9deca5dddd021c/6.PNG)

- Possibly receive, if your email address isn't registered in our database with an audio profile yet (Audio profile registration invitation):
![3](uploads/1e147d93b152864fd257b007615b39e7/3.PNG)
![4](uploads/3db51d7c479e071994f602299919d6db/4.PNG)

#### 1b).2: **To Schedule meeting from WebEx website**,
#### 1. Head to https://www.webex.com, 
and click the **Sign in** button at the top right of the page. 

You will prompted to pick which of Webex services you would like to use. 

![webex_signin](uploads/50ac99ceb4675bde9272bbbf4f474ed1/webex_signin.png)

#### 2. Select **Webex Meetings**, and sign in. You can use your own WebEx Account or the DiScribe WebEx account: 
    * Username: kengqiangmk@gmail.com
    * Password: Cs319_APP 

![webex_enter_email](uploads/c0dbeca9285e44eafa1cd59417138167/webex_enter_email.PNG)

![webex_signin_redirect](uploads/0728c3f08ebf1e1c6bc289489acf7e1b/webex_signin_redirect.PNG)

From here you will have two options, start a meeting, and schedule a meeting. 

![webex_start_or_sched_meeting](uploads/9686bea4bbe240a0fefde54fa35848b3/webex_start_or_sched_meeting.PNG)

#### 3. Choose **Schedule a Meeting**, and fill in all required fields. Make sure to include our bot's email in the participants list: 
    * DiScribe Bot Email: `levana@workplacefupurists.onmicrosoft.com` 

![webex_sched_meeting](uploads/6f6794cdb851138c445c0d7d97e7e7e0/webex_sched_meeting.png)

#### 4. Press start and you should be all set. 

#### 5. Once you send out the invitation email from outlook, participants will receive the following emails shorly:

- Definitely will receive (Invitation to participate in meeting from WebEx):
![5](uploads/0f8d0646ad82cf6a7d1c51886bf446e9/5.PNG)
![6](uploads/749336eee91bb4fa7b9deca5dddd021c/6.PNG)

- Possibly receive, if your email address isn't registered in our database with an audio profile yet (Audio profile registration invitation):
![3](uploads/1e147d93b152864fd257b007615b39e7/3.PNG)
![4](uploads/3db51d7c479e071994f602299919d6db/4.PNG)

## II. Registering your Unique Audio Profile.

### 1. After receiving an audio registration invitation email, 
you can click the link to navigate to the following page. You will find your email address is already filled in the registration form for you:
![4](uploads/3db51d7c479e071994f602299919d6db/4.PNG)
![1](uploads/5712c2ed1a493c63ea2b4b2fdd62cf4a/1.PNG)

### 2. Click on **Record** button and start reading the text in the text box above the “Record” button. 
This is to make sure that DiScribe has enough voice data to accurately assign your audio profile, **we need 1 minute of recording to help the voice recognition accuracy**. you will also see a countdown to tell you how long you still need to read:
![2](uploads/316776f11f6c192144e5b11da318e958/2.PNG)

### 3. Once you are finished reading, click on the **Stop** button, and you will see an audio box gradually loading. **Wait until it is fully loaded with audio duration length value>0** (it can take some of time). This is where the wav file is converted into a byte array before being retrieved.

#### a. Before the audio file is fully loaded:
![before_getting_numbers](uploads/91a66fdce7deb37200fe86c88419dddc/before_getting_numbers.PNG)

#### b. After the audio file is fully loaded:
![after_getting_numbers](uploads/85a62e838fe76feeaab9585bf3a971e3/after_getting_numbers.PNG)

After the voice file has fully loaded, you can play back your voice, you can also click on the three dots in vertical on the right of the audio player.
 
### 4. Click on the **Register Audio Profile** button to register your audio profile into the DiScribe database:
![3](uploads/8f2dead7835f3ce7639a17a16e18d16e/3.PNG)


Once you send out the invitation email from outlook, participants will receive the following emails shorly:

- Definitely will receive (Invitation to participate in meeting from WebEx):
![5](uploads/0f8d0646ad82cf6a7d1c51886bf446e9/5.PNG)
![6](uploads/749336eee91bb4fa7b9deca5dddd021c/6.PNG)

- Possibly receive, if your email address isn't registered in our database with an audio profile yet (Audio profile registration invitation):
![3](uploads/1e147d93b152864fd257b007615b39e7/3.PNG)
![4](uploads/3db51d7c479e071994f602299919d6db/4.PNG)


## II. Start and join your meeting.

**When meeting is about to start, depends on how you scheduled the meeting originally, you can stat the meeting differently."
PLEASE MAKE SURE TO CALL IN SLIGHTLY **BEFORE** THE SCHEDULED MEETING TIME**

### 1) If you schedule through our Discribe website:

You would have received a start link email mentioned above, click on the link and follow the steps, the meeting is started:
![1](uploads/0bc732f7271f94c46c0923d197c52f46/1.PNG)
![2](uploads/3d473c9994efdc76e65b75113f6be6d4/2.PNG)

### 1) If you schedule through outlook or WebEx website, 
you will need to login into WebEx using our test account mentioned above, to start a meeting first:

Open and start your WebEx meeting before the scheduled meeting time. The DiScribe Bot will join punctually right at the start of the scheduled meeting, so if the meeting has not been started by the scheduled time, it will miss its window to join.

![webex_start_meeting](uploads/177a118839f4ff84522626187708513e/webex_start_meeting.png)

The DiScribe Bot will continue to listen in and record the meeting until the  meeting has ended, or until the meeting moderator has expelled it from the meeting. (Please remember to expel the bot when testing, so the Workplace Futurists Team does not incur extra Twilio storage costs for the meeting recording length)

![webex_expel_bot](uploads/651cfeb923c92da4f97e63511f2e5900/webex_expel_bot.PNG)![webex_end_meeting](uploads/c659526e08b4f0df29c63265807928a3/webex_end_meeting.PNG)

### 4) End your Meeting and receive your Meeting Minutes.

After ending the meeting, a copy of the meeting recording will be sent to the DiScribe for Voice Identification and Transcription. Post-transcription, the meeting minutes will be emailed to all the participants.

##### Happy Testing!