Packed Light

<img src="./assets/media/image1.png"
style="width:5.98in;height:1.93777in" />

<img src="./assets/media/image2.png"
style="width:4.6569in;height:1.21892in" />

<img src="./assets/media/image3.png"
style="width:2.32324in;height:1.33352in" />

<img src="./assets/media/image4.png"
style="width:1.21892in;height:2.20864in" />

<img src="./assets/media/image5.png"
style="width:1.47937in;height:0.40631in" />

<img src="./assets/media/image6.png"
style="width:6.26806in;height:0.72778in" />

<img src="./assets/media/image7.png"
style="width:6.26806in;height:5.37361in" />

1.  tshark -r traffic.pcapng -Y 'http.cookie contains
    "hotel_sess_state="' -T fields -e http.cookie \| grep -oP
    'hotel_sess_state=\K\[^;\]+'

<img src="./assets/media/image8.png"
style="width:4.928in;height:3.5767in" />

2.  tshark -r traffic.pcapng -Y 'http.cookie contains
    "hotel_sess_state"' -T fields -e http.cookie \> cookies.txt

<img src="./assets/media/image9.png"
style="width:3.52317in;height:4.28607in" />

<img src="./assets/media/image10.png"
style="width:1.6392in;height:3.91917in" />

Finding the key:

1.  **Decode the first Base64 value:** HA== decodes to the raw hex byte
    0x1c (decimal 28).

2.  **Use the known flag format:** Since this is a TryHackMe challenge,
    you know the flag almost certainly starts with **T** (THM{...}). In
    ASCII, T is 0x54.

3.  **XOR the two together:** Because XOR is reversible (ciphertext ⊕
    plaintext = key):

    - 0x1c ^ 0x54 = 0x48

    - In ASCII, 0x48 is **H**.

4.  **Verify on the next values:**

    - AA== (0x00) ^ 0x48 = 0x48 (**H**)

    - BQ== (0x05) ^ 0x48 = 0x4d (**M**)

    - Mw== (0x33) ^ 0x48 = 0x7b (**{**)

Since the first four characters spell **THM{**, you immediately confirm
H (0x48) is the right key.

After extracting the encoded letters, I used Cyber chef to decode it and
get the flag.

<img src="./assets/media/image11.png"
style="width:6.26806in;height:4.19028in" />
