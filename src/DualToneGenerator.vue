<!--
  DualToneGenerator.vue  -  Vue 3 port of the standalone "Dual-Tone External Test Generator" page.

  * Transmits the same 36-symbol dual-tone set as the decoder, plus white/pink noise, a click burst and
    five "should be rejected" invalid-signal tests, so the decoder can be checked over a real
    speaker -> air -> microphone path.
  * Audio is generated with the Web Audio API.  Nothing is recorded, uploaded or sent anywhere.
  * The frequency table below is a deliberate, independent copy: if the decoder agrees with what this
    page plays, that is a stronger check than the decoder agreeing with itself.  If you ever change
    LOW_GROUP / HIGH_GROUP in DualToneDecoder.vue, change LOW / HIGH here to match.

  Props
    active : true while this view is on screen.  The oscilloscope only animates while active, and the
             first tap only arms audio while active.
  Slots
    nav    : optional view switcher, rendered in the header (App.vue puts the Decoder / Generator switch here).

  Usage:  <DualToneGenerator :active="true" />
-->
<script setup>
import { ref, computed, watch, onMounted, onBeforeUnmount } from 'vue';

const props = defineProps({
  active: { type: Boolean, default: true },
});

/* ==========================================================================
   36-symbol frequency allocation (must match the decoder exactly)
   ========================================================================== */
const LOW = [725, 825, 1025, 1150, 1325, 1475];
const HIGH = [1600, 1900, 2250, 2575, 2825, 3125];
const CHARS = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789';

function charFreqs(ch) {
  const i = CHARS.indexOf(ch.toUpperCase());
  if (i < 0) return null;
  return [LOW[Math.floor(i / 6)], HIGH[i % 6]];
}

// rows of the keypad / frequency matrix
const GRID = LOW.map((lo, r) => ({ lo, cells: HIGH.map((hi, c) => ({ ch: CHARS[r * 6 + c], lo, hi })) }));

/* ==========================================================================
   Reactive UI state
   ========================================================================== */
const message = ref('');
const duration = ref(300);       // ms
const gap = ref(150);            // ms
const level = ref(70);           // %
const deviation = ref(0);        // %
const imbalance = ref(0);        // dB (high vs. low)

const noiseType = ref('white');
const noiseLevel = ref(35);      // %
const noiseOn = ref(false);

const playing = ref(false);
const activeKey = ref(null);
const scopeState = ref('idle');
const audioLive = ref(false);
const scopeCanvas = ref(null);

const NOISE_TYPES = [{ value: 'white', label: 'White' }, { value: 'pink', label: 'Pink' }];

const sanitize = (text) => text.toUpperCase().replace(/[^A-Z0-9 ]/g, '');
const firstSymbol = () => sanitize(message.value).replace(/ /g, '')[0] || 'A';

const preview = computed(() => {
  const clean = sanitize(message.value);
  return clean ? clean.split('').map((c) => (c === ' ' ? '\u00b7' : c)).join(' ') : '\u00a0';
});
const deviationLabel = computed(() => `${deviation.value.toFixed(1)}%`);
const snrLabel = computed(() => {
  const noiseAmp = noiseLevel.value / 100;
  if (noiseAmp <= 0.001) return 'no noise';
  const ratioDb = 20 * Math.log10(Math.max(level.value / 100, 0.001) / noiseAmp);
  return `${ratioDb >= 0 ? '+' : ''}${ratioDb.toFixed(1)} dB`;
});
const audioStatusText = computed(() => (audioLive.value ? 'audio armed' : 'tap anywhere to arm audio'));

/* ==========================================================================
   Audio engine (non-reactive)
   ========================================================================== */
let ctx = null;
let toneBus = null, noiseGain = null, masterGain = null, analyser = null;
let noiseSource = null;
const noiseBuffers = { white: null, pink: null };
const activeNodes = new Set();
let playToken = 0;

function updateAudioStatus() {
  audioLive.value = !!ctx && ctx.state === 'running';
}

function ensureAudio() {
  if (ctx) {
    if (ctx.state === 'suspended') ctx.resume();
    return ctx;
  }
  ctx = new (window.AudioContext || window.webkitAudioContext)();
  toneBus = ctx.createGain();
  toneBus.gain.value = 1;
  noiseGain = ctx.createGain();
  noiseGain.gain.value = (noiseLevel.value / 100) * 0.6;
  masterGain = ctx.createGain();
  masterGain.gain.value = 1;
  analyser = ctx.createAnalyser();
  analyser.fftSize = 2048;
  scopeData = new Uint8Array(analyser.fftSize);

  toneBus.connect(masterGain);
  noiseGain.connect(masterGain);
  masterGain.connect(analyser);
  analyser.connect(ctx.destination);

  ctx.onstatechange = updateAudioStatus;
  buildNoiseBuffers();
  updateAudioStatus();
  startScope();
  return ctx;
}

/* -------------------------------------------------------------- tones --- */
/**
 * Schedule one tone (1, 2, or N simultaneous frequencies) starting at an
 * AudioContext time. amp is the overall peak amplitude of the sum.
 */
function scheduleTone(freqs, startTime, durationMs, amp, imbDb) {
  const durS = Math.max(durationMs, 1) / 1000;
  const atk = Math.min(0.005, durS / 4);
  const env = ctx.createGain();
  env.gain.setValueAtTime(0, startTime);
  env.gain.linearRampToValueAtTime(1, startTime + atk);
  env.gain.setValueAtTime(1, Math.max(startTime + atk, startTime + durS - atk));
  env.gain.linearRampToValueAtTime(0, startTime + durS);
  env.connect(toneBus);
  activeNodes.add(env);

  const perTone = amp / freqs.length;
  freqs.forEach((f, idx) => {
    const osc = ctx.createOscillator();
    osc.type = 'sine';
    osc.frequency.value = f;
    const g = ctx.createGain();
    let a = perTone;
    if (freqs.length === 2 && idx === 1) a *= Math.pow(10, -imbDb / 20);
    g.gain.value = a;
    osc.connect(g);
    g.connect(env);
    osc.start(startTime);
    osc.stop(startTime + durS + 0.02);
    activeNodes.add(osc);
    osc.onended = () => activeNodes.delete(osc);
  });

  setTimeout(() => activeNodes.delete(env), (startTime - ctx.currentTime + durS + 0.05) * 1000);
}

function playFreqs(freqs, durationMs) {
  ensureAudio();
  scheduleTone(freqs, ctx.currentTime, durationMs, level.value / 100, imbalance.value);
}

function playChar(ch, durationMs) {
  const f = charFreqs(ch);
  if (!f) return;
  const d = deviation.value / 100;
  playFreqs([f[0] * (1 + d), f[1] * (1 + d)], durationMs);
}

function stopAll() {
  playToken++;
  if (!ctx) return;
  const now = ctx.currentTime;
  activeNodes.forEach((n) => {
    try {
      if (n.stop) n.stop(now);
      else { n.gain.cancelScheduledValues(now); n.gain.setValueAtTime(0, now); }
    } catch (e) { /* already stopped */ }
  });
  activeNodes.clear();
  playing.value = false;
  activeKey.value = null;
  scopeState.value = 'idle';
}

/* ------------------------------------------------------------- noise --- */
function makeWhiteBuffer(context, seconds) {
  const len = Math.floor(context.sampleRate * seconds);
  const buf = context.createBuffer(1, len, context.sampleRate);
  const d = buf.getChannelData(0);
  for (let i = 0; i < len; i++) d[i] = Math.random() * 2 - 1;
  return buf;
}

function makePinkBuffer(context, seconds) {
  const len = Math.floor(context.sampleRate * seconds);
  const buf = context.createBuffer(1, len, context.sampleRate);
  const d = buf.getChannelData(0);
  let b0 = 0, b1 = 0, b2 = 0, b3 = 0, b4 = 0, b5 = 0, b6 = 0;
  for (let i = 0; i < len; i++) {
    const white = Math.random() * 2 - 1;
    b0 = 0.99886 * b0 + white * 0.0555179;
    b1 = 0.99332 * b1 + white * 0.0750759;
    b2 = 0.96900 * b2 + white * 0.1538520;
    b3 = 0.86650 * b3 + white * 0.3104856;
    b4 = 0.55000 * b4 + white * 0.5329522;
    b5 = -0.7616 * b5 - white * 0.0168980;
    const pink = b0 + b1 + b2 + b3 + b4 + b5 + b6 + white * 0.5362;
    b6 = white * 0.115926;
    d[i] = pink * 0.11;
  }
  return buf;
}

function buildNoiseBuffers() {
  noiseBuffers.white = makeWhiteBuffer(ctx, 4);
  noiseBuffers.pink = makePinkBuffer(ctx, 4);
}

function stopNoiseSource() {
  if (noiseSource) {
    try { noiseSource.stop(); } catch (e) { /* already stopped */ }
    noiseSource.disconnect();
    noiseSource = null;
  }
}

function startNoise() {
  ensureAudio();
  stopNoiseSource();
  const src = ctx.createBufferSource();
  src.buffer = noiseBuffers[noiseType.value];
  src.loop = true;
  src.connect(noiseGain);
  src.start();
  noiseSource = src;
  noiseOn.value = true;
}

function stopNoise() {
  stopNoiseSource();
  noiseOn.value = false;
}

function toggleNoise() {
  ensureAudio();
  if (noiseSource) stopNoise(); else startNoise();
}

function playClickBurst() {
  ensureAudio();
  const buf = noiseBuffers.white;
  const src = ctx.createBufferSource();
  src.buffer = buf;
  const offset = Math.random() * (buf.duration - 0.05);
  const g = ctx.createGain();
  const now = ctx.currentTime;
  g.gain.setValueAtTime(0, now);
  g.gain.linearRampToValueAtTime(1.1, now + 0.002);
  g.gain.linearRampToValueAtTime(0, now + 0.04);
  src.connect(g);
  g.connect(masterGain);
  src.start(now, offset, 0.05);
  activeNodes.add(src);
  src.onended = () => activeNodes.delete(src);
}

// the sliders drive the live noise gain, and the same value is applied when audio is first armed
watch(noiseLevel, (v) => { if (noiseGain) noiseGain.gain.value = (v / 100) * 0.6; });
// swap white <-> pink live, without needing a second click
watch(noiseType, () => { if (noiseSource) startNoise(); });

/* ==========================================================================
   Message sequencing
   ========================================================================== */
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));

async function playMessage(text) {
  const clean = sanitize(text);
  if (!clean.trim()) return;
  ensureAudio();
  const token = ++playToken;
  playing.value = true;
  const dur = duration.value;
  const gp = gap.value;
  for (const ch of clean) {
    if (token !== playToken) break;
    if (ch === ' ') {
      activeKey.value = null;
      scopeState.value = 'silence';
      await sleep(gp);
      continue;
    }
    const f = charFreqs(ch);
    scopeState.value = `'${ch}'  ${f[0]} / ${f[1]} Hz`;
    activeKey.value = ch;
    playChar(ch, dur);
    await sleep(dur + gp);
  }
  if (token === playToken) {
    playing.value = false;
    activeKey.value = null;
    scopeState.value = 'idle';
  }
}

function playRandom() {
  const ch = CHARS[Math.floor(Math.random() * CHARS.length)];
  message.value = ch;
  playMessage(ch);
}

let keyTimer = null;
function pressKey(cell) {
  ensureAudio();
  message.value = cell.ch;
  scopeState.value = `'${cell.ch}'  ${cell.lo} / ${cell.hi} Hz`;
  activeKey.value = cell.ch;
  playChar(cell.ch, duration.value);
  clearTimeout(keyTimer);
  keyTimer = setTimeout(() => { if (activeKey.value === cell.ch && !playing.value) activeKey.value = null; }, duration.value);
}

/* ==========================================================================
   Edge-case (invalid-signal) tests
   ========================================================================== */
function edgeSingle() {
  ensureAudio();
  const [lo] = charFreqs(firstSymbol());
  scopeState.value = `single tone  ${lo} Hz  (${duration.value} ms) \u2014 expect INVALID`;
  playFreqs([lo], duration.value);
}

function edgeTriple() {
  ensureAudio();
  const [lo, hi] = charFreqs(firstSymbol());
  const extra = 2000;
  scopeState.value = `three tones  ${lo}/${hi}/${extra} Hz \u2014 expect INVALID`;
  playFreqs([lo, hi, extra], duration.value);
}

function edgeOutOfTable() {
  ensureAudio();
  scopeState.value = 'out-of-table  1000 / 2000 Hz \u2014 expect INVALID';
  playFreqs([1000, 2000], duration.value);
}

function edgeShort() {
  ensureAudio();
  const ch = firstSymbol();
  scopeState.value = `'${ch}' forced to 80 ms \u2014 expect TOO SHORT`;
  playChar(ch, 80);
}

function edgeLong() {
  ensureAudio();
  const ch = firstSymbol();
  scopeState.value = `'${ch}' forced to 1400 ms \u2014 expect OVERLONG`;
  playChar(ch, 1400);
}

/* ==========================================================================
   Oscilloscope
   ========================================================================== */
let raf = 0;
let scopeData = null;

function drawScope() {
  const canvas = scopeCanvas.value;
  if (!canvas) return;
  const g = canvas.getContext('2d');
  const w = canvas.width, h = canvas.height;
  g.fillStyle = '#0f1113';
  g.fillRect(0, 0, w, h);

  // grid
  g.strokeStyle = 'rgba(255,255,255,0.05)';
  g.lineWidth = 1;
  for (let x = 0; x <= w; x += w / 8) { g.beginPath(); g.moveTo(x, 0); g.lineTo(x, h); g.stroke(); }
  for (let y = 0; y <= h; y += h / 4) { g.beginPath(); g.moveTo(0, y); g.lineTo(w, y); g.stroke(); }

  if (!analyser || !scopeData) return;
  analyser.getByteTimeDomainData(scopeData);
  g.strokeStyle = '#5fe3a0';
  g.lineWidth = 1.5;
  g.beginPath();
  const step = w / scopeData.length;
  for (let i = 0; i < scopeData.length; i++) {
    const y = (scopeData[i] / 255) * h;
    const x = i * step;
    if (i === 0) g.moveTo(x, y); else g.lineTo(x, y);
  }
  g.stroke();
}

function frame() {
  drawScope();
  raf = requestAnimationFrame(frame);
}
function startScope() {
  if (raf || !props.active) return;
  raf = requestAnimationFrame(frame);
}
function stopScope() {
  if (raf) cancelAnimationFrame(raf);
  raf = 0;
}

// animate only while this view is visible
watch(() => props.active, (on) => {
  if (on) { drawScope(); if (ctx) startScope(); } else stopScope();
});

/* ==========================================================================
   Lifecycle
   ========================================================================== */
// Browsers only allow audio after a gesture: arm it on the first tap while this view is showing.
function armOnTap() {
  if (!props.active) return;
  ensureAudio();
  document.removeEventListener('pointerdown', armOnTap);
}

onMounted(() => {
  drawScope();
  document.addEventListener('pointerdown', armOnTap);
});

onBeforeUnmount(() => {
  document.removeEventListener('pointerdown', armOnTap);
  playToken++;
  clearTimeout(keyTimer);
  stopScope();
  stopNoiseSource();
  if (ctx) { ctx.onstatechange = null; ctx.close().catch(() => {}); ctx = null; }
  activeNodes.clear();
});
</script>

<template>
  <div class="dtg">
    <div class="dtg-rack">

      <header class="dtg-faceplate">
        <div class="dtg-faceplate__title">
          <h1>Dual-Tone External Test Generator</h1>
          <p>An independent 36-symbol tone &amp; noise source for testing the dual-tone decoder over a real speaker&ndash;air&ndash;microphone path.</p>
        </div>
        <div class="dtg-faceplate__side">
          <slot name="nav" />
          <div class="dtg-faceplate__status" role="status" aria-live="polite">
            <span class="dtg-led" :class="{ 'is-live': audioLive }"></span>
            <span>{{ audioStatusText }}</span>
          </div>
        </div>
      </header>

      <main class="dtg-panels">

        <!-- ============================= SIGNAL PANEL ============================= -->
        <section class="dtg-panel dtg-panel--signal" aria-labelledby="dtgSignalTitle">
          <h2 id="dtgSignalTitle" class="dtg-panel__title">Signal <span class="dtg-panel__subtitle">dual-tone transmitter</span></h2>

          <div class="dtg-matrix-wrap">
            <table class="dtg-matrix" aria-label="36-symbol frequency matrix / keypad">
              <thead>
                <tr>
                  <th class="dtg-matrix__corner">Hz</th>
                  <th v-for="hi in HIGH" :key="hi">{{ hi }}</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="row in GRID" :key="row.lo">
                  <th class="dtg-matrix__rowhead">{{ row.lo }}</th>
                  <td v-for="cell in row.cells" :key="cell.ch">
                    <button
                      type="button"
                      class="dtg-key"
                      :class="{ 'is-playing': activeKey === cell.ch }"
                      :title="`${cell.ch}  \u2192  ${cell.lo} / ${cell.hi} Hz`"
                      @click="pressKey(cell)"
                    >{{ cell.ch }}</button>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>

          <div class="dtg-field">
            <label for="dtgMsgInput">Message</label>
            <input id="dtgMsgInput" v-model="message" type="text" maxlength="64" placeholder="TEST 123" autocomplete="off" spellcheck="false" @keydown.enter="playMessage(message)">
            <div class="dtg-field__hint">{{ preview }}</div>
          </div>

          <div class="dtg-button-row">
            <button type="button" class="dtg-btn dtg-btn--primary" :disabled="playing" @click="playMessage(message)">Play message</button>
            <button type="button" class="dtg-btn" :disabled="playing" @click="playRandom">Play random character</button>
            <button type="button" class="dtg-btn dtg-btn--ghost" @click="stopAll">Stop</button>
          </div>

          <div class="dtg-sliders">
            <div class="dtg-slider">
              <label for="dtgDur">Tone duration</label>
              <input id="dtgDur" v-model.number="duration" type="range" min="50" max="2000" step="10">
              <output>{{ duration }} ms</output>
            </div>
            <div class="dtg-slider">
              <label for="dtgGap">Gap between characters</label>
              <input id="dtgGap" v-model.number="gap" type="range" min="50" max="500" step="10">
              <output>{{ gap }} ms</output>
            </div>
            <div class="dtg-slider">
              <label for="dtgLevel">Tone level</label>
              <input id="dtgLevel" v-model.number="level" type="range" min="0" max="100" step="1">
              <output>{{ level }}%</output>
            </div>
            <div class="dtg-slider">
              <label for="dtgDev">Frequency deviation</label>
              <input id="dtgDev" v-model.number="deviation" type="range" min="-5" max="5" step="0.1">
              <output>{{ deviationLabel }}</output>
            </div>
            <div class="dtg-slider">
              <label for="dtgImb">Tone imbalance (high vs. low)</label>
              <input id="dtgImb" v-model.number="imbalance" type="range" min="-20" max="20" step="1">
              <output>{{ imbalance }} dB</output>
            </div>
          </div>

          <details class="dtg-edge-cases">
            <summary>Invalid-signal tests <span>should be rejected by the decoder</span></summary>
            <div class="dtg-button-row">
              <button type="button" class="dtg-btn dtg-btn--edge" @click="edgeSingle">Single tone only</button>
              <button type="button" class="dtg-btn dtg-btn--edge" @click="edgeTriple">Three tones at once</button>
              <button type="button" class="dtg-btn dtg-btn--edge" @click="edgeOutOfTable">Out-of-table frequencies</button>
              <button type="button" class="dtg-btn dtg-btn--edge" @click="edgeShort">Too short &middot; 80 ms</button>
              <button type="button" class="dtg-btn dtg-btn--edge" @click="edgeLong">Overlong &middot; 1400 ms</button>
            </div>
          </details>
        </section>

        <!-- ============================= NOISE PANEL ============================= -->
        <section class="dtg-panel dtg-panel--noise" aria-labelledby="dtgNoiseTitle">
          <h2 id="dtgNoiseTitle" class="dtg-panel__title">Noise <span class="dtg-panel__subtitle">external interference source</span></h2>

          <div class="dtg-field">
            <span class="dtg-field__label">Noise type</span>
            <div class="dtg-segmented" role="radiogroup" aria-label="Noise type">
              <button
                v-for="t in NOISE_TYPES"
                :key="t.value"
                type="button"
                class="dtg-segmented__opt"
                :class="{ 'is-active': noiseType === t.value }"
                role="radio"
                :aria-checked="noiseType === t.value"
                @click="noiseType = t.value"
              >{{ t.label }}</button>
            </div>
          </div>

          <div class="dtg-slider">
            <label for="dtgNoise">Noise level</label>
            <input id="dtgNoise" v-model.number="noiseLevel" type="range" min="0" max="100" step="1">
            <output>{{ noiseLevel }}%</output>
          </div>

          <div class="dtg-button-row">
            <button type="button" class="dtg-btn dtg-btn--primary" @click="toggleNoise">{{ noiseOn ? 'Stop noise' : 'Start noise' }}</button>
            <button type="button" class="dtg-btn dtg-btn--ghost" @click="playClickBurst">Click / pop burst</button>
          </div>

          <div class="dtg-readout">
            <span class="dtg-readout__label">Tone &rarr; noise level ratio</span>
            <span class="dtg-readout__value">{{ snrLabel }}</span>
            <p class="dtg-readout__note">An output-level reference only, not a measured acoustic SNR &mdash; the real figure depends on your speaker, room and microphone.</p>
          </div>
        </section>

      </main>

      <section class="dtg-scope" aria-label="Output monitor">
        <div class="dtg-scope__head">
          <span>Output monitor</span>
          <span>{{ scopeState }}</span>
        </div>
        <canvas ref="scopeCanvas" class="dtg-scope__canvas" width="900" height="160"></canvas>
      </section>

      <footer class="dtg-notes">
        <p>This page is a standalone signal source &mdash; it shares no code with the decoder. Run it on a phone or a second computer, place it near the microphone the decoder is listening on, and use it to confirm the decoder works over a real acoustic path and correctly rejects invalid signals, not just its own internal simulation.</p>
      </footer>

    </div>
  </div>
</template>

<style scoped>
/* ==========================================================================
   Tokens (local to this view so they never leak into the decoder's theme)
   ========================================================================== */
.dtg {
  --g-bg-void:     #141618;
  --g-panel:       #1d2023;
  --g-panel-raised:#23272b;
  --g-line:        #2d3237;
  --g-ink:         #e9e7e2;
  --g-ink-dim:     #91979c;
  --g-ink-faint:   #5c6267;

  --g-trace:       #5fe3a0;   /* scope trace / tone accent, phosphor green */
  --g-trace-dim:   #2e5c48;
  --g-noise:       #e8a33d;   /* noise accent, amber */
  --g-noise-dim:   #5e4a28;
  --g-edge:        #e0655c;   /* invalid-signal accent, dim red */

  --g-mono: ui-monospace, "SF Mono", "JetBrains Mono", Menlo, Consolas, "Liberation Mono", monospace;
  --g-sans: -apple-system, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  --g-radius: 3px;

  min-height: 100vh;
  background: var(--g-bg-void);
  color: var(--g-ink);
  font: 400 16px/normal var(--g-sans);
  color-scheme: dark;
}

.dtg-rack {
  max-width: 980px;
  margin: 0 auto;
  padding: 28px 20px 48px;
}

.dtg h1, .dtg h2 { margin: 0; font-weight: 600; letter-spacing: -0.01em; }
.dtg button { font-family: inherit; cursor: pointer; }

/* ==========================================================================
   Faceplate / header
   ========================================================================== */
.dtg-faceplate {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  gap: 20px;
  flex-wrap: wrap;
  border-bottom: 1px solid var(--g-line);
  padding-bottom: 18px;
  margin-bottom: 22px;
}
.dtg-faceplate__title h1 { font-size: 1.5rem; line-height: 1.25; }
.dtg-faceplate__title p {
  margin: 6px 0 0;
  color: var(--g-ink-dim);
  font-size: 0.9rem;
  max-width: 54ch;
  line-height: 1.5;
}
.dtg-faceplate__side {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 12px;
}
.dtg-faceplate__status {
  display: flex;
  align-items: center;
  gap: 8px;
  font-family: var(--g-mono);
  font-size: 0.78rem;
  color: var(--g-ink-dim);
  white-space: nowrap;
  padding-bottom: 4px;
}

.dtg-led {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--g-ink-faint);
  box-shadow: none;
  flex: none;
  transition: background .15s, box-shadow .15s;
}
.dtg-led.is-live {
  background: var(--g-trace);
  box-shadow: 0 0 6px 1px var(--g-trace);
}

/* ==========================================================================
   Panels
   ========================================================================== */
.dtg-panels {
  display: grid;
  grid-template-columns: 1.4fr 1fr;
  gap: 18px;
  align-items: start;
}
@media (max-width: 760px) {
  .dtg-panels { grid-template-columns: 1fr; }
}

.dtg-panel {
  background: var(--g-panel);
  border: 1px solid var(--g-line);
  border-radius: var(--g-radius);
  padding: 20px;
}
.dtg-panel__title {
  font-size: 1rem;
  margin-bottom: 16px;
  display: flex;
  align-items: baseline;
  gap: 10px;
}
.dtg-panel__subtitle {
  font-family: var(--g-mono);
  font-size: 0.72rem;
  font-weight: 400;
  color: var(--g-ink-faint);
}
.dtg-panel--signal .dtg-panel__title { color: var(--g-trace); }
.dtg-panel--noise  .dtg-panel__title { color: var(--g-noise); }

/* ==========================================================================
   Frequency matrix / keypad
   ========================================================================== */
.dtg-matrix-wrap { overflow-x: auto; margin-bottom: 18px; }

.dtg-matrix {
  border-collapse: collapse;
  width: 100%;
  font-family: var(--g-mono);
}
.dtg-matrix th, .dtg-matrix td {
  border: 1px solid var(--g-line);
  text-align: center;
  padding: 0;
}
.dtg-matrix thead th {
  color: var(--g-ink-faint);
  font-weight: 400;
  font-size: 0.72rem;
  padding: 6px 4px;
  background: var(--g-panel-raised);
}
.dtg-matrix__corner { background: var(--g-panel-raised); }
.dtg-matrix__rowhead {
  color: var(--g-ink-faint);
  font-size: 0.72rem;
  font-weight: 400;
  background: var(--g-panel-raised);
  padding: 0 8px;
  white-space: nowrap;
}

.dtg-key {
  width: 100%;
  min-width: 46px;
  aspect-ratio: 1 / 1;
  background: var(--g-panel-raised);
  border: none;
  color: var(--g-ink);
  font-family: var(--g-mono);
  font-size: 1rem;
  font-weight: 600;
  transition: background .08s, color .08s;
}
.dtg-key:hover { background: #2a2f34; }
.dtg-key:active,
.dtg-key.is-playing {
  background: var(--g-trace);
  color: #0d1410;
}

/* ==========================================================================
   Fields / sliders / buttons
   ========================================================================== */
.dtg-field { margin-bottom: 16px; }
.dtg-field label,
.dtg-field__label {
  display: block;
  font-size: 0.82rem;
  color: var(--g-ink-dim);
  margin-bottom: 6px;
}

#dtgMsgInput {
  width: 100%;
  background: var(--g-panel-raised);
  border: 1px solid var(--g-line);
  border-radius: var(--g-radius);
  color: var(--g-ink);
  font-family: var(--g-mono);
  font-size: 1rem;
  letter-spacing: 0.04em;
  padding: 10px 12px;
}
.dtg #dtgMsgInput:focus-visible,
.dtg button:focus-visible,
.dtg input[type="range"]:focus-visible {
  outline: 2px solid var(--g-trace);
  outline-offset: 2px;
}

.dtg-field__hint {
  font-family: var(--g-mono);
  font-size: 0.72rem;
  color: var(--g-ink-faint);
  margin-top: 6px;
  min-height: 1em;
}

.dtg-button-row {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 18px;
}

.dtg-btn {
  background: var(--g-panel-raised);
  border: 1px solid var(--g-line);
  color: var(--g-ink);
  border-radius: var(--g-radius);
  padding: 9px 16px;
  font-size: 0.85rem;
}
.dtg-btn:hover { border-color: var(--g-ink-faint); }
.dtg-btn--primary {
  background: var(--g-trace-dim);
  border-color: var(--g-trace);
  color: var(--g-trace);
}
.dtg-panel--noise .dtg-btn--primary {
  background: var(--g-noise-dim);
  border-color: var(--g-noise);
  color: var(--g-noise);
}
.dtg-btn--ghost { color: var(--g-ink-dim); }
.dtg-btn--edge {
  border-color: #4a3230;
  color: var(--g-edge);
  font-size: 0.8rem;
  padding: 8px 12px;
}
.dtg-btn--edge:hover { border-color: var(--g-edge); }
.dtg-btn[disabled] { opacity: 0.4; cursor: not-allowed; }

.dtg-sliders { display: flex; flex-direction: column; gap: 14px; }

.dtg-slider {
  display: grid;
  grid-template-columns: 1fr auto;
  column-gap: 10px;
  align-items: center;
}
.dtg-slider label {
  grid-column: 1 / -1;
  font-size: 0.82rem;
  color: var(--g-ink-dim);
  margin-bottom: 2px;
}
.dtg-slider output {
  font-family: var(--g-mono);
  font-size: 0.8rem;
  color: var(--g-ink);
  min-width: 5.5ch;
  text-align: right;
}

.dtg input[type="range"] {
  -webkit-appearance: none;
  appearance: none;
  width: 100%;
  height: 2px;
  background: var(--g-line);
  border-radius: 2px;
}
.dtg input[type="range"]::-webkit-slider-thumb {
  -webkit-appearance: none;
  width: 14px;
  height: 14px;
  border-radius: 50%;
  background: var(--g-ink);
  border: none;
  margin-top: -6px;
}
.dtg-panel--signal input[type="range"]::-webkit-slider-thumb { background: var(--g-trace); }
.dtg-panel--noise  input[type="range"]::-webkit-slider-thumb { background: var(--g-noise); }
.dtg input[type="range"]::-moz-range-thumb {
  width: 14px; height: 14px; border-radius: 50%; border: none; background: var(--g-ink);
}
.dtg-panel--signal input[type="range"]::-moz-range-thumb { background: var(--g-trace); }
.dtg-panel--noise  input[type="range"]::-moz-range-thumb { background: var(--g-noise); }

/* segmented control (noise type) */
.dtg-segmented {
  display: inline-flex;
  border: 1px solid var(--g-line);
  border-radius: var(--g-radius);
  overflow: hidden;
}
.dtg-segmented__opt {
  background: var(--g-panel-raised);
  border: none;
  color: var(--g-ink-dim);
  padding: 8px 18px;
  font-size: 0.85rem;
  border-right: 1px solid var(--g-line);
}
.dtg-segmented__opt:last-child { border-right: none; }
.dtg-segmented__opt.is-active {
  background: var(--g-noise-dim);
  color: var(--g-noise);
}

/* edge-case disclosure */
.dtg-edge-cases summary {
  cursor: pointer;
  font-size: 0.82rem;
  color: var(--g-ink-dim);
  margin-bottom: 12px;
}
.dtg-edge-cases summary span {
  font-family: var(--g-mono);
  font-size: 0.72rem;
  color: var(--g-ink-faint);
  margin-left: 8px;
}

/* readout (tone -> noise ratio) */
.dtg-readout {
  border-top: 1px solid var(--g-line);
  padding-top: 14px;
  margin-top: 4px;
}
.dtg-readout__label {
  display: block;
  font-size: 0.78rem;
  color: var(--g-ink-dim);
}
.dtg-readout__value {
  font-family: var(--g-mono);
  font-size: 1.4rem;
  color: var(--g-noise);
}
.dtg-readout__note {
  font-size: 0.74rem;
  color: var(--g-ink-faint);
  line-height: 1.5;
  margin: 8px 0 0;
}

/* ==========================================================================
   Scope
   ========================================================================== */
.dtg-scope {
  margin-top: 18px;
  background: var(--g-panel);
  border: 1px solid var(--g-line);
  border-radius: var(--g-radius);
  padding: 14px 16px 16px;
}
.dtg-scope__head {
  display: flex;
  justify-content: space-between;
  font-family: var(--g-mono);
  font-size: 0.72rem;
  color: var(--g-ink-faint);
  margin-bottom: 8px;
}
.dtg-scope__canvas {
  width: 100%;
  height: 140px;
  display: block;
  background: #0f1113;
  border-radius: 2px;
}

/* ==========================================================================
   Footer
   ========================================================================== */
.dtg-notes {
  margin-top: 20px;
  padding-top: 16px;
  border-top: 1px solid var(--g-line);
}
.dtg-notes p {
  color: var(--g-ink-faint);
  font-size: 0.78rem;
  line-height: 1.6;
  max-width: 72ch;
  margin: 0;
}

/* ==========================================================================
   Reduced motion
   ========================================================================== */
@media (prefers-reduced-motion: reduce) {
  .dtg * { transition: none !important; }
}
</style>
