# Instructions

## I. Firstly, below is an outline of configuration parameters used by DiScribe:

- The DiScribe Website url: https://discribe-cs319.azurewebsites.net/

    - For Registering User Audio Profiles
    - Scheduling Meetings
    - Look up filter search past Meeting Minutes

- DiScribe Bot Email address: `levana@workplacefupurists.onmicrosoft.com`

## II. Please click on one of the 2 links below to see how to 1) Install the Discribe solution 2) Use the Discribe solution.

### [Installation and Deployment Guide](./instructions/installation-guide)

### [User Manual](./instructions/User Manual)

## III. Rules to Keep in Mind

- **Background**: We use a shared account under the hood to do all the scheduling and dialing in: kengqiangmk@gmail.com. So for each meeting there will be a delegate host, who initialize the schedule of meeting, but the meeting is not setup under his/her account. In face she/he may not even have a WebEx account. 

- **Time zone**: Since we use a delegated host, our solution converts outlook timezone to the delegate host time zone, which is configurable through appsettings.xml, then converts to the server timezone where the Main.exe runs on, to ensure the discribe bot calls in in the correct time. 

- **Timeing**: Delegate host must start the meeting beforethe bot can call in the meeting to record.
If the bot calls in and the meeting not started yet, bot will leave the meeting. 

- **Spam check**: For emails sent from Discribe bot, please check your spam inbox as well, and set these emails as "not spam". 
It would help if you add our bot's email address: discribe_sender@outlook.com in your email provider white list. 

- **Using URL**: We used to send out emails with clickable urls, 
But now to prevent email from getting blacklisted, we changed the urls to plain text, so user will need to copy and paste the url to browser address bar. 

- **Use Chrome**: Whenever a browser is needed, we recommend using Chrome. 
You can potentially use other browsers too, but Chrome is the one we have thoroughly tested with. 