# Overheard at Breakfast

<div align="center">

**Two strangers. One conversation. One profile they never meant to reveal.**

</div>

> **Challenge type:** Open-Source Intelligence (OSINT)

Unlike most CTF challenges, this one did not begin with Nmap. Because it is an OSINT challenge, I started by examining the file provided.

## 1. Reviewing the Evidence

The file contains a screenshot of what appears to be a private conversation. It was unusual to find it in the challenge package, but it provided the first important clues.

There are two main voices in the conversation:

1. **Ponzi**
2. **Lambo**

The conversation mentions social media, revealing two useful clues:

- Lambo uses a service to synchronize his social media profiles.
- The email address associated with him is **lambobytelotushotel@gmail.com**.

<img src="./assets6/image1.png" alt="Conversation screenshot" />

## 2. Identifying the Service

A quick online search identified the service as **Gravatar**.

I also knew that applications commonly use hashes of a user's identifier to avoid exposing it directly. Gravatar uses a weak-enough identifier that can be reproduced when the source value is available.

## 3. Hashing the Email Address

I used the following command to hash the email address:

```bash
echo -n "lambobytelotushotel@gmail.com" | md5sum
```

<img src="./assets6/image2.png" alt="MD5 hash result" />

I appended the resulting hash to the Gravatar profile URL and found the associated user profile.

## 4. Finding the Hidden Flag

Another hash was displayed on the profile page:

<img src="./assets6/image3.png" alt="Hash found on the profile page" />

I decoded the value in CyberChef. It was not hashed, but encoded with **Base64**, a common technique for hiding information.

<img src="./assets6/image4.png" alt="Decoded flag result" />

---

<div align="center">

**Challenge completed**

</div>
