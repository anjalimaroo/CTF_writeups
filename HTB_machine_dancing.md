This HackTheBox machine teaches us basics of SMB. <br>
## Introduction
<img src="https://github.com/anjalimaroo/CTF_writeups/blob/main/imgs/SMB_intro.png" width="600" height="600"><br>
- SMB stands for **Server Message Block**. It is a protocol that lets devices on the same network(on same LAN) share files, folders, and printers. It lives on the application layer of OSI model and focuses on user actions like opening, saving, and printing.
- SMB rums on two ports 445 and 139:
  - **port 445** which runs direct SMB over TCP and is the modern standard across Windows, Mac, Linux, and NAS devices, and
  - **Port 139** carries NetBIOS over TCP for legacy compatibility and is usually avoided today unless needed.
- SMB is built for trusted local networks like home Wi-Fi or internal office LANs. and exposing its ports directly to the public internet is a major security risk.
- To reach SMB in kali linux, we use smbclient and if it was not installed in advance (like in my virtual machine), use command `sudo apt install smbclient` to download it.
<img src="https://github.com/anjalimaroo/CTF_writeups/blob/main/imgs/HTB_machine_dancing_2.png" width="600" height="600">


# Tasks
Now lets solve the Dancing machine by solving the given tasks
### Task 1: What does the 3-letter acronym SMB stand for?
SMB stands for **Server Message Block** as mentioned above.
### Task 2: What port does SMB use to operate at?
SMB operates on **port 445** as mentioned above.
### Task 3: What is the service name for port 445 that came up in our Nmap scan?
- To complete this task, we need to first run Nmap. I will use command `nmap  -Pn 10.129.205.227` since we only want the service name running on port 445. <br><br>
<img src="https://github.com/anjalimaroo/CTF_writeups/blob/main/imgs/HTB_machine_dancing_1.png" width="600" height="600"><br><br>
- After executing the command, I obtained **microsoft-ds** as the result, as shown in the image above.
### Task 4: What is the 'flag' or 'switch' that we can use with the smbclient utility to 'list' the available SMB shares on Dancing?
- **-L** switch is used with smbclient to list the available SMB shares on Dancing and the commmand is `smbclient -L <target-ip>`
### Task 5: How many shares are there on Dancing?
- To identify the available SMB shares, smbclient command `smbclient -L <target-ip>` is used.<br><br>
<img src="https://github.com/anjalimaroo/CTF_writeups/blob/main/imgs/HTB_machine_dancing_3.png" width="600" height="600"><br><br>
- After executing the command, we can see that the dancing has four SMB shares: ADMIN$, C$, IPC$, and WorkShares, as shown in the screenshot above.
### Task 6: What is the name of the share we are able to access in the end with a blank password?
- Among the four shares displayed, WorkShares is a disk share and can be investigated further.<br>
<img src="https://github.com/anjalimaroo/CTF_writeups/blob/main/imgs/HTB_machine_dancing_4.png" width="600" height="600"><br>
- By executing `smbclient //<ip_addr>/WorkShares` and pressing Enter when prompted for a password, we successfully gain access to the share using a blank password as shown above.<br>
### Task 7: What is the command we can use within the SMB shell to download the files we find?
- To download files from the remote SMB share to our local machine, we use the get command followed by the filename (e.g., get flag.txt), as shown in the screenshot above.<br>
<img src="https://github.com/anjalimaroo/CTF_writeups/blob/main/imgs/HTB_machine_dancing_5.png" width="600" height="600"><br>
### Flag Task: Submit the flag located on the SMB share. 
- After downloading the files, we use the `cat` command to view their contents.
<img src="https://github.com/anjalimaroo/CTF_writeups/blob/main/imgs/HTB_machine_dancing_6.png" width="400" height="500"><br>
- The worknotes.txt file reveals some notes about the target machine, while flag.txt contains the flag, as shown in the screenshot above.

---

***With this, we have successfully compromised the Dancing machine and retrieved the flag. This concludes the walkthrough.***
