Jenkins Mac OSX package can be downloaded from https://jenkins.io/. Once the installation is complete the browser opens http://localhost:8080, home of Jenkins.

One of the key steps to follow after Jenkins is successfully installed is to set up Jenkins User and promote it to admin and also adding it to developer group. 

### To add Jenkins user to admin:  
    sudo dseditgroup -o edit -a jenkins -t user admin
### To add Jenkins user to developer group:  
    sudo dscl . append /Groups/_developer GroupMembership jenkins