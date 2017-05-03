# New iOS project with Jenkins

## Prerequisites
Install [Xcode Plugin](https://wiki.jenkins-ci.org/display/JENKINS/Xcode+Plugin) for Jenkins in _Manage Settings_ → _Manage Plugins_. 
Make sure that [Git](https://wiki.jenkins-ci.org/display/JENKINS/Git+Plugin) and [Github](https://wiki.jenkins-ci.org/display/JENKINS/Github+Plugin) plugins and their depedencies are installed and configured.

If `xcodebuild`, `agvtool` or `xrun` are not installed in the default location, their paths need to be configured in _Configure System_ → _Xcode builder_.

[[https://github.com/TheSoftwareFactory/Setting-Up-The-Factory/blob/master/Images/Jenkins-iOS/Xcodesetup1.png]]

## Configuring the job
1. Create a new Freestyle job (_New Item_ → _Freestyle Project_)

2. Add a git repository for the job in _Source Code Management_

[[https://github.com/TheSoftwareFactory/Setting-Up-The-Factory/blob/master/Images/Jenkins-iOS/Buildsettings1.png]]

3. Configure a build trigger

The project can be built either by setting up a build trigger or clicking the Build Now-button in the job page. It's possible to set up builds with a Github hook (for exaple on push or pull request) or by configuring _Poll SCM_. For example, the repository can be checked every five minutes with: `H/5 * * * *`).

4. Add Xcode as a build step

In _General build settings_, set the target to build if needed. Set the configuration to Debug or release depending on the project.

[[https://github.com/TheSoftwareFactory/Setting-Up-The-Factory/blob/master/Images/Jenkins-iOS/Buildsettings2.png]]

In _Advanced Xcode build options_, a Schema File can be specified. In _Custom xcodebuild arguments_ it's possible to specify extra parameters. For example to test the app following parameters can be added:
`”test -destination "platform=iOS Simulator,name=iPhone 6,OS=10.2”`

[[https://github.com/TheSoftwareFactory/Setting-Up-The-Factory/blob/master/Images/Jenkins-iOS/Buildsettings3.png]]

5. Add creation of JUnit test reports as an task after the build if wanted.

Notice:
When building using scheme, make sure that the scheme is shared (_Product_ → _Scheme_ → _Manage schemes_), otherwise it will not be added to repository and be visible for Jenkins. 

[[https://github.com/TheSoftwareFactory/Setting-Up-The-Factory/blob/master/Images/Jenkins-iOS/Schemes.png]]

When running tests, in OSX Jenkins needs to be running as its own user or the simulator cannot be started. 

## Creating .ipa
1. In Xcode build configuration, in General build settings click advanced and click on the checkbox that says ”_Pack application and build .ipa?_” and fill the form.

[[https://github.com/TheSoftwareFactory/Setting-Up-The-Factory/blob/master/Images/Jenkins-iOS/Jenkins1.png]]
 
2. Add archiving of the artifacts into Post-build Actions

[[https://github.com/TheSoftwareFactory/Setting-Up-The-Factory/blob/master/Images/Jenkins-iOS/Jenkins2.png]]

3. The artifacts can be seen on the main page after successful build.

[[https://github.com/TheSoftwareFactory/Setting-Up-The-Factory/blob/master/Images/Jenkins-iOS/Jenkins3.png]]

4. It’s possible to automatically update version number in the _Versioning_-tab at _Xcode build settings_.

## Signing
With the xcode and [credentials plugin](https://wiki.jenkins-ci.org/display/JENKINS/Credentials+Plugin) the developer profile can be stored in Jenkins. To add the profile to Jenkins go to _Configure credentials_ → _Apple developer profile_ → _Add_.

To use the profile with signing, _Import developer profile_ must be added as a build step before executing xcode build so that the developer profile is installed to the slave machine before.

If the signing is done using certificates, identities and provisions, they must be installed on the build machine separately to be able to sign the ipa file.

Make sure that the project includes screenshots, app icon and other necessities before uploading to the App Store.