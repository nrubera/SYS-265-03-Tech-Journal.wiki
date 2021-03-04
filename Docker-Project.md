**For this project I chose to create my own botnet using a pre-established git repository of it and utilizing docker to host a web-gui of it.**

## Installation Process 

1. You must first install docker on to the system you want to use. For this, use _`sudo apt-get install docker.io -y`_ this will add docker to the system.

2. Clone the git repository to get all of the required files for the botnet. For this, use _`git clone https://github.com/malwaredllc/byob.git`_

3. Navigate to the directory you cloned the git to and go into the web-gui directory. From there run  startup script with _`./startup.sh`_

Note: This script will take a long time to run the first time through

4. Once the script runs a reboot will be required for the first time you run the script.

5. Once booted back up, run the script again, this will only take a few seconds

6. Connect to the ip shown in the script and configure your botnet!

![image](https://user-images.githubusercontent.com/70775749/110014244-904ea300-7cf0-11eb-8294-b367b047e902.png)
