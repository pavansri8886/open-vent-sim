# Open Vent Sim: test automation practice copy

A browser-based simulator of an ICU ventilator, an anaesthesia machine and a high-flow oxygen device.

**[▶ Open the live simulator](https://pavansri8886.github.io/open-vent-sim/)**

[![The simulated ICU ventilator running](docs/press/09-icu-running-en.png)](https://pavansri8886.github.io/open-vent-sim/)

> ⚠️ **For education only.** This is not a medical device. Never use it for clinical decisions.

## About this copy

I did not create the simulator. It was made by Federico Lorenzo Barra and the Open Vent Sim contributors: see the [original project](https://github.com/fedebarra/open-vent-sim).

I use this copy, based on v3.12.0, as the application under test for practising test automation. My changes:

- published the simulator as a live website
- removed unused code and the original end-to-end tests
- simplified the footer and this README

## Try it

1. Open the [live simulator](https://pavansri8886.github.io/open-vent-sim/) and choose **Ventilator**.
2. Choose invasive ventilation and confirm the patient.
3. Open the **Standby** tab on the left and press **Run self-test**.
4. Press **Start ventilation** and watch the waveforms.

The live version is for one person. The classroom mode, where an instructor controls the patient, needs the local server below.

## Run it on your computer

You need [Node.js](https://nodejs.org) 20 or later.

```bash
git clone https://github.com/pavansri8886/open-vent-sim.git
cd open-vent-sim
npm install
npm run dev        # simulator at http://localhost:3000
npm run server     # classroom mode, port 8787
npm test           # unit and server tests (can take over 10 minutes)
```

## Licence and credits

[MIT](LICENSE), copyright Federico Lorenzo Barra and the Open Vent Sim contributors.

Research sources, dataset credits and how to cite the original paper are in [docs/SOURCES.md](docs/SOURCES.md). The full user guide is in the [original README](https://github.com/fedebarra/open-vent-sim#readme).
