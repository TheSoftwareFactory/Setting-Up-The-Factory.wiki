Jenkins Mac OSX package can be downloaded from https://jenkins.io/. Once the installation is complete the browser opens http://localhost:8080, home of Jenkins.

One of the key steps to follow after Jenkins is successfully installed is to set up Jenkins User and promote it to admin and also adding it to developer group. Follow the following steps: 

### To add Jenkins user to admin:  
    sudo dseditgroup -o edit -a jenkins -t user admin
### To add Jenkins user to developer group:  
    sudo dscl . append /Groups/_developer GroupMembership jenkins
### To make Jenkins user login automatically when computer restarts:
On _System Preferences -> User & Groups_ , click on the lock sign found on the bottom left of the page. Enter your credentials for the current user account that is being used.

<img src="https://github.com/TheSoftwareFactory/Setting-Up-The-Factory/blob/master/Images/Jenkins-iOS/setupjenkinsOSX_1.png"  height="300" >

Then select the Jenkins user from the list of users on the left side of the page. If you see an empty user, right click it and select **Advanced Options**. You can set **Full Name** of user as **Jenkins**. 

<img src="https://github.com/TheSoftwareFactory/Setting-Up-The-Factory/blob/master/Images/Jenkins-iOS/setupjenkinsOSX_2.png"  height="300" width="600">

Select **Reset Password** to set a password of your preference for Jenkins.

Then click **Login Option** and in **Automatic Login** set **Jenkins** like shown in the picture below. 
<img src="https://github.com/TheSoftwareFactory/Setting-Up-The-Factory/blob/master/Images/Jenkins-iOS/setupjenkinsOSX_3.png"  height="300">




