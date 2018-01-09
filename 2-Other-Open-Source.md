<table>
<tr><td colspan="4" style="text-align:center"><H2>Federated and Centralized Open Source</H2></td></tr>
  <tr><td><b>Application (notes)</b></td>
  <td><b>Platforms</b></td>
  <td><b>Communication types</b></td>
  <td><b>Websites</b></td></tr>

<tr>
  <td><img src="images/checkmark.gif"><img src="images/checkmark.gif"><a name="signal" href="https://www.signal.org">Signal</a></td>
  <td>Android (<a href="https://signal.org/android/apk/">Direct APK download</a>), iPhone, Desktop</td>
  <td>Text, voice, video, files, images</td>
  <td><a href="https://github.com/WhisperSystems">Source Code</a>, <a href="https://www.signal.org/docs/">Technical docs</a></td>
</tr>
<tr><td colspan="4">
Requires a phone number to register
<blockquote>
What the server sees:[1]<br>
- The phone number used for your registration.<br>
- SHA-2 Hashes of your contacts' telephone numbers to check for a match. OWS claims
  to delete this as soon as it is no longer needed.<br>
<br>
What Signal claims to keep:<br>
- The day you first joined the service<br>
- The last day you used it.<br>
<br>
Disadvantages:<br>
- People must know your phone number. It is possible to register a burner number or
  a VOIP number, but this is an advanced-use case.
</blockquote>
<br>
My verdict: Best SMS replacement app<br>
This app may be the easiest to convince other people to use. However it requires the use of your phone number as an identifier, so if you are not comfortable giving some people your phone number there are better options to communicate with them.
</td></tr>

<tr>
  <td><img src="images/checkmark.gif"><img src="images/checkmark.gif"><a name="xmpp" href="https://xmpp.org">XMPP</a> (with <a href="https://wiki.xmpp.org/web/OTR">OTR</a> or OMEMO)</td>
  <td>Linux, Windows, MacOS, Android, iOS</td>
  <td>Text, group chat</td>
  <td><a href="https://xmpp.org/getting-started/">Getting Started</a></td>
</tr>
<tr><td colspan="4">
<a href="https://otr.cypherpunks.ca/software.php">OTR clients</a><br>
OMEMO Clients:<br>
<ul>
  <li>Android- <a href="https://conversations.im/">Conversations</a></li>
  <li>iOS- <a href="https://chatsecure.org/">ChatSecure</a></li>
  <li>Linux and Windows- <a href="https://gajim.org/">Gajim</a> with <a href="https://dev.gajim.org/gajim/gajim-plugins/wikis/OmemoGajimPlugin">OmemoGajimPlugin</a></li>
  <li>Linux- <a href="https://www.pidgin.im/">Pidgin</a> with <a href="https://github.com/gkdr/lurch">lurch</a></li>
  <li>MacOS- <a href="https://adium.im/">Adium</a> with <a href="https://github.com/shtrom/Lurch4Adium">Lurch4Adium</a></li>
</ul>
<blockquote>
What the server sees:[1]<br>
- Your plaintext chats unless you use encryption such as OTR, PGP, or OMEMO.<br>
- Your contact list is saved to the server in plaintext<br>
- Precise time you logged in or out<br>
- Precise time you sent any messages to a contact and what messages they send you.<br>
- Whether you are online or not, and your status.<br>
- Who you contacted, when, and how frequently.<br>
- SHA-1 hash of your password. Improperly configured servers may store passwords in plaintext.
</blockquote>
Excellent <a href="documents/OMEMO__Cryptographic_Analysis___Report__for__Pacific_Research_Alliance.pdf">cryptographic analysis</a><br>
<br>
My verdict: The best option for a wide base of users.<br>
XMPP is a protocol, and clients are built on top of that so there are many options across all platforms which will help adoptability.<br>
One drawback is the clients are all different so there is a lack of consistency in experience and features across platforms.
</td></tr>

<tr>
  <td><img src="images/checkmark.gif"><img src="images/checkmark.gif"><a name="keybase" href="https://www.keybase.io">Keybase.io</a></td>
  <td><a href="https://keybase.io/download">Android, iOS, MacOS, Windows, Linux</a></td>
  <td>Text, group chat, file sharing</td>
  <td><a href="https://github.com/keybase">Source code</a></td>
</tr>
<tr><td colspan="4">
  You can also verify other website identities, GPG keys, domains, etc that you own.<br>
  <br>
  My verdict: Great for chat and other uses<br>
  Keybase has several unique features, which now also includes secured personal and group file storage and sharing and encrypted git.  It is also very easy for someone new to PGP to create a new key for themselves.
</td></tr>

<tr>
  <td><img src="images/checkmark.gif"><img src="images/checkmark.gif"><a name="riot" href="https://about.riot.im">Riot/Matrix</a></td>
  <td><a href="https://about.riot.im/downloads/">Android, iOS, Linux, Mac, Windows, Web</a></td>
  <td>Text, voice, video, file sharing</td>
  <td><a href="https://github.com/vector-im">Source code</a></td>
</tr>
<tr><td colspan="4">
Riot <a href="https://about.riot.im/security/">Security</a> (E2EE still in beta)<br>
  The web app can be used over Tor (thanks lwinch2006)<br>
  <br>
  My verdict: Great social platform<br>
  Riot/Matrix is a great way to meet new people, and with E2EE (in beta) for individual and group chats it offers a way to go dark for private conversations.<br>
  E2EE is still in the works and takes a bit of manual effort to get setup in chats, but that should be improving with time.
</td></tr>

<tr>
  <td><img src="images/checkmark.gif"><img src="images/checkmark.gif"><a href="https://trac.torproject.org/projects/tor/wiki/doc/TorMessenger">Tor Messenger</a></td>
  <td>Linux, Windows, MacOS</td>
  <td>Text</td>
  <td></td>
</tr>
<tr><td colspan="4">
Connect via multiple OTR protocols (IRC, XMPP, Google Talk, etc.)<br>
**Please note that Tor Messenger is still in beta.**
</td></tr>

<tr>
  <td><img src="images/checkmark.gif"><a href="http://www.kontalk.org">Kontalk (XMPP)</a></td>
  <td><a href="https://github.com/kontalk/androidclient/releases">Android</a> (does not require Google Play), <a href="https://github.com/kontalk/desktopclient-java/releases">Java</a></td>
  <td>text</td>
  <td><a href="https://github.com/kontalk/desktopclient-java">Java Client source</a>,<br>
    <a href="https://github.com/kontalk/androidclient">Android client source</a></td>
</tr>
<tr><td colspan="4">
  Pros:<br>
    On F-Droid<br>
    Not dependent on Google play services<br>
  Cons:<br>
    People have to know your phone#
</td></tr>

<tr>
  <td><img src="images/checkmark.gif"><a href="http://retroshare.net">RetroShare</a></td>
  <td><a href="http://retroshare.net/downloads.html">Windows, Mac, Linux</a></td>
  <td>Text, voice, video, email, file sharing</td>
  <td><a href="https://github.com/RetroShare/RetroShare">Source code</a></td>
</tr>
<tr><td colspan="4">
<blockquote>
What is leaked to the world when using the DHT.[1]<br>
- Your IP address.<br>
- The IP addresses that you are connecting to.<br>
Optionally, Retroshare may be configured to tunnel through I2P or Tor
with friend finding turned off to function as a true darknet. This
however, is slow, unreliable, high-latency, and very difficult to set up.<br>
<br>
- Retroshare may appear to use PGP, but what actually seems to be
happening under the hood is that it's using the RSA keys to sign
ephemeral keys which are then used to establish connections to your
friends via perfect forward secrecy. The PGP parts of it look like they
are used only for certifying and authentication, and are not used to
encrypt the data.<br>
<br>
- Certificate authorities are not used, the networks are fully
friend-to-friend. This is markedly different from peer-to-peer because
it is expected in a friend-to-friend network, you already know, and
already trust the people you will be connecting and routing for. This is
a VERY important distinction in the differences between peer-to-peer and
friend to friend.<br>
<br>
- Key signing or setting up a PGP web of trust model is in some cases
mandatory.<br>
<br>
- Retroshare is difficult to set up for the average user. Every user on
the Retroshare network MUST know how to port forward or the friend
lookup will not function.<br>
<br>
- Because it is assumed you already trust the people that you will be
using retroshare to connect to, Retroshare makes no effort to disguise
or hide your IP address from them. In fact, if your IP address changes,
they will get a warning message.<br>

- When operating through the regular Internet, it looks like Retroshare
uses a Distributed Hash Table for IP address lookups and friend finding.
If this is correct this may present a source of metadata leakage. I will
need to look into this some more and find out how it works, because I
don't want to spread F-U-D.<br>
<br>
- Retroshare *can be made to* go over I2P, but doing so is very slow and
requires configuration of the I2P Router. You will need to set up your
own tunnels. The documentation for this is a little bit sparse and some
of it is in Spanish. You may need to do a bit of experimentation before
it works. During this time on I2P, friend finding and the DHT can be
turned off, and in this case, Retroshare will function as a true Darknet
which will allow for TLS-secured traffic to be wrapped up within I2P's
native encryption functions. But this is extremely slow and difficult.<br>
<br>
- Retroshare is loaded with features and probably hands down has the
most features of any instant messaging bundle. It is VERY good at
distributing large files among friends who trust each other.<br>
<br>
- Retroshare's trust model is transitory. Friends-of-friends have a
certain amount of privilege in some areas. For the rest, a lot of it
uses the PGP web of trust.<br>
<br>
- The code base has not recently been audited (if ever?). This is the
same situation with I2P, where the weak link might be the client
software and not the protocol.<br>
<br>
- If your Retroshare private key is stolen, although technically you
have perfect forward secrecy with TLS, the problem with Retroshare tends
to be that much of the content on the network is distributed among your
friends. It can be difficult to take back down once. So, for instance,
let us say that Alice, Bob, Charlie and Daniel start posting on a
Retroshare messageboard that is private to them. Sometime later, Mallory
steals Alice's plaintext private key. Even if she does not have Alice's
computer, she can still impersonate Alice to Bob, Charlie and Daniel,
and re-synchronize her 'copy' of the messageboard with theirs and see
all of their would-be private communications. If Alice sent movie.mov to
Charlie, and Charlie sent it to Bob, even if Charlie moved movie.mov
out of his share, Mallory can use Alice's private key to impersonate
Alice and re-download movie.mov from Bob instead.<br>
<br>
- The more friends you have on your Retroshare network, the more routing
your computer must do and the more bandwidth and processing power the
program will need to function comfortably.<br>
<br>
- There is a commandline version of Retroshare that is intended to be
used as a retroshare server. I have never used it, so I cannot comment
on it.
</blockquote>
</td></tr>

<tr>
  <td><img src="images/x.gif"><a href="https://wire.com">Wire</a></td>
  <td>Android, iOS, MacOS, Windows, Linux, Web</td>
  <td>Text, voice, video</td>
  <td><a href="https://github.com/wireapp">Source code</a></td>
</tr>
<tr><td colspan="4">
<a href="https://medium.com/@wireapp/open-sourcing-wire-server-code-ef7866a731d5">Server code open sourced</a><br>
<a href="https://crysp.uwaterloo.ca/opinion/wire/">CrySP Wire analysis</a>:
<ul>
  <li>Wire client sends the unencrypted, unhashed password to the central server over TLS, the server hashes the plaintext password with scrypt, and the hash is compared to the hash stored by the server.		This process leaks the user's password to the central server; the server operators (or anyone who compromises the server) could log all of the plaintext passwords as users authenticate.</li>
  <li>The desktop application is implemented as a packaged web application</li>
</ul>
<blockquote>
What the server sees and may save:[1]<br>
- Your contact list is saved to the server in plaintext.<br>
- Who you talk to, when, and for how long.
</blockquote>
Massive battery usage- even when not actively being used:<br>
<img src="images/wire_battery.png">
</td></tr>

<tr>
  <td><img src="images/checkmark.gif"><a href="https://www.surespot.me">Surespot</a></td>
  <td>Android, iOS</td>
  <td>Text, voice, images</td>
  <td><a href="https://github.com/surespot">Source code</a></td>
</tr>
<tr><td colspan="4">
Development seems to have ceased in May 2017.<br>
<a href="https://www.surespot.me/documents/threat.html">Data and threat analysis</a>
</td></tr>
</table>