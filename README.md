# ICN Alpha: guide for testers

Thanks for helping test! This page is for the friends who were invited to try **ICN Alpha**. If nobody invited you, this app is no use to you yet: it only works with a personal join code.

## What it is

ICN Alpha lends your PC's spare graphics power to a small test network while you're not using it. Your PC runs small pieces of AI text jobs (an AI model writes short answers) and sends the results back.

**It's a test.** There's no pay, and the jobs are test jobs. We want to know whether the app works on real PCs.

## What you need

- **Windows 10 or 11, 64-bit.** No Mac or Linux yet.
- **An NVIDIA RTX card (20, 30, 40 or 50 series)** does the work on the graphics card. It needs a recent NVIDIA driver (version 580 or newer; update it from nvidia.com or the NVIDIA app).
- **AMD, Intel and older NVIDIA cards** aren't used in this version: the app uses the processor instead. That works, but slowly.
- **Free space** on the drive you unzip it to. The app is about 1 GB unzipped. On first start it downloads an AI model once, sized to your PC:
  - PCs that use the processor, or cards with less than 6 GB of graphics memory: about 0.8 GB
  - RTX cards with 6 or 8 GB: about 4.3 GB
  - RTX cards with 10 GB or more: about 8.7 GB

  So keep about 6 GB free, or about 10 GB if your card has 10 GB or more.
- An internet connection.

## 1. Download

1. Open the [latest release](https://github.com/ChrisPowers28/icn-alpha/releases/latest) and download **ICN-Alpha-Windows-x64.zip** (about 620 MB).
2. *Optional check:* the release also has **ICN-Alpha-Windows-x64.zip.sha256**. Open it with Notepad. In PowerShell, run
   `Get-FileHash $HOME\Downloads\ICN-Alpha-Windows-x64.zip`
   The long number it shows must match the one in the .sha256 file. If it doesn't, don't run the app; tell the person who invited you.

## 2. Unzip into Downloads

Right-click the zip, **Extract All…**, and keep it in your **Downloads** folder.

**Not on the Desktop or in Documents:** on many PCs those are copied to OneDrive, which would upload the large AI model and your join code. Not in Program Files either, and not on a USB stick or network drive. Keep all the files in the folder together.

## 3. Start it

Double-click **ICN Alpha.exe** in the unzipped folder.

**Windows may say "Windows protected your PC".** This test app isn't code-signed yet (signing costs money and takes time), so Windows doesn't know who made it. Check that the message names **ICN Alpha.exe**, then click **More info**, then **Run anyway**. If it names any other program, don't run it and tell the person who invited you.

## 4. First start

1. **Read the first screen.** It says what the app tells the network and what it never does (also below). **Read on** shows the next part; at the end, agree, and the app checks your PC.
2. **Download the AI model** when it asks (once only; sizes above).
3. **Paste the join code** you got from the person who invited you, and press **Join**.
   - The code is personal. **Never share it and never post it**, not in a chat group, a screenshot or online.
   - The app keeps it in a file called `alpha.json` in its folder. Don't send that file or a picture of it to anyone.
4. Press **Start**. That's it.

## What it does, and what it doesn't

- **It pauses by itself** while you play a full-screen game, give a presentation, or (on a laptop) run on battery, and starts again shortly after. **When to share** on the main screen changes this.
- **It never reads, opens or copies your files.**
- **The jobs run locked away**, in a separate process at the lowest priority with a memory limit. That process can't reach your files or the internet, and can't start other programs.
- **It keeps everything in its own folder.** Nothing in AppData, temp folders or the registry. (Like every program, Windows and NVIDIA's software note that it ran; that stays when you delete the folder.)
- The jobs are private to the network: the app doesn't show them to you, and doesn't save them.

## Electricity

While it's working, your graphics card runs at or near full power. With the US average price of about 18 cents per kWh:

- most RTX cards draw about 100 to 300 W while working, which is **roughly 2 to 5 cents an hour**;
- the biggest cards (RTX 4090, 5090: 450 to 575 W) cost up to about 8 to 10 cents an hour;
- PCs that use only the processor: about 1 to 2 cents an hour.

How we estimated it: the card's rated power × 18 ¢/kWh (for example 200 W = 0.2 kWh per hour × 18 ¢ ≈ 3.6 ¢). That's an upper estimate. While paused or stopped, it uses almost nothing extra. Your own electricity price may be higher or lower.

## Pause, stop, remove

- **Stop sharing:** press **Stop**. Nothing runs until you press **Start** again, and the AI model leaves your graphics memory.
- **When it pauses by itself**, the AI model may stay in graphics memory (about 4.3 GB on an 8 GB card) for up to about 30 minutes, so it can start again quickly. If a game needs that memory, press **Stop**.
- **Quit:** close the window. Everything stops.
- **Remove it completely:** quit, then delete the folder. Everything the app stored is in that folder.
- **New version:** unzip it into a **new** folder, move the `models` folder over from the old one (so you don't download the AI model again), start it, paste your join code again, then delete the old folder.

## After about 10 minutes, please tell us

Once it has been running for about ten minutes, open **Details** in the app and **message the person who invited you directly** (text or DM) with:

1. what it says after **Job sandbox** (it should say "fully locked down");
2. what it says after **Engine**;
3. whether the main screen says your graphics card isn't being used;
4. which graphics card you have, and whether it's Windows 10 or 11.

If it doesn't work at all, tell us that too.

**Please don't post about it publicly** (there are no public issues here on purpose). Don't send screenshots that show your join code, and remove your username and folder paths from anything you send. If you think you found a security or privacy problem, tell the person who invited you directly.

## Privacy

The app tells our test server about this PC (graphics card, processor, memory; versions of Windows, the graphics driver and the app), about its work (AI model and engine, speed, jobs finished or failed, the kind of problem but never the words of a job), when sharing is paused and for how long (which roughly shows when you use this PC), and its internet (IP) address. Only we see this. We keep it linked to this PC for up to 90 days after it last connected, plus 7 days in backups; the IP address is only in the server's logs, for 14 days. A safety check (whether memory integrity, Secure Boot and the security chip are on) is sent only if you tick its box on the first screen, and you can change that at any time under **What I share**. The app never looks at your files, and the work it does is never saved on your PC.

---

ICN Alpha is unreleased test software. See [NOTICE](NOTICE). There's no source code in this repository; it only holds the downloads and this guide.
