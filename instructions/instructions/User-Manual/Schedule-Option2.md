# Schedule meeting from Outlook

## Step1. In outlook, create an event, make sure to invite the bot: 
levana@workplacefupurists.onmicrosoft.com, and click on "Send"

![image](uploads/d3368969f0d344990c33a75a4dea8744/image.png)

## Step2. Check your inbox

After the event is sent out, shortly, all meeting participants will receive an email from WebEX to join the meeting:
![image](uploads/5843cf3cadae8d91bf16fba3b43d88d9/image.png)

The delegated "host", which is the person who initially created the event in the outlook, will also receive a start url email. When it is time to start the meeting, this delegated "host" can copy the url and paste in Chrome browser to start meeting (without needing to enter user name or password). (we used to implement the email so that user can click on the start url to load the meeting, but we removed the clicking feature to prevent the email from being treated as spam/or blacklisted. So users now need to copy and past the url).

![image](uploads/f6b172d742567d49da58f36c64949706/image.png) 

And if the participant or delegate host does not yet have an audio profile in our database, they will receive an email with the link for them to register their audio profile. Again, this email hyper link requires copy and paste into Chrome, cannot directly click, to prevent being blocked/blacklisted by servers.

![image](uploads/14643bf387a3312f2b777cb2120ec7bd/image.png)


This completes the scheduling from Outlook step, and we can proceed to the next step. 