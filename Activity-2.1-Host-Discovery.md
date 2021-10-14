This lab was rather simple as most commands were simple ones that we have already used before, the only difficulty came when I had to create my own basj scripts for 3 of the deliverable, which took a little bit of time to create all of them. Once they were created without any error messages I was able to finish rather quickly. 

The following is a 1 line bash code to print the results from the deliverable.
'''bash
for ip in $(seq 2 50); e < sweep.txt'''

Sudo nmap -sn 10.0.5.2 10.0.5.50 -a -g > sweep.txt

