<table>
<tr><td colspan="4" style="text-align:center"><H2>Federated or Centralized Closed Source</H2></td></tr>
  <tr><td><b>Application (notes)</b></td>
  <td><b>Platforms</b></td>
  <td><b>Communication types</b></td>
  <td><b>Websites</b></td></tr>

<tr>
  <td><img src="images/checkmark.gif"><img src="images/checkmark.gif"><a name="threema" href="https://threema.ch">Threema</a></td>
  <td>iOS, Android, Windows Phone, Web</td>
  <td>Text, group chat, voice, files</td>
  <td><a href="https://threema.ch/press-files/cryptography_whitepaper.pdf">Cryptography Whitepaper</a></td>
</tr>
<tr><td colspan="4">
Country of origin: Switzerland<br>
Threema is very easy to setup and use.  Linking to an email or phone number is totally optional. 
To add a contact you need to acquire their Threema ID via a separate channel, search your contacts list for a match,
 or scan their fingerprint QR code in person.  These three methods attach 3 levels of "verification" 
to your contacts:
<ul>
<li>Red- Anonymous (added manually)</li>
<li>Yellow- Matches a contact in your address book</li>
<li>Green- QR code scanned in person</li>
</ul>
This is a nice feature so you can have and easily see different trust levels of your contacts.<br>
It is also very easy to create encrypted group chats with multiple contacts.  All individual and 
group chats will show up in the same list.<br>
Search feature in individual and group chats.<br>
Threema is <a href="https://threema.ch/en/faq/source_code">partially open source</a><br>
From the <a href="https://threema.ch/en/faq">FAQ</a>:
<blockquote cite="https://threema.ch/en/faq">
Which data gets stored at Threema?<br>
<br>
Using Threema ought to generate as little data on servers as possible – this is part of the concept.
For that reason, data like e.g. contacts or group chats are stored in a decentralized way on user
devices, instead of on a Threema server. Our servers assume the role of a switch; messages and data
get forwarded, but not permanently stored. Where there is no data, there is nothing to be accessed
or misused. However: without some kind of (temporary) data storage, there cannot be any asynchronous
communication. In the following we will explain what kind of data we store, how we store it and for
how long.<br>
<br>
Messages and group chats: As soon as a message has been successfully delivered to the recipient, it
is immediately deleted from the server. All messages and media are transmitted end-to-end encrypted
in Threema. This means: even if someone intercepted your message, it would be completely useless.
Only the intended recipient is able to decrypt and read a message.<br>
No contact lists are stored when synchronizing contacts: The email addresses and phone numbers from
your address book get anonymized (hashed) before they reach the server. Once the comparison is
finished, they are immediately deleted from the server.<br>
Key pairs are generated in a decentralized way on your device. Your private key is never known to
us, and therefore we cannot decrypt any message contents.<br>
Threema doesn't log who is communicating with whom (which Threema IDs are communicating).
</blockquote>
</td></tr>

<tr>
  <td><img src="images/checkmark.gif"><img src="images/checkmark.gif"><a name="eleet" href="https://eleet.im">Eleet</a></td>
  <td><a href="https://eleet.im/download/#tap-mobile">Android, iOS</a>, <a href="https://eleet.im/download/#tab-desktop">MacOS, Windows, Linux</a>, <a href="https://eleet.im/download/#tap-web">Web</a></td>
  <td>Text, group chat, photos, videos, audio files</td>
  <td></td>
</tr>
<tr><td colspan="4">
Country of origin: Scotland, UK<br>
Eleet is very easy to setup and there is no requirement for an email or phone number.  To add a contact 
you need to acquire their Eleet ID or scan their QR code.  In chats you can see an indicator when someone is typing. 
Encrypted group chats are very easy to create.  Group chats have the option to be anonymous (where 
you will not see anyone's ID only their nickname), and/or temporary where the group chat will be deleted 
from everyone's device at a specified time.<br>
One very nice feature is the ability to create private IDs, which are in addition to your primary ID. 
These private IDs are not linked in any way to your primary one.  Each private ID has a separate list 
of contacts and chats, and they are all accessible without needing to log in and out.<br>
The desktop clients will sync up all messages so you can transition between devices and see all messages.
</td></tr>

<tr>
  <td><img src="images/checkmark.gif"><a name="wickrme" href="https://www.wickr.com/personal">Wickr Me</a></td>
  <td><a href="https://me-download.wickr.com/#/version/me">Android, iOS, MacOS, Windows, Ubuntu</a></td>
  <td>Text, group chat, video, files</td>
  <td><a href="https://github.com/WickrInc/wickr-crypto-c">Secure Messaging Protocol source</a></td>
</tr>
<tr><td colspan="4">
Country of origin: USA<br>
Partially open source (cypto protocol only)<br>
WickrMe synchronizes your chats across all your devices.<br>
There are not many unique features, but as a basic chat client it works very well.<br>
Conversations expire after a set time or can be set to erase once read.
</td></tr>

<tr>
  <td><img src="images/checkmark.gif"><a href="https://www.vipole.com">VIPole</a></td>
  <td><a href="https://www.vipole.com/en/download">Android, iOS, Mac, Windows, Linux</a></td>
  <td>Text, files, photos, video, location, contacts, audio</td>
  <td><a href="https://www.vipole.com/en/security/encryption">Encryption</a></td>
</tr>
<tr><td colspan="4">
Country of origin: UK<br>
This is a very nice multi-device application that will sync your content across all devices.  There are several tiers of features for use by individuals, teams or enterprises.  The individual free tier is very nice, unfortunately it is missing locally encrypted database and sent message editing.  The $5.99/month package adds these features.<br>
Also included are online saving of notes, passwords, files and a calendar.
</td></tr>

<tr>
  <td><img src="images/checkmark.gif"><a href="https://hoccer.com">Hoccer</a></td>
  <td><a href="https://hoccer.com/#section-download">Android, iOS</a></td>
  <td>Text, file sharing</td>
  <td><a href="https://hoccer.com/faq/">FAQ</a></td>
</tr>
<tr><td colspan="4">
Country of origin: Germany<br>
Only works on a single device
</td></tr>

<tr>
  <td><img src="images/checkmark.gif"><a href="https://www.sims.me">SIMSme</a></td>
  <td><a href="https://www.sims.me/en#Download">Android, iOS</a></td>
  <td>Text, group chat, images, videos, location, contacts</td>
  <td><a href="https://www.sims.me/data-protection">Data Protection</a></td>
</tr>
<tr><td colspan="4">
Country of origin: Germany<br>
Developed by the Deutsche Post, servers are located in Germany<br>
The SIMSme encryption key is tied to the phone and cannot be transfered to another.  Requires a phone number to register.<br>
Invite contacts based on their phone number.  SIMSme checks your address book for existing registered users.<br>
Three levels of contact trust- High, Medium and Low.<br>
Self destructing messages.<br>
It gives an error on Android without Google Play Services that it won't run, but it seems to work.
</td></tr>

<tr>
  <td><img src="images/checkmark.gif"><a href="https://www.gdata.de/mobile">GDATA Secure Chat</a></td>
  <td>Android</td>
  <td>Text, voice, photos</td>
  <td></td>
</tr>
<tr><td colspan="4">
Country of origin: Germany<br>
This is an SMS app with encryption between Secure Chat users.  Requires Google Play Services so I am unable to test it.  There is a version on Amazon App Store but it is from 2015.
</td></tr>

<tr>
  <td><img src="images/x.gif"><a href="https://www.goldenfrog.com/cyphr">Goldenfrog Cypher</a></td>
  <td>Android, iOS</td>
  <td>Text, group chat, pictures</td>
  <td><a href="https://www.goldenfrog.com/cyphr/how-cyphr-works">How Cypher Works</a></td>
</tr>
<tr><td colspan="4">
Country of origin: Switzerland<br>
Servers based in Switzerland are only used as temporary location for messages until they are delivered to the recipient. Minimal meta data is known.<br>
Registration requires an email address which is used as your account ID which other people must search for.  I would like to see this changed so your email is hidden and you can search for others by their display name.<br>
Fairly basic messenger app, and last update was in March 2017 for Android so I am not sure how much this is being worked on.  The forum has very infrequent posts and there were no blog posts on the website dedicated to this app.<br>
Multi device sync does seem to work with Android and the web app.  How do they accomplish that?<br>
Update: December 2017: Golden Frog has no plans to provide further updates, so any improvements I would like to see do not look like they will happen.  As it is now, since your email address is your ID I do not consider this a secure application.<br>
<br>
My Verdict:<br>
Without any further updates this application is only useful to communicate with anyone you trust to know your email address.
</td></tr>

<tr>
  <td><img src="images/x.gif"><a name="telegram" href="https://telegram.org">Telegram</a> (E2EE only in secret chats)</td>
  <td><a href="https://telegram.org/apps">Android, iOS, Windows, MacOS, web</a></td>
  <td>Text, voice, file sharing</td>
  <td><a href="https://telegram.org/faq#q-how-secure-is-telegram">Security</a></td>
</tr>
<tr><td colspan="4">
Country of origin: Russia, now Dubai<br>
<br>
Telegram channels are monitored by Telegram and government authorities. Telegram <a href="https://www.recode.net/2017/12/30/16833542/telegram-iran-demostrations-messaging-protests-pavel-durov">shuts down a public channel</a> then <a href="https://www.dailydot.com/debug/iran-protests-telegram-instagram-apps/">Iran shuts off access to Telegram</a><br>
The CEO of Telegram shows an unwillingness to consider that encrypting communications may actually preserve freedom of speech:<br>
<a href="https://twitter.com/durov/status/947208697188581381?s=17"><img src="images/telegram_tweet.png"></a>
<br>
<a href="https://core.telegram.org/mtproto">MTProto protocol</a>: This is a roll-your-own protocol by Telegram (not a good idea).  All traffic is encrypted by MTProto Part I encryption, but this is only between the client device and the server.  Only secret chats are encrypted end to end using MTProto Part II.<br>
<br>
<a href="https://telegram.org/privacy#2-storing-data">Data storage</a>:
<ul>
  <li>Telegram stores regular cloud chats encrypted on their servers but they control all the encryption keys.</li>
  <li>All your contacts' phone numbers and names are stored on their servers.</li>
</ul>
<br>
On the CCA (in)security of MTProto<br>
Jakob Jakobsen and Claudio Orlandi (Spring 2015)<br>
<a href="https://eprint.iacr.org/2015/1177.pdf">https://eprint.iacr.org/2015/1177.pdf</a><br>
<br>
Security Analysis of the Telegram IM<br>
Tomas Susanka (January 2017)<br>
<a href="https://www.susanka.eu/files/master-thesis-final.pdf">https://www.susanka.eu/files/master-thesis-final.pdf</a><br>
<br>
Security Analysis of Telegram<br>
Hayk Saribekyan, Akaki Margvelashvili (May 2017)<br>
<a href="https://courses.csail.mit.edu/6.857/2017/project/19.pdf">https://courses.csail.mit.edu/6.857/2017/project/19.pdf</a><br>
<br>
<blockquote>
Metadata leakage:[1]<br>
- When you are online or not or whether the application is running or not is
  publicly viewable.<br>
- Who you talk to, when, and the precise time you send a message, and how frequently
  is publicly viewable via commandline tools.<br>
- If an attacker knows your phone number, the attacker will be able to silently log
  your Telegram activity without you knowing about it or being informed they have you
  as a contact.<br>
<br>
Stalking via Telegram through the use of Commandline Tools (Flisback, Ola, updated 2015,
  December 16th)<br>
<a href="https://oflisback.github.io/telegram-stalking/">https://oflisback.github.io/telegram-stalking/</a><br>
<br>
Contact Theft through Telegram, Paragraph 9 and 10.<br>
"Operational Telegram"  "The Grugq (assumed name" (Posted November 18th, 2015)<br>
<a href="https://medium.com/@thegrugq/operational-telegram-cbbaadb9013a#.a62knhv8x">https://medium.com/@thegrugq/operational-telegram-cbbaadb9013a#.a62knhv8x</a><br>
<br>
A practical Analysis of the Telegram Messaging Protocol<br>
Jakobsen, Jakob B. (Published September 2015)<br>
<a href="http://cs.au.dk/~jakjak/master-thesis.pdf">http://cs.au.dk/~jakjak/master-thesis.pdf</a>
</blockquote>
<br>
My verdict: Too many problems with the protocol and data storage!<br>
There are many issues with the protocol as shown by the referenced papers above.  Rolling your own crypto is hard and MTProto has many problems.<br>
Also all your phone contacts are stored on their servers, and non-secret chats are accessible to Telegram.
</td></tr>

<tr>
  <td><img src="images/x.gif"><a href="https://www.viber.com">Viber</a></td>
  <td>Android, iOS, Mac, Windows, Linux</td>
  <td>Text, group messaging, voice and video calls, photos</td>
  <td><a href="https://support.viber.com">Support</a>,<br>
  <a href="https://www.viber.com/security-overview">Security Overview</a></td>
</tr>
<tr><td colspan="4">
Thanks to "C" for pointing out Viber really is E2EE.  They don't mention that specifically on their main page, you have to go to their support site to read about it.<br>
Requires a phone number to register, add contacts using their phone number.<br>
Custom protocol- from the security overview:
<blockquote>
Viber’s protocol uses the same concepts of the “double ratchet” protocol used in
Open Whisper Systems Signal application, however, Viber’s implementation was
developed from scratch and does not share Signal’s source code.
</blockquote>
</td></tr>

<tr>
  <td><img src="images/x.gif"><a href="https://getconfide.com">Confide</a></td>
  <td><a href="https://getconfide.com/download">Android, iOS, Mac, Windows</a></td>
  <td>Text, group messaging, voice and video messages, file sharing</td>
  <td><a href="https://getconfide.com/faq">FAQ</a>,<br>
  <a href="https://static.getconfide.com/audits/Confide-PT_A4.ENG.0001.02.pdf">Security Audit</a></td>
</tr>
<tr><td colspan="4">
Messages are destroyed after they are read
<blockquote>
Information provided by "C":<br>
<a href="https://www.wired.com/2017/03/confide-security-holes/">That Encrypted Chat App the White House Liked? Full of Holes</a><br>
Which links to: <a href="https://blog.quarkslab.com/make-confide-great-again-no-we-cannot.html">Make Confide great again? No, we cannot</a>
</blockquote>
<br>
My verdict: Stay Away!<br>
It is very concerning that such lax security practices (weak password rules, no message authentication or integrity validation) were allowed to be a part of the design in the first place.<br>
Also the desktop clients are written in JavaScript which is easily modified to bypass security checks.<br>
Did they fix these issues?  Maybe but without open code to inspect we cannot know.  
</td></tr>

</table>