Setting up an automatic build in Jenkins for an Android project is quite straightforward. Before starting, make sure that you have properly installed Jenkins and Docker. And it is advisable that you open [this](https://github.com/semihiseri/cautious-happiness) and [this](https://github.com/El-khamis/ButtonGame) repositories in a separate tab as example cases.

## Extra files
To simplify the Jenkins configuration process and make this configuration editable without having to use Jenkins interface, two shell script files are introduced. These are `kedi.sh` and `build.sh`. The idea is that, Jenkins calls `kedi.sh` to start Docker to run `build.sh`. 

_...to be continued_