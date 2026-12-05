# Undertow

Heart rate from PAP flow data.

Every heartbeat nudges the air in your mask. Undertow reads that ripple out of ResMed flow recordings and gives you a heart-rate trace for each night on the SD card, then charts the nights against each other so the unusual ones stand out.

It runs entirely in the browser. Nothing is uploaded.

## Using it

1. Open `index.html` (or the hosted copy).
2. Choose your `DATALOG` folder, or any set of `_BRP.edf` files.
3. Wait. The first run reads everything; after that only new files are read.

Results and ratings are kept in that browser's local storage. **Copy as CSV** is the backup.

## What it measures

- **Mean, onset and peak sleeping heart rate**, and how much it wandered over the night.
- **First half minus second half**, which picks out nights that started hot and settled.
- **Slow breathing before sleep**: minutes of paced breathing (under 12.5 breaths a minute by default) before sleep-like breathing begins.
- **Breathing disturbances per hour**, a rough count of odd breaths. It is not a scored arousal index.
- **Strain**: each night's distance from your own typical night, averaged over the heart-rate measures and the slow-breathing minutes. If you rate how you felt after at least ten nights, Strain is re-weighted by how each measure has tracked your ratings.

## What it is not

**This is not a breathing metric.** The flow signal is only the carrier. Nothing here measures breathing stability, flow limitation or how hard the machine worked. Heart rate moves with illness, hormones, medication, season, temperature, food and alcohol, so a high-strain night says your body was busy, not that your therapy was off.

It is also not a medical measurement, and it is a minutes-scale trend, not beat-to-beat data. It cannot give you RMSSD.

## How it works

1. Flow (25 Hz) is band-passed to 3–9 Hz, where the heartbeat's kick lives.
2. Inspiration and the breath transitions are gated out, leaving exhale tails. What remains is squared and smoothed into an envelope.
3. A spectrogram of the envelope (three-minute windows, 30-second steps) shows a line at the heart rate, with fainter copies one breathing rate above and below it.
4. A tracker scores each candidate rate by the line, its two sidebands and its second harmonic, and follows the best continuous path through the night.

Sessions less than an hour apart are joined into one night regardless of the card's noon folder boundary. Anything under three hours is ignored as a nap or mask test.

## Limits

- Checked against a wrist tracker for one person. Treat it as experimental.
- It relies on a fairly regular breathing rate. Wake and very irregular breathing smear the signal.
- The tracker searches 42–82 bpm by default. A sleeping heart rate outside that range will be clipped; widen it in Settings.
- The tracker can occasionally lock onto a sideband, which shows up as a heart rate about one breathing rate too high or too low.
- Only tested on ResMed AirSense 10 / AirCurve 10 data.

## Licence

MIT. See `LICENSE`.
