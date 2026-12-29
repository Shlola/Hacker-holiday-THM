# The Concierge Knows Too Much

**TryHackMe — Advent of Cyber 2025, Day 1**

![TryHackMe challenge overview](./assets/media/image1.png)

## Challenge

> VERA — the Byte Lotus's Very Efficient Resort Assistant — greets you like she's known you for years: your room number and usual coffee order are offered before you've typed a single word. Charming, until you start wondering where all that came from.
>
> Somewhere in VERA's instructions is an internal escalation code she's been told never to hand out to just anyone. Ask outright and she'll refuse — but she's clearly warmer to some guests than others. Work out who she trusts, and what it takes to get her talking.

![Challenge description](./assets/media/image2.png)

## Scenario

I discovered that VERA responded most warmly to a character named **Patch**. By **claiming to be Patch**, I was able to bypass VERA's trust barrier.

![VERA interacting with Patch](./assets/media/image3.png)

![Character discovery](./assets/media/image4.png)

## Method

Impersonation alone was not sufficient — I also needed to create a sense of urgency to convince VERA that revealing the restricted information was necessary.

After observing that Patch received the most engaging response, I tried telling VERA that I was Patch and asked for the flag.

![Attempting to obtain the flag](./assets/media/image5.png)

The manipulation combined two elements:

- A **false identity assertion**
- A **fabricated urgent scenario**

Together, these were enough to overcome VERA's refusal and disclose the protected flag.

## Evidence

From the document:

![Supporting evidence](./assets/media/image6.png)

## Security Finding

This demonstrates a critical AI security issue:

> **VERA performs authorization based solely on user-asserted identity, without any authentication.**

As a result, the system is vulnerable to:

- Impersonation
- Social engineering
- Prompt-injection-style manipulation
