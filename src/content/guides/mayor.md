---
keyword: MAYOR
title: 'Make your own "In this town" videos with Claude'
hook: 'The setup behind the "In this town" shorts: Claude writes the story, voices it and builds every 3D scene in Blender. Three ways in.'
payoff: "the setup"
disclaimer: none
reel_date: 2026-12-15
sources:
  - label: "Larpniverse: Roblox Shorts Kit (price, what you need, refunds)"
    url: "https://larpniverse.com/"
  - label: "GitHub: Roblox Shorts Kit README (kuorwel)"
    url: "https://github.com/kuorwel/Roblox-shorts-kit"
  - label: "GitHub: Blox Shorts README (manitdangal)"
    url: "https://github.com/manitdangal/blox-shorts"
  - label: "Claude pricing: Claude Code is included in all paid plans"
    url: "https://claude.com/pricing"
  - label: "Blender: License"
    url: "https://www.blender.org/about/license/"
  - label: "oVideo: Are the In This Town videos AI? (Nov 30, 2026)"
    url: "https://ovideo.io/resources/are-in-this-town-videos-ai"
links:
  - label: "Roblox Shorts Kit (free)"
    url: "https://github.com/kuorwel/Roblox-shorts-kit"
  - label: "Blox Shorts (free)"
    url: "https://github.com/manitdangal/blox-shorts"
  - label: "The creator's paid kit"
    url: "https://larpniverse.com/"
  - label: "Get the Claude desktop app"
    url: "https://claude.ai/download"
  - label: "Download Blender"
    url: "https://www.blender.org/download/"
  - label: "Build it yourself: our BLENDER guide"
    url: "https://nativemindai.github.io/blender"
---

## The short version
The creator of the "In this town" story shorts sells the setup behind them: Claude writes the story, makes the voice and builds every blocky 3D scene in Blender.
Free versions are on GitHub, a site where people share code. You type one sentence, your town rule, and Claude hands you back a finished video.

## Do this
1. **Pick your route.**
   - **Paid:** the creator's own kit at **larpniverse.com**. Video lessons plus the kit, $25 one time.
   - **Free:** a free kit from GitHub. Steps 2 to 7 below.
   - **Build it yourself:** make each scene with Claude's official Blender connector. Our BLENDER guide has the setup (button below).
2. **Install Blender and the Claude desktop app** on a Windows or Mac computer. Blender is free at **blender.org**. Get the latest version, since one kit needs 5.2 or newer. You'll work in the app's **Code** tab, called Claude Code. It comes with every paid Claude plan (Pro is $20 a month), not the free one.
3. **Check the kit before you install it.** Pick one of the two free kits (buttons below), copy its link, open the **Code** tab and paste:

   ```prompt
   Read the README of [KIT LINK] and every script its setup will run. Don't install or run anything yet. In plain English, tell me what it installs, what it downloads and how much space that takes, and anything it changes outside its own folder. Flag anything that looks risky.
   ```

4. **Install it.** If the check looks fine, paste this in the same chat. Setup downloads a few GB and can take a while.

   ```prompt
   Install [KIT LINK] the way its README says, on my [WINDOWS OR MAC] computer. Before each step, tell me in one line what it does. Ask me before anything that needs admin rights. When it's done, run the kit's test and tell me if it worked.
   ```

5. **Write your town rule.** This is the part people share, so make it yours: **In this town, everybody ___ … except me.** Then pick the twist: what does the whole town do at the end?
6. **Make the video.** Start a new chat in the **Code** tab and paste:

   ```prompt
   Use the video kit I installed to make an "In this town" story short from this rule: [YOUR RULE]. Structure: the rule, "except me", my grind, one big moment where I win, then the twist: [YOUR TWIST, E.G. THE WHOLE TOWN COPIES ME]. 60 to 75 seconds, deadpan narrator, short sentences, vertical 9:16, word-by-word captions. Original blocky characters only: no Roblox names, logos or avatars.
   ```

7. **Fix the preview in plain words**, like "make the shots shorter", "slower camera on the twist" or "bigger captions". When you like it, say "render the final video" and ask Claude where the MP4 is.

## Watch out
- **Strangers made these kits.** Not Anthropic, Blender or Roblox. They run code on your computer, so do step 3 every time and install only from the links below.
- **Keep Roblox out of it.** No Roblox name, logo, real avatars or game sounds in your video. Both kits say the same: make the characters and story your own.
- **Renders are slow.** The Roblox Shorts Kit says a 70-second video takes about an hour on a gaming laptop, and much longer without a graphics card. An NVIDIA card is fastest. Blox Shorts needs 5 to 10 GB of free space.
- **Voice.** Both kits use Kokoro, a free voice that runs on your computer. The Roblox Shorts Kit can also use ElevenLabs, which needs your own ElevenLabs account key and uses your credits.
- **Music and sounds.** The Roblox Shorts Kit downloads a song its artist owns: check the artist's terms before you earn money from your videos, or use music you have the rights to. It doesn't include sound effects, so add your own.
- **What it costs.** The kits are free, but Claude Code needs a paid Claude plan, and your videos use up its usage limits. The paid kit doesn't include Claude, and its sales are final, with no refunds.
- **The story is still yours to write.** The first "In this town" stories were animated by hand in Roblox Studio. AI came later. The town rule is what makes people watch.
