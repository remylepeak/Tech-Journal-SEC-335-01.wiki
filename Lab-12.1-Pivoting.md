This lab was mostly straight-forward for me, as the commands are farily easy to un derstand and work as long as you have had prior access to the server, 10.0.5.23. The following two commands will allow you to SSH and connect a single port to a remote system...

ssh -N -L 8033:10.0.5.22 samwise@10.0.5.23
ssh gandalf@127.00.1 -p 8003

Entering these commands will first create port forward to allow the pivot, and then be able to pivot and connect with ssh to the specific user on 10.0.5.23, which is gandalf in this case.

After this, you need to create an AWS instance for the next part of the lab. The videos provided were quite helpful as I may have tried to set up on my own before but was unsuccessful; here I was not. First, you need to install FoxyProxy and configure the settings accordingly to allow for a connection to happen. After these are set properly, turn on the Proxy so you can navigate and see the EC2 instances IP address. 

Finally, the command will be able to ssh to the actual EC2.... ssh -D 8003 -i "SEC335-Final.pem" ubuntu@ec2-52-91-94-7.compute-1.amazonaws.com
