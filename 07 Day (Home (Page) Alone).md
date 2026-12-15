How a Web Page is Made

The Bait Behind the Holidays<br>
The email that tricked Wareville into leaving the town for "holidays" serves the dual purpose: to leave the town undefended and McSkidy home alone, and lure the town into clicking the link, https://tbfc-holiday-2026.thm/confirm. The attackers already disabled access there, but McSkidy was quick enough to save the copy in the TBFC office. Let's find out how it works and what's inside!

<img width="694" height="354" alt="image" src="https://github.com/user-attachments/assets/dd83147e-5cbf-48b2-b92c-e4e2d2c7c8c0" />

What the Browser Really Sees<br>
Open the website on the right by clicking the View Site button above. You should see three tabs, the first tab is what email recepients saw when clicking the link, the second is the code that your browser reads and builds the page from it, and let's keep the third tab for later. Your web browser builds the page by reading HTML, CSS, and JavaScript, the three pillars of any website. Let's see how they work!

<img width="979" height="457" alt="image" src="https://github.com/user-attachments/assets/43c3956b-bdb7-45c0-8d8c-775a08cbf305" />

HTML<br>
(HyperText Markup Language) defines the structure of web pages: text blocks, buttons, images, and more. It does this by wrapping content in tags like < h1 >, < p >, and < img > that label each piece of content and tell the browser what it is and how the tags work together. Below is the simplest HTML page that you can copy to your text editor, save as webpage.html, and open with your browser:

<img width="761" height="451" alt="image" src="https://github.com/user-attachments/assets/21ae801c-154f-4e42-a8a6-ed8841b8219f" />

Note that the whole HTML page should be wrapped in the <html> tag, which contains two more tags: <head> for styles and JavaScript, and <body> for what you actually see on the page. If you want to add a paragraph, add it inside the body.

CSS<br>
(Cascading Style Sheets) defines the style of HTML elements: colors, fonts, sizes, alignment, and backgrounds. Without CSS, every website would look the same - and pretty boring. CSS syntax is different from HTML: instead of tags, you write rules. For example, the rule h1 { color: red; } makes all headings red. You can add CSS rules to the <style> tag; try it out yourself:

<img width="819" height="807" alt="image" src="https://github.com/user-attachments/assets/c8148366-fa01-449d-8e4a-15513ea70faf" />

JavaScript<br>
is at the core of modern websites. Without it, sites are static: no animations, no pop-ups, no sounds and notifications, no interactivity. A simple phishing page like the one you just saw doesn't need JavaScript, but complex apps like TryHackMe can't function without it. JavaScript is a big topic, so let's skip the details for now.

The Site Purpose<br>
Once the user clicks Confirm, everything they entered is sent to the site's owners: the tools employees use, the security software installed, and their roles. The attackers clearly want to gather as much confidential information about Wareville and TBFC as possible, preparing for the attack while McSkidy is home alone! But who is behind this trick? Answer the questions below and open the next task to find out!

Get Bandits and Their Site

Meet the GET Bandits<br>
The GET Bandits, named for their deep specialty in web applications and cyber attacks, are a well-known duo of green Echo and red Techo who are surely behind the phishing email, the website, and the whole operation. McSkidy heard about them, and even chatted with Echo some time ago, but what's their goal now? Let's continue investigating the website, and the answer will be there sooner or later.

<img width="823" height="468" alt="image" src="https://github.com/user-attachments/assets/d4905f67-1571-46db-82ab-a4e43b16b0ab" />

Locating the Website<br>
Before receiving HTML or CSS, your browser needs to locate the website on the World Wide Web. When you simply click https://tbfc-holiday-2026.thm/confirm, your browser does a lot of work, starting from DNS resolution. In short, DNS is a protocol that translates human-readable labels like tbfc-holiday-2026.thm (domain names) into numbers like 10.10.87.42 (IP addresses). Machines only understand IP addresses, so DNS resolution is very important - it happens every time you open any website.

<img width="831" height="419" alt="image" src="https://github.com/user-attachments/assets/20626082-ab74-445d-98c8-1cefcf7764f6" />

Requests and Responses<br>
Once your browser locates the website's IP address, it connects to it. Both your browser and billions of websites worldwide follow the rules of HTTP (Hypertext Transfer Protocol). By these rules, your browser starts with a request, such as "give me the /confirm page". The website then finds the page on its server and creates a response: the HTML, CSS, and JavaScript for that page. In summary, the whole process looks like this:

1. You open the URL, such as https://tbfc-holiday-2026.thm/confirm
2. Your browser resolves tbfc-holiday-2026.thm to 10.10.87.42 IP
3. Your browser connects to the resolved IP address
4. Your browser gets the page from the URL: /confirm
5. Your browser requests the page via the HTTP protocol
6. The website responds to you with the web page content

<img width="602" height="610" alt="image" src="https://github.com/user-attachments/assets/155c604b-4358-4bb9-b565-acb284562d8c" />

Note that HTTPS is a secure version of the same HTTP protocol. The requests and responses over HTTPS work the same, but the traffic between you and the server is encrypted, so no one can spy on your or the server's data.

Digging Deeper Into HTTP<br>
When anyone in Wareville opened the web page, their browser made an HTTP GET request to the phishing web server. Once they clicked "Claim My Gift", their browser made another request, a POST, sending their data to the same server. Request methods are a key part of HTTP that tell the server what you want to do, such as:

- GET: Used when you simply open the page in a web browser
- POST: Used when you log in, send a form, add a comment, etc.
- DELETE: Used when you want to delete a comment, user, etc.
- And many other methods

<img width="841" height="524" alt="image" src="https://github.com/user-attachments/assets/d2d050e5-24c9-4ead-a896-f692541635b3" />

Together with the requested page and HTTP method, your browser sends headers, specific lines that clarify the request. For example, the User-Agent header describes your browser and OS. In response, the server sends the data, its own headers, and a status code. For example, 200 means OK, and 404 means Not Found. Status codes are important to understand whether a user logged in successfully or not, and even to monitor for cyber attacks (as you will see in the next days).

