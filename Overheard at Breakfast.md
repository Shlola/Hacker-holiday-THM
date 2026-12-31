**Overheard at Breakfast**

Two strangers. One conversation. One profile they never meant to reveal.

Unlike most CTf’s, because this is OSINT, I didn’t start with Nmap but
with looking at the file I was given.

The file has this screenshot of what looks like private conversation.
Which is strange, because how did t get there? But ok, let investigate.

There were 2 main voices:

1.  Ponzi

2.  Lambo

They are talking about social media, which then we lean 2 clues:

1.  Lambo uses a social media to update all his social media’s. That
    social is called something with a G....

2.  He uses an email <lambobytelotushotel@gmail.com>

<img src="./assets/media/image1.png"
style="width:6.26806in;height:4.16181in" />

A quick search online, gave a name of a social named Gravatar. Rom being
online, I know that to avoid (or try) vulnerabilities on user side,
developers hash the user’s id to hide it. But this social used a very
weak hash and we also have already a detail that might help us.

I used the command

Echo “email” -n \| md5sum

To hash the email address I found:

<img src="./assets/media/image2.png"
style="width:4.34436in;height:1.33352in" />

I pasted it at the end off the URL, and there is the user:

There is another hash on the web page:

<img src="./assets/media/image3.png"
style="width:4.93391in;height:4.08281in" />

I pasted it to Cyberchef and there is a flag, I was not hashed but
encoded using Base64. A very common tatic used today by attacker to hide
information.

<img src="./assets/media/image4.png"
style="width:6.26806in;height:3.3125in" />
