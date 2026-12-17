What is Malware?<br>
"Malware" is just a short way of saying malicious software, a program written to do something harmful to you, your computer, or your information, usually without you realizing it's there.

That's the whole idea. It's software, like any other program on your computer. The only difference is that it was built to work against you rather than for you. It doesn't need to be loud or dramatic. In fact, the best malware is the kind you never notice, like the little program McSkidy found.

A Few Myths Worth Clearing Up<br>
Before we go further, let's knock down some common ideas that simply aren't true. Believing these is exactly what lets malware do its job.

- "I'd know if my computer was infected." Usually not. The most successful malware is designed to stay hidden and keep your computer working normally, so you have no reason to suspect anything.
- "It only happens if you visit dodgy websites." Ordinary, trustworthy-looking downloads, email attachments, and even ads on normal websites can carry it.
- "Antivirus means I'm completely safe." Antivirus is genuinely helpful and worth having, but it's a safety net, not a force field. New malware is created faster than any single tool can catch all of it. Your habits matter just as much.
- "It's only a problem for big companies." Everyday people are targeted constantly, precisely because their passwords, bank logins, and accounts are valuable and often less protected.

The Main Types of Malware<br>
Malware isn't one single thing, it's a family. Here are the members you're most likely to hear about, in plain English, each with an everyday comparison to make it stick.

<img width="1041" height="380" alt="image" src="https://github.com/user-attachments/assets/1f91510d-810f-4b8c-9176-93d2af6f7bb4" />

There is No Such Thing as Free Software

McSkidy now knows what she's dealing with: an info stealer, the digital pickpocket. The next question is the one that matters most for the rest of Wareville: how did it get onto everyone's machines, and how do we make sure it can't hurt us again?

How a Pickpocket Gets Into Your Pocket<br>
An info stealer can't do anything until someone runs it. So its whole job is to trick you into running it. The most common tricks are surprisingly ordinary:
- "Free" versions of software that normally costs money. A cracked game, a "free" copy of an expensive program, an activation tool that "unlocks" paid features. These are among the most common ways info stealers spread.
- Fake downloads. A site that looks like the real thing and offers you the installer you were searching for, except the installer has a passenger.
- Ads and search results that aren't what they claim. Attackers pay to show fake download links right at the top of search results.
- Email attachments and links. The old classic: an attachment that "needs" you to open it.

<img width="1019" height="327" alt="image" src="https://github.com/user-attachments/assets/bc7de0be-f073-414e-8b7a-118f68cec7df" />

Here's the mindset to take away, and it's worth saying plainly: if something valuable is being handed to you for free, stop and ask why. Making good software costs real money. When the price tag disappears, the cost usually hasn't. It's just been moved somewhere you can't see. Very often, you and your data are the payment. There's no such thing as free software; there's only software where you haven't spotted the price yet.

Why Your Browser's Saved Passwords Are a Jackpot<br>
When you tell your web browser "yes, remember this password," it saves that password on your computer so it can fill it in for you next time. That's genuinely convenient. It's also exactly what the info stealer came for.

You might think: surely the browser locks those away? It does, sort of. The saved passwords are kept in a scrambled (encrypted) form so a stranger can't just read the file. There's a problem, though: the key that unscrambles them is sitting on the same computer, because your browser needs it to fill your passwords in for you.

So when a program runs as you, on your computer, it can simply ask for that key the same way your browser does, and unscramble every saved password in a fraction of a second. No cracking, no guessing. To the computer, the info stealer looks just like you asking to see your own passwords.

<img width="847" height="443" alt="image" src="https://github.com/user-attachments/assets/8f52ad13-39b1-41b4-9659-e69afc6c750e" />

That's why the Bandits walked into every machine in Wareville: everyone had let their browser remember everything.

The Habits That Shut It Down<br>
The good news is that you don't need to be technical to defeat this. You need three habits.

1. Use a password manager instead of your browser. A password manager is a separate app whose only job is to store your passwords in a proper locked vault. The vault stays locked behind one strong master password that you type and that isn't just sitting unlocked on the machine. If a stealer grabs the vault file, it gets a locked box with no key, very different from the browser's "here you go" behavior. As a bonus, a good password manager also creates long, unique passwords for every site, so one leak can't unlock everything else. Once your passwords are in the manager, clear the ones already saved in your browser, so there's nothing left there for a stealer to grab.

One honest caveat, the same as with MFA below: a password manager isn't magic. Malware already running as you can sometimes catch the master password as you type it. But it defeats the quick, silent file-grab that emptied every browser in Wareville, which is exactly the attack we're worried about here.

2. Turn on the second step (MFA / two-step verification). MFA (multi-factor authentication, also called two-step verification) means that even someone who has your password still needs a second thing to log in: a code from an app, a tap on your phone, a physical key. It's a second lock on the door. It's one of the single most effective habits you can adopt, and it takes a few minutes to switch on.

A note of honesty for the curious: clever stealers sometimes grab your logged-in "session" too, which can occasionally bypass the second step. That's not a reason to skip MFA, which is still a huge improvement. It's a reason to combine all three habits rather than relying on any one alone.

3. Be careful what you download. Get software from the maker's own website or an official app store. Skip the "free" cracked versions entirely; that's the front door for info stealers. If a download appeared in an ad, a random link, or an unexpected email, treat it as guilty until proven innocent.

Do those three things and the pickpocket comes up almost empty-handed. That's the message McSkidy wants every resident of Wareville to hear.

Catch It in the Act<br>
Reading about a pickpocket is one thing. Watching one work is another. You'll now run a safe stand-in for the Bandits' info stealer inside a locked-down practice machine, so you can see with your own eyes exactly what it took from Wareville, and then see the defense that stopped it.

Nothing here touches a real browser or a real account. The machine is pre-loaded with made-up logins belonging to fictional Wareville residents, and the tool only reads that practice data. It's a museum exhibit behind glass, not a loaded weapon.

The practice machine you started in Task 1 is ready. Open a terminal on its desktop, then move into the folder where McSkidy has quarantined the recovered tool:

<img width="172" height="42" alt="image" src="https://github.com/user-attachments/assets/35f55ab6-c585-4ad1-8a11-f4db100cd0d4" />

Have a look at what's there:

<img width="47" height="26" alt="image" src="https://github.com/user-attachments/assets/975ba056-8a39-4d5d-8ba7-dea883a90016" />

You'll see the tool, peek-passwords.sh, alongside its helper peek-passwords.py. You only need to run the first one. This is our safe stand-in for the info stealer. Do exactly what the real one did, read the browser's saved passwords, and watch what comes out:

<img width="186" height="41" alt="image" src="https://github.com/user-attachments/assets/a95b3f94-fc09-4ad8-90aa-e6de068545b1" />

Look at the output. In a couple of seconds, the tool has pulled every login the residents saved in their browsers and printed the usernames and passwords in plain text. No locked vault, no master password, nothing standing in its way. This is the whole attack. It really is this quick and this quiet.

Read through the stolen logins carefully. One of the residents' entries contains this room's flag in place of a password. That flag is your proof that you saw exactly what the Bandits saw.

Now see the defense in action. One resident, Van Freezy, took McSkidy's advice and kept her bank login in a password manager instead of her browser. Try to open her vault the way the stealer would:

<img width="262" height="31" alt="image" src="https://github.com/user-attachments/assets/0121a7d5-25fc-46c4-97ac-f9158dfc03b9" />

This time the tool comes up empty: the vault is locked behind a master password that lives only in Van Freezy's head, not on the machine. The pickpocket reaches into the pocket and finds nothing worth taking. That single habit is the difference between "everything I own" and "nothing at all."

