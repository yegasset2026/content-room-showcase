# Content Room: font pairs for social media

**Type a text and get fonts that look good together.** No need to be a designer.

**Live:** [smm.teper.kz/fp](https://smm.teper.kz/fp)

![Font pairs for one text](images/font-pairs.png)

## How it works

1. Type a headline and a second line.
2. Choose a pair you like.
3. Change it in the editor.
4. Copy the result without downloading it, or download the image and the fonts.

## What I built

- **517 font pairs** for English, Russian and Kazakh
- **Matching rules:** the size of the second line depends on the real height of the letters
- **Google Fonts** and **56 custom versions** of open fonts. In some of them we added Kazakh letters
- **Editor:** text, size, colors, shadow, glow, outline and background; move, scale and rotate
- **Accounts:** projects and favorites are saved in a database
- **Sign-in** with a WhatsApp code, a PIN and Face ID
- **Admin panel** with users and statistics

## A problem I remember

On my phone, the cards showed a normal system font. The mobile internet was cutting the font downloads, and the browser did not try again. Now the app loads fonts in small groups, tries again after an error, and shows a card only when its fonts are ready.

## Under the hood

| Part | What is used |
|---|---|
| App | Next.js, React, TypeScript |
| Database | PostgreSQL |
| Fonts | Python scripts with fontTools, open licenses (OFL, Apache 2.0) |
| Server | my own Linux server with nginx |
| Quality | 375 automatic tests |

## My part

I chose the pairs, set the matching rules, planned the editor, wrote the tasks for Claude Code and tested the result on real phones.

The code is private. I can show it on request.

**Asset Yeginzhanov**, AI Product Builder and Automation Engineer · [Profile](https://github.com/yegasset2026) · [LinkedIn](https://linkedin.com/in/asset-yeginzhanov-37a7042b6)
