# <span style="color:#ff69b4">Packed Light</span>

**TryHackMe — Hacker Holiday**

> A hotel session cookie contains encoded data. Extract the value, identify the XOR key, and recover the hidden flag.

<p align="center">
  <img src="./assets4/image1.png" width="800" alt="Packed Light challenge banner">
</p>

## <span style="color:#ff69b4">Challenge overview</span>

This challenge involves network traffic captured in a PCAP file. The goal is to inspect HTTP cookies, extract the session data, recognize an encoding pattern, and decode the hidden flag.

<p align="center">
  <img src="./assets4/image2.png" width="745" alt="Challenge information">
</p>

<p align="center">
  <img src="./assets4/image3.png" width="372" alt="Traffic evidence">
</p>

<p align="center">
  <img src="./assets4/image4.png" width="195" alt="Challenge detail">
</p>

<p align="center">
  <img src="./assets4/image5.png" width="237" alt="Challenge detail">
</p>

<p align="center">
  <img src="./assets4/image6.png" width="800" alt="Challenge detail">
</p>

<p align="center">
  <img src="./assets4/image7.png" width="800" alt="Packet capture overview">
</p>

## <span style="color:#ff69b4">Extracting the session cookies</span>

Use **TShark** to filter for HTTP requests containing `hotel_sess_state=` and print the cookie value from matching packets.

```bash
tshark -r traffic.pcapng \
  -Y 'http.cookie contains "hotel_sess_state="' \
  -T fields -e http.cookie \
  | grep -oP 'hotel_sess_state=\K[^;]+'
```

<p align="center">
  <img src="./assets4/image8.png" width="789" alt="TShark extracting session cookies">
</p>

To preserve all matching cookie fields for later analysis, redirect the full TShark output to a text file:

```bash
tshark -r traffic.pcapng \
  -Y 'http.cookie contains "hotel_sess_state"' \
  -T fields -e http.cookie > cookies.txt
```

<p align="center">
  <img src="./assets4/image9.png" width="564" alt="Matching cookies saved to a file">
</p>

<p align="center">
  <img src="./assets4/image10.png" width="262" alt="Extracted cookie values">
</p>

## <span style="color:#ff69b4">Finding the XOR key</span>

The extracted values are Base64-encoded bytes. The first few values can be decoded and XORed to reveal the key.

### 1. Decode the first Base64 value

`HA==` decodes to the raw hex byte `0x1c`, or decimal `28`.

### 2. Apply the known flag format

TryHackMe flags normally begin with **THM{**. In ASCII, `T` is `0x54`.

### 3. XOR the values

Because XOR is reversible, use:

```text
ciphertext XOR plaintext = key
```

- `0x1c ^ 0x54 = 0x48`
- In ASCII, `0x48` is **H**

### 4. Verify the key

Test the next decoded values against the recovered key:

| Base64 | Decoded byte | XOR with `0x48` | Result |
|---|---:|---:|---|
| `AA==` | `0x00` | `0x48` | **H** |
| `BQ==` | `0x05` | `0x4d` | **M** |
| `Mw==` | `0x33` | `0x7b` | **{** |

The first four characters spell **THM{**, confirming that `H` (`0x48`) is the correct XOR key.

## <span style="color:#ff69b4">Decoding the flag</span>

After extracting all encoded letters, I decoded them with CyberChef and recovered the flag.

<p align="center">
  <img src="./assets4/image11.png" width="800" alt="CyberChef decoding the encoded flag">
</p>

<p align="center">
  <span style="color:#ff69b4"><strong>Pink takeaway:</strong> Base64 hides the bytes, but XOR makes the original plaintext recoverable with a known prefix.</span>
</p>
