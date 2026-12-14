---
keyword: GRAIN
title: "Turn your own hum into a pad in Serum 2 or Vital"
hook: "Hum one note into your phone, load it into Serum 2's granular oscillator and stretch it into a pad nobody else has. Free Vital route too."
payoff: "the patch, step by step"
disclaimer: none
reel_date: 2026-12-19
sources:
  - label: "Xfer Records: Serum 2 User Guide, Using Granular Synthesis"
    url: "https://xferrecords.com/manual/serum-2"
  - label: "Production Music Live: How to Use Granular Synthesis in Serum 2 (Apr 28, 2025)"
    url: "https://www.productionmusiclive.com/blogs/news/how-to-use-granular-synthesis-in-serum-2"
  - label: "EDMProd: Serum 2 guide (price, free upgrade)"
    url: "https://www.edmprod.com/serum-2-guide/"
  - label: "Xfer Records: Serum 2 (price)"
    url: "https://xferrecords.com/products/serum-2"
  - label: "Vital forum: dropping a WAV on an oscillator (Wavetable, Vocode, Pitch Splice)"
    url: "https://forum.vital.audio/t/vital-not-loading-wav-samples-onto-oscillator/13068/2"
  - label: "Vital: plans and features"
    url: "https://vital.audio"
  - label: "Vital: Basic plan (free)"
    url: "https://account.vital.audio/basic"
  - label: "Vital: End User License Agreement"
    url: "https://vital.audio/eula"
links:
  - label: "Serum 2"
    url: "https://xferrecords.com/products/serum-2"
  - label: "Get Vital (free)"
    url: "https://vital.audio"
---

## The short version
Serum 2's granular oscillator chops a recording into tiny grains and stretches them, so a 5-second hum becomes an endless pad.
It's your voice, so nobody else can download it. No Serum? Free Vital gets close by turning the hum into a wavetable.

## Do this
All values are starting points. Tweak them by ear.

1. **Hum one steady note for 3 to 5 seconds** into your phone's voice recorder, somewhere quiet: room noise becomes part of the sound. Send the recording to your computer. Holiday version: record sleigh bells or jingling keys instead.
2. **Turn it into a WAV.** Drag the recording into your DAW, trim the silence off both ends and export it as a WAV file.
3. **Load it into Serum 2.** Click the **OSC A** header and choose **Granular**. Then drag your WAV onto the oscillator's display, or pick **Load Sample** from its menu.
4. **Stretch it into a pad.** Turn **SCAN** way down, so it drifts slowly through your hum instead of playing it straight. Turn **LENGTH** up for longer grains and **DENS** up for more of them. In the lower row, add a little **OFFSET** and **PITCH** randomization.
5. **Fade it in and out.** On **ENV 1**, the volume envelope, set attack to 1 to 2 seconds and release to 2 to 3 seconds.
6. **Add space, then play chords.** In the **FX** tab, add **Reverb** with **MIX** around 30 to 40% and a little **Chorus**. If it sounds harsh, add a gentle low-pass filter. That's your pad.
7. **No Serum? Use Vital.** Drag your WAV over an oscillator and drop it on **Wavetable** (or try **Vocode**). Drag **LFO 1** onto the oscillator's wavetable position and slow the LFO right down. Then give **Env 1** a long attack and add a big reverb in the **Effects** tab.

## Watch out
- **Granular is heavy on your computer.** The Serum 2 manual warns it can use a lot of processing power. If it stutters, lower **DENS** or the number of unison voices.
- **Vital isn't granular.** It turns your hum into a wavetable, so it sounds more like a synth than a cloud. It gets close, not the same. Try **Pitch Splice** too.
- **File lands in your DAW instead of Vital?** Some DAWs grab the dropped file and make a new track. Move the windows so they don't overlap, then drop it right on the oscillator.
- **Cost.** Serum 2 is $249, and a free upgrade if you own Serum 1. Vital's Basic plan is free: the full synth with 75 presets and 25 wavetables. You need a free Vital account to download it, and you can use it in music you release and sell.
