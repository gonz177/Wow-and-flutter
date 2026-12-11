# Wow & Flutter Meter

A browser-based tool for adjusting tape decks. Play a test tape with a steady tone (for example 3000 Hz or 3150 Hz) into your computer's or phone's audio input. The app then:

- **measures tape speed** and tells you which way to turn the speed trimmer (too fast or too slow, with a needle gauge and a tolerance band)
- **measures wow & flutter**: DIN/IEC 60386 weighted peak (2σ), weighted RMS (JIS/WRMS), unweighted RMS, and separate wow and flutter figures
- **shows the flutter spectrum** and names the strongest components. If you enter the capstan and pinch-roller diameters, it marks their rotation rates and links each peak to a likely mechanical cause.
- plots the **deviation over time** and the **speed history**, so you can watch the speed settle while you adjust

Everything runs locally in the browser in one file (`index.html`), with no install, no server-side code and no data upload. It works in Safari, Chrome and Firefox on macOS, Windows, Linux, iOS and Android.

## Running it

Browsers allow audio input only on `https://` pages or on `localhost`.

**On a Mac (or any computer):**

```sh
cd Wow-and-flutter
python3 -m http.server 8000
```

Then open <http://localhost:8000> in Safari or Chrome. In Safari you can choose *File → Add to Dock*, and in Chrome *Install page as app*, so it opens like a normal Mac app.

**On a smartphone:** host it over HTTPS. The easiest way is GitHub Pages: go to *Settings → Pages → Deploy from a branch*, pick the branch and `/ (root)`, then open `https://<user>.github.io/<repo>/` on the phone. On a phone, use a wired line-in (a USB-C/Lightning audio interface or a TRRS headset adapter). The built-in microphone also works, but it picks up room noise.

## Hardware hookup

Connect the deck's line out (or headphone out) to the input of the computer or phone. On a Mac without a line input, use any USB audio interface. Set the level so the meter peaks at about 30–80 % without clipping. Choose *Left* or *Right* under *Channel* if only one channel carries the tone.

## How it works

1. **Quadrature FM demodulation.** An AudioWorklet mixes the input with a complex oscillator at the nominal tone frequency. It then low-pass filters the result (6th-order Butterworth, 600 Hz) and decimates to about 2 kHz. The phase change between samples gives the instantaneous frequency. The measurable range is about ±600 Hz around the nominal tone (±20 % at 3 kHz).
2. **Speed** is the mean frequency over the last 2 s (and 8 s for the long-term value), compared with the nominal tone.
3. **Wow & flutter** take a 4 s window of relative frequency deviation, remove the linear trend, apply a Hann window and an FFT, and weight the spectrum with the IEC 60386 curve. RMS values come from the band power between 0.5 and 200 Hz. "Peak" is the usual 2σ estimate (2 × weighted RMS), not a hardware quasi-peak detector.
4. **Dropouts:** if the tone collapses, the last good frequency is held instead, so a dropout doesn't inflate the flutter figure. Dropouts are counted.

Speed accuracy is limited by the sound card's clock, typically within ±50 ppm (0.005 %).

## Testing without a tape

Choose **Built-in test signal** as the source. It creates a 3 kHz tone with adjustable speed error, wow, flutter and noise, so you can see what the readings should be. Example: a 4 Hz wow at 0.1 % peak reads 0.070 % weighted RMS and 0.141 % weighted peak (2σ). You can also analyse a recording of the tape with **Audio file**.
