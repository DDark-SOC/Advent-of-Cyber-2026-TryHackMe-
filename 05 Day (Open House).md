Looking Up Wareville

Nothing Was Stolen<br>
"Right. If I were them, where would I start?" she asks the empty SOC hall.

Not with hacking. That comes later, and often it never comes at all. An attacker's first move is usually to sit and read, because there is an astonishing amount of information about people and organisations sitting in plain sight, free to anyone who bothers to look.

Theory: OSINT stands for Open Source Intelligence. "Open source" here has nothing to do with software; it just means the information is out in the open and free for anyone to access. Reading someone's public profile is OSINT. Looking up a company's staff page is OSINT. No hacking, no passwords, no laws broken. That is exactly what makes it so useful to attackers, and so hard to spot: the target never even knows you were looking.

The Town Notice Board<br>
Open Firefox on the AttackBox and go to http://MACHINE_IP. That is the public website for the Wareville Gazette, and it looks exactly like every small-town newspaper site you have ever seen.

<img width="855" height="611" alt="image" src="https://github.com/user-attachments/assets/6a459b56-a741-45f4-b0cb-6dfeef22c98c" />

Have a click around. Most of it is what you would expect, but open the Our Team page and stop there. It lists everyone who works at the paper, their job title, and their work email address.

"Names, roles, and the email format all on one page," she mutters. "I could write a convincing email to any one of these people in about thirty seconds."

That is the thing about a staff page. Nobody publishing it is doing anything wrong; it is genuinely useful for readers. But an attacker reads it as a shopping list. Once you know that Wareville emails look like firstname.lastname@gazette.thm, you can reach anyone in the building without ever needing to be told their address.

The Page Nobody Linked To<br>
"That's the front door," she says. "Now, what did they leave round the back?"

Theory: Most websites have a file called robots.txt sitting at the root of the site. It is a polite note to search engines like Google, listing the pages the site owner would rather not have appear in search results. Two things to know about it. First, it is public, and you can read it just by visiting it. Second, "please don't index this" is not the same as "you can't go here". It is a note asking search engines to look away, and nothing more.

Visit http://MACHINE_IP/robots.txt in the browser. You will get a short, plain text file.

Read the line beginning Disallow:. That is a path on the website, and there is no link to it anywhere on the Gazette's pages. Type that path onto the end of http://MACHINE_IP in the address bar and press enter.

"Well. Hello."

The page loads perfectly. It was never hidden; it was just never linked, and someone assumed that was enough.

he Report That Talks Too Much<br>
The hidden page has a document on it, an old annual report, free to download. Save it to the machine.

"A PDF," she says flatly. "People always forget about the PDFs."

Theory: Every file quietly records information about itself, called metadata. A photo remembers the camera that took it, the date, and sometimes the exact GPS location. A document remembers the program that made it and, very often, the account name of the person who wrote it. None of this shows on screen when you open the file. It is written automatically, and almost nobody publishing a file knows it is in there.

The tool for reading it is exiftool, and it is already installed on the AttackBox. Firefox saves downloads to ~/Downloads, so switch to the AttackBox terminal and run exiftool followed by the path to the file.

<img width="715" height="288" alt="image" src="https://github.com/user-attachments/assets/94d4fa75-79ea-4823-be1f-879ec4ac2b51" />

The output above is trimmed. Run it yourself and look for the Author line. It is not a person's name. It is a username, the one whoever wrote this report uses to log in to their computer.

"And there it is," she says.

One Name, Everywhere<br>
A username feels like a small thing to find. It is not.

Theory: Hardly anyone invents a fresh username for every website they join. People pick a handle they like and reuse it for years, across social media, forums, gaming accounts, and work systems. So one username found in one place becomes a thread you can pull. Search for it everywhere and you start collecting the same person's accounts, one after another. There are tools that automate this, such as Sherlock and WhatsMyName, which check a single name against hundreds of sites at once.

Take the username from the report and search for it on the Gazette site. It turns up on that unlinked page you found earlier, next to a real name, a job title, and a short personal bio the author wrote about themselves.

"So now I've got a name, a face, a job, an email address, and whatever they felt like sharing in their bio." She sits back. "That's a phishing email. That's exactly how you'd write one that works."

<img width="854" height="405" alt="image" src="https://github.com/user-attachments/assets/6c974497-f03b-46e3-8fae-53722f5bba83" />

<img width="572" height="164" alt="image" src="https://github.com/user-attachments/assets/d5ef97e0-41b6-4272-848f-3e020b5d1e7d" />

<img width="1066" height="606" alt="image" src="https://github.com/user-attachments/assets/286fa126-5a60-4ab5-936f-7dc19c2ab609" />

<img width="649" height="806" alt="image" src="https://github.com/user-attachments/assets/df3b5040-ae7f-4a97-9f43-647164c26ed8" />

<img width="602" height="528" alt="image" src="https://github.com/user-attachments/assets/ca282b6f-554e-445d-98ee-00f7726a0489" />

<img width="722" height="490" alt="image" src="https://github.com/user-attachments/assets/07cd7753-5c03-439a-afc8-260581d6d05b" />

<img width="820" height="368" alt="image" src="https://github.com/user-attachments/assets/de257c60-4496-4cbe-992d-67bf588027cc" />

