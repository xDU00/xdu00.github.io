---
title: "Writeup challenge Ghost Ship Securinets TEK-UP friendly CTF 2026"
published: 2026-12-19
cover: "./img/ghost-ship/ghost-ship.png"
description: "Writeup for my ghost-ship stego challenge: a decoy in the red LSBs, a key in the PNG metadata, and the real flag in the green LSBs read column by column."
tags: [CTF, Steganography, LSB, zsteg, PNG, XOR]
category: CTF Write-ups
draft: false
---

> A fishing crew snapped a photo of a ship flying the Jolly Roger off an uncharted coast, then the harbour master swore the picture was just a picture. The captain thinks otherwise. Find what the ship is hiding.

This is a medium stego challenge I wrote. You get one PNG and nothing else.

![The challenge image](./img/ghostship/image-viewer.png)

It's a plain 1758×744 photo with nothing visible in it. (The images on this page are recompressed by my blog, so grab the original PNG if you want to follow along.)

## Metadata first

I always check metadata before looking at pixels. Aperi'Solve's exiftool panel shows two text chunks:

![exiftool output](./img/ghostship/exiftool.png)

`Comment` is just flavour text. `Description` ends in `=`, which almost always means Base64:

![Decoding the Description field](./img/ghostship/key-base64.png)

That gives `n1ght`. There's nothing to use it on yet, so I put it aside.

## The decoy

Next, zsteg:

```
$ zsteg ghost-ship.png
meta Comment        .. text: "ship spotted off the coast"
meta Description    .. text: "bjFnaHQ="
b1,r,lsb,xy         .. text: "nothing_here_keep_looking"
b1,rgb,msb,xy       .. file: OpenPGP Secret Key
...
```

The red-channel LSBs say `nothing_here_keep_looking`. That's the decoy, and plenty of people stop here. The other lines ("OpenPGP Secret Key", short random strings) are false positives from natural noise.

The useful hint is the `xy` at the end of every line. That's the order zsteg walks the pixels in: **row by row**. Nothing forces a hider to write that way.

## Reading it the other way

![Row-major vs column-major](./img/ghost-ship/read-order.png)

If the data was written **column by column**, reading it row by row turns it into noise. zsteg calls column order `yx`, and only tries it with `-a`. Pulling the green channel that way:

```
$ zsteg -E b1,g,lsb,yx ghost-ship.png | head -c 40 | xxd
00000000: 0000 0024 3d54 041d 0607 5f02 1c07 155d  ...$=T...._....]
00000010: 520a 2b06 0003 5b07 3101 0937 0006 0238  R.+...[.1..7...8
00000020: 0044 1c00 1d58 1a13                      .D...X..
```

It still isn't readable, but now it has structure. `00 00 00 24` is a length (36), followed by 36 bytes of what looks like random data. A clean length header in front of noise means encrypted data, and we already have a key.

## XOR

Take the 36 bytes after the length header and XOR them with the key. In CyberChef, setting the key type to **BASE64** and pasting `bjFnaHQ=` directly avoids typos:

![XOR with the key gives the flag](./img/ghostship/xor-flag.png)

A trailing space after `n1ght` was enough to break it the first time I tried: the first five letters came out right and the rest was garbage. Using BASE64 mode avoids that.

## Solver

The whole thing in Python:

```python
import base64, sys
from PIL import Image

img = Image.open(sys.argv[1]); px = img.load(); W, H = img.size
key = base64.b64decode(img.info["Description"])                  # n1ght
bits = (px[x, y][1] & 1 for x in range(W) for y in range(H))     # green LSB, column by column

def take(n):
    out = bytearray()
    for _ in range(n):
        v = 0
        for _ in range(8):
            v = (v << 1) | next(bits)
        out.append(v)
    return bytes(out)

n = int.from_bytes(take(4), "big")
print(bytes(c ^ key[i % len(key)] for i, c in enumerate(take(n))).decode())
```

The trick is in the generator: `y` is the inner loop, so it walks down each column. Swap the loops and you're back to the decoy view.

**Flag:** `Securinets{l5b_h1d3s_0n_th3_h0r1z0n}`

## Takeaway

LSB has more settings than just which channel: the bit order and the pixel order matter too. When the tools say "nothing here", look at which settings they actually tried.
