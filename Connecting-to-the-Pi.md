Connecting to the Raspberry Pi is a relatively simple process. Regardless of operating system, you should connect the Raspberry Pi with an Ethernet cable to the computer you are using. From there, the process is slightly different by operating system. Once connected, you can SSH into the Raspberry Pi with the address `pi@robotics-pi.local`. 

## Windows
Windows does not come with the SSH command line tool, so you will need to download [PuTTY](http://www.putty.org/). SSH will allow you to access the Raspberry Pi command line.

For file transfer, it is easiest to download [WinSCP](https://winscp.net/eng/download.php). After you have it downloaded, select `New Site`. The settings should be as follows:
- File protocol: `SFTP`
- Host name: `robotics-pi.local`
- Port number: `22`
- User name: `pi`
- Password: `robotics`

Once connected, you can drag between one directory into another using the WinSCP GUI.

## Mac
TODO: Write Mac instructions...