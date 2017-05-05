Jenkins Mac OSX package can be downloaded from https://jenkins.io/. Once the installation is complete the browser opens http://localhost:8080, home of Jenkins.

One of the key steps to follow after Jenkins is successfully installed is to set up Jenkins User and promote it to admin and also adding it to developer group. Follow the following steps: 

### To add Jenkins user to admin:  
    sudo dseditgroup -o edit -a jenkins -t user admin
### To add Jenkins user to developer group:  
    sudo dscl . append /Groups/_developer GroupMembership jenkins
### To make Jenkins user login automatically when computer restarts:
On _**System Preferences -> User & Groups **_ click on the lock sign found on the bottom left of the page. Enter your credentials for the current user account that is being used.

<img src="https://github.com/TheSoftwareFactory/Setting-Up-The-Factory/blob/master/Images/Jenkins-iOS/setupjenkinsOSX_1.png" align="centre" height="300"   >

