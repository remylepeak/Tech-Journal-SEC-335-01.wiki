Code for portscanner.sh:
#! /bin/bash

hostfile=$1
portfile=$2
echo "host,port"
for host in $(cat $hostfile); do
  for port in $(car $portfile); do
    timeout .1 bash -c "echo >dev/tcp/$host/$port" 2>dev/null &&
      echo "$host,$port"
  done
done

Without sudo command or -Pn flag nmap will not specify the specific port that is open.
Pretty straightforward besides the file that was created, using basic wireshark tools and Kali/Nmap commands.