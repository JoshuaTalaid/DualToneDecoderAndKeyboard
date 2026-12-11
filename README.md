# Dual-Tone Decoder (Vue 3)

Pure Vue.js port of the Python `dualtone` decoder (36 symbols, 0-9 A-Z). No backend, no database.

## Run

```
npm install
npm run dev
```

Then open http://localhost:5173 (the microphone only works on localhost or https).

## Build for deployment

```
npm run build      # output in dist/ (static files, host anywhere over https)
npm run preview
```

## Files

- `src/DualToneDecoder.vue` - the decoder: DSP core, state and page layout
- `src/DualToneGenerator.vue` - the external test generator (tones, noise, invalid-signal tests, output monitor), a Vue port of the standalone DualToneGenerator page
- `src/components/` - small presentational components (`ResultCard`, `SegmentedControl`, `CollapsibleSection`, `NumberField`, `KeyValueList`, `AlertBanner`, `ModalDialog`)
- `src/styles/theme.css` - design tokens (colors, radius, shadows) and shared button / input / switch styles
- `src/App.vue` - switches between the Decoder and the Test generator views (both stay mounted)
- `src/main.js`, `index.html`, `vite.config.js` - minimal Vite shell

## Using the interface

- The **result card** at the top of the left column always shows the decoded character, its status, the detected tones and the history.
- The left column is split into four sections: **Run** (mode, actions, audio devices), **Signal** (tone, sampling, optional channel impairments), **Decoder** (validation thresholds) and **Details** (detection details, DSP configuration, event log, reports).
- Advanced options are collapsed by default. The Decoder tab shows a dot when you have changes that are not applied yet.
- The plot area has seven views; each has a one-line explanation, and view-specific controls (undersampling Fs, SNR sweep) appear only on the view that uses them.

## Test generator

The **Test generator** view (switch at the top of the page) is the Vue port of the standalone DualToneGenerator page. It transmits the same 36-symbol tone set, plus white/pink noise, a click burst and five "should be rejected" invalid-signal tests (single tone, three tones, out-of-table frequencies, too short, overlong), with a live output monitor.

- Open it on a second device (or play it from this page through the speakers) and use the decoder's **Real-time** mode to test a real speaker-air-microphone path.
- Its frequency table is an intentional independent copy (`LOW` / `HIGH` in `DualToneGenerator.vue`). If you change `LOW_GROUP` / `HIGH_GROUP` in `DualToneDecoder.vue`, update it to match.
- Audio starts after the first tap or click, per browser autoplay policy.

## Notes

- Use "Record" then "Stop & Decode" if real-time listening stutters on a slow machine.
- Output-device selection works in Chromium-based browsers only.
