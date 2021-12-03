Using metasploit was much easier for me than the other options used in the previous lab when exploiting Nancurunir. Is much easier to use when exploiting a system, specifically. I used basic commands, like sudo mfconsole and use exploit <path-to-exploit> as the commands to start the process and to find the specific way to exploit.

Commands that are useful include show payloads, exploit, shell, and sysinfo. 

From the previous lab, we used the vulnerability against CVE 2018-12613. With this knowledge I was able to find the right thing to use within Metasploit to exploit the user. I used the following exploit package... exploit(multi/http/apache_mod_cgi_bash_env_exec) > use exploit/multi/http/phpmyadmin_lfi_rce

Following when you enter every configuration option, one can exploit and begin the shell session. Once this is activated you can elevate to root using a python code line, as follows... python -c "import pty; pty.spawn('/bin/bash')"

AS mentioned before, using metasploit was far less time consuming and overall much easier to use compared to the last lab. It is safe to assume that part of the process was faster because we had just exploited the same system in the last lab and I already had some information that I would've otherwise had to search for this time, but this is a small time percentage as I was able to complete the lab in less than an hour when working on it. 