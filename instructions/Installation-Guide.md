# Install and Deploy DiScribe

**This project is based on Microsoft .Net technologies, we have all our projects in one Visual Studio solution, and all projects ustilizes .NET framework core 3.0**

## Background

Our product consists of two components, the 1) the Main.exe runner 2) the Website. 

- The Main.exe runner is a multi-threading console application that you can run on any Windows 64bit Operating systems of Windows Standard version 10 or later, or Windows Server 2016 or later. Below is a sample output of Main.exe during running time:
[Main_exe_output_sample.txt](uploads/600725d99bdd4a7f9ea6c7aa16c0580c/Main_exe_output_sample.txt)

- The Web component is an ASP.net core based website, that you can publish to any Windows server 2016 or later, or Azure services. If you want to deploy a website yourself, please let us know. Otherwise please make use of our existing website: [https://discribe-cs319.westus.cloudapp.azure.com/](https://discribe-cs319.westus.cloudapp.azure.com/)

## Table of Content

- [Install and Deploy DiScribe](#install-and-deploy-discribe)
      - [What you will need:](#what-you-will-need-)
      - [Steps](#steps)
  * [Scheduler and Main feature Deployment](#scheduler-and-main-feature-deployment)
      - [First time in Visual Studio Community 2019?](#first-time-in-visual-studio-community-2019-)
  * [Website Deployment](#website-deployment)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


#### What you will need:
A bash terminal ex. [Git Bash](https://www.google.com/url?q=https://git-scm.com/downloads&sa=D&source=hangouts&ust=1575318543310000&usg=AFQjCNFhbSULZD7wHOdWmIxkRBApBtG4WA)

And [Visual Studio Community 2019](https://www.google.com/url?q=https://visualstudio.microsoft.com/vs/&sa=D&source=hangouts&ust=1575318563562000&usg=AFQjCNF8fRDQyqaLHoQN6iO-Udy-dF1-Sg) installed on your Windows platform. We went through the installation process with the following settings:

![vs_community_2019_settings](uploads/4e1812899df75853675c0e5318076dd7/vs_community_2019_settings.PNG)

Make sure you have access to our gitlab repository, and have [set up your ssh key](Set up your account SSH key on GitLab) in preparations to clone the repository.

#### Steps
1) Navigate to our main projects page [here](https://gitlab.com/team-workplace-futurists/cs319-2019w1-hsbc), and clone the repository into your folder of choice.

![gitlab_clone](uploads/b59673cf725605bcf42911dc39ffe7ec/gitlab_clone.PNG "Clone button on main gitlab page")

You can clone the repo by navigating to your desired folder in bash, and typing the command `git clone git@gitlab.com:team-workplace-futurists/cs319-2019w1-hsbc.git`

![gitlab_cp_paste_into_bash](uploads/c5af303c98b402665ee7f94a19030cae/gitlab_cp_paste_into_bash.png)

After cloning the repository, you should be able to navigate to the folder you cloned it in

![navigate_folders](uploads/feaf86e5ad0baaa081e057b39487f0cb/navigate_folders.png)

2) Enter the folder to see our full backend directory.

![folder_view](uploads/cad7eed2be7cd632eb80d42f1ff72e08/folder_view.PNG)

3) Double click `DiScribe.sln` to open the project in Visual Studio 2019.


## Scheduler and Main feature Deployment

#### First time in Visual Studio Community 2019?
You might be prompted with this screen if it's your first time using Visual Studio 2019 on your PC. Just click the **Not now, maybe later** button to proceed to the IDE:

![visual_studio_start](uploads/87863a522255d5466ec7a09bd19b727d/visual_studio_start.PNG)

Visual Studio will get things ready for you to view all the DiScribe service code.

![visual_studio_prepare_first_use](uploads/de3c68b5647a8c29358fcc22f460a19c/visual_studio_prepare_first_use.PNG)

After VS 2019 loads, you should see something similar to this interface. Notice the **Solutions Explorer** panel on the right hand side which contains all the classes necessary to deploy the DiScribe backend process which will do the bulk of the work for scheduling, calling in, and transcribing:

![visual_studio_interface](uploads/84b979ce5b13dcab4dc13c8573e07e78/visual_studio_interface.PNG)

Now you need to deploy the project. Besides the website (which is already published), we only need to deploy one project, **Main**, which will incorporate all the features needed for running scheduled inbox checks, calling meetings, recording, transcribing, voice recognition, and sending corresponding emails. 

Here is what to do, right click on the Main project, and select Publish:
![Main](uploads/ac5a27f01ebce08454b527ec85d44013/Main.PNG)
![pubdropdown](uploads/3ea52e57e3e394ea2811c7814f86356d/pubdropdown.png)

Change to "Folder Option" (for now, we plan to make it a WebJob Deployment in the near future), browse to where you would like to create the executable publish folder, and click on "Create Profile":
![Publish_Main_3](uploads/b9fef75228c91f86363e7b0f722853b1/Publish_Main_3.PNG)

A publish profile shows up, click on "Edit":
![Publish_Main_4](uploads/b99c038c3c7dc94bd1338e5bf27c8775/Publish_Main_4.PNG)

Makesure the configuration is exactly the same as the screenshot for the highlighted fields, and click on "Save":
![Publish_Main_5](uploads/c824cb59cce3df61af0ffed725236d5f/Publish_Main_5.PNG)

After profile saved, click on "Publish" so the publish to folder process starts:
![Publish_Main_6](uploads/16c4ffb1dd3cad056904ba173a32eb40/Publish_Main_6.PNG)

After publish completes, go to Windows command line console, "cd" into the directory that was the destination of your publish (keep all files intact in that directory), and run "Main.exe". 
![Publish_Main_7](uploads/a5b6ac7d776c5d01e2c7317d4d86e768/Publish_Main_7.PNG)

Then leave the Main running (Do not close it or turn it off please!). And you can go on with daily meeting scheduling, following the instructions in our user manual. 

## Website Deployment

The current already-deployed website can be found at https://discribe-cs319.azurewebsites.net/

Since we have made our Main.exe schedule project to reference this webiste that we created, mentioned above, we do not see a point for you to test deploy the website, as our website is likely online 24/7, however if you do really hope to try the publish of the webiste, please:
 
- Make sure you have access to a hosting service (we use Azure)
- If you are deploying to Azure service or Azure virtual machine, please make sure you have an Azure account 

- ***Note if you are deploying to your own hosting service, please let us know, we need to change some Main.exe settings for you to point to the right website***. 

- ***Also note, you will need to registered a https certificate to ensure our Audio registration recording to work***

To Deploy to an Azure environment, provided you have all authorizations and authentications ready, please right click the WebMVC project in our solution, and select "publish". 

Publish to an Azure virtual machine or to Azure App Service both work fine. 

And the publish settings should be as follows:

![image](uploads/e2df39b2cbd611f00302fb0c6f858a3e/image.png)

Sample connection configuration interface when deploy to Azure App Service as follows:

![image](uploads/7408847ad7d0d71bb75a580cf994c9ba/image.png)
