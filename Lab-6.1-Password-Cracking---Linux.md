Using sudo cat /etc/shadow as a command, you can view the password hashes once you have root privilege. Once you can view the contents of /etc/shadow, it is very important to understand what is happening in the code. The specific $1$ represents different algorithmic hashes, where $1$ is MD5, $2a and $2y$ are blowfish, $5$ is SHA-265, $6$ is SHA-512, $y$ is yescrypt. After the second dollar sign, the password salt is found. After that salt and another $, the hashed salt and password are found. Finally, after the colon is some miscellaneous information, such as the days since the last password and the number of days that password has been used, as well as the number of days the password is valid for.   

When using John the Ripper, make sure to unshadow, as this makes is much easier for the password cracking application to use... unshadow passwdcopy.txt shadowcopy.txt > unshadowed.txt.

The specific code used when running hashcat is as follows: hashcat -m 1800 -a 0 -o cracked.txt 3usershadow.txt /usr/share/wordlists/rockyou.txt

Link to hashcat extensive man page... https://hashcat.net/wiki/doku.php?id=hashcat
