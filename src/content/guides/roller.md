---
keyword: ROLLER
title: "Make a rolling tech house bass in Serum 2 or Vital"
hook: "One saw, a low-pass filter, 16th notes that skip the kick and a short envelope. The patch for Serum 2 and free Vital, plus the MIDI."
payoff: "the patch and the MIDI"
disclaimer: none
reel_date: 2026-12-16
sources:
  - label: "Production Music Live: How to Make a Rolling Bassline (Aug 3, 2026)"
    url: "https://www.productionmusiclive.com/blogs/news/how-to-make-a-rolling-bassline"
  - label: "Attack Magazine: Sculpting Warehouse-Style Rolling Techno Basslines (Jul 31, 2020)"
    url: "https://www.attackmagazine.com/technique/tutorials/warehouse-rolling-techno-bass/"
  - label: "The Producer School: Building a Rolling Bassline (May 28, 2026)"
    url: "https://theproducerschool.com/blogs/featured-blogs/building-a-rolling-bassline-like-chris-stussy-the-3-note-pattern-that-defines-modern-tech-house"
  - label: "Xfer Records: Serum 2 (price, free upgrade for Serum 1 owners)"
    url: "https://xferrecords.com/products/serum-2"
  - label: "Vital: plans"
    url: "https://vital.audio"
  - label: "Vital: Basic plan (free)"
    url: "https://account.vital.audio/basic"
  - label: "Vital: End User License Agreement"
    url: "https://vital.audio/eula"
links:
  - label: "Get Vital (free)"
    url: "https://vital.audio"
  - label: "Serum 2"
    url: "https://xferrecords.com/products/serum-2"
---

## The short version
That rolling tech house bassline is one saw wave, a low-pass filter and straight 16th notes that skip the kick.
The roll comes from the envelope, not the synth: shorten the decay and the same notes start rolling. It works the same in Serum 2 or free Vital.

## Do this
All values are starting points. Tweak them by ear.

1. **Load the init patch**, the blank one: **Init Preset** in Serum, **Initialize Preset** in Vital. Keep one oscillator on a saw wave. Set it to play one note at a time (**Mono** in Serum, 1 voice in Vital), with **Legato** off so every note restarts the envelope, and unison off.
2. **Set the filter.** Turn it on and pick a 24 dB low-pass: **MG Low 24** in Serum, **Analog** at **24dB** in Vital. Cutoff about 200 Hz, resonance about 10%. Drag **Env 2** onto the cutoff knob, set the amount to about 40%, and give Env 2: attack 1 ms, decay 80 ms, sustain 30%, release 100 ms.
3. **Make it roll with Env 1**, the volume envelope: attack 0, decay about 120 ms, sustain 0 to 20%, release about 30 ms. Shorter decay = more roll. Each note should sound like a short, round pluck.
4. **Write the MIDI.** Set the grid to 1/16 and draw one bar of F#: **F#1** in Ableton, **F#3** in FL Studio. It's the same note (about 92 Hz): the two apps number octaves differently. Fill every step except 1, 5, 9 and 13, where the kick lands. Example tempo and key: 132 BPM, F# minor.

   <svg role="img" aria-label="One bar, 16 steps. Kick on steps 1, 5, 9 and 13. Bass on all the other steps." width="100%" viewBox="0 0 340 40" xmlns="http://www.w3.org/2000/svg">
   <rect x="0" y="0" width="16" height="16" fill="#969696"/><rect x="21" y="1" width="14" height="14" fill="none" stroke="#464646" stroke-width="2"/><rect x="41" y="1" width="14" height="14" fill="none" stroke="#464646" stroke-width="2"/><rect x="61" y="1" width="14" height="14" fill="none" stroke="#464646" stroke-width="2"/><rect x="88" y="0" width="16" height="16" fill="#969696"/><rect x="109" y="1" width="14" height="14" fill="none" stroke="#464646" stroke-width="2"/><rect x="129" y="1" width="14" height="14" fill="none" stroke="#464646" stroke-width="2"/><rect x="149" y="1" width="14" height="14" fill="none" stroke="#464646" stroke-width="2"/><rect x="176" y="0" width="16" height="16" fill="#969696"/><rect x="197" y="1" width="14" height="14" fill="none" stroke="#464646" stroke-width="2"/><rect x="217" y="1" width="14" height="14" fill="none" stroke="#464646" stroke-width="2"/><rect x="237" y="1" width="14" height="14" fill="none" stroke="#464646" stroke-width="2"/><rect x="264" y="0" width="16" height="16" fill="#969696"/><rect x="285" y="1" width="14" height="14" fill="none" stroke="#464646" stroke-width="2"/><rect x="305" y="1" width="14" height="14" fill="none" stroke="#464646" stroke-width="2"/><rect x="325" y="1" width="14" height="14" fill="none" stroke="#464646" stroke-width="2"/>
   <rect x="1" y="25" width="14" height="14" fill="none" stroke="#464646" stroke-width="2"/><rect x="20" y="24" width="16" height="16" fill="#FFFFFF"/><rect x="40" y="24" width="16" height="16" fill="#FFFFFF"/><rect x="60" y="24" width="16" height="16" fill="#FFFFFF"/><rect x="89" y="25" width="14" height="14" fill="none" stroke="#464646" stroke-width="2"/><rect x="108" y="24" width="16" height="16" fill="#FFFFFF"/><rect x="128" y="24" width="16" height="16" fill="#FFFFFF"/><rect x="148" y="24" width="16" height="16" fill="#FFFFFF"/><rect x="177" y="25" width="14" height="14" fill="none" stroke="#464646" stroke-width="2"/><rect x="196" y="24" width="16" height="16" fill="#FFFFFF"/><rect x="216" y="24" width="16" height="16" fill="#FFFFFF"/><rect x="236" y="24" width="16" height="16" fill="#FFFFFF"/><rect x="265" y="25" width="14" height="14" fill="none" stroke="#464646" stroke-width="2"/><rect x="284" y="24" width="16" height="16" fill="#FFFFFF"/><rect x="304" y="24" width="16" height="16" fill="#FFFFFF"/><rect x="324" y="24" width="16" height="16" fill="#FFFFFF"/>
   </svg>

   Top row: the kick. Bottom row: the bass. As text, steps 1 to 16 (x = a note, - = empty):

   **- x x x - x x x - x x x - x x x**

5. **Duck the bass under the kick.** **Ableton:** put a **Compressor** on the bass, open its **Sidechain** section, switch it on and pick the kick track in **Audio From**. **FL Studio:** select the kick's mixer track, right-click the arrow under the bass's mixer track and pick **Sidechain to this track**. Then add **Fruity Limiter** to the bass, switch it to **COMP** and set **SIDECHAIN** to the kick's track number. In both, lower the threshold until the bass dips on every kick.
6. **Add the gallop.** In each group of three notes, set the first note's velocity to about 60 and the next two to about 100. Then, in the synth's **Matrix** tab, route velocity to the filter cutoff so the quiet notes also sound darker.
7. **Finish the mix.** If the low end turns muddy against the kick, put an EQ on the bass and cut below about 40 Hz. A touch of saturation helps the bass come through on phone speakers.

## Watch out
- **Too low to hear?** If the bass sounds like a rumble with no notes, it's in the wrong octave. Move it up one.
- **Filter does nothing in Vital?** Check that Oscillator 1 is sent to Filter 1, in the small menu on the oscillator.
- **Cost.** Serum 2 is $249, and a free upgrade if you own Serum 1. Vital's Basic plan is free: the full synth with 75 presets and 25 wavetables. You need a free Vital account to download it, and you can use it in music you release and sell.
- **Make it yours.** This is a classic genre technique, not one track. Change the notes, tempo and sound so the bassline is yours.
