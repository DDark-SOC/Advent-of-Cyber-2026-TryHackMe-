Old Ghost

Whoami?<br>
She tried for a couple of minutes to remember her old credentials.

"Good, I'm in. Glad my old credentials still work," she thinks. "Now, first things first, same as with any machine I do not recognize: figure out where I am and what's around me."

<img width="731" height="488" alt="image" src="https://github.com/user-attachments/assets/b40373d9-a402-4134-8326-21b742def866" />

Theory: pwd stands for "print working directory" and it tells you exactly where you currently are in the file system. It doesn't take any real beginner-friendly flags; it's about as simple as commands get, and you'll use it constantly to stay oriented.

<img width="662" height="90" alt="image" src="https://github.com/user-attachments/assets/c4fc463a-ca84-41d1-8634-3ca092d90f48" />

Theory: ls lists the contents of a directory. On its own it just shows names, but ls -l gives you a more detailed view (permissions, size, last modified date), and ls -a shows hidden files too (anything starting with a dot). You'll see both used a lot as you get more comfortable.

<img width="604" height="103" alt="image" src="https://github.com/user-attachments/assets/5c4c480c-8f1d-4f4a-b150-a9520dd070c8" />

Wait, I Know You<br>
She kept digging to find out more about this forgotten machine.

Theory: whoami tells you which user you're currently logged in as, handy on any machine you didn't set up yourself. hostname does the same job for the machine itself, printing the name it's been given on the network. By default on most Linux systems, a standard shell prompt will look like this: [username@hostname directory]$ but there are variations and you can also customize it.

<img width="625" height="137" alt="image" src="https://github.com/user-attachments/assets/a669e593-b37c-4090-bf82-fbe1ef9cdb72" />

ECTO1-WEB...I know that name," she says it slowly.<br>
She frowns. The routine inventory check just got a lot more interesting.

"Let's see how long this thing has been running."

Theory: uptime tells you how long the system has been running since it last booted, plus how many users are logged in and how busy it is. Add -p ("pretty") for a plain-English version if the default format looks a bit cryptic.

<img width="638" height="92" alt="image" src="https://github.com/user-attachments/assets/0346ae91-e756-40c0-9be4-7ff2d7c7341c" />

The Old Note<br>
"Let's see what secrets you hide."

Theory: cat ("concatenate") prints the entire contents of a file straight to your terminal. It's the simplest way to read a short file. For longer ones, commands like less let you scroll, but in this case, cat does the job perfectly.

<img width="612" height="747" alt="image" src="https://github.com/user-attachments/assets/d2b68c9c-f9c2-4f33-9f75-9f47323e6f76" />

A Quick System Check<br>
"Let's see what it's actually doing. First things first, I'll do a quick health check," she thought.

Theory: lsb_release -a prints details about the specific Linux distribution installed, useful for quickly checking what you're working with. The -a flag just means "show all available info".

<img width="653" height="197" alt="image" src="https://github.com/user-attachments/assets/36873a6b-f0d5-4d3b-9ede-a1e9242b8175" />

Theory: free shows memory (RAM) usage, and df shows disk usage. Both default to raw byte counts, which are hard to read at a glance. Add -h ("human-readable") to either one and you'll get friendly units like MB and GB instead.

<img width="669" height="332" alt="image" src="https://github.com/user-attachments/assets/edbf0a1f-5c7b-40f5-9209-1e2c3ead0d5f" />

"Not the best machine. Disk seems to be running out," she notes in her inventory.<br>
"Ahh...I must have forgotten to automate log rotation," she added.

Theory: systemctl status <service> shows you whether a specific background service is running, and since when. If the output drops you into a scrollable view instead of returning straight to your prompt, press q to get back out. Running the command with no parameters will display the overall runtime status of the system.

<img width="714" height="821" alt="image" src="https://github.com/user-attachments/assets/15c92c76-8b2e-4d84-86a7-a2cc20d03b7d" />

"A web server? Still running? Man, I was sloppy," she almost laughed.

Finding the Ghost<br>
She switched to the web server folder to dig a bit more.

Theory: cd ("change directory") moves you into a different folder. Apache's default web content lives under /var/www/ and that's the natural place to start looking for whatever this server is actually running.

<img width="628" height="268" alt="image" src="https://github.com/user-attachments/assets/df455e14-d3f5-455e-8cf2-c0ac446f7dd8" />

Theory: Bash scripts are files containing a series of commands like the ones you have used so far. They are denoted by the .sh extension, are coloured in green on certain terminals, and have the execute permission set.

"call-ecto1.sh...that's not a web page, that's a script," she exclaims out loud.<br>
"Let's see what it's actually doing."

Theory: The pipe character | is used to combine two or more commands and, in this way, the output of the first command acts as the input to the second command, and then the output from that command goes to the next command, and so on. In this case, you will pipe the output of cat as input for less so that you can scroll up or down using the arrow keys. To exit, press q.

<img width="613" height="311" alt="image" src="https://github.com/user-attachments/assets/5499fb56-86c4-4997-a35a-ca826c6724ea" />

<img width="482" height="568" alt="image" src="https://github.com/user-attachments/assets/2365a692-382c-441e-b125-2fb7760bbeaf" /><br>

<img width="359" height="104" alt="image" src="https://github.com/user-attachments/assets/58fc9bcd-c7d2-4be3-b64b-30d9e8246287" />

<img width="856" height="592" alt="image" src="https://github.com/user-attachments/assets/15594bfb-0f19-4f6a-8a0b-38c94dc56792" />
