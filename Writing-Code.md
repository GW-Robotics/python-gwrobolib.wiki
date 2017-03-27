There are two ways to edit the code for the Raspberry Pis used with GW Robotics:
1. Write the code directly on the Raspberry Pi
2. Write the code elsewhere, then upload it to the Pi

Regardless of which method is chosen, you must first [connect to the Raspberry Pi](https://github.com/GW-Robotics/gwrobolib/wiki/Connecting-to-the-Pi) via an Ethernet cable. This page also has details on file transfer and internet connectivity.
## Writing Code on the Pi
This is the simplest process as it does not require file transfer. The Raspberry Pi for GW Robotics has Vi, Emacs, and Nano (and Ed if you really want to use that...) preinstalled. You can edit the code with whichever text editor you are familiar with.
## Writing the Code Elsewhere and Uploading
There are two ways to do this, one for offline use and one for online use.
### Offline
Connect to the Raspberry Pi using WinSCP (for Windows users), then drag and drop the entire project directory onto the Raspberry Pi. Select `Yes to All` when prompted to replace all same named files.
### Online
Connect to the Raspberry Pi to Internet using the steps linked above. On the computer the code was changed on, `git commit` and `git push` the changes to GitHub. On the Raspberry Pi, use `git pull` to update the project files.