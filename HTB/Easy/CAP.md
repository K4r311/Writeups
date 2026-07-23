Cap is an "easy" rated web box. First, i had to enumerate the target ports using `nmap`. I found the ports 80(HTTP), 22(SSH), and 21(FTP).

So, we landed on the web page using our browser. On this web page, we noticed an endpoint `/data/1` . We tried to switch from `data/1` to `data/0` , and it worked.

We now could download the log file exposed, and inspected it with wireshark. By inspecting it carefully, we can see the FTP credentials of `nathan`.  

After getting those credentials, we tried using them on both FTP and SSH. Surprisingly, it worked on both. 

We can now read the content of `user.txt` !

Now we are authenticated as `nathan`, we can use the following command to enumerate the binaries with `SUID` permissions.

We could notice `pkexec` was there. I ran `pkexec --version` to see its version, and i saw it was version 0.105 .

That version was vulnerable to pwnkit (CVE-2021-4034). I then compiled the code, ran it, and got root access.

We now have pwned the box !
