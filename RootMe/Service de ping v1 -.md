This is a web-server challenge. When I reached the website, i saw a field that was supposed to take an IP address as an input. The server expected something like this:
```ip= 127.0.0.1 ```
It was supposed to execute: ```ping {user-input}```
This is why the vulnerability exists: it assumes the user would only put an IP address, and the server doesn't sanitize it either.
Instead of only putting the IP address, i've used input field to inject a command, so the server would run:
```bash
ping 127.0.0.1 | ls
```
By listing the current directory, i've seen a file called ".passwd" : Its content was the flag. I then made the server run the following:
```bash 
ping 127.0.0.1 | cat .passwd
```
