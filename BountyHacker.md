This story contains the steps I followed to solve Bounty Hacker room of TryHackMe.

![BH1](https://github.com/anjalimaroo/CTF_writeups/blob/main/Challenges/imgs/BountyHacker_1.webp)

- Category: Linux
- Difficulty: Easy
- Description: You were boasting on and on about your elite hacker skills in the bar and a few Bounty Hunters decided to take you up on your claim. Prove your skills and capture the flags.
- Solved on **Mar 21, 2026** <br><br>
# Step 1: Scanning and Enumeration
- To identify open ports, running services, and their version, I performed a scanning and enumeration phase using Nmap with service version detection.<br>

`nmap -sV -Pn  <ip_address>`<br>

![BH1](https://github.com/anjalimaroo/CTF_writeups/blob/main/Challenges/imgs/BountyHacker_2.webp)<br>
- It showed me that I can do Anonymous login on the FTP services

# Step 2: Access the FTP
- On access the FTP, I was prompted to give name which was Anonymous as per nmap port scan.
- On giving ls command, it showed me two .txt files locks and tasks.<br><br>
![BH1](https://github.com/anjalimaroo/CTF_writeups/blob/main/Challenges/imgs/BountyHacker_3.webp)<br>
- Tasks file contained the name of person writing tasks file which is the answer of question third.
- Locks file contained a list which seemed to be passwords of something.<br><br>
  ![BH1](https://github.com/anjalimaroo/CTF_writeups/blob/main/Challenges/imgs/BountyHacker_4.webp)<br>
- When I questioned “of which service”, first name was of ssh which brings us answer to the fourth question.


# Step 3 : Initial Access
- To gain initial access, I used SSH as per suggested by the this room. 
- To do so, I was required to get the password of ssh with username “lin”.
- To know the password, I performed brute force with password list found in last step.<br><br>

  ![BH1](https://github.com/anjalimaroo/CTF_writeups/blob/main/Challenges/imgs/BountyHacker_5.webp)<br>

- And, we found the password and answer to the fifth question, that is, **RedDr4gonSynd1cat3**.
- With above password, I was able to get inside SSH with username : *lin* and password : _RedDr4gonSynd1cat3_.<br><br>

# Step 4 : Post-Exploitation
- On giving ls command, it showed me user.txt file which contained our first flag and answer to sixth question THM{CR1M3_SyNd1C4T3}. <br><br>
  ![BH1](https://github.com/anjalimaroo/CTF_writeups/blob/main/Challenges/imgs/BountyHacker_6.webp)<br>
- Next, I attempted privilege escalation by checking which privileges _Lin_ have by command sudo -l.<br>

  ![BH1](https://github.com/anjalimaroo/CTF_writeups/blob/main/Challenges/imgs/BountyHacker_7.webp)<br>

- The output showed us that user _Lin_ can run /bin/tar with root privileges using sudo .
- Now, I used this **sudo misconfiguration** in **GNU Tar** to escalate privileges from _Lin_ user to root-level access using the checkpoint mechanism.

    `sudo tar -cf /dev/null /dev/null — checkpoint=1 — checkpoint-action=exec=/bin/bash`

- This command runs `tar` as root and creates an archive of nothing (`/dev/null`) and discards it. The ` — checkpoint-action` tells tar to execute `/bin/bash` when it hits a checkpoint. Since tar runs with root privileges, this spawns a root shell, giving us the full system control.
- And, we got the access.
- To verify successful privilege escalation, I executed the whoami command, which returned root, confirming that I had successfully obtained root-level privileges.
- I then navigated to the root directory and used the cat command to read the contents of root.txt, and successfully retrieved my second flag and the answer to Question 7.

  ![BH1](https://github.com/anjalimaroo/CTF_writeups/blob/main/Challenges/imgs/BountyHacker_8.webp)<br>

### ***And with this I successfully solved the Bounty Hacker room.***
