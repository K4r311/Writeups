DevHub is an HTB box where your goal is to find your way through a web application and root it.
First, you have to run nmap to scan the target, and find its open ports. I used the following syntax:
```
nmap -p- -A -sS -T4 <DEVHUB-IP>
```
Once the scan completed, We notice the ports 6274(Marked unknown by nmap), 80(HTTP), and 22(SSH) are open.

Then, we decide to reach the web page of devhub using our browser. Once the web page loaded, it says the port 6274 is reachable, and port 8000 is only accessible internally. 

So, we switch to that one, only to see an MCPJam app is running there. In the settings, we discover it is running the version `v1.4.2` , which allowed remote code execution (CVE-2026-23744)

Using this vulnerability, we could generate a reverse shell, as `mcp-dev` .

Once we get our reverse shell, we can list the `/home` directory content to see other existing users on the machine. It happens to be a user called `analyst`. Our goal is now to pivot to this user.

When enumerating the processes with `ps aux` command, we notice a "Jupiter" app is running locally, as `analyst` .When we look closely, we notice its token is exposed. We now can use to authenticate.

However, the Jupiter web interface is running internally, making it unaccessible directly from the internet. We now decide to use `chisel` to forward that port to our own machine.

Once we have successfully forwarded that port to our machine, we can reach the Jupiter app using our browser, on localhost. There is a possibility to run a shell as `analyst`. /analyst/user.txt is now readable, congrats!

-------------

Here, the next step is to get root access. Once again, we enumerate the processes. We notice a python server (`/opt/opsmcp/server.py`) is running as root, but is editable by `analyst`.

By reading the file, we notice an hardcoded API key for the internal admin interface. We now used it to call a function to dump the ssh private key.

Then, we notice the key was base64 encoded, inside a JSON body. We now had to "clean" it using tools like `jq`, so it could be used to authenticate on the SSH port.

Once the key was ready, we used it to get root access.
