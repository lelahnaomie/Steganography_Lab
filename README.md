WADF202 Lab 4: Steganography and Hidden Data Detection

Hands-on steganography work completed on Kali Linux in VirtualBox as part of the WADF202 Practical Laboratories course at ICDFA. Every step is documented with commands, hash values, screenshots and a written report so that another examiner can repeat the work.

**Author:** Lelah Nde Ide Naomie

## Goal

Understand how steganography hides data, hide a controlled evidence note inside a bitmap image, extract it, prove the result by hash, compare the original and the stego image, and test password recovery with a small wordlist. All work used the authorised lab carrier image and files created for this exercise.

## Environment and tools

Kali Linux in Oracle VirtualBox. Tools: Steghide 0.6.0, StegSeek 0.6, `xxd`, `strings`, `cmp`, `diff`, `md5sum`, `sha256sum`.

## Carrier image

| Property | Value |
| --- | --- |
| File | `tower_original_image_for_lab.bmp` |
| Type | PC bitmap, Windows 3.x format, 1365 x 2265 x 24, pixel data at offset 54 |
| Size | 9,277,494 bytes |
| MD5 | `7f77e02253d5ae6426c4d0c932325ae3` (matches the lecture slide) |
| SHA-256 | `6508bebb94bd8ec0833b9f85580cda4261d89632ddc89e7f9f7093b5e653c4db` |

The original is made read-only (`chmod a-w`) and all embedding uses a copy in a separate work folder.

## Folder layout

```
Lab4/
  original/    preserved carrier image
  work/        copy of carrier, secret.txt, stego images, my note
  extracted/   files extracted from the stego images
  wordlists/   lab4_wordlist.txt, my_wordlist.txt
  output/      hash records
```

## Method and results

### Parts B and C: secret file and embedding

`secret.txt` (179 bytes: full name, a controlled evidence message, and a statement that it was created for the ICDFA lab) was embedded with the lab password `1234`.

```bash
steghide embed -ef secret.txt -cf tower_original_image_for_lab.bmp -sf tower_stego_lab4.bmp -p 1234
steghide info tower_stego_lab4.bmp -p 1234
```

`steghide info` shows capacity 377.4 KB, embedded file `secret.txt` (179.0 bytes), encrypted with rijndael-128 in CBC mode, and compressed. The stego image is the same size as the original (9,277,494 bytes) but has a different SHA-256 hash.

### Part D: extraction and verification

```bash
steghide extract -sf tower_stego_lab4.bmp -xf ../extracted/extracted_secret.txt -p 1234
diff secret.txt ../extracted/extracted_secret.txt && echo IDENTICAL
sha256sum secret.txt ../extracted/extracted_secret.txt
```

The extracted file is identical to `secret.txt` (SHA-256 `b2b3197117fc36da4580d7f235a5a3b10907c1db4d8fd7ca5072d516703e8ebe`). Extraction with a wrong password fails with `could not extract any data with that passphrase!`.

### Part E: original versus stego image

| Property | Original | Stego |
| --- | --- | --- |
| Size | 9,277,494 bytes | 9,277,494 bytes |
| SHA-256 | `6508bebb...653c4db` | `d18e125e960b4a030a27d0530bf82cd024f287c3cb511a780210a90462afb171` |
| First 64 bytes (`xxd`) | `42 4d 36 90 8d 00 ...` | identical |
| First differing byte (`cmp`) | n/a | byte 6041 (pixel data) |
| Differing bytes (`cmp -l`) | n/a | 1,513 of 9,277,494 |

The pictures look the same, but a hash covers every bit, so even a few changed colour values give a completely different hash. The size alone cannot reveal the hidden data. The secret text cannot be found with `strings` because it is compressed and encrypted.

### Part F: StegSeek test

```bash
printf 'password\nqwerty\nletmein\n1234\nadmin\n' > ../wordlists/lab4_wordlist.txt
stegseek tower_stego_lab4.bmp ../wordlists/lab4_wordlist.txt
```

StegSeek found the passphrase `1234`, reported the original filename `secret.txt`, and extracted it to `tower_stego_lab4.bmp.out`.

### Part G: independent task

`lelah_naomie_hidden_note.txt` (a short explanation of what steganography is and why it matters in digital forensics) was embedded into the same carrier with a password of my own choice, extracted, verified by hash (`67eb1063cb2afe3c3a7d50a35421ea9f02ccf8e8bdcdbd8eecb5264c1fec2180` for both the original and the extracted note), and then recovered with StegSeek from my own wordlist.

## Hash record

| File | SHA-256 |
| --- | --- |
| `original/tower_original_image_for_lab.bmp` | `6508bebb94bd8ec0833b9f85580cda4261d89632ddc89e7f9f7093b5e653c4db` |
| `work/secret.txt` and extracted copy | `b2b3197117fc36da4580d7f235a5a3b10907c1db4d8fd7ca5072d516703e8ebe` |
| `work/tower_stego_lab4.bmp` | `d18e125e960b4a030a27d0530bf82cd024f287c3cb511a780210a90462afb171` |
| `work/lelah_naomie_hidden_note.txt` and extracted copy | `67eb1063cb2afe3c3a7d50a35421ea9f02ccf8e8bdcdbd8eecb5264c1fec2180` |
| `work/tower_stego_note.bmp` | `e25dc1f9bf5c2e4c07168b3b03b913bc99500bf7ffa3117b0e9fb610c1e34b02` |
| `wordlists/lab4_wordlist.txt` | `f9be71d76ec84574bd2ecff92dccc71a322fb005474ca38d837ba63dfd947404` |
| `wordlists/my_wordlist.txt` | `cc09b0515cf20ae517ae0886aab287b61ea308adbb5176b59fadb8e9bfa0ba81` |

Steghide encrypts with a random initialisation vector, so repeating an embedding is expected to give a different stego hash. The stego hashes above belong to the files created in this run.

## Limitations

- One carrier image (BMP) and one hiding tool (Steghide) were used.
- Weak lab passwords and tiny wordlists were used on purpose. They show the workflow, not how long a real attack would take.
- No steganalysis tool was used, and the comparison depended on having the original image.
- Resizing, conversion or compression of the stego image was not tested.
- Times come from the Kali VM clock (EST).

## Report

The full report with screenshots is in the report PDF submitted with this lab.

## Note

This work uses an authorised training image and files created for the exercise, for educational purposes only.
