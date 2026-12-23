# Three PC audio enhancements worth trying on Windows 11

If you keep reaching for the volume control during a movie, start with Loudness Equalization. If you lose track of where a sound came from in a game, try Windows Sonic first. Each of these picks solves a different listening problem, so you can skip the ones you don't need.

| What you hear | Try first | How to tell it helped |
| --- | --- | --- |
| Quiet dialogue followed by loud effects | **1. Loudness Equalization** | You can follow the scene at one volume setting. |
| It's hard to tell whether a sound is in front of you or behind you | **2. Windows Sonic for Headphones** | You can point toward a sound more reliably in a supported game. |
| Kick drums and bass lines sound thin | **3. Bass Boost** | Bass notes sound fuller and you can still hear the words clearly. |

## Find the right output first

1. Connect your headphones or speakers. Open **Start → Settings → System → Sound**.
2. Under **Output**, choose the device you use. Play a familiar clip and confirm you hear it through that device. If one app plays elsewhere, check its output in **Sound → Volume mixer**.
3. Select the device name to open its properties. Take a screenshot of the current settings so you can restore them later.
4. For Loudness Equalization or Bass Boost, look for **Audio enhancements**. If the menu offers **Device Default Effects**, select it to allow the driver's effects. This switch alone doesn't tell you which effects are active.
5. Return to **System → Sound**. Scroll to **Advanced → More sound settings**. In the **Playback** tab, double-click the same device and open **Enhancements**. Clear **Disable all enhancements** if checked. If the tab is missing, see [Missing controls](#missing-controls).

**Windows Sonic** has its own **Spatial sound** menu. You can go straight to section 2 even if there's no Enhancements tab.

### Make a fair comparison

Start at a low, comfortable volume. Pick 20–30 seconds of material you know well. Play it once with the effect off and again with it on. Match the perceived volume of a steady sound, such as a speaking voice, between passes. A louder version can easily seem better. Change one setting at a time.

## 1. Loudness Equalization

**Best for late-night movies, streams and playlists with uneven volume.** Loudness EQ automatically adjusts playback gain as the sound changes. A regular graphic equalizer adjusts frequency bands. Loudness EQ works on the level of the mix, so it can't isolate a voice buried under music.

1. In **Playback → your device → Properties → Enhancements**, check **Loudness Equalization**.
2. Select its name and open **Settings** if available. Leave **Release Time** at its default for the first test. Click **OK** in the small dialog, then **Apply** in Properties.
3. Replay a scene with quiet dialogue, a loud effect and another line of dialogue. Listen closely to the first few words after the loud effect.
4. If those words stay too quiet, try a **shorter release**. This lets the volume recover sooner. If background noise swells in the pauses, try a **longer release** to smooth the transition. Move one step at a time and apply each change.

**When to turn it off** — If a chorus loses its impact or distant game sounds seem as close as nearby ones, compare with Loudness EQ unchecked. If your player has a night mode, test it separately before combining the two.

## 2. Windows Sonic for Headphones

**Best for positional audio in supported games and movies.** Sonic uses timing and tonal cues to give sounds a sense of direction over stereo headphones. A plain stereo recording may change very little.

1. Open **Settings → System → Sound → Output** and select your headphones.
2. Find **Spatial sound**. Open the **Type** menu and choose **Windows Sonic for Headphones**. Another route is **More sound settings → Playback → headphones → Properties → Spatial sound**. Select Sonic and click **Apply**.
3. Turn off any separate virtual surround effect in your headset app. If the game supports Windows spatial audio, follow its instructions for that mode.
4. In a practice area, find a steady sound such as a running engine. Stand still and turn the camera slowly through a full circle. Check whether you can identify the source when it's behind you, then turn back to verify.
5. Set **Spatial sound → Off** and repeat. If the game offers its own binaural or HRTF headphone mode, test that mode separately with Sonic off. HRTF processing simulates how your head and ears shape sounds from different directions.

**Keep the mode that gives you the fewest direction mistakes.** A wider sound can be enjoyable even if it makes precise positioning harder. For music, compare again with spatial sound off.

## 3. Bass Boost

**Best for speakers or headphones that sound thin.** Bass Boost raises low frequencies your device can reproduce. Small laptop speakers may gain some warmth but still struggle with deep rumble.

1. Open **Playback → your device → Properties → Enhancements**. Check **Bass Boost**, select its name and open **Settings** if available.
2. If you see **Frequency** and **Boost Level**, try **100 Hz** and **+3 dB** or the nearest modest setting. These are starting points. If there's only a checkbox, click **Apply** and go straight to the listening test.
3. Replay a song with a clear vocal, a kick drum and a moving bass line. Listen for separate bass notes and clear consonants. If the voice sounds muffled or the speaker rattles, lower the boost or switch it off.
4. If the bass sounds boomy around 100 Hz, try a lower frequency such as **80 Hz** at the same modest boost. If your speakers barely respond, return to the previous setting and reduce the boost. A large boost can cause distortion.

**For gaming**, compare the same busy scene with Bass Boost off. If explosions cover footsteps or voice chat, leave it off for that game.

## Missing controls

| Problem | What to check |
| --- | --- |
| No Enhancements tab | Look under **Properties → Advanced** for **Enable audio enhancements**. It may only be a master switch. Check the PC or headset maker's audio app for individual effects. |
| The effect appears for speakers but disappears on a headset | USB, Bluetooth, HDMI and onboard audio can use different drivers. Check the properties of the output actually playing audio. Some drivers omit these controls entirely. |
| The options disappeared after a driver change | Check **Settings → Windows Update → Advanced options → Optional updates** for a matching audio driver, or visit the manufacturer's support page for your exact model. An update doesn't guarantee extra effects. |
| Changes make no audible difference | Confirm the app's output in Volume mixer, restart playback and compare the same clip again. For Sonic, use a game or film with spatial or surround audio. |
| Sound becomes distorted or delayed | Turn off the last effect and retest. Check whether a second effect is active in the player or headset app. |

### Restore your original sound

Uncheck the effects you enabled, click **Apply → OK**, then restore **Audio enhancements** and **Spatial sound** to the values in your screenshot. For a quick troubleshooting test, set both menus to **Off** where available. Restore any manufacturer presets you changed separately.

## Further reading

- Microsoft Learn explains [Loudness Equalization](https://learn.microsoft.com/en-us/windows-hardware/drivers/audio/loudness-equalization-dsp) and [Bass Boost](https://learn.microsoft.com/en-us/windows-hardware/drivers/audio/bass-boost).
- Microsoft Support covers [turning on spatial sound](https://support.microsoft.com/en-us/windows/hardware/drivers/how-to-turn-on-spatial-sound-in-windows) and [troubleshooting quiet audio](https://support.microsoft.com/en-us/windows/hardware/audio/fix-low-or-quiet-sound-in-windows).

## Support DeshaunDoesTech

If this guide helped you dial in your PC audio, [buy me a coffee ☕](https://buymeacoffee.com/DeshaunDoesTech) to support more step-by-step tech guides.

© 2026 Deshaun Fowlkes · [Creative Commons Attribution 4.0 International](LICENSE.md)
