---
layout: default
title: First CTF
---

# Pointer Overflow CTF

Three challenges completed in total.

> - Letters Never Sent
> - Archaeology of Mistakes
> - Thirty Two Steps Down

## Letters Never Sent (Cryptography)

The objective of this game is to use the information provided to you to decode the ciphertext. You are required to use the context to find the correct cipher and key. 

This particular challenge is quite simple; it is meant to develop pattern recognition and subtext skills in the player.

#### Process

![[Pasted image 20261205181606.png]]

You are at first given this letter which contains a few hints. The recipient is named **Admiral Sir Francis Beaufort, K.C.B.**. Typing this into Google you will find that Beaufort was a Royal Navy Hydrographer who developed his own cryptography formula. This is our first step to decoding the cipher-text.

Skipping over the rest of the writing, you will see that the following words are coloured and starred:

> Dove
> Anchor
> Rose
> Key
> Elder
> Nautilas

Returning to the letter, the sender mentions his interest in the occult. Applying this to the list above, you may recognise that the initial letter on each word is combined to spell: 'DARKER' which, for this level is the key to the Beaufort cipher.

You can either use online tools, or decipher the provided message by hand (lengthy) to complete the level.

#### Mistakes

Don't rely too much on the actual message to try and work out the key (i.e. researching 'occultist ciphers', 'common ciphers used in 1887').

Beware of some online tools as they may provide the wrong output and lead you to thinking the key is wrong: if **OMPRZ{...}** translates to **POCTF{...}** the output is likely correct.

Take no notice of the other words in the margin and do not try to count their frequency in search of anything interesting as it leads to nowhere.

---
## Archaeology of Mistakes (Forensics)

The objective of this level is to search the metadata in the raw image for a token linked to Elena's disappearance.  

The purpose here is to cultivate the correct command line skills for an investigation, which as you will see is mainly filtering specific information from a large dataset.

#### Process

If you are new to EXIF metadata, Canon provides a good explanation:

> "So how is EXIF different from IPTC or XMP metadata? In brief, EXIF is used mainly to store technical information about the image, whereas IPTC metadata describes the content of the image and the rights associated with it. While EXIF is more focused on details such as focal length, exposure and flash settings, IPTC can include the copyright status, caption information and keywords."

After installing the files, you can use `cat disk.raw` to see the length of data in the file. 

Thankfully, we have been provided with a precise date. By piping the output of this command into `grep '2026:06:05'` the correct `token=` will show up to pass the level.

```
cat disk.raw | grep '2026:06:05'
```

#### Mistakes

Using an image processor such as rawtherapee to try and render `disk.raw`. All you will require is metadata. 

It is best to filter the output by the date rather than keywords from the subtext like `Halberd` or `Archive`.

---

## Thirty Two Steps Down

The aim of this level is to use assembly instructions to increment the level count until it reaches the vulnerable level, so you can call the `READ_HOST_FLAG` function to access the token.

This level is designed to practice your assembly language skills for exploitation.

#### Process

The `isa.md` file specifically states:

> "**Kernel level (33) is documented as unreachable from user code.**"

However, the source code suggests otherwise:

```
MAX_CALL_DEPTH = 32 

...
...

if self.level < self.MAX_CALL_DEPTH:
	...
```

Considering the maximum level you can reach without causing an overflow is 33: calling the `READ_HOST_FLAG` function on 32 is a pretty good idea.

Once you are authorised using your token, you are then prompted to enter an assembly script that will achieve this using only the operands listed in `isa.md`.

#### Mistakes

A subroutine call will increment the level by one. Do not try to recursively `PUSH` the same number onto the stack as it will cause an error.

Remember to add the `.` on a new line to execute the code on the assembler.
