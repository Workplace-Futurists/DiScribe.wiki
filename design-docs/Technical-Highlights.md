Here, we discuss technologies or methodologies we used and we consider worth mentioning. 

## Overall Flow
- Handling timezones

Since we use a mechanism where **delegated host** known to user, but **actual host** under-the-hood, ensuring the support of multiple time zones is a matter of converting all end-user time zones to and from the **actual** host time zones. We broadcast the actual host timezone in the appsettings.xml in the Main project. Currently it is using the timezone of the WebEx account kengqiangmk@gmail.com, which is Pacific time. Then the **handler for events scheduled from Outlook** will convert the timezone of the user who did the scheduling **to** the time based on the actual host timezone(Pacific time right now), and the **Main.exe bot scheduler** will convert **from** the actual host timezone(Pacific time right now), to the time zone of the computer where Main.exe is running on. 

**Note** right now to schedule from our discribewebMVC website cannot really support different timezones, it will always assume a timezone same as the actual host timezone. 

## Dialer Component

- Ensure the process automated and convenient. 

As we have discovered, among all the possible APIs, to be able to automatically schedule a WebEx meeting, get the meeting code, participant, and to start a meeting, we need host user name and password. There is no way to get host information from another account. 

To get around this, we use a delegate mechanism. Basically hide all the account details from end user. Under the hood, all scheduled meetings will share the same host account(which is reasonable as we have seen companies share one or a few host accounts among the staff). On the surface, we do identify a host, by either in DiscribeWeb, indicate who is the "host", or in the outlook, the one schedule the event is considered default "host". And these hosts will receive a start meeting url, so that when they click on the url, they will be able to start a meeting without needing to know the under-the-hood actually host user name or password. 

- Ensure the scheduling sustainable. 

Our process need to keep on checking an inbox for newly scheduled WebEx meeting, and call in the meetings when meeting starts. In order for this process to be able to run continuously and indefinitely, while not blocking other system processes, we run a main skeleton process that track the email, while spin out new task that use thread resources asynchronously whenever the main skeleton sees a meeting is scheduled from WebEx, so this task will call in when the meeting starts. 

## Transcription and Voice Recognition Component
- Ensure performance processing large size audio profiles

We convert the audio blobs into binary arrays and streams so as to process the data in an asynchronous manner. 

- Determine switch of users

To determine when the user switches when doing speaker identification, we make use of the nature text segmentation made by "Azure speech to Text SDK", and get the time offset from the begin and end of the segmentation, so the stream can be divided up by the start and end offsets, and each data piece between start and end offset is considered from the same person. 

- Robust to different audio formats

We used NAudio .Net library to standardize any audio of other formats to what the transcriber requires: mono, 16KHz, etc. 

## Website Component
- passing audio recording from client to server

The audio recording in JavaScript is a data blob, we read the blob asynchronously into a byte array. But depends on the website technology, how the byte array is sent to server is different. For our case, because we are using Microsoft ASP.net technology, it requires byte array to be base-64 encoded when transferred. So we did base-64 encode before sending to server, and base-64 decode on the server after receiving the data. 

