## Cylab Security Academy PW Crack 5 CTF Writeup
Crack the password to get the flag.

**Category:** Password Cracking, Hashing, Python.

**CTF Year:** 2022.

<img src="https://github.com/Daneyal-Bajwa/Writeups/blob/main/ctf/pw%20crack%205/images/brief.png" alt="Assignment description provided by the challenge" width="600" align="center">

###### Figure 1 – Assignment description provided by the challenge

## TL;DR

We _brute-force_ a password checker by iterating through all possible combinations, using **python** programming skills and understanding _hashing_.
## Overview:
We are provided a password checker and must crack it to acquire the password. This is Part 5 and the finale of a series of challenges. **Our objective is to inspect and modify the password checker to decrypt the encrypted flag.**

In Part 1 & 2 we are introduced to inspecting files and decrypting the flag upon providing the correct password. Part 3 introduced hashing to verify the key, Part 4 required python skills to iterate through a list of possible 100 passwords provided in the program. Part 5 is the culmination of these skills and provided the possible passwords in a separate txt file, and so we need to follow a similar format of problem solving.  

<img src="https://github.com/Daneyal-Bajwa/Writeups/blob/main/ctf/pw%20crack%205/images/terminal.png" alt="Online terminal provided for challenges" width="800" align="center">

###### Figure 2 – Online terminal provided by Cylab Security Academy for challenge solving purposes
We begin by downloading all the files via **wget** in the online terminal provided by Cylab. The files include the follwing: 

* Password checker written in python

* Encrypted _flag_

* **Hash** of the correct password

* Dictionary with all the possible passwords

Inspecting the password checker using **vim**, we can see its basic structure.

<img src="https://github.com/Daneyal-Bajwa/Writeups/blob/main/ctf/pw%20crack%205/images/program.png" alt="The password checking python script" width="600" align="center">

###### Figure 3 – Password checker written in python
 
The first function is an XOR one, applying the operation to the encrypted flag with the correct password to generate he decrypted flag.

The program also loads the encrypted flag and the hash from the current directory.

The hashing function uses **MD5** (Message-Digest Algorithm 5).

The final function verifies the password, by comparing inputted password's hash to the one in the directory. If the hashes match, the inputted password is the key used to decrypt the flag.

<img src="https://github.com/Daneyal-Bajwa/Writeups/blob/main/ctf/password%20crack%205/images/open_file.png" alt="Loading dictionary.txt in the program" width="400" align="center">

###### Figure 4 - Loading dictionary.txt in the program
 
We begin by opening 'dictionary.txt' in the program and converting its contents into a list.

<img src="https://github.com/Daneyal-Bajwa/Writeups/blob/main/ctf/pw%20crack%205/images/pwd_list.png" alt="Function iterating through the passwords" width="600" align="center">

###### Figure 5 - Function iterating through the passwords

We iterate through the passwords and hash each one, then compare the hash to the one provided by the challenge until they match. Upon matching, we output the password onto the console for the user to type in when prompted.

<img src="https://github.com/Daneyal-Bajwa/Writeups/blob/main/ctf/pw%20crack%205/images/flag.png" alt="Function iterating through the passwords" width="600" align="center">

###### Figure 6 - Acquiring the flag



