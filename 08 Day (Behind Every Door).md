What is a Hidden Folder, Really?

Think about the last time you organized a filing cabinet, or a phone full of photo albums. You don't dump everything into one giant pile; you sort things into folders. One folder for "Holiday Photos," another for "Bills," another for "Recipes." Inside each folder, there are individual files.

A website works the same way behind the scenes. The homepage you see is just one file. Click "About Us" or "Contact," and you're really just opening a different folder on the same web server, the same way you'd open a different folder on your own computer.

<img width="945" height="615" alt="image" src="https://github.com/user-attachments/assets/24ad9485-a4a1-46e6-9a2e-7d856cda124d" />

Not Every Folder Has a Sign on the Door<br>
On a real filing cabinet, every folder usually gets a label. Web developers don't always label everything for the public to see.

Imagine a school with hundreds of rooms. Most doors have a sign: "Library," "Cafeteria," "Gym." Somewhere in the building there's also a staff-only supply closet with no sign at all, because staff assume nobody but them would ever try that door. The room is still there. It still opens if you turn the handle. Nobody just labelled it for visitors.

Websites have supply closets too: an admin login page, a folder of backup files, a settings file a developer forgot to delete. None of these are linked anywhere on the homepage, but the address still works if you type it in directly, the same way that closet door still opens if you try the handle.

So How Do You Find a Door With No Sign?<br>
You could try guessing addresses one at a time, like /admin, /staff, /backup, typing each one into your browser and seeing what happens. That works, but it takes forever if you want to try a few thousand guesses.

This is the trick the GET Bandits use, and it has a name: directory brute-forcing. Instead of guessing one folder name at a time, you use a tool that automatically tries thousands of common names in seconds and tells you which ones exist.

Picture handing a friend a list of the thousand most common closet names schools use, then having them run down the hallway and try every door on the list for you. Most doors won't open. You only care about the ones that do.

Not All Guessing Is the Same<br>
The friend running down the hallway with a list of common closet names is doing what's called a dictionary attack: trying the guesses most likely to work first, based on a list of realistic names. This is the kind of brute-forcing Gobuster does with a wordlist, and it's exactly what you'll do in Task 3.

There's also a slower, more stubborn method called pure brute-force. Picture a bike lock with a 4-digit combination. Instead of guessing likely codes, you try every single combination in order: 0000, 0001, 0002, all the way to 9999. It takes far longer, but it's guaranteed to work eventually, even if the real code was never on anyone's list of "likely" numbers.

<img width="941" height="672" alt="image" src="https://github.com/user-attachments/assets/56f4ba9e-17f5-4e3a-a6a4-38295356d10b" />

Brute-Forcing the Wareville Gazette

As discussed in Task 1, open http://MACHINE_IP in your browser. You'll see the Gazette's homepage: news articles, a search bar, nothing unusual. There's no link anywhere to a login page or an admin panel. As far as a normal visitor can tell, none exists.

<img width="944" height="463" alt="image" src="https://github.com/user-attachments/assets/e2d160d2-a617-4266-8078-2cc4f8c38af2" />

McSkidy isn't convinced. Every site like this needs some way for staff to publish articles. That means a hidden door exists somewhere. We have to find it.

Meet Your Tool: Gobuster<br>
We're going to use a tool called Gobuster. Think of Gobuster as the friend from Task 2 who runs down the hallway checking every door on a list for you, except it can check hundreds of doors per second.

To do its job, Gobuster needs two things:

<img width="872" height="167" alt="image" src="https://github.com/user-attachments/assets/5571f048-c7d1-4abb-87ac-61fb753cbcad" />

A wordlist is a text file with one folder or file name guess per line, like admin, login, backup, config. Security professionals maintain huge, ready-made wordlists of the most common names developers use, so nobody has to invent one from scratch.

Opening Your Terminal<br>
In the attached AB, if a terminal window isn't already open on your machine, look for a terminal icon and click it. A dark window with some text and a blinking cursor will appear, that's completely normal. It won't do anything until you type a command and press Enter, so there's nothing you can accidentally break just by having it open.

<img width="980" height="546" alt="image" src="https://github.com/user-attachments/assets/76571a90-1cbc-4f39-87d8-4b5ef629d859" />

Running the Search<br>
In your terminal, type the following exactly as written, then press Enter:

gobuster dir -u http://MACHINE_IP -w /usr/share/wordlists/dirb/common.txt

<img width="629" height="40" alt="image" src="https://github.com/user-attachments/assets/954e49b1-170d-4111-bcf9-f34be3fd3756" />

Breaking that down in simple terms:
- gobuster dir - search for hidden folders and files
- -u http://MACHINE_IP - here's the website to check
- -w /usr/share/wordlists/dirb/common.txt - here's the list of names to try

Gobuster runs down the list, trying each name in turn, and prints a result every time it gets a real answer back instead of "page not found." Here's what that looks like:

<img width="924" height="716" alt="image" src="https://github.com/user-attachments/assets/1eea99c3-af33-4478-bfca-2182117eb55b" />

If nothing happens or you get an error: double-check you typed the command exactly as shown, even one missing space stops it from working. This happens to everyone the first time. It isn't a sign you've done something wrong.

Reading the Results<br>
Once it finishes, you'll see a short list of results. Each one comes with a status code, but you only need to recognize a couple of them today:

<img width="806" height="238" alt="image" src="https://github.com/user-attachments/assets/a55cce57-f01e-4f95-965f-311e84cdc8a7" />

Ignore anything you don't recognise from that list for now. One result should stand out from the rest: a folder that returns a working page instead of an error. That's our hidden door. In our case, we found /admin with status code 301, which means there is something worth a look.

Visit the address in your browser. You should land on a login page for the Gazette's admin panel, the page the GET Bandits are hoping nobody else finds first.

<img width="413" height="394" alt="image" src="https://github.com/user-attachments/assets/f6125ea1-9869-4d06-882a-2a51bb5a7d3a" />

The Login Page Needs a Password<br>
Finding the door is only half the job. We still need the key. Run Gobuster again, but this time look specifically for exposed files rather than folders, since developers sometimes leave configuration files sitting in the open by mistake.

gobuster dir -u http://MACHINE_IP -w /usr/share/wordlists/dirb/common.txt -x env

<img width="652" height="35" alt="image" src="https://github.com/user-attachments/assets/1bf1e7d0-0df6-4ebd-aef2-f3b2f16a2d57" />

The new -x env flag tells Gobuster to also try every name on the list with .env stuck on the end, like config.env or backup.env. Files like this are small settings files that many websites use behind the scenes to store things like database logins and admin passwords, so the website's own code can read them automatically. They're never meant to be opened by a visitor's browser, but if one is sitting in a public folder, nothing stops it from being opened like any other file.

This time, one new line shows up that wasn't there before:

<img width="1037" height="853" alt="image" src="https://github.com/user-attachments/assets/8bd67d7f-ca28-4668-aef9-06b2db875ac3" />

That new config.env line only shows up now, with the -x env flag turned on, it's a file, not a folder, so the first scan could never have found it.

Reading the Leaked File<br>
Visit the config.env file's address directly in your browser by entering the URL http://MACHINE_IP/config.env. You'll see its raw contents in plain text, no login required.

<img width="776" height="164" alt="image" src="https://github.com/user-attachments/assets/fcaa34bf-7e03-40a5-a759-c16638f14c34" />

Somewhere in that file are lines that look like CMS_USERNAME= and CMS_PASSWORD=, each followed by a value. That's the login McSkidy needs.

Getting In<br>
Go back to the admin panel you found earlier. Log in using the username admin and the password you just found in the config.env file.

<img width="1144" height="485" alt="image" src="https://github.com/user-attachments/assets/44e4962f-7e40-458f-bdec-9d6ed78124bc" />

You're in. The Gazette's admin panel, the exact door the GET Bandits were counting on nobody finding, now belongs to McSkidy instead.

<img width="936" height="776" alt="image" src="https://github.com/user-attachments/assets/2d4e07c0-7b8e-4b1f-8140-b6a358ea2c28" />

How Real Companies Protect Against This<br>
The GET Bandits only got this far because a hidden page existed and nobody protected it. Real companies avoid this by:
- Never relying on a page being "hidden" as protection. If it exists, assume someone will eventually find it.
- Putting a proper login in front of anything sensitive, like an admin panel, so finding the page isn't the same as getting in.
- Removing leftover config and backup files once they're no longer needed, instead of leaving them sitting in a public folder.
- Watch for this kind of scanning activity, since a real directory brute-force creates a recognisable pattern of rapid requests that a defender like McSkidy can spot.

