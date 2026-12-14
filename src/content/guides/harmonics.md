---
keyword: HARMONICS
title: "Make your 808 audible on phone speakers"
hook: "Phones can't play an 808's low note. Copy it, distort the copy, cut its lows and tuck it under, and your brain fills in the rest."
payoff: "the three-step chain"
disclaimer: none
reel_date: 2026-12-17
sources:
  - label: "LANDR: How to Make Bass Audible on Phone Speakers (Mar 2, 2026)"
    url: "https://blog.landr.com/make-bass-audible-phone-speakers"
  - label: "Violet Recording: How to make 808s hit harder (Aug 7, 2026)"
    url: "https://violetrecording.com/how-to-make-808s-hit-harder/"
  - label: "MusicTech: Make subs that cut through on small speakers (Mar 1, 2021)"
    url: "https://www.musictech.com/tutorials/subs-for-small-speakers/"
  - label: "Image-Line: Compare FL Studio editions"
    url: "https://www.image-line.com/fl-studio/compare-editions"
  - label: "FL Studio manual: Fruity Blood Overdrive"
    url: "https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/plugins/Fruity%20Blood%20Overdrive.htm"
  - label: "Softube: Saturation Knob (free, requirements)"
    url: "https://www.softube.com/plug-ins/saturation-knob"
  - label: "Airwindows: ToTape9"
    url: "https://www.airwindows.com/totape9/"
  - label: "Airwindows source code (MIT license)"
    url: "https://github.com/airwindows/airwindows"
links:
  - label: "Saturation Knob (free)"
    url: "https://www.softube.com/plug-ins/saturation-knob"
  - label: "ToTape9 (free)"
    url: "https://www.airwindows.com/totape9/"
---

## The short version
Most phone speakers barely play anything under 100 Hz, and an 808's low note usually sits around 30 to 80 Hz, so turning it up won't help.
Add a distorted copy with its lows cut. Your phone can play the copy's overtones, and your brain fills in the low note by itself.

## Do this
All values are starting points. Trust your ears and your phone.

1. **Copy the 808 to a new mixer track**, and keep the original clean. **FL Studio:** select the 808's mixer track, then click the small arrow at the bottom of an empty mixer track. The 808 now plays through both. **Ableton:** duplicate the 808 track (**Ctrl+D**, or **Cmd+D** on a Mac).
2. **Distort the copy.** On the copy's track, add **Fruity Blood Overdrive** (turn up **Pre Amp**, then lower **Post Gain** to match the volume) or **Fruity Soft Clipper**. Both come with every FL Studio edition. Free options for any app: **Saturation Knob** or **ToTape9** (buttons below). Push it until the 808 growls, not fizzes.
3. **Cut the copy's lows.** After the distortion, add **Fruity Parametric EQ 2** (or any EQ), set its first band to **high pass**, and drag it to about 100 to 150 Hz.
4. **Tuck it under.** Start the copy's fader about 12 dB below the original. Raise it bit by bit, checking on your phone (step 5) as you go, and stop as soon as you can hear the 808 there.
5. **Run the phone test.** Export 30 seconds, send it to your phone and play it out loud on the speaker, no headphones. Hold the phone upright: its two speakers stack and sound almost like one, so also check your mix in mono: in Ableton, put **Utility** on the master and switch on **Mono**. In FL Studio, turn the master track's stereo separation knob all the way to merged.

## Watch out
- **Don't scoop the original's 40 to 80 Hz.** That's the weight people feel on big speakers and headphones. The copy brings the overtones, and the original keeps the weight.
- **Turning the 808 up doesn't help.** Phones still can't play the low note, and the extra low end just eats space in your mix.
- **Fizz means too much.** If the copy turns buzzy or harsh in the mix, back off the drive or lower its fader.
- **The free plugins.** Saturation Knob is free, but you need a Softube account and a free iLok account (no USB key needed), and you install it through Softube Central. ToTape9 is free with no copy protection, for Mac, Windows and Linux, and its code is open source.
