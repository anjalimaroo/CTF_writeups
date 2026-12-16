This blog is a writeup on how to solve HackTheBox challenge SpookyPass

## Step 1
Download the given file using the command : 
       ``` wget -O SpookyPass.zip ‘https://labs.hackthebox.com/api/v4/challenge/download/806?auth_user_id=4345261&expires=1797361073&signature=88d018525934f3c243f2bba39cae62e0aa9ed9b3437e89bb798040096e158c8d’ ```

<br>
        
![wget](https://github.com/anjalimaroo/CTF_writeups/blob/main/Challenges/imgs/0_HnKdtUnuo-heLAhH.webp?raw=true)

## Step 2
Unzip the file using the command
  ```unzip SpookyPass.zip```.
You will get a prompt to enter password enter the password.

<br>

![unzip](https://github.com/anjalimaroo/CTF_writeups/blob/main/Challenges/imgs/0_DUKLbOvJGeHaMG43.webp)

## Step 3
lets see what we have in the folder via commands to change the directory and list the contents

```cd rev_spookypass && ls```

<br>

![](https://github.com/anjalimaroo/CTF_writeups/blob/main/Challenges/imgs/0_aiyRZwEPimRhVWfk.webp)

## Step 4
Let’s see what pass is via command

```file pass```

<br>

![](https://github.com/anjalimaroo/CTF_writeups/blob/main/Challenges/imgs/0_Miifdo-M5AVQW9aE.webp)

It is executable so lets convert .exe to string format via command

```strings pass```

<br>

![](https://github.com/anjalimaroo/CTF_writeups/blob/main/Challenges/imgs/0_hKqlK66ZUSDEfXn7.webp)

On analyzing the result we now have password.

## Step 5
Executing the program pass via command

```./pass```

Enter the above retrieved password and the flag

<br>

![](https://github.com/anjalimaroo/CTF_writeups/blob/main/Challenges/imgs/0_RM4TmINUzQBPc3Tp.webp)

---

### ***And with that I have successfully completed my first HackTheBox challenge SpookyPass***

