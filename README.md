# OS Command Injection

# TL;DR
Command Injection is a vulnerability where an application passes unvalidated user input into a shell, allowing an attacker to execute commands on the server. It leads to full compromise of all three parts of the CIA triad.

# Vulnerability
Command Injection is a type of vulnerability that belongs to the "Injection" class. This vulnerability occurs because the application takes user input and passes it into a shell without proper filtering or validation. An attacker who exploits this vulnerability can endanger confidentiality, availability, and integrity of data.

Here is an example in code:
```
ip = request.form["ip"]
command = "ping -c 4 " + ip
result = subprocess.run(command, shell=True, capture_output=True, text=True)
```

Let's break down each line:

1. `ip = request.form["ip"]` — this is the source. We take the value of "ip" from our pre-built input form, in other words, whatever the user entered.
2. `command = "ping -c 4 " + ip` — this is a simple string concatenation of the command. If the `ip` value is harmless, something like "8.8.8.8", it looks safe — but what if something else is glued onto this harmless command? The answer is simple: that "something else" gets attached to the command as-is, with no check at all.
3. `result = subprocess.run(command, shell=True, capture_output=True, text=True)` — this is the sink, the exact place where the vulnerability occurs. The key part here is `shell=True`. In our case, this tells Python not to run the program directly, but to first hand the string over to the shell, which parses it according to its own rules.

Since shell syntax has special characters (`; && |`) that separate commands, and the shell cannot tell the difference between "part of the ip" and "a new command", this is exactly what gives the attacker the ability to use different commands.

Examples:
```
8.8.8.8 ; whoami
8.8.8.8 && ls -la
8.8.8.8 | cat /etc/passwd
8.8.8.8; cat /etc/passwd
```

Why does this happen? The core reason is a difference in intent:

The programmer writing the code has one intended purpose in mind. Mentally, they expect input like "8.8.8.8". But the shell doesn't know what the programmer expects or wants — it sees text and parses it according to its own syntax. Meanwhile, an attacker can take advantage of this and look at the exact same code with a completely different goal. This is where a lot of problems come from, problems that can harm people or people's data.

# Environment
- OS: Ubuntu Server 26.04 LTS
- Language/Framework: Python/Flask
- Flask's built-in server, `app.run()`
- Port: 5000
- Start: `python3 app.py`
- Access: `http://<serverIP>:5000/`

# PoC

First, I started Flask's built-in server with `python3 app.py` and opened the page.
![text](screenshots/01.png)

I see a simple input field to check ping. Let's try entering, for example, 8.8.8.8:
![text](screenshots/02.png)

We can see the server responds and returns the ping. Let's go further and try chaining two different commands with the special `;` character, to find out if there's a vulnerability here. I'll demonstrate with the commands `8.8.8.8 ; whoami` and `8.8.8.8 ; pwd`.

![text](screenshots/03.png)
![text](screenshots/04.png)

The server returned the name "lowkeyroutine1234" and the path "/home/lowkeyroutine1234/flask_project". We can conclude that this server has the vulnerability. The training attack was successful.

# Impact
Command Injection can be considered one of the most dangerous types of web vulnerabilities, because it grants not partial access, but full RCE.

Below are specific examples of what can happen:

- Reconnaissance: with commands like `whoami`, `id`, etc., you can find out what system it is and which user the application runs as
- Reading files: with commands like `cat /etc/passwd` you can obtain sensitive data from the system
- Full control over the server process: any action available to that user

# Remediation

Before explaining, I want to clearly separate 2 levels:

- Level 1 — the root fix, the exact level where the vulnerability is removed directly in the code.
- Level 2 — I will present this level only theoretically, namely "Defense in depth".

Level 1:

As the root fix, I propose removing the need to call the shell at all. Example:
```
# VULNERABLE — the string goes into the shell, which parses it
subprocess.run("ping -c 4 " + ip, shell=True)

# SAFE — arguments are passed as an array directly to the program, WITHOUT the shell involved
subprocess.run(["ping", "-c", "4", ip], shell=False)
```
This is the most reliable fix, one that removes the vulnerability at its root.

If we break down how this protection works mechanically: without `shell=True`, the `ip` string is passed to the `ping` program as a single, whole argument, because the shell doesn't need to parse it — meaning the special characters simply stop functioning as special characters. The command `8.8.8.8 ; whoami` would be passed as a whole, `ping` wouldn't understand it, and it would return an "unknown host" error.

In addition to disabling the shell, I also want to add input validation (whitelist): if by our logic the input needs to be strictly an IP address, we can check it matches the expected format before it's used. Example from my code:
```
if not re.match(r"^[\d\.]+$", ip):
    output = "locked"
```

Important note! Adding validation is NOT the fix for the problem, only a supplement — the root fix is disabling the shell.

Level 2 — Defense in depth

As mentioned, I'll present this level only as theoretical knowledge:

- Follow the principle of least privilege: the web application should not run as root, so that even if a successful RCE happens, the attacker gets limited — ideally minimal — rights on the system, not full control over it.
- Containerization: isolating the web application significantly reduces the damage from an RCE — even after a successful compromise, the attacker stays locked inside the container.
- WAF (Web Application Firewall): can detect typical attack patterns in requests. This is perimeter defense, in no way a replacement for fixing the code.

# Verification

Let's test the fix shown above in practice!

![text](screenshots/05.png)

As we can see, after the fix, sending the chained payload no longer returns any data — the screen shows "locked". This confirms the payload is being blocked and the vulnerability is fixed.

Now let's try sending a clean command, `8.8.8.8`:

![text](screenshots/06.png)

As we can see, the command still works correctly — this confirms that the fix didn't break the legitimate functionality of the application, while the injection payload is blocked. The web application is protected.

# References
* [OWASP: Command Injection](https://owasp.org/www-community/attacks/Command_Injection)
* [OWASP: OS Command Injection Defense Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html)
* [CWE-78: Improper Neutralization of Special Elements used in an OS Command ('OS Command Injection')](https://cwe.mitre.org/data/definitions/78.html)
* [Python docs: subprocess module (Security Considerations)](https://docs.python.org/3/library/subprocess.html#security-considerations)
* [PortSwigger Web Security Academy: OS command injection](https://portswigger.net/web-security/os-command-injection)
