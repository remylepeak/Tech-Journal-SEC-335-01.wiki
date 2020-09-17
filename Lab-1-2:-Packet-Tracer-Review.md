nmap -sp command tells nmap to not scan the ports, and simply print out all the hosts that respond to the simple scan. It prints both live hosts and hosts that are down. You can scan one IP address, multiple ones, or all of possible Ip addresses on a network. 

-p signifies nmap so scan all of the ports for the specific list of Ip addresses it is told to scan. An example of this is nmap -p (Ip address here). 

-iL is a different way to scan hosts, this does it by reading a text file. I had a bit of trouble with the -iL command, as I didn't realize you had to create a file with a list of IP's to scan. You cannot just input an Ip address, as NMap will refuse to read this and quit the scan. Creating a simple file with cat, touch, (I used touch) is all it takes for then nmap to properly read and scan the file.

-sV is used to scan the version running on each Ip address, where the command would be nmap -sV (Ip address)

-A (Os detection) is a better command than -sV bascially, because it shows the version running but also many other things, like the ssh-host key and the type of HTTP packet.  

 Besides the issue with -iL, I was able to complete this lab with little difficulties, as all of the other deliverables for me were easy using the other nmap commands. 

Fping is another useful command, to tell whether or not a host is live. Simply type fping and whatever IP address, server, or any other one address to scan it and determine whether or not it is live. 