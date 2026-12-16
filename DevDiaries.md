This is the solution writeup for Dev Diaries room of TryHackMe.

![DevDiaried1](https://github.com/anjalimaroo/CTF_writeups/blob/main/imgs/0_5GRboXSyXuaI4aJN.webp)
- Category: OSINT
- Difficulty: Easy
- Description: Hunt through online development traces to uncover what was left behind.
- Solved on **Mar 25, 2026**
# Step 1 : Finding subdomain
To find subdomain, here I have used https://pentest-tools.com/information-gathering/find-subdomains-of-domain, you can any other subdomain finder.

I got the following subdomains:

![DevDiaries2](https://github.com/anjalimaroo/CTF_writeups/blob/main/imgs/1_34ZesftLUEdT19lcWTzupg.webp)

The redacted part contains the subdomain where the development version of the website is hosted. Let’s visit it!

# Step 2: Site visitation
After finding the sub- domain of site, visit the subdomain site and find out the GitHub username of the developer in the footer of the site.

![DevDiaried3](https://github.com/anjalimaroo/CTF_writeups/blob/main/imgs/1_9WRG4XqXsviAgbK7Yrd--A.webp)

# Step 3: GitHub repository
After finding the GitHub username, go to the user’s account. Then click on the marvenly_site repository ➡️️️ index.html ➡️click on history icon.

![DevDiaried1](https://github.com/anjalimaroo/CTF_writeups/blob/main/imgs/1_PL3YDcuz4vGADduW0-K7CA.webp)

Upon clicking the history icon, we will see a list of commits made by the developer.

![DevDiaried1](https://github.com/anjalimaroo/CTF_writeups/blob/main/imgs/1_zS8I-0IK7xEs_j-rekclhQ.webp)

One of the commit history statement contains the reason for removing the source code.

# Step 4: Inspection
On careful inspection of the code at each commit, we will find out the hidden flag THM{…}.
# Step 5: Developer’s email address
- Now let’s find out the developer’s email address.
- To do this
  - clone the GitHub repository in your local device
  - change the directory to repository folder
  - Run the git log command in Linux to get the email address
![DevDiaried1](https://github.com/anjalimaroo/CTF_writeups/blob/main/imgs/1_A3dNuR4k1lJegl2hNHGryw.webp)

---

### ***With this we have successfully solved the Dev Diaries room.***

