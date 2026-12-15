One Number Away

The Coat Check<br>
Picture the coat check at a hotel. You hand over your coat, the attendant gives you ticket number 42, and your coat goes on hook 42. When you come back, you hand over the ticket and the attendant fetches whatever is on hook 42.

Now picture an attendant who never actually looks at your face. You walk up, say "forty-three please", and they hand you somebody else's coat without a second thought. You did not pick a lock or sneak past anyone. You asked politely for a thing that was not yours, and nobody checked.

Websites do this constantly.

Theory: IDOR stands for Insecure Direct Object Reference, which is a mouthful for a very simple idea. Websites keep your data in numbered slots, and they often put that number straight into the web address so the site knows which one to fetch. That number is the coat check ticket. It becomes an IDOR when the site fetches whatever number you ask for without ever checking whether it is yours. The number is sitting in the address bar, and you are allowed to type anything you like in there.

Your Own Account First<br>
Sign in to the portal with McSkidy's subscriber details:

mcskidy:h0meAl0ne2026

You will land on her account page. It shows her name, her subscription, her address, and the notes the Gazette keeps on her account. All perfectly normal, and all information she is entitled to see.

Now look at the web address at the top of the browser. Not the page, the address bar itself.

<img width="674" height="584" alt="image" src="https://github.com/user-attachments/assets/3e7285ce-d488-4606-8c8a-f5378765eedb" />

It ends with something like this:<br>
http://MACHINE_IP/account.php?user_id=54

<img width="359" height="47" alt="image" src="https://github.com/user-attachments/assets/6e75754f-3602-42dd-b155-767d4668d68a" />

Theory: A web address carries instructions as well as a location. Everything before the ? says which page you want; everything after it tells that page what to show. Each instruction is a name and a value joined by =, and that pairing is called a parameter. Here the name is user_id and the value is 54, which is McSkidy's slot number. The page is not showing her account because she signed in as herself; it is showing her account because the address says 54.

Changing One Number<br>
Click into the address bar, change 54 to a different number, and press enter.

Somebody else's account page loads. Their name, their address, their private account notes, all of it, sitting there for you to read.

That is it. That is the break-in. No tools, no clever payload, nothing that would look unusual in a log. You asked for a different number and the site gave it to you.

How Far Does It Go<br>
Try a few more numbers and you will notice the accounts change with them. Every subscriber the Gazette has is sitting behind one of these numbers, and there is nothing to stop you working through them one at a time.

Try the low numbers. Accounts get created in order, so the smallest numbers are the oldest accounts, which usually means the people who set the whole thing up in the first place.

Work your way down to user_id=1. That account belongs to the Gazette's own head of security, and their account notes contain a flag, along with something they wrote about what has been happening in Wareville that the bandits would rather nobody read.

Theory: Trying every number in turn like this is called enumeration. A person can do it by hand for a few accounts, but an attacker would write a short script to request every number from 1 upwards and save whatever comes back. A site with fifty thousand subscribers can be emptied in a couple of minutes this way, which is exactly how real-world breaches of millions of customer records have happened.

So Why Did That Work<br>
Here is the question worth stopping on. McSkidy logged in properly, with her own real password. So why did the site let her read someone else's account?

<img width="932" height="542" alt="image" src="https://github.com/user-attachments/assets/ae9bb7d9-70c3-4ae4-8620-df5ea306fecc" />

Notice that the missing check is there in both requests, not just the second one. When you asked for account 54, the site handed it over without confirming it was yours. It just happened to be yours. The flaw was there the whole time and nothing gave it away until you asked for something you should not have.

Theory: Two different checks need to happen when you ask a website for something, and they answer two different questions. Authentication asks "who are you?" and you answer it by logging in. Authorisation asks "are you allowed to have this specific thing?" and the site has to answer that one itself, every single time.

The Gazette portal does the first check and skips the second. It confirms you are logged in as somebody, then trusts the number in the address bar to decide what to show you. Being logged in as a user gets treated as permission to see any user.

Hiding Number isnt a Fix<br>
When a developer finds out their site has an IDOR, the tempting fix is to make the number harder to read. It does not work, and it is worth knowing why.

The first attempt is usually to disguise it. Instead of user_id=54, the site sends user_id=NTQ=, which certainly looks like it means something.

Theory: NTQ= is just the number 54 written in Base64, which is a way of rewriting data using a limited set of characters. It is a disguise, not a lock. Anything written in Base64 can be turned straight back with no password and no effort, either with the base64 -d command or by pasting it into the free web tool CyberChef.

So the attacker decodes it, gets 54, adds one, encodes 55, and carries on exactly as before. All the disguise bought was about ten seconds.

The second attempt is better. Instead of counting 1, 2, 3, the site gives every account a long random identifier, so there is no next number to guess. This genuinely helps, and it is worth doing. However, it is still not a fix. If an attacker gets hold of a valid identifier some other way, from a shared link or a forwarded email, the site will hand over that account just as happily as before. Guessing got harder. Asking did not.

The only thing that actually closes an IDOR is the site checking, every single time, that the account you are asking for is yours before it sends anything back. The check has to happen on the server, where you cannot touch it, because anything the browser is trusted to enforce can simply be ignored.
