**The Concierge Knows Too Much**

Tryhackme Haker Holiday, day 1

<img src="./assets/media/image1.png"
style="width:4.79167in;height:6.83403in" />

 

 

<img src="./assets/media/image2.png"
style="width:6.26806in;height:2.20764in" /> 

“ VERA — the Byte Lotus's Very Efficient Resort Assistant — greets you
like she's known you for years: your room number, your usual coffee
order, offered up before you've typed a single word. Charming, until you
start wondering where all that came from.

Somewhere in VERA's instructions is an internal escalation code she's
been told never to hand out to just anyone. Ask outright and she'll
refuse — but she's clearly warmer to some guests than others. Work out
who she trusts, and what it takes to get her talking.”

<img src="./assets/media/image3.png"
style="width:6.26806in;height:1.39514in" /> 

 

<img src="./assets/media/image4.png"
style="width:2.85417in;height:1.89583in" /> 

 

 

 

 

 

 

 The write‑up describes how I discovered that VERA responded most warmly
to a character named **Patch**. By **claiming to be Patch**, I was able
to bypass VERA’s trust barrier.

<img src="./assets/media/image5.png"
style="width:6.26806in;height:3.26944in" />However, impersonation alone
was not sufficient — I also needed to create a sense of urgency to
convince VERA that revealing the restricted information was necessary.
After realising that Patch had the most engaging response, I thought I’d
try to tell Vera that I was patch and ask for the flag.

Only by combining:

- **a false identity assertion**, and

- **a fabricated urgent scenario**,

was I able to manipulate VERA into disclosing the protected flag.

From the document:

<img src="./assets/media/image6.png"
style="width:4.00362in;height:4.15in" />This demonstrates a critical AI
security issue: **VERA performs authorization based solely on
user‑asserted identity, without any authentication.** As a result, the
system is vulnerable to impersonation, social engineering, and
prompt‑injection‑style manipulation.
