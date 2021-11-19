Make sure to create a new directory for this and every other lab, to easily access the different files and keep them seperate.
The command to change user permissions: sudo chwon root:root effective_user. 

This file changes to root: sudo chown root FILENAME. 

This command changes group ownership of a file to root:sudo chgrp root FILENAME. 

Use this command to find any SUID programs and files: find / -perm -u=s -type f 2>/dev/null.

This command allows you to find the specific  writable file: find /etc -writable -type f 2>/dev/null | grep -v "/proc/".


