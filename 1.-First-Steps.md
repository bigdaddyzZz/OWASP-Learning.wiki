So, I really have just a vague idea of where to start. Here's some assumptions I'm working with.
* I need a target, something vulnerable to explore. DVWA (Damn Vulnerable Web App) seems like a likely candidate for this.
* I need a client system. My current laptop seems like it'll do the job. It's a Mac with OWASP ZAP installed.
* I need a way of looking into the backend. I have a Kali Linux Virtual Machine sitting idle and I could install DVWA on it, but I think that Metasploitable2 might be the best option. It has DVWA already installed and ready for use. 

***

So with about 30 minutes, I've set up a lab environment. Here's how it lays out:
1) Server: metasploitable2 - 192.168.0.45/24
2) Client: Mac OS - Chrome - OWASP ZAP - 192.168.0.22/24
3) Spare VM: Kali Linux with additional Tools - 192.168.0.x/24 (powered off, using DHCP)

But here I go: ![Working Target](https://raw.githubusercontent.com/bigdaddyzZz/OWASP-Learning/master/DVWA_Working.jpeg)

It looks like the lab setup is up and running. Tomorrow, i'll jump into some basic tutorials and see what I can learn, and share.