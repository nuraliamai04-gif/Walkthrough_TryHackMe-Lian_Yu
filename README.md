# Walkthrough_TryHackMe-Lian_Yu

Link : https://tryhackme.com/room/lianyu


# 1. Scanning the IP
  
  ```bash
  nmap -sC -sV 10.10.228.22 
```
  
  ![1]()

```bash
Ports found ---
port 21/tcp - FTP - (vsftpd 3.0.2)
port 22/tcp - SSH - (OpenSSH 6.7p1)
port 80/tcp - HTTP - (Apache httpd)
port 111/tcp - RPC - (rpcbind) 
```

# 2. Enumeration

```bash
Visit the IP 
```
![ipvisit]()
  ```bash
Now run gobuster for hidden Directories.
```
```bash
gobuster dir -u http://10.10.228.22/ -w/usr/share/wordlists/dirbuster/directory-list-lowercase-2.3-medium.txt
```
![hidden dr]()
```bash
Found a directory : /island
```
```bash
Now go to the browser and serarch http://10.10.228.22/island
```

![highligj]()

![gottheword]()

```bash
Found out the Code Word by highlighting the page text or viewing the page source.
Code Word -  'vigilante' - (this is our FTP username)
```

```bash
Again run gobuster on /island directory to discover a different directory.
```
```bash
gobuster dir -u http://10.10.228.22/island -w/usr/share/wordlists/dirbuster/directory-list-lowercase-2.3-medium.txt
```
![2100]()

```bash
Here we found another directory : /2100 -- (What is the Web Directory you found?)
```

```bash
Now doing the same again go to the browser and serarch http://10.10.228.22/island/2100
```
![pgsource]()

```bash
View the page source -- 
```
![ticket]()

```bash
Here it says there is a file with a '.ticket' extension.
```
```bash
Now again run gobuster to look for files with a '.ticket' extension.
```
```bash
gobuster dir --url 10.10.228.22/island/2100 --wordlist /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -x .ticket 
```
![green ticket]()

```bash
Found another director : /green_arrow.ticket -- (what is the file name you found?)
```
```bash 
Again going to the browser search http://10.10.228.22/island/2100/green_arrow.ticket.
```
![rty]()

```bash
Seems we found an encryption : 'RTy8yhBQdscX' .  So now lets try to decode it ---

Go to https://gchq.github.io/CyberChef/

Use 'FromBase58' to decode it.
```
![hash]()

```bash
Seems like we have cracked it : '!#th3h00d' - This is the FTP Password. -- (what is the FTP Password?)
```

# 3. Now the FTP Login

```bash
Now as we have the username and passowrd ---
Username - vigilante
password - !#th3h00d

We can log in to the FTP service - 
```
![img files]()

```bash
We got two users: 'vigilante' and 'slade' .
Also found 3 image files in the server. Download them in you system --- Follow the down commands to download the files -- 
```
![download]()

```bash
Now view the image files and we see that 'Leave.me.alone.png' is not opening.
Also the exiftool shows 'File Format error'
```
![pics]()
![exiftool]()

```bash
Checking the header file of the image we found that it is actually wrong there.
```
![change]()

```bash
The correct header -- https://en.wikipedia.org/wiki/Portable_Network_Graphics
```
![correct](g)

```bash
Now lets change it -- 
```
![nowcorrect]()

```bash
Now you can open the image file Here you got a password : 'password' 
```
![leaveme]()

```bash
Now lets use steghide to extract any hidden files within the other image files.
```
```bash
steghide extract -sf aa.jpg
```
![extr]()

```bash
Now using the password 'password' we got earlier successfully extracted the .jpg file to a ss.zip file. 
We found a  a 'passwd.txt' and a 'shado file' unzipping the ss.zip file. 
```
![m3ta]()

```bash
Now cat 'shado' file and you get a password : 'M3tahuman' -- (ssh password) --- (what is the file name with SSH password?)
```
![mt]()

# 4. SSH Login

```bash
Now as we have got the ssh password we can now login -- 
User - slade 
password - M3tahuman
```
```bash
ssh slade@10.10.228.22   
```
![slade]()

```bash
Now that you're logged in search the user.txt flag --
```
```bash
command ls
user.txt
```
![user]()

```bash
user.txt - 'THM{P30P7E_K33P_53CRET5__C0MPUT3R5_D0N'T}'
```

# 5. Root Privilege Escalation

```bash
To find which commands we can run with root privileges we can run: ---
```
```bash
sudo -l
```
![slade2]()

```bash
After running sudo -l , it will again ask for slade password -- use the same password - 'M3tahuman'.


Now we can ou see it says we can run the 'pkexec' with root privileges ---- So now we can run run '/bin/sh' program as root & get the root access.
```
```bash
sudo pkexec /bin/sh
```
![root]()

```bash
root.txt - 'THM{MY_W0RD_I5_MY_B0ND_IF_I_ACC3PT_YOUR_CONTRACT_THEN_IT_WILL_BE_COMPL3TED_OR_I'LL_BE_D34D}'
```

```bash
Submit the flags
```


```bash
Answers:
Deploy the VM and Start the Enumeration.
:No answer needed

What is the Web Directory you found?
: 2100

what is the file name you found?
: green_arrow.ticket

what is the FTP Password?
:!#th3h00d

what is the file name with SSH password?
: shado

user.txt
: THM{P30P7E_K33P_53CRET5__C0MPUT3R5_D0N'T}

root.txt
:THM{MY_W0RD_I5_MY_B0ND_IF_I_ACC3PT_YOUR_CONTRACT_THEN_IT_WILL_BE_COMPL3TED_OR_I'LL_BE_D34D}
```
