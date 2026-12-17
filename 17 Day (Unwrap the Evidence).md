Bringing the Evidence Back to Life

When attackers want to hide what a file contains, one of the simplest and most effective things they can do is deliberately corrupt it. A corrupted file refuses to open, and to a casual observer it looks like useless junk. But a forensic investigator knows that the data is usually still intact, and that a corrupted file can often be repaired and read. There are several ways an attacker can corrupt a file. They might tamper with bytes deep inside it, or they might damage the magic bytes at the very start. In this task, we will focus on the second and most common case. To understand it, we first need to understand how a computer decides what a file actually is.

<img width="688" height="489" alt="image" src="https://github.com/user-attachments/assets/a143e10b-4c9c-4f8f-83a4-213a7b84208b" />

How a Computer Knows What a File Is<br>
Here is something that surprises most people: the name of a file, including its extension like .jpg, is really just a label, and anyone can rename it. Different systems decide what a file is in different ways, and forensic tools in particular look inside the file rather than trusting its name. What they read are the very first few bytes of the file, a hidden signature called the magic bytes (sometimes called a "file signature"). Every file type begins with its own unique signature, and this is what lets an investigator identify a file no matter what its name says.

You do not need to become an expert in bytes or hexadecimal to work with this. Just hold on to one simple idea: the start of a file is its ID card, and each file type has a different ID. Here are a few common ones:

<img width="421" height="296" alt="image" src="https://github.com/user-attachments/assets/59b99c03-9094-4f8b-b539-6707e0c12bc0" />

The attacker's trick is now clear. If you damage those first few bytes, every program checks the signature, fails to recognise it, and refuses to open the file, even though all the real data inside is perfectly intact. The investigator's job is to work out what the file really is and restore that signature.

Two ways to identify the file: notice that the table above has two useful columns, "Magic Bytes" and "Readable Marker". Sometimes an attacker only damages part of the signature, so a few of the original magic bytes survive, and you can match those surviving bytes directly against the table. Other times the attacker wipes the whole signature, and no magic bytes are left at the start. In that case, you identify the file from the readable marker on the right-hand side (like JFIF or %PDF), find that file type in the table, and restore its full signature. Keep both approaches in mind, you will need them.

Walking Through an Example<br>
Let's see how this works on an example corrupted file. Suppose we recover a file with no extension and try to open it, but it will not open. Our first step is to ask the system to identify it, using the file command. The file command inspects the actual contents of a file and reports what type it is, which is why it is one of the first commands a forensic investigator runs, it reveals what a file truly is regardless of its name.

<img width="689" height="98" alt="image" src="https://github.com/user-attachments/assets/c0c21140-3b15-4823-aa60-9a69fa075019" />

The system says data, which is its way of saying "I have no idea what this is." That confirms the file has been tampered with. To see the damage for ourselves, we look at the raw bytes using xxd. The xxd command displays a file as raw hexadecimal on the left and any readable text on the right. Investigators use it to inspect the exact contents of a file byte by byte, which is essential when a file has been tampered with. We only need the first couple of lines:

<img width="711" height="133" alt="image" src="https://github.com/user-attachments/assets/d4e9215b-b06f-49a4-b6c3-1ca7aa6841d1" />

In this example, only the first byte was wiped to 00. The rest of the signature survived: the bytes 50 44 46 are still there, and the readable text on the right clearly shows PDF. Checking the table, %PDF belongs to a PDF document with the signature 25 50 44 46, so the missing first byte must be 25. Here we were lucky that most of the signature survived. (In the real evidence, you may not be so lucky, remember the two approaches above.)

Now we repair it using a hex editor called hexedit. A hex editor lets you view and directly change the individual bytes of a file. Forensic investigators and malware analysts use hex editors to examine and, when needed, repair files at the byte level.

<img width="714" height="72" alt="image" src="https://github.com/user-attachments/assets/e6fa75d5-f18b-4587-8a98-34ed57f842de" />

Tip for using hexedit: the cursor starts on the very first byte. Use the arrow keys to move to the byte you want to change, then simply type the new hex value over it (for example, type 25 to set the first byte to 25). When you are finished, press Ctrl + X to exit, then press Y to save your changes. If you ever want to leave without saving, press Ctrl + C.

After restoring the missing byte, running file again confirms the repair:

<img width="711" height="111" alt="image" src="https://github.com/user-attachments/assets/a18833d2-987c-4abf-9719-bdf752959680" />

The file is recognised again, and it will now open normally. That is the whole technique: find whatever the file leaves behind (surviving magic bytes, or the readable marker), identify the true type from the table, and restore the correct signature.

Now help McSkidy<br>
McSkidy stares at the file she pulled from the bandits' machine, sitting on the Desktop with no extension and named grid_dump. She double-clicks it. Nothing. It refuses to open, exactly like the corrupted file in our example. She recognises the trick at once.

Getting started: open the terminal from the Desktop (or from the applications menu). By default, the terminal opens in your home folder, so before running anything, move into the Desktop folder where the evidence is:

<img width="701" height="132" alt="image" src="https://github.com/user-attachments/assets/4c1a7142-996f-4752-a966-a3a527b93562" />

Now apply what you have just learned to the real evidence. Use file to see how the system identifies it, then xxd to inspect the first bytes. Important: unlike the example, the whole signature at the start of this file has been wiped, so you will not find surviving magic bytes to match. Instead, look at the readable marker on the right-hand side, match that file type against the table, and restore its full signature in hexedit. Once repaired, open the image and study the picture closely, the bandits were working in a hurry and something in the image itself may give them away.

<img width="827" height="100" alt="image" src="https://github.com/user-attachments/assets/32cc921a-6a45-49ab-93bf-d5ad77e11a68" />

<img width="803" height="172" alt="image" src="https://github.com/user-attachments/assets/5fdfa7a5-c7db-43d9-9dec-868e671e7b3b" />

<img width="302" height="125" alt="image" src="https://github.com/user-attachments/assets/8192aed6-b074-4154-bbf6-9113985c2052" />

<img width="703" height="93" alt="image" src="https://github.com/user-attachments/assets/3f6df9a3-3853-456e-9138-9f24adaa4273" />

<img width="494" height="127" alt="image" src="https://github.com/user-attachments/assets/843d220c-e0a4-4920-b330-601bcd44c2ff" />

<img width="489" height="30" alt="image" src="https://github.com/user-attachments/assets/6b218f93-b5c1-4ca0-a3bc-ca79f0f86e64" />

<img width="803" height="265" alt="image" src="https://github.com/user-attachments/assets/e820b85f-58ef-48fc-96af-1422c28a76c9" />

<img width="359" height="110" alt="image" src="https://github.com/user-attachments/assets/0a6dc35c-3cc0-4249-88c2-b8c7c9a0dd58" />

<img width="967" height="692" alt="image" src="https://github.com/user-attachments/assets/87bdeace-3b80-4c12-bd16-5e769d1651ee" />

What the File Remembers

Repairing a file is only the beginning. A file quietly records a great deal of information about itself, and a forensic investigator knows to look for it. For a photograph, this can include the exact moment it was taken, the device that took it, and sometimes even the location where it was captured. Attackers and careless users alike often forget that this information is riding along inside their files, and it has cracked many real investigations.

<img width="679" height="463" alt="image" src="https://github.com/user-attachments/assets/db01e240-1df7-47de-9182-041224749add" />

This hidden information is called metadata, which simply means data about data. For photos it is stored in a standard called EXIF (Exchangeable Image File Format), which cameras and phones automatically write into every picture.

Walking Through an Example<br>
To read metadata we use a tool called exiftool. The exiftool command reads and displays the hidden metadata inside a file. It is a standard tool in real investigations, where photo metadata has been used to establish timelines and even place a suspect at a scene. Running it on a file with no options shows everything it can find, which is often a long list:

<img width="814" height="351" alt="image" src="https://github.com/user-attachments/assets/3fa5f6eb-d88b-419d-9b54-db0bb384baf2" />

That is a lot to read through. A handy investigator's habit is to ask exiftool only for the specific fields you care about. Here we ask for just the original date and time, and the GPS position, by adding the -DateTimeOriginal and -GPSPosition options:

<img width="715" height="134" alt="image" src="https://github.com/user-attachments/assets/f0a1a96a-94f4-4895-943f-e109961a4f48" />

The Date/Time Original tells us the precise moment the photo was captured, and the GPS Position gives its location. However, notice the position is shown in degrees, minutes, and seconds (the "deg" format). Most online map services will not accept that format if you paste it directly. To get coordinates that are ready to paste into a map, ask exiftool to show them in decimal form using the -c option with "%.6f":

<img width="756" height="102" alt="image" src="https://github.com/user-attachments/assets/8333acec-b8b2-4441-81f7-9f289e473108" />

This gives clean decimal numbers. One last thing to know: a map expects the two numbers written as latitude, longitude, and for any coordinate marked West or South you must put a minus sign in front of it. So 40.689200 N, 74.044500 W becomes 40.689200, -74.044500. Pasting that into an online map service drops a pin exactly on the location, in this case, New York City.

<img width="689" height="121" alt="image" src="https://github.com/user-attachments/assets/6d6e0b39-83bc-4909-b061-d17c48456fb0" />

<img width="652" height="50" alt="image" src="https://github.com/user-attachments/assets/9082d845-c874-4a4b-ab7c-cfc203476a88" />

<img width="624" height="98" alt="image" src="https://github.com/user-attachments/assets/3e2030e4-b370-4490-96f5-00f6f4267e9a" />

<img width="720" height="47" alt="image" src="https://github.com/user-attachments/assets/d4af22bc-c981-4440-9301-03b6223ad4f8" />

The Bandits Hidden Stach

Skilled attackers rarely leave important information sitting in the open. They hide it. One of their favourite techniques takes advantage of a simple fact: every file is really just a long stream of bytes, so readable notes, or even an entire second file, can be tucked away inside something as innocent as a photo. A casual glance would never find it. A curious forensic investigator, however, knows to look, and knows the tools that reveal what is hidden.

<img width="657" height="388" alt="image" src="https://github.com/user-attachments/assets/eae09746-5edd-4ae1-9697-7f3b175e1dc1" />

Finding Hidden Text<br>
The first tool is strings. The strings command scans through a file's raw bytes and prints out anything that forms readable text, ignoring the rest. It is one of the first tools an analyst reaches for on a suspicious file, because hidden messages, file names, and other clues often sit in plain sight among the raw data. Let's run it on an example image and read through the output:

<img width="736" height="236" alt="image" src="https://github.com/user-attachments/assets/905199a3-6fd7-490a-88d5-f551178e5cbe" />

Most of that output is just the raw data of the image, patterns and fragments that mean nothing to us right now. But two things stand out to a careful eye. First, there is a readable note left behind in the file. Second, and this is the important clue, we can see a file name, secret_note.txt, sitting inside the image. A normal photo does not contain another file's name. Seeing one here strongly suggests that a whole file has been hidden inside this image. (You may notice the name appears more than once, sometimes with a few odd characters attached. That is simply the internal record-keeping of the hidden file, and the repetition is another hint that something is tucked inside.)

Finding a File Hidden Inside Another File<br>
That file name is our lead. To confirm whether a file really is hidden inside, we use binwalk. The binwalk command searches through a file looking for the signatures of other files buried inside it, and investigators and malware analysts use it constantly to pull concealed data out of innocent-looking files. Let's scan the example image:

<img width="721" height="247" alt="image" src="https://github.com/user-attachments/assets/51b10eb4-71b5-4063-90fe-d55d0a0e581e" />

Let's read this. The first line confirms the file begins as a JPEG image. The second line, the TIFF data, is just part of the photo's own metadata, nothing hidden, that belongs to a normal image. But the third line is the smoking gun: binwalk reports the exact type of the buried file, a Zip archive. Notice that the file inside the zip happens to be called secret_note.txt, but the hidden file itself, the thing concealed in the image, is a Zip archive. Always trust what binwalk reports in the description column.

When a hidden archive is not protected, we can extract it directly with the unzip command, which unpacks the contents of a compressed archive:

<img width="738" height="182" alt="image" src="https://github.com/user-attachments/assets/ba2e90c5-5b47-43f2-99ff-8f264f28d25a" />

The hidden file is extracted and can now be read. That warning about "extra bytes at beginning" is completely normal, it is simply unzip noticing the image data sitting in front of the hidden archive, a reminder that we really did pull one file out of another.

In this example the archive opened freely. But attackers often lock a hidden archive with a password. When that happens, binwalk will describe the archive as encrypted, and unzip will refuse to open it until you supply the password using the -P option, like this: unzip -P thepassword file.jpg. So if an archive is locked, the investigator's next job is to find that password, and a locked archive is a strong hint that the password is hidden somewhere nearby.

<img width="370" height="112" alt="image" src="https://github.com/user-attachments/assets/063490ac-35e4-4090-9b12-88ec65a7bb23" />

<img width="463" height="32" alt="image" src="https://github.com/user-attachments/assets/a73a7eb9-e6ca-4da9-9468-70d080baf87d" />

<img width="411" height="35" alt="image" src="https://github.com/user-attachments/assets/9315bd2a-ace7-4cc7-a0d1-74c09cc94d84" />

<img width="569" height="131" alt="image" src="https://github.com/user-attachments/assets/5e92ce74-aa05-4264-a646-d746f9db8d4b" />

<img width="809" height="222" alt="image" src="https://github.com/user-attachments/assets/ce7d67b2-1a44-4c04-920f-0210e4ce2b0e" />

<img width="617" height="139" alt="image" src="https://github.com/user-attachments/assets/237f63fe-8cda-42ac-bdeb-fa707a3e3f43" />

<img width="738" height="141" alt="image" src="https://github.com/user-attachments/assets/6ba829dd-c48d-4e29-9af6-ad2773629cfc" />

Password: bl4ck0ut

<img width="634" height="185" alt="image" src="https://github.com/user-attachments/assets/25564c34-2e2a-4ac9-8bae-cbbbf716475c" />

<img width="478" height="119" alt="image" src="https://github.com/user-attachments/assets/648a965f-c175-43fb-9904-c9eb48489da0" />
