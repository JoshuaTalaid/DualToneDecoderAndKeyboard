<!--
  DualToneDecoder.vue  —  36-symbol dual-tone decoder (0-9, A-Z), pure Vue 3 port of the Python `dualtone` package.

  * No backend, no database, no runtime dependencies besides Vue 3. DSP + state live in this file;
    presentational pieces are in ./components and the design tokens in ./styles/theme.css.
  * All DSP (Butterworth design, Goertzel, resampler, receiver, channel simulator) is plain JavaScript below.
  * Live mode uses the browser microphone (Web Audio + AudioWorklet).  getUserMedia needs https:// or localhost.

  Usage:  <DualToneDecoder />      (e.g. in App.vue: import DualToneDecoder from './DualToneDecoder.vue')
  Slot:   #nav  (optional) - rendered in the top bar; App.vue puts the Decoder / Test generator switch here.
-->
<template>
  <div class="app">
    <!-- ================= TOP BAR ================= -->
    <header class="topbar">
      <div class="brand">
        <svg class="logo" width="34" height="34" viewBox="0 0 32 32" aria-hidden="true">
          <rect width="32" height="32" rx="9" fill="#0f5d94" />
          <path d="M3 16q2 -9 4 0t4 0 4 0 4 0 4 0 4 0 4 0" fill="none" stroke="#fff" stroke-opacity=".55" stroke-width="1.8" stroke-linecap="round" />
          <path d="M3 16q3.25 -11 6.5 0t6.5 0 6.5 0 6.5 0" fill="none" stroke="#fff" stroke-width="2.2" stroke-linecap="round" />
        </svg>
        <div>
          <h1>Dual-Tone Decoder</h1>
          <p>36 symbols &middot; 0&ndash;9 and A&ndash;Z</p>
        </div>
      </div>
      <slot name="nav" />
      <div class="state" :class="appState.kind" role="status" aria-live="polite">
        <span class="state-dot"></span>{{ appState.label }}
      </div>
    </header>

    <div v-if="errMsg" class="banner-wrap">
      <AlertBanner kind="danger" dismissible @dismiss="errMsg = ''">{{ errMsg }}</AlertBanner>
    </div>

    <div class="layout">
      <!-- ================= LEFT: result + settings ================= -->
      <aside class="side">
        <ResultCard
          :char="det.big"
          :badge="verdict.badge"
          :note="verdict.note"
          :stats="resultStats"
          :history="history"
          :listening="listening"
          :level-db="levelDb"
          @copy="copyHistory"
          @clear="history = []"
        />

        <section class="panel card">
          <div class="panel-nav">
            <SegmentedControl v-model="panel" :options="panelOptions" tabs label="Settings sections" />
          </div>

          <div class="panel-body">
            <!-- ---------- RUN ---------- -->
            <div v-show="panel === 'run'" role="tabpanel" aria-label="Run">
              <SegmentedControl v-model="mode" :options="MODE_OPTIONS" label="Input mode" />
              <p class="hint mode-help">
                {{ mode === 'sim'
                  ? 'Generate a tone, pass it through a simulated channel and decode it. Set up the tone in the Signal tab.'
                  : 'Decode tones picked up by a microphone or other audio input as they arrive.' }}
              </p>

              <div class="actions">
                <template v-if="mode === 'sim'">
                  <button type="button" class="btn btn-primary btn-lg btn-block" :disabled="busy" @click="runSimulation">
                    {{ busy ? 'Working…' : 'Run simulation' }}
                  </button>
                </template>
                <template v-else>
                  <button type="button" class="btn btn-lg btn-block" :class="listening ? 'btn-danger' : 'btn-primary'" :disabled="recording || decoding" @click="toggleListen">
                    {{ listening ? 'Stop listening' : 'Start listening' }}
                  </button>
                  <button type="button" class="btn btn-block" :disabled="listening || decoding" @click="toggleRecord">
                    {{ recording ? 'Stop & decode' : 'Record' }}
                  </button>
                </template>
                <button type="button" class="btn btn-block" @click="generatePlay">Generate &amp; play tone</button>
              </div>
              <p v-if="mode === 'live'" class="hint actions-hint">
                <b>Record</b> captures first and decodes everything when you press Stop &amp; decode. Use it if live listening lags or stutters.
                <b>Generate &amp; play</b> sends the configured tone to your speakers so you can test the microphone path.
              </p>

              <div class="section-gap">
                <CollapsibleSection v-model:open="acc.devices" title="Audio devices" :summary="deviceSummary">
                  <label class="field-label" for="sel-in">Input device</label>
                  <select id="sel-in" v-model="selIn" class="select" :disabled="listening || recording">
                    <option v-for="d in inputs" :key="d.deviceId" :value="d.deviceId">{{ d.label }}</option>
                  </select>
                  <label class="field-label field-gap" for="sel-out">Output device</label>
                  <select id="sel-out" v-model="selOut" class="select" :disabled="!canSetSink">
                    <option value="">System default</option>
                    <option v-for="d in outputs" :key="d.deviceId" :value="d.deviceId">{{ d.label }}</option>
                  </select>
                  <p v-if="!canSetSink" class="hint field-gap">This browser cannot choose an output device; sound plays on the system default.</p>
                  <div class="row field-gap">
                    <button type="button" class="btn btn-sm" :disabled="listening || recording" @click="refreshDevices">Refresh devices</button>
                    <button type="button" class="btn btn-sm" @click="testOutput">Test output</button>
                  </div>
                </CollapsibleSection>
              </div>
            </div>

            <!-- ---------- SIGNAL ---------- -->
            <div v-show="panel === 'signal'" role="tabpanel" aria-label="Signal">
              <div class="group">
                <h3 class="group-title">Tone</h3>
                <div>
                  <label class="field-label" for="sel-char">Character to send</label>
                  <select id="sel-char" v-model="sig.char" class="select">
                    <option v-for="c in CHARS" :key="c">{{ c }}</option>
                  </select>
                </div>
                <div class="grid2 field-gap">
                  <NumberField
                    v-for="f in basicSigFields" :key="f[0]"
                    v-model="sig[f[0]]" :label="f[1]" :min="f[2]" :max="f[3]" :step="f[4]"
                    :disabled="f[0] === 'snr' && sig.clean"
                  />
                </div>
                <label class="switch field-gap">
                  <input v-model="sig.clean" type="checkbox" /><span class="track"></span><span>Clean signal (no added noise)</span>
                </label>
              </div>

              <div class="group">
                <h3 class="group-title">Sampling</h3>
                <label class="field-label" for="sel-fs">Sampling frequency</label>
                <select id="sel-fs" v-model.number="sig.adc_fs" class="select">
                  <option v-for="r in ADC_RATES" :key="r" :value="r">{{ r.toLocaleString() }} Hz</option>
                </select>
                <label class="switch field-gap">
                  <input v-model="sig.aa" type="checkbox" /><span class="track"></span><span>Anti-aliasing filter</span>
                </label>
              </div>

              <div class="group">
                <CollapsibleSection v-model:open="acc.impair" title="Channel impairments" :summary="impairmentCount ? impairmentCount + ' changed' : 'Defaults'">
                  <div class="grid2">
                    <NumberField
                      v-for="f in advSigFields" :key="f[0]"
                      v-model="sig[f[0]]" :label="f[1]" :min="f[2]" :max="f[3]" :step="f[4]"
                    />
                  </div>
                  <div class="stack field-gap">
                    <label class="switch">
                      <input v-model="sig.trans" type="checkbox" /><span class="track"></span><span>Speaker / microphone frequency response</span>
                    </label>
                    <label class="switch">
                      <input v-model="sig.bg_on" type="checkbox" /><span class="track"></span><span>Pink background noise</span>
                    </label>
                    <NumberField v-model="sig.bg" label="Noise level (dB rel. signal)" :min="-60" :max="10" :step="5" :disabled="!sig.bg_on" />
                  </div>
                  <div class="row field-gap">
                    <button type="button" class="btn btn-sm" :disabled="!impairmentCount" @click="resetImpairments">Reset impairments</button>
                  </div>
                </CollapsibleSection>
              </div>
            </div>

            <!-- ---------- DECODER ---------- -->
            <div v-show="panel === 'decoder'" role="tabpanel" aria-label="Decoder">
              <p class="hint">Thresholds that decide when a tone is accepted as a character. The defaults suit most situations.</p>
              <div v-for="g in decGroups" :key="g.title" class="group">
                <h3 class="group-title">{{ g.title }}</h3>
                <div class="grid2">
                  <NumberField
                    v-for="f in g.fields" :key="f[0]"
                    v-model="dec[f[0]]" :label="f[1]" :min="f[2]" :max="f[3]" :step="f[4]"
                  />
                </div>
              </div>
              <div v-if="notice" class="group"><AlertBanner kind="warning">{{ notice }}</AlertBanner></div>
              <div class="row group">
                <button type="button" class="btn btn-primary" :disabled="!decDirty" @click="applyDecoder">Apply changes</button>
                <button type="button" class="btn" @click="resetDecoder">Restore defaults</button>
              </div>
              <p v-if="decDirty" class="hint">You have changes that are not applied yet.</p>
            </div>

            <!-- ---------- DETAILS ---------- -->
            <div v-show="panel === 'details'" role="tabpanel" aria-label="Details">
              <CollapsibleSection v-model:open="acc.detect" title="Detection details" :summary="det.big !== '-' ? 'Last: ' + det.big : ''">
                <KeyValueList :items="det" :keys="DET_KEYS" />
              </CollapsibleSection>
              <CollapsibleSection v-model:open="acc.dsp" title="DSP configuration">
                <KeyValueList :items="dspInfo" />
              </CollapsibleSection>
              <CollapsibleSection v-model:open="acc.log" title="Event log" :summary="logLines.length ? logLines.length + ' events' : ''">
                <pre ref="logEl" class="log">{{ logLines.join('\n') || 'No events yet.' }}</pre>
              </CollapsibleSection>
              <div class="group">
                <h3 class="group-title">Reports</h3>
                <div class="row">
                  <button type="button" class="btn btn-sm" @click="showDesign">Engineering calculations</button>
                  <button type="button" class="btn btn-sm" :disabled="busy" @click="runSelfTest">Run self-test</button>
                </div>
              </div>
            </div>
          </div>
        </section>
      </aside>

      <!-- ================= RIGHT: plots ================= -->
      <main class="stage">
        <section class="plot-card card">
          <div class="tabs" role="tablist" aria-label="Plot views">
            <template v-for="t in TABS" :key="t">
              <span v-if="GROUP_START.has(t)" class="tab-sep" aria-hidden="true"></span>
              <button type="button" role="tab" class="tab" :class="{ on: tab === t }" :aria-selected="tab === t" @click="selectTab(t)">{{ t }}</button>
            </template>
          </div>

          <div class="plot-meta">
            <p class="plot-help">{{ TAB_HELP[tab] }}</p>
            <div v-if="tab === 'Reconstruction'" class="toolbar">
              <label for="sel-cmp" class="toolbar-label">Undersampling demo Fs</label>
              <select id="sel-cmp" v-model.number="sig.cmp_fs" class="select toolbar-select">
                <option v-for="r in ADC_RATES" :key="r" :value="r">{{ r.toLocaleString() }} Hz</option>
              </select>
            </div>
            <div v-else-if="tab === 'SNR vs accuracy'" class="toolbar">
              <button type="button" class="btn btn-primary btn-sm" :disabled="busy" @click="runSnrSweep">{{ snrDone ? 'Run sweep again' : 'Run SNR sweep' }}</button>
            </div>
          </div>

          <div ref="plotWrap" class="plotwrap">
            <canvas v-for="t in TABS" :key="t" v-show="tab === t" :ref="(el) => (canvases[t] = el)" role="img" :aria-label="t + ' plot'"></canvas>
          </div>
        </section>

        <div class="statusbar" role="status" aria-live="polite">
          <span class="dot" :class="appState.kind"></span>
          <span class="status-text">{{ status }}</span>
        </div>
      </main>
    </div>

    <ModalDialog v-if="modal" :title="modal.title" :text="modal.text" @close="modal = null" />
  </div>
</template>

<script>
/* ======================= dualtone core (JS port) ======================= */
const CHARS = "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789";
const LOW_GROUP = [725, 825, 1025, 1150, 1325, 1475];
const HIGH_GROUP = [1600, 1900, 2250, 2575, 2825, 3125];
const F_MIN = LOW_GROUP[0], F_MAX = HIGH_GROUP[5];
const DSP_FS_DEFAULT = 16000, SIM_FS = 192000, SNR_REF_BW = 8000;

const charToFreqs = (ch) => { const i = CHARS.indexOf(ch.toUpperCase()); return [LOW_GROUP[Math.floor(i / 6)], HIGH_GROUP[i % 6]]; };
const freqsToChar = (il, ih) => CHARS[6 * il + ih];
const db10 = (x, floor = 1e-30) => 10 * Math.log10(Math.max(x, floor));
const sum = (a) => { let s = 0; for (let i = 0; i < a.length; i++) s += a[i]; return s; };
const mean = (a) => (a.length ? sum(a) / a.length : 0);
const median = (a) => { const b = Float64Array.from(a).sort(); const n = b.length, m = n >> 1; return n % 2 ? b[m] : 0.5 * (b[m - 1] + b[m]); };
const concat = (a, b) => { const o = new Float64Array(a.length + b.length); o.set(a); o.set(b, a.length); return o; };

function defaultConfig() {
  return {
    window_ms: 80, hop_ms: 25, guard_ms: 0, confirm_windows: 3,
    min_tone_ms: 150, max_tone_ms: 1000, duration_tol_ms: 10, max_margin_ms: 25, min_gap_ms: 50, stuck_ms: 3000,
    frame_ms: 5, onset_db: 3, offset_db: 2.5, offset_rel_db: 10, onset_debounce_frames: 2, settle_ms: 50,
    calib_ms: 150, floor_alpha: 0.02,
    freq_tol_pct: 1, tol_floor_bins: 1, tone_to_noise_db: 12, min_snr_db: -3, dominance_db: 10,
    max_twist_db: 15, harmonic_db: 9, max_residual: 0.3, min_rms: 0.002,
  };
}

/* ---------------------- RNG (seedable) ---------------------- */
class Rng {
  constructor(seed) { this.s = (seed == null ? (Math.random() * 2 ** 32) : seed) >>> 0; this.spare = null; }
  next() { let t = (this.s += 0x6d2b79f5); t = Math.imul(t ^ (t >>> 15), t | 1); t ^= t + Math.imul(t ^ (t >>> 7), t | 61); return ((t ^ (t >>> 14)) >>> 0) / 4294967296; }
  normal() {
    if (this.spare !== null) { const v = this.spare; this.spare = null; return v; }
    let u = 0, v = 0; while (u === 0) u = this.next(); v = this.next();
    const r = Math.sqrt(-2 * Math.log(u)); this.spare = r * Math.sin(2 * Math.PI * v); return r * Math.cos(2 * Math.PI * v);
  }
  normals(n) { const o = new Float64Array(n); for (let i = 0; i < n; i++) o[i] = this.normal(); return o; }
}

/* ---------------------- FFT (radix-2, in place) ---------------------- */
function fft(re, im, inverse = false) {
  const n = re.length;
  for (let i = 1, j = 0; i < n; i++) {
    let bit = n >> 1; for (; j & bit; bit >>= 1) j ^= bit; j ^= bit;
    if (i < j) { let t = re[i]; re[i] = re[j]; re[j] = t; t = im[i]; im[i] = im[j]; im[j] = t; }
  }
  for (let len = 2; len <= n; len <<= 1) {
    const ang = (2 * Math.PI / len) * (inverse ? 1 : -1), wr = Math.cos(ang), wi = Math.sin(ang);
    for (let i = 0; i < n; i += len) {
      let cr = 1, ci = 0;
      for (let k = 0; k < len / 2; k++) {
        const a = i + k, b = a + len / 2;
        const tr = re[b] * cr - im[b] * ci, ti = re[b] * ci + im[b] * cr;
        re[b] = re[a] - tr; im[b] = im[a] - ti; re[a] += tr; im[a] += ti;
        const nr = cr * wr - ci * wi; ci = cr * wi + ci * wr; cr = nr;
      }
    }
  }
  if (inverse) for (let i = 0; i < n; i++) { re[i] /= n; im[i] /= n; }
}
const nextPow2 = (n) => { let p = 1; while (p < n) p <<= 1; return p; };

/* ---------------------- complex helpers ---------------------- */
const cmul = (a, b) => [a[0] * b[0] - a[1] * b[1], a[0] * b[1] + a[1] * b[0]];
const cdiv = (a, b) => { const d = b[0] * b[0] + b[1] * b[1]; return [(a[0] * b[0] + a[1] * b[1]) / d, (a[1] * b[0] - a[0] * b[1]) / d]; };
const csqrt = (a) => { const r = Math.hypot(a[0], a[1]), re = Math.sqrt((r + a[0]) / 2), im = Math.sqrt(Math.max((r - a[0]) / 2, 0)); return [re, a[1] < 0 ? -im : im]; };

/* ---------------------- Butterworth design (buttord / butter -> SOS) ---------------------- */
// SOS section: {b:[b0,b1,b2], a:[1,a1,a2]}
function butterProto(n) { const p = []; for (let k = 0; k < n; k++) { const th = Math.PI * (2 * k + n + 1) / (2 * n); p.push([Math.cos(th), Math.sin(th)]); } return p; }
const bilin = (s, fs2) => cdiv([fs2 + s[0], s[1]], [fs2 - s[0], -s[1]]);
function pairPoles(poles) {
  const secs = [], reals = [];
  for (const p of poles) {
    if (Math.abs(p[1]) < 1e-9) reals.push(p[0]);
    else if (p[1] > 0) secs.push([-2 * p[0], p[0] * p[0] + p[1] * p[1]]);
  }
  for (let i = 0; i + 1 < reals.length; i += 2) secs.push([-(reals[i] + reals[i + 1]), reals[i] * reals[i + 1]]);
  if (reals.length % 2) secs.push([-reals[reals.length - 1], 0]);
  return secs;
}
function sosResponse(sos, f, fs) {
  const w = 2 * Math.PI * f / fs; let H = [1, 0];
  const e1 = [Math.cos(w), -Math.sin(w)], e2 = [Math.cos(2 * w), -Math.sin(2 * w)];
  for (const s of sos) {
    const num = [s.b[0] + s.b[1] * e1[0] + s.b[2] * e2[0], s.b[1] * e1[1] + s.b[2] * e2[1]];
    const den = [1 + s.a[1] * e1[0] + s.a[2] * e2[0], s.a[1] * e1[1] + s.a[2] * e2[1]];
    H = cmul(H, cdiv(num, den));
  }
  return Math.hypot(H[0], H[1]);
}
function butterLow(order, fc, fs) {
  if (!(order >= 1) || !Number.isFinite(fc)) throw new Error(`Butterworth low-pass design failed (order ${order}, cutoff ${fc} Hz, Fs ${fs} Hz)`);
  const wc = 2 * fs * Math.tan(Math.PI * fc / fs), fs2 = 2 * fs;
  const poles = butterProto(order).map((p) => bilin([p[0] * wc, p[1] * wc], fs2));
  const sos = pairPoles(poles).map(([a1, a2]) => ({ b: [1, 2, 1], a: [1, a1, a2] }));
  if (order % 2 && sos.length) { /* odd order: last section is first-order (a2=0) with a zero at -1 */ const l = sos[sos.length - 1]; l.b = [1, 1, 0]; }
  const dc = sosResponse(sos, 1e-6, fs);
  sos[0].b = sos[0].b.map((v) => v / dc);
  return sos;
}
function butterHigh(order, fc, fs) {
  if (!(order >= 1) || !Number.isFinite(fc)) throw new Error(`Butterworth high-pass design failed (order ${order}, cutoff ${fc} Hz, Fs ${fs} Hz)`);
  const wc = 2 * fs * Math.tan(Math.PI * fc / fs), fs2 = 2 * fs;
  const poles = butterProto(order).map((p) => bilin(cdiv([wc, 0], p), fs2));
  const sos = pairPoles(poles).map(([a1, a2]) => ({ b: [1, -2, 1], a: [1, a1, a2] }));
  if (order % 2 && sos.length) { const l = sos[sos.length - 1]; l.b = [1, -1, 0]; }
  const g = sosResponse(sos, 0.5 * fs * 0.999999, fs);
  sos[0].b = sos[0].b.map((v) => v / g);
  return sos;
}
function butterBand(order, f1, f2, fs) {
  const fs2 = 2 * fs;
  const wl = fs2 * Math.tan(Math.PI * f1 / fs), wu = fs2 * Math.tan(Math.PI * f2 / fs);
  const bw = wu - wl, w0 = Math.sqrt(wl * wu), poles = [];
  for (const p of butterProto(order)) {
    const a = [p[0] * bw / 2, p[1] * bw / 2], d = csqrt([a[0] * a[0] - a[1] * a[1] - w0 * w0, 2 * a[0] * a[1]]);
    poles.push(bilin([a[0] + d[0], a[1] + d[1]], fs2), bilin([a[0] - d[0], a[1] - d[1]], fs2));
  }
  const sos = pairPoles(poles).map(([a1, a2]) => ({ b: [1, 0, -1], a: [1, a1, a2] }));
  const f0d = fs / Math.PI * Math.atan(w0 / fs2), g = sosResponse(sos, f0d, fs);
  sos[0].b = sos[0].b.map((v) => v / g);
  return { sos, wn: [f1, f2] };
}
function buttordLow(fp, fst, gpass, gstop, fs) {
  const wp = Math.tan(Math.PI * fp / fs), ws = Math.tan(Math.PI * fst / fs);
  const GS = 10 ** (0.1 * gstop), GP = 10 ** (0.1 * gpass);
  const ord = Math.ceil(Math.log10((GS - 1) / (GP - 1)) / (2 * Math.log10(ws / wp)));
  const W0 = (GP - 1) ** (-1 / (2 * ord));
  const WN = W0 * 2 * fs * wp; // warped
  return { order: ord, fc: fs / Math.PI * Math.atan(WN / (2 * fs)) };
}
function buttordBand(fp, fst, gpass, gstop, fs) {
  const w = (f) => 2 * fs * Math.tan(Math.PI * f / fs);
  const passb = [w(fp[0]), w(fp[1])], stopb = [w(fst[0]), w(fst[1])];
  const GS = 10 ** (0.1 * gstop), GP = 10 ** (0.1 * gpass);
  const nat = Math.min(...stopb.map((s) => Math.abs((s * s - passb[0] * passb[1]) / (s * (passb[0] - passb[1])))));
  const ord = Math.ceil(Math.log10((GS - 1) / (GP - 1)) / (2 * Math.log10(nat)));
  const W0 = (GP - 1) ** (-1 / (2 * ord)), bw = passb[1] - passb[0];
  const WN0 = (W0 * bw + Math.sqrt(W0 * W0 * bw * bw + 4 * passb[0] * passb[1])) / 2, WN1 = passb[0] * passb[1] / WN0;
  const toHz = (W) => fs / Math.PI * Math.atan(W / (2 * fs));
  return { order: ord, wn: [toHz(Math.min(WN0, WN1)), toHz(Math.max(WN0, WN1))] };
}

/* ---------------------- sosfilt with state ---------------------- */
function sosfilt(sos, x, zi) { // zi: Array of [z1,z2] per section (mutated); returns Float64Array
  const y = Float64Array.from(x);
  for (let s = 0; s < sos.length; s++) {
    const { b, a } = sos[s]; const z = zi ? zi[s] : [0, 0];
    let z1 = z[0], z2 = z[1];
    for (let n = 0; n < y.length; n++) {
      const xn = y[n], yn = b[0] * xn + z1;
      z1 = b[1] * xn - a[1] * yn + z2; z2 = b[2] * xn - a[2] * yn; y[n] = yn;
    }
    z[0] = z1; z[1] = z2;
  }
  return y;
}
const newZi = (sos) => sos.map(() => [0, 0]);

/* ---------------------- Goertzel ---------------------- */
function goertzelPower(x, freqs, fs) {
  const out = new Float64Array(freqs.length);
  for (let k = 0; k < freqs.length; k++) {
    const c = 2 * Math.cos(2 * Math.PI * freqs[k] / fs); let s1 = 0, s2 = 0;
    for (let n = 0; n < x.length; n++) { const s0 = x[n] + c * s1 - s2; s2 = s1; s1 = s0; }
    out[k] = s1 * s1 + s2 * s2 - c * s1 * s2;
  }
  return out;
}

/* ---------------------- SystemDesign ---------------------- */
class SystemDesign {
  constructor(fsDsp = DSP_FS_DEFAULT, cfg = null) {
    this.cfg = cfg || defaultConfig(); const c = this.cfg;
    this.fs = fsDsp; this.nyq = fsDsp / 2;
    this.N = Math.round(c.window_ms * 1e-3 * fsDsp);
    this.hop = Math.max(1, Math.round(c.hop_ms * 1e-3 * fsDsp));
    this.frame = Math.max(1, Math.round(c.frame_ms * 1e-3 * fsDsp));
    this.guard = Math.round(c.guard_ms * 1e-3 * fsDsp);
    this.bin_hz = this.fs / this.N; this.step_hz = this.bin_hz / 2;
    this.tone_freqs = [...LOW_GROUP, ...HIGH_GROUP];
    this.tone_tol = this.tone_freqs.map((f) => this.tolHz(f));
    this.tone_ok = this.tone_freqs.map((f, i) => f + this.tone_tol[i] < 0.92 * this.nyq);
    const okF = this.tone_freqs.filter((_, i) => this.tone_ok[i]);
    this.f_max_valid = okF.length ? Math.max(...okF) : 0;
    this.undersampled = !this.tone_ok.every(Boolean);
    this.aa_f_pass = Math.ceil((F_MAX + this.tolHz(F_MAX)) / 100) * 100;
    this.dc_fc = 20;
    this.bpf_pass = this._bpfEdges();
    this._designBpf();
    // ENBW of the band-pass (one-sided trapz of |H|^2 over 0..nyq, 4096 pts)
    let acc = 0, prev = null; const M = 4096;
    for (let i = 0; i < M; i++) { const f = this.nyq * i / (M - 1), h = sosResponse(this.bpf_sos, Math.min(f, this.nyq * 0.999999), this.fs) ** 2; if (prev !== null) acc += 0.5 * (h + prev) * (this.nyq / (M - 1)); prev = h; }
    this.enbw_bpf = acc;
    this.offsets = this.tone_freqs.map((f, i) => { const k = Math.ceil(this.tone_tol[i] / this.step_hz) + 1; const o = []; for (let j = -k; j <= k; j++) o.push(j * this.step_hz); return o; });
    this.probe_freqs = this._chooseProbes();
  }
  tolHz(f) { const c = this.cfg, bin = 1 / (c.window_ms * 1e-3); return Math.max(c.freq_tol_pct / 100 * f, c.tol_floor_bins * bin); }
  _bpfEdges() {
    const tl = this.tolHz(F_MIN), th = this.tolHz(F_MAX);
    let fp1 = Math.round(0.85 * (F_MIN - tl) / 50) * 50;
    const fp2 = Math.min(Math.round(1.08 * (F_MAX + th) / 100) * 100, 0.85 * this.nyq);
    return [fp1, fp2, fp1 / 2, Math.min(fp2 * 1.9, 0.98 * this.nyq)];
  }
  _designBpf() {
    const [fp1, fp2, fs1, fs2] = this.bpf_pass; const info = {};
    let order, wn;
    try { const r = buttordBand([fp1, fp2], [fs1, fs2], 3, 30, this.fs); order = r.order; wn = r.wn; if (!isFinite(order)) throw 0; }
    catch (e) { order = 8; wn = [fp1, fp2]; }
    if (order > 8) { order = 8; wn = [fp1, fp2]; info.note = "order capped at 8 (Nyquist too close)"; }
    this.bpf_sos = butterBand(order, wn[0], wn[1], this.fs).sos;
    info.order = order; info.wn = wn;
    info.att_stop_lo_db = -20 * Math.log10(sosResponse(this.bpf_sos, fs1, this.fs) + 1e-12);
    info.att_stop_hi_db = -20 * Math.log10(sosResponse(this.bpf_sos, fs2, this.fs) + 1e-12);
    this.bpf_info = info;
  }
  _chooseProbes(want = 24) {
    const lo = this.bpf_pass[0] + 50, hi = this.bpf_pass[1] - 50, forb = [];
    this.tone_freqs.forEach((f, i) => forb.push([f, this.tone_tol[i] + 3 * this.bin_hz]));
    for (const l of LOW_GROUP) for (const h of HIGH_GROUP)
      for (const p of [2 * l, 3 * l, h - l, h + l, 2 * l - h, 2 * h - l, 2 * l + h, 2 * h + l]) forb.push([p, 1.5 * this.bin_hz]);
    const ok = [];
    for (let c = lo; c < hi; c += this.bin_hz) if (c < 0.92 * this.nyq && forb.every(([f, w]) => Math.abs(c - f) >= w)) ok.push(c);
    if (ok.length > want) { const o = []; for (let i = 0; i < want; i++) o.push(ok[Math.floor(i * (ok.length - 1) / (want - 1))]); return o; }
    return ok;
  }
  validateAllocation() {
    const out = [], tol = this.tone_tol, F = this.tone_freqs;
    for (const [name, G] of [["low", LOW_GROUP], ["high", HIGH_GROUP]]) {
      let minGap = 1e9, ratio = 1e9;
      for (let i = 0; i < 5; i++) { const g = G[i + 1] - G[i]; minGap = Math.min(minGap, g); ratio = Math.min(ratio, g / (this.tolHz(G[i]) + this.tolHz(G[i + 1]))); }
      out.push(`${name} group: min spacing ${minGap.toFixed(0)} Hz, spacing/(tol_i+tol_j) >= ${ratio.toFixed(2)}`);
    }
    let wh = 1e9, wi = 1e9;
    for (const l of LOW_GROUP) for (const h of HIGH_GROUP) {
      for (const p of [2 * l, 3 * l]) F.forEach((f, k) => { if (f === l || f === h || p < 500 || p > 3500) return; wh = Math.min(wh, Math.abs(p - f) - tol[k]); });
      for (const p of [h - l, h + l, 2 * l - h, 2 * h - l, 2 * l + h, 2 * h + l]) F.forEach((f, k) => { if (f === l || f === h || p < 500 || p > 3500) return; wi = Math.min(wi, Math.abs(p - f) - tol[k]); });
    }
    out.push(`harmonic (2f,3f) clearance from any other tolerance zone: ${wh.toFixed(1)} Hz`);
    out.push(`IM (f2+-f1, 2f1-f2, ...) clearance from any tolerance zone: ${wi.toFixed(1)} Hz`);
    out.push(`all tones on integer Goertzel bins of the ${this.cfg.window_ms} ms window (${+this.bin_hz.toPrecision(6)} Hz): ${F.every((f) => Math.abs(f / this.bin_hz - Math.round(f / this.bin_hz)) < 1e-6)}`);
    out.push(`noise probes available: ${this.probe_freqs.length}`);
    return out;
  }
  report() {
    const c = this.cfg, [fp1, fp2, fs1, fs2] = this.bpf_pass, g = (v) => String(+v.toPrecision(6)), L = [];
    L.push("=".repeat(78), "ENGINEERING CALCULATIONS (derived by SystemDesign)", "=".repeat(78));
    L.push(`Symbols                     : 36 = 6 low x 6 high tones`);
    L.push(`Low group  (Hz)             : ${LOW_GROUP.join(", ")}`);
    L.push(`High group (Hz)             : ${HIGH_GROUP.join(", ")}`);
    L.push(`Max signal frequency        : ${F_MAX} Hz (+tol -> ${(F_MAX + this.tolHz(F_MAX)).toFixed(1)} Hz)`);
    L.push(`DSP sample rate Fs          : ${g(this.fs)} Hz   (Fs/Fmax = ${(this.fs / F_MAX).toFixed(2)})`);
    L.push(`Nyquist frequency Fs/2      : ${g(this.nyq)} Hz`);
    L.push(`Analysis window T           : ${c.window_ms} ms -> N = ${this.N} samples`);
    L.push(`Frequency resolution 1/T    : ${g(this.bin_hz)} Hz (Goertzel step ${g(this.step_hz)} Hz)`);
    L.push(`Hop / frame                 : ${c.hop_ms} ms (${this.hop} samp) / ${c.frame_ms} ms (${this.frame} samp)`);
    L.push(`Tolerance                   : +-${c.freq_tol_pct} % (min ${c.tol_floor_bins} bin) -> ${Math.min(...this.tone_tol).toFixed(1)}..${Math.max(...this.tone_tol).toFixed(1)} Hz`);
    L.push(`Analog AA passband edge     : ${this.aa_f_pass} Hz; stopband edge = Fs_adc - ${this.aa_f_pass} Hz`);
    L.push(`DC blocker corner           : ${this.dc_fc} Hz`);
    L.push(`Digital band-pass (Butter.) : order ${this.bpf_info.order} (x2 poles), -3 dB edges ${fp1}-${fp2} Hz, stop edges ${fs1}/${fs2} Hz (${this.bpf_info.att_stop_lo_db.toFixed(0)}/${this.bpf_info.att_stop_hi_db.toFixed(0)} dB)`);
    L.push(`Tone duration limits        : ${c.min_tone_ms} ms .. ${c.max_tone_ms} ms; gap >= ${c.min_gap_ms} ms`);
    L.push(`Confirmation                : ${c.confirm_windows} consecutive windows (earliest decision ${c.guard_ms + c.window_ms + (c.confirm_windows - 1) * c.hop_ms} ms after onset)`);
    L.push(`Thresholds                  : TNR >= ${c.tone_to_noise_db} dB, SNR >= ${c.min_snr_db} dB, dominance >= ${c.dominance_db} dB, twist <= ${c.max_twist_db} dB, harmonics <= -${c.harmonic_db} dB, residual <= ${c.max_residual}`);
    L.push("Allocation checks:", ...this.validateAllocation().map((s) => "   " + s));
    return L.join("\n");
  }
}

/* ---------------------- DC blocker / band-pass / AA ---------------------- */
class DCBlocker {
  constructor(d) { this.R = 1 - 2 * Math.PI * d.dc_fc / d.fs; this.xp = 0; this.yp = 0; }
  process(x) { const y = new Float64Array(x.length); let xp = this.xp, yp = this.yp; const R = this.R;
    for (let n = 0; n < x.length; n++) { const v = x[n] - xp + R * yp; xp = x[n]; yp = v; y[n] = v; }
    this.xp = xp; this.yp = yp; return y; }
}
class BandpassFilter { constructor(d) { this.sos = d.bpf_sos; this.zi = newZi(this.sos); } process(x) { return sosfilt(this.sos, x, this.zi); } }

class AntiAliasFilter {
  constructor(fPass, adcFs, simFs = SIM_FS, gpass = 1, gstop = 60, maxOrder = 20) {
    this.f_pass = fPass; this.adc_fs = adcFs; this.sim_fs = simFs; this.f_stop = adcFs - fPass;
    this.insufficient = this.f_stop <= 1.15 * fPass;
    // The filter is designed with the bilinear transform at the simulation rate, so its stopband edge must stay below that rate's Nyquist.
    // For very fast ADCs (>= ~100 kHz, e.g. a 192 kHz sound card) the true edge Fs - Fpass is out of range and is clamped for the model.
    this.f_stop_design = Math.min(this.f_stop, 0.45 * simFs);
    this.clamped = !this.insufficient && this.f_stop_design < this.f_stop;
    if (this.insufficient) { this.order = 8; this.fc = 0.4 * adcFs; }
    else {
      const r = buttordLow(fPass, this.f_stop_design, gpass, gstop, simFs);
      this.order = Number.isFinite(r.order) && r.order >= 1 ? Math.min(r.order, maxOrder) : 2;
      this.fc = Number.isFinite(r.fc) && r.fc > 0 ? r.fc : 1.1 * fPass;
    }
    this.sos = butterLow(this.order, this.fc, simFs);
  }
  apply(x) { return sosfilt(this.sos, x, null); }
  response(freqs) { return freqs.map((f) => sosResponse(this.sos, f, this.sim_fs)); }
  describe() {
    let s = `Butterworth order ${this.order}, fc(-3dB)=${this.fc.toFixed(0)} Hz, passband<= ${this.f_pass.toFixed(0)} Hz, stopband>= ${this.f_stop.toFixed(0)} Hz, Nyquist=${(this.adc_fs / 2).toFixed(0)} Hz`;
    if (this.insufficient) s += "  [Fs < 2*(Fmax+tol): no valid AA filter exists]";
    else if (this.clamped) s += `  [model limit: designed for a ${this.f_stop_design.toFixed(0)} Hz stopband edge]`;
    return s;
  }
}

/* ---------------------- Streaming polyphase resampler ---------------------- */
const gcd = (a, b) => (b ? gcd(b, a % b) : a);
const bessI0 = (x) => { let s = 1, t = 1; for (let k = 1; k < 60; k++) { t *= (x / (2 * k)) ** 2; s += t; if (t < 1e-18 * s) break; } return s; };
class StreamResampler {
  constructor(fsIn, fsOut, fPass = 4000, att = 80) {
    this.fs_in = Math.round(fsIn); this.fs_out = Math.round(fsOut);
    const g = gcd(this.fs_in, this.fs_out); this.up = this.fs_out / g; this.down = this.fs_in / g;
    this.bypass = this.up === this.down; if (this.bypass) return;
    const fsUp = this.fs_in * this.up, fp = Math.min(fPass, 0.4 * Math.min(this.fs_in, this.fs_out));
    const fstop = Math.min(this.fs_in, this.fs_out) - fp, cutoff = 0.5 * (fp + fstop);
    const width = (fstop - fp) / (fsUp / 2);
    const beta = att > 50 ? 0.1102 * (att - 8.7) : att > 21 ? 0.5842 * (att - 21) ** 0.4 + 0.07886 * (att - 21) : 0;
    let nt = Math.ceil((att - 7.95) / 2.285 / (Math.PI * width) + 1); nt |= 1;
    const h = new Float64Array(nt), c = (nt - 1) / 2, wc = cutoff / fsUp * 2; let s = 0; const i0b = bessI0(beta);
    for (let k = 0; k < nt; k++) {
      const m = k - c, sinc = m === 0 ? wc : Math.sin(Math.PI * wc * m) / (Math.PI * m);
      const r = m / c, w = bessI0(beta * Math.sqrt(Math.max(0, 1 - r * r))) / i0b; h[k] = sinc * w; s += h[k];
    }
    for (let k = 0; k < nt; k++) h[k] *= this.up / s;
    this.h = h; this.ntaps = nt; this.c = c; this.f_pass = fp; this.f_stop = fstop;
    this.x = new Float64Array(0); this.x0 = 0; this.m = 0; // x0 = absolute index of x[0]; m = next output index
  }
  describe() { return this.bypass ? "Resampling: disabled (hardware rate = DSP rate)" :
    `Resampling: ${this.fs_in} -> ${this.fs_out} Hz (L/M = ${this.up}/${this.down}), Kaiser FIR ${this.ntaps} taps, pass<= ${this.f_pass.toFixed(0)} Hz, stop>= ${this.f_stop.toFixed(0)} Hz`; }
  process(xin) {
    if (this.bypass) return Float64Array.from(xin);
    this.x = concat(this.x, xin); const total = this.x0 + this.x.length, out = [];
    const { up, down, h, ntaps, c } = this;
    for (;;) {
      const pos = this.m * down + c, nmax = Math.floor(pos / up);
      if (nmax >= total) break;
      const nmin = Math.max(Math.ceil((pos - (ntaps - 1)) / up), 0); let acc = 0;
      for (let n = nmin; n <= nmax; n++) acc += this.x[n - this.x0] * h[pos - n * up];
      out.push(acc); this.m++;
    }
    const keepFrom = Math.max(Math.ceil((this.m * down + c - (ntaps - 1)) / up), 0), drop = keepFrom - this.x0;
    if (drop > 0 && drop <= this.x.length) { this.x = this.x.slice(drop); this.x0 = keepFrom; }
    return Float64Array.from(out);
  }
}

/* ---------------------- Sampler ---------------------- */
const Sampler = {
  sample(x, simFs, fs, ppm = 0) {
    const ratio = simFs / fs;
    if (Math.abs(ratio - Math.round(ratio)) < 1e-9 && ppm === 0) { const r = Math.round(ratio), o = new Float64Array(Math.ceil(x.length / r)); for (let i = 0; i < o.length; i++) o[i] = x[i * r]; return o; }
    const nOut = Math.floor((x.length - 1) / simFs * fs / (1 + ppm * 1e-6)), o = new Float64Array(nOut);
    for (let k = 0; k < nOut; k++) { // cubic (Catmull-Rom) interpolation of the heavily oversampled waveform
      const t = k / (fs * (1 + ppm * 1e-6)) * simFs, i = Math.floor(t), u = t - i;
      const p0 = x[Math.max(i - 1, 0)], p1 = x[i], p2 = x[Math.min(i + 1, x.length - 1)], p3 = x[Math.min(i + 2, x.length - 1)];
      o[k] = p1 + 0.5 * u * (p2 - p0 + u * (2 * p0 - 5 * p1 + 4 * p2 - p3 + u * (3 * (p1 - p2) + p3 - p0)));
    }
    return o;
  },
  quantise(x, bits) { if (bits <= 0) return x; const q = 2 ** (bits - 1) - 1, o = new Float64Array(x.length); for (let i = 0; i < x.length; i++) o[i] = Math.round(Math.max(-1, Math.min(1, x[i])) * q) / q; return o; },
  aliasFrequency(f, fs) { return Math.abs(f - Math.round(f / fs) * fs); },
};

/* ---------------------- Signal generation / channel ---------------------- */
function dualTone(ch, fs, durMs, amp = 0.5, imbDb = 0, devPct = 0, rampMs = 5, phases = [0, 0]) {
  const fl = charToFreqs(ch).map((f) => f * (1 + devPct / 100)), R = Math.round(rampMs * 1e-3 * fs), n = Math.round(durMs * 1e-3 * fs) + R;
  const A1 = amp / 2, amps = [A1, A1 * 10 ** (-imbDb / 20)], x = new Float64Array(n);
  for (let k = 0; k < 2; k++) { const w = 2 * Math.PI * fl[k] / fs; for (let i = 0; i < n; i++) x[i] += amps[k] * Math.sin(w * i + phases[k]); }
  for (let i = 0; i < R; i++) { const r = 0.5 * (1 - Math.cos(Math.PI * i / R)); x[i] *= r; x[n - 1 - i] *= r; }
  return x;
}
function pinkNoise(n, rng) {
  const M = nextPow2(n), re = rng.normals(M), im = new Float64Array(M); fft(re, im);
  for (let k = 0; k <= M / 2; k++) { const s = k === 0 ? 0 : 1 / Math.sqrt(k); re[k] *= s; im[k] *= s; if (k > 0 && k < M / 2) { re[M - k] = re[k]; im[M - k] = -im[k]; } }
  im[0] = 0; im[M / 2] = 0; fft(re, im, true);
  const y = re.slice(0, n), mu = mean(y); let v = 0; for (let i = 0; i < n; i++) v += (y[i] - mu) ** 2; const sd = Math.sqrt(v / n) + 1e-30;
  for (let i = 0; i < n; i++) y[i] = y[i] / sd; return y;
}
function slowRandom(n, fs, fc, rng) {
  const y = sosfilt(butterLow(2, fc, fs), rng.normals(n), null), mu = mean(y); let v = 0; for (let i = 0; i < n; i++) v += (y[i] - mu) ** 2;
  const sd = Math.sqrt(v / n) + 1e-30; for (let i = 0; i < n; i++) y[i] = y[i] / sd; return y;
}
function defaultChannel() {
  return { duration_ms: 300, amplitude: 0.5, snr_db: null, freq_dev_pct: 0, imbalance_db: 0, dc_offset: 0, harmonic_pct: 0,
    attenuation_db: 0, fading_pct: 0, background_db: null, transducer: false, adc_bits: 16, clock_ppm: 0, lead_ms: 400, tail_ms: 400, ramp_ms: 5 };
}
function transducerResponse(x, fs) {
  let y = sosfilt(butterHigh(2, 350, fs), x, null); y = sosfilt(butterLow(2, 4500, fs), y, null);
  const tilt = sosfilt(butterLow(1, 1500, fs), y, null), o = new Float64Array(y.length);
  for (let i = 0; i < o.length; i++) o[i] = 0.5 * y[i] + 0.5 * tilt[i]; return o;
}
function renderChannel(ch, fs, p, rng) { // -> {x, start, end}
  let tone = dualTone(ch, fs, p.duration_ms, p.amplitude, p.imbalance_db, p.freq_dev_pct, p.ramp_ms, [rng.next() * 2 * Math.PI, rng.next() * 2 * Math.PI]);
  const n = tone.length;
  if (p.fading_pct > 0) { const s = slowRandom(n, fs, 6, rng); for (let i = 0; i < n; i++) tone[i] *= Math.max(1 + p.fading_pct / 100 * s[i], 0); }
  const att = 10 ** (-p.attenuation_db / 20); for (let i = 0; i < n; i++) tone[i] *= att;
  if (p.transducer) tone = transducerResponse(tone, fs);
  if (p.harmonic_pct > 0) {
    let mx = 0; for (let i = 0; i < n; i++) mx = Math.max(mx, Math.abs(tone[i])); const A = Math.max(mx / 2, 1e-12), h = p.harmonic_pct / 100;
    for (let i = 0; i < n; i++) { const t = tone[i]; tone[i] = t + (2 * h / A) * t * t + (4 * h / (A * A)) * t * t * t; }
  }
  const lead = Math.floor(p.lead_ms * 1e-3 * fs), tail = Math.floor(p.tail_ms * 1e-3 * fs), x = new Float64Array(lead + n + tail);
  x.set(tone, lead);
  const ramp = Math.floor(p.ramp_ms * 1e-3 * fs), a = lead + ramp, b = lead + n - ramp; let pSig = 1e-12;
  if (b > a) { let m = 0; for (let i = a; i < b; i++) m += x[i]; m /= b - a; let v = 0; for (let i = a; i < b; i++) v += (x[i] - m) ** 2; pSig = v / (b - a); }
  if (p.snr_db != null) { const sg = Math.sqrt(pSig * (fs / 2) / (10 ** (p.snr_db / 10) * SNR_REF_BW)); for (let i = 0; i < x.length; i++) x[i] += sg * rng.normal(); }
  if (p.background_db != null) { const pk = pinkNoise(x.length, rng), g = Math.sqrt(pSig) * 10 ** (p.background_db / 20); for (let i = 0; i < x.length; i++) x[i] += g * pk[i]; }
  if (p.dc_offset) for (let i = 0; i < x.length; i++) x[i] += p.dc_offset;
  return { x, start: lead, end: lead + n };
}

/* ---------------------- Goertzel detector / validator ---------------------- */
class GoertzelDetector {
  constructor(d) {
    this.d = d; const N = d.N; this.win = new Float64Array(N);
    for (let k = 0; k < N; k++) this.win[k] = 0.5 - 0.5 * Math.cos(2 * Math.PI * k / N);
    this.sumw = sum(this.win); this.sumw2 = 0; for (const w of this.win) this.sumw2 += w * w;
    this.scale = 2 / this.sumw ** 2; this.enbw = d.fs * this.sumw2 / this.sumw ** 2;
    const fr = []; this.slices = []; let pos = 0;
    d.tone_freqs.forEach((f, i) => { const off = d.offsets[i]; off.forEach((o) => fr.push(f + o)); this.slices.push([pos, pos + off.length]); pos += off.length; });
    this.probe = [pos, pos + d.probe_freqs.length]; d.probe_freqs.forEach((f) => fr.push(f));
    this.all_freqs = Float64Array.from(fr);
  }
  analyze(seg) {
    const d = this.d, N = seg.length; let m = 0; for (let i = 0; i < N; i++) m += seg[i]; m /= N;
    const x = new Float64Array(N), xw = new Float64Array(N);
    for (let i = 0; i < N; i++) { x[i] = seg[i] - m; xw[i] = x[i] * this.win[i]; }
    const pw = goertzelPower(xw, this.all_freqs, d.fs); for (let i = 0; i < pw.length; i++) pw[i] *= this.scale;
    const pTone = new Float64Array(12), fEst = d.tone_freqs.slice(), inTol = new Array(12).fill(false), grids = [], eps = 1e-30;
    for (let i = 0; i < 12; i++) {
      const blk = pw.subarray(this.slices[i][0], this.slices[i][1]); grids.push(blk);
      if (!d.tone_ok[i]) continue;
      let k = 0; for (let j = 1; j < blk.length; j++) if (blk[j] > blk[k]) k = j;
      const off = d.offsets[i];
      if (k > 0 && k < blk.length - 1) {
        const y0 = Math.log(blk[k - 1] + eps), y1 = Math.log(blk[k] + eps), y2 = Math.log(blk[k + 1] + eps), den = y0 - 2 * y1 + y2; let delta;
        if (den < -1e-12) { delta = Math.max(-1, Math.min(1, 0.5 * (y0 - y2) / den)); pTone[i] = Math.exp(y1 - (y0 - y2) ** 2 / (8 * den)); }
        else { delta = 0; pTone[i] = blk[k]; }
        fEst[i] = d.tone_freqs[i] + off[k] + delta * d.step_hz; inTol[i] = Math.abs(fEst[i] - d.tone_freqs[i]) <= d.tone_tol[i];
      } else { pTone[i] = blk[k]; fEst[i] = d.tone_freqs[i] + off[k]; }
    }
    const probes = pw.subarray(this.probe[0], this.probe[1]); let sx = 0; for (const v of xw) sx += v * v;
    return { p_tone: pTone, f_est: fEst, in_tol: inTol, grid_power: grids, probe_power: probes, noise_bin: mean(probes), p_total: sx / this.sumw2, xw, samples: x };
  }
  harmonicPower(a, f0, order) {
    const fh = order * f0; if (fh > this.d.bpf_pass[1] || fh > 0.9 * this.d.nyq) return null;
    const p = goertzelPower(a.xw, [fh - this.d.step_hz, fh, fh + this.d.step_hz], this.d.fs); return Math.max(...p) * this.scale;
  }
}

class FrequencyValidator {
  constructor(d, det) { this.d = d; this.c = d.cfg; this.det = det; }
  evaluate(a) {
    const d = this.d, c = this.c, nb = Math.max(a.noise_bin, 1e-18), p = Array.from(a.p_tone, (v, i) => (d.tone_ok[i] ? v : 0));
    const v = { valid: true, char: null, i_low: -1, i_high: -1, f_low: 0, f_high: 0, err_low: 0, err_high: 0, p_low: 0, p_high: 0, noise_bin: nb, noise_ref: 0,
      snr_db: -99, tnr_low_db: -99, tnr_high_db: -99, dom_low_db: 0, dom_high_db: 0, twist_db: 0, harm_db: -99, residual: 0, confidence: 0, criteria: [], fail: [] };
    if (!d.tone_ok.slice(0, 6).some(Boolean) || !d.tone_ok.slice(6).some(Boolean)) { v.valid = false; v.fail.push("sampling rate too low: a tone group is above Nyquist"); return v; }
    const argmax = (arr, o) => { let k = 0; for (let i = 1; i < arr.length; i++) if (arr[i] > arr[k]) k = i; return k + o; };
    const il = argmax(p.slice(0, 6), 0), ih = argmax(p.slice(6), 6);
    const pl = Math.max(p[il], 1e-30), ph = Math.max(p[ih], 1e-30);
    const okL = d.tone_ok.slice(0, 6).filter(Boolean).length, okH = d.tone_ok.slice(6).filter(Boolean).length;
    const secL = okL > 1 ? Math.max(...p.slice(0, 6).filter((_, i) => i !== il)) : 0, secH = okH > 1 ? Math.max(...p.slice(6).filter((_, i) => i + 6 !== ih)) : 0;
    Object.assign(v, { char: freqsToChar(il, ih - 6), i_low: il, i_high: ih, f_low: a.f_est[il], f_high: a.f_est[ih], err_low: a.f_est[il] - d.tone_freqs[il], err_high: a.f_est[ih] - d.tone_freqs[ih], p_low: pl, p_high: ph });
    v.noise_ref = nb * SNR_REF_BW / this.det.enbw;
    const ps = Math.max(pl - nb, 0) + Math.max(ph - nb, 0);
    v.snr_db = db10(ps) - db10(v.noise_ref); v.tnr_low_db = db10(pl / nb); v.tnr_high_db = db10(ph / nb);
    v.dom_low_db = secL > 0 ? db10(pl) - db10(Math.max(secL, 1e-30)) : 99; v.dom_high_db = secH > 0 ? db10(ph) - db10(Math.max(secH, 1e-30)) : 99;
    v.twist_db = db10(pl) - db10(ph);
    const nIn = nb * d.enbw_bpf / this.det.enbw; v.residual = ps > 0 ? (a.p_total - ps - nIn) / ps : 99;
    let worst = -99;
    for (const [i, ft] of [[il, v.f_low], [ih, v.f_high]]) for (const order of [2, 3]) {
      const hp = this.det.harmonicPower(a, ft, order); if (hp !== null) worst = Math.max(worst, db10(Math.max(hp - nb, 0) + 1e-30) - db10(p[i]));
    }
    v.harm_db = worst;
    const add = (name, ok, txt) => { v.criteria.push([name, !!ok, txt]); if (!ok) v.fail.push(`${name}: ${txt}`); };
    const f1 = (x) => x.toFixed(1), sg = (x) => (x >= 0 ? "+" : "") + x.toFixed(1);
    add("Minimum energy", Math.sqrt(ps) >= c.min_rms, `tone RMS ${Math.sqrt(ps).toFixed(4)} (min ${c.min_rms})`);
    add("Low tone-to-noise", v.tnr_low_db >= c.tone_to_noise_db, `${f1(v.tnr_low_db)} dB (min ${c.tone_to_noise_db})`);
    add("High tone-to-noise", v.tnr_high_db >= c.tone_to_noise_db, `${f1(v.tnr_high_db)} dB (min ${c.tone_to_noise_db})`);
    add("Minimum SNR", v.snr_db >= c.min_snr_db, `${f1(v.snr_db)} dB (min ${c.min_snr_db})`);
    add("Low freq tolerance", a.in_tol[il], `error ${sg(v.err_low)} Hz (tol ${d.tone_tol[il].toFixed(1)})`);
    add("High freq tolerance", a.in_tol[ih], `error ${sg(v.err_high)} Hz (tol ${d.tone_tol[ih].toFixed(1)})`);
    add("Low dominance", v.dom_low_db >= c.dominance_db, `${f1(v.dom_low_db)} dB (min ${c.dominance_db})`);
    add("High dominance", v.dom_high_db >= c.dominance_db, `${f1(v.dom_high_db)} dB (min ${c.dominance_db})`);
    add("Tone balance (twist)", Math.abs(v.twist_db) <= c.max_twist_db, `${sg(v.twist_db)} dB (max ${c.max_twist_db})`);
    add("Harmonic rejection", v.harm_db <= -c.harmonic_db, `${f1(v.harm_db)} dB (max -${c.harmonic_db})`);
    add("Spectral purity", v.residual <= c.max_residual, `residual ${v.residual.toFixed(2)} (max ${c.max_residual})`);
    v.valid = v.fail.length === 0; if (!v.valid) v.char = null;
    const margins = [(v.snr_db - c.min_snr_db) / 10, (Math.min(v.tnr_low_db, v.tnr_high_db) - c.tone_to_noise_db) / 10,
      (Math.min(v.dom_low_db, v.dom_high_db) - c.dominance_db) / 10, (c.max_twist_db - Math.abs(v.twist_db)) / 10, (-c.harmonic_db - v.harm_db) / 10];
    v.confidence = v.valid ? Math.max(0, Math.min(1, Math.min(...margins))) : 0;
    return v;
  }
}

/* ---------------------- Tone detector ---------------------- */
class ToneDetector {
  constructor(d) {
    const c = d.cfg; this.c = c; this.on_ratio = 10 ** (c.onset_db / 10); this.off_ratio = 10 ** (c.offset_db / 10);
    this.settle = Math.ceil(c.settle_ms / c.frame_ms); this.calib = Math.ceil(c.calib_ms / c.frame_ms); this.gap_frames = Math.ceil(c.min_gap_ms / c.frame_ms);
    this.abs_thr = 0.25 * c.min_rms ** 2; this.rel_off = 10 ** (-c.offset_rel_db / 10); this.reset();
  }
  reset() { this.fidx = 0; this.floor = null; this.buf = []; this.state = 0; this.on_count = 0; this.off_count = 0; this.last_active = -1; this.level = 0; }
  get calibrating() { return this.floor === null; }
  get thr_on() { return Math.max((this.floor || 0) * this.on_ratio, this.abs_thr); }
  get thr_off() { return Math.max((this.floor || 0) * this.off_ratio, 0.5 * this.abs_thr); }
  forceFloor(p) { this.floor = Math.max(p, 1e-16); this.state = 0; this.on_count = 0; this.off_count = 0; }
  update(p) {
    const f = this.fidx++;
    if (this.floor === null) {
      if (f >= this.settle) this.buf.push(p);
      if (this.buf.length >= this.calib) this.floor = Math.max(median(this.buf), 1e-16);
      return null;
    }
    if (this.state === 0) {
      if (p > this.thr_on) {
        this.on_count++;
        if (this.on_count >= this.c.onset_debounce_frames) { this.state = 1; this.last_active = f; this.off_count = 0; this.level = p; return ["onset", f - (this.on_count - 1)]; }
      } else { this.on_count = 0; this.floor = Math.max(this.floor + this.c.floor_alpha * (p - this.floor), 1e-16); }
    } else if (p > Math.max(this.thr_off, this.rel_off * this.level)) {
      this.last_active = f; this.off_count = 0; this.level += (p > this.level ? 0.3 : 0.02) * (p - this.level);
    } else { this.off_count++; if (this.off_count >= this.gap_frames) { this.state = 0; this.on_count = 0; return ["offset", this.last_active]; } }
    return null;
  }
}

/* ---------------------- Streaming receiver ---------------------- */
class StreamingReceiver {
  constructor(design, keepHistory = false, historyS = 2.5) {
    this.d = design; this.c = design.cfg; this.det = new GoertzelDetector(design); this.val = new FrequencyValidator(design, this.det);
    this.tone = new ToneDetector(design); this.keep_history = keepHistory; this.hist_n = Math.floor(historyS * design.fs); this.resetStream();
  }
  resetStream() {
    this.dc = new DCBlocker(this.d); this.bpf = new BandpassFilter(this.d); this.tone.reset();
    this.buf = new Float64Array(0); this.buf0 = 0; this.n_in = 0; this.frame_ptr = 0; this.seg = null; this.events = [];
    this.hist_raw = new Float64Array(0); this.hist_filt = new Float64Array(0);
    this.last_analysis = null; this.last_verdict = null; this.best_analysis = null; this.best_verdict = null; this.status = "CALIBRATING";
  }
  time(s) { return s / this.d.fs; }
  process(x) {
    if (!x.length) return [];
    const y = this.bpf.process(this.dc.process(x));
    if (this.keep_history) { this.hist_raw = concat(this.hist_raw, x).slice(-this.hist_n); this.hist_filt = concat(this.hist_filt, y).slice(-this.hist_n); }
    this.buf = concat(this.buf, y); this.n_in += y.length;
    const F = this.d.frame, nfr = Math.floor((this.n_in - this.frame_ptr) / F);
    for (let k = 0; k < nfr; k++) {
      const a = this.frame_ptr - this.buf0; let s = 0; for (let i = 0; i < F; i++) { const v = this.buf[a + i]; s += v * v; }
      this._onFrame(this.frame_ptr, s / F); this.frame_ptr += F;
    }
    let keep = Math.floor(0.6 * this.d.fs); if (this.seg) keep = Math.max(keep, this.n_in - this.seg.next_win + this.d.N);
    if (this.buf.length > keep) { const drop = this.buf.length - keep; this.buf = this.buf.slice(drop); this.buf0 += drop; }
    const ev = this.events; this.events = []; return ev;
  }
  snapshot() {
    const seg = this.seg; let toneMs = 0;
    if (seg) toneMs = (Math.min(this.n_in, (this.tone.last_active + 1) * this.d.frame) - seg.onset) / this.d.fs * 1e3;
    const raw = this.buf.slice(-Math.floor(0.25 * this.d.fs)); let s = 0; for (const v of raw) s += v * v;
    return { status: this.status, tone_ms: Math.max(toneMs, 0), consec: seg ? seg.consec : 0, n_win: seg ? seg.n_win : 0, floor: this.tone.floor || 0,
      level_rms: raw.length ? Math.sqrt(s / raw.length) : 0, analysis: this.last_analysis, verdict: this.last_verdict,
      best_analysis: this.best_analysis, best_verdict: this.best_verdict, hist_raw: this.hist_raw, hist_filt: this.hist_filt, active: !!seg };
  }
  _emit(kind, char, seg, tEvent, kw = {}) {
    this.events.push(Object.assign({ kind, char, onset_s: this.time(seg.onset), t_event_s: this.time(tEvent), duration_ms: 0, latency_ms: 0, low_hz: 0, high_hz: 0,
      err_low: 0, err_high: 0, p_low: 0, p_high: 0, noise: 0, snr_db: 0, n_windows: 0, reason: "" }, kw));
  }
  _onFrame(start, p) {
    const F = this.d.frame, tr = this.tone.update(p);
    if (this.tone.calibrating) { this.status = "CALIBRATING"; return; }
    if (tr && tr[0] === "onset") {
      this.seg = { onset: tr[1] * F, next_win: tr[1] * F + this.d.guard, n_win: 0, consec: 0, cand: null, locked: null, lock_v: [], overlong: false, lock_t: 0, last_v: null, recent: [] };
      this.status = "TONE ACTIVE";
    } else if (tr && tr[0] === "offset") { this._endSegment((tr[1] + 1) * F); return; }
    if (this.seg) this._service(start + F);
  }
  _service(now) {
    const seg = this.seg, d = this.d, c = this.c, avail = Math.min(now, (this.tone.last_active + 1) * d.frame), durMs = (avail - seg.onset) / d.fs * 1000;
    if (durMs > c.stuck_ms) { let s = 0; const t = this.buf.slice(-Math.floor(0.2 * d.fs)); for (const v of t) s += v * v; this.tone.forceFloor(s / t.length); this.seg = null; this.status = "LISTENING"; return; }
    if (durMs > c.max_tone_ms + c.max_margin_ms && !seg.overlong) {
      seg.overlong = true; this._emit("OVERLONG", seg.locked, seg, now, { duration_ms: durMs, n_windows: seg.n_win, reason: "tone longer than max duration (confirmation revoked)" }); this.status = "OVERLONG";
    }
    if (seg.overlong || seg.locked) return;
    while (seg.next_win + d.N <= avail) {
      const a = seg.next_win - this.buf0, an = this.det.analyze(this.buf.subarray(a, a + d.N)), v = this.val.evaluate(an);
      this.last_analysis = an; this.last_verdict = v; seg.last_v = v; seg.n_win++; seg.next_win += d.hop;
      if (v.valid) { if (v.char === seg.cand) seg.consec++; else { seg.cand = v.char; seg.consec = 1; seg.recent = []; } seg.recent.push(v); }
      else { seg.cand = null; seg.consec = 0; seg.recent = []; }
      if (seg.consec >= c.confirm_windows) { this._lock(seg, an, v, seg.next_win - d.hop + d.N); return; }
    }
  }
  _avg(rec, k) { return mean(rec.map((r) => r[k])); }
  _lock(seg, an, v, tEnd) {
    seg.locked = v.char; seg.lock_t = tEnd; const rec = seg.recent, m = (k) => this._avg(rec, k); seg.lock_v = rec; this.best_analysis = an; this.best_verdict = v;
    const ms = (tEnd - seg.onset) / this.d.fs * 1e3;
    this._emit("CONFIRMED", v.char, seg, tEnd, { duration_ms: ms, latency_ms: ms, low_hz: m("f_low"), high_hz: m("f_high"), err_low: m("err_low"), err_high: m("err_high"),
      p_low: m("p_low"), p_high: m("p_high"), noise: m("noise_bin"), snr_db: m("snr_db"), n_windows: seg.n_win, reason: "K consecutive windows agree" });
    this.status = "CONFIRMED";
  }
  _endSegment(endSample) {
    const seg = this.seg, c = this.c; this.seg = null; const dur = (endSample - seg.onset) / this.d.fs * 1000;
    if (seg.overlong) { this.status = "LISTENING"; return; }
    const tNow = endSample + c.min_gap_ms * 1e-3 * this.d.fs;
    if (dur < 30) { this.status = "LISTENING"; return; }
    if (dur < c.min_tone_ms - c.duration_tol_ms) {
      this._emit("TOO_SHORT", null, seg, tNow, { duration_ms: dur, n_windows: seg.n_win, reason: `tone ${dur.toFixed(0)} ms < ${c.min_tone_ms.toFixed(0)} ms` + (seg.locked ? " (confirmation revoked)" : "") }); this.status = "TOO SHORT";
    } else if (seg.locked) {
      const rec = seg.lock_v, m = (k) => this._avg(rec, k);
      this._emit("COMMIT", seg.locked, seg, tNow, { duration_ms: dur, latency_ms: (seg.lock_t - seg.onset) / this.d.fs * 1e3, low_hz: m("f_low"), high_hz: m("f_high"),
        err_low: m("err_low"), err_high: m("err_high"), p_low: m("p_low"), p_high: m("p_high"), noise: m("noise_bin"), snr_db: m("snr_db"), n_windows: seg.n_win, reason: "accepted" });
      this.status = "COMMITTED";
    } else {
      const v = seg.last_v, why = v === null ? "no analysis window completed" : v.fail.length ? v.fail.slice(0, 3).join("; ") : "windows disagree";
      this._emit("INVALID", null, seg, tNow, { duration_ms: dur, n_windows: seg.n_win, reason: why }); this.status = "INVALID / NO SIGNAL";
    }
  }
}

/* ---------------------- Simulation pipeline ---------------------- */
class SimulationPipeline {
  constructor(cfg) { this.cfg = cfg || defaultConfig(); this.designs = new Map(); this.aas = new Map(); }
  design(fs) { const k = fs + JSON.stringify(this.cfg); if (!this.designs.has(k)) this.designs.set(k, new SystemDesign(fs, this.cfg)); return this.designs.get(k); }
  aaFilter(fp, adc) { const k = fp + "|" + adc; if (!this.aas.has(k)) this.aas.set(k, new AntiAliasFilter(fp, adc)); return this.aas.get(k); }
  simulate(ch, params, st, seed) {
    const rng = new Rng(seed), r = renderChannel(ch, SIM_FS, params, rng);
    return this.processAnalog(r.x, r.start / SIM_FS, st, params.adc_bits, params.clock_ppm);
  }
  processAnalog(xAnalog, toneStartS, st, adcBits = 16, ppm = 0) {
    const t0 = performance.now(), dspFs = Math.min(st.dsp_fs || DSP_FS_DEFAULT, st.adc_fs), design = this.design(dspFs), aa = this.aaFilter(design.aa_f_pass, st.adc_fs);
    const xAA = st.aa_enabled ? aa.apply(xAnalog) : xAnalog, xAdc = Sampler.quantise(Sampler.sample(xAA, SIM_FS, st.adc_fs, ppm), adcBits);
    const rs = new StreamResampler(st.adc_fs, dspFs), rx = new StreamingReceiver(design, !!st.keep_arrays), events = [], chunk = Math.max(1, Math.floor(0.02 * st.adc_fs));
    for (let i = 0; i < xAdc.length; i += chunk) events.push(...rx.process(rs.process(xAdc.subarray(i, i + chunk))));
    const commit = events.find((e) => e.kind === "COMMIT"), kinds = events.map((e) => e.kind);
    const cat = commit ? "DECODED" : kinds.includes("OVERLONG") ? "OVERLONG" : kinds.includes("TOO_SHORT") ? "TOO_SHORT" : kinds.includes("INVALID") ? "INVALID" : "NO_SIGNAL";
    const conf = events.find((e) => e.kind === "CONFIRMED");
    return { events, committed: commit ? commit.char : null, category: cat, latency_ms: conf ? (conf.t_event_s - toneStartS) * 1000 : null,
      proc_ms: performance.now() - t0, design, aa, resampler: rs, receiver: rx, adc_fs: st.adc_fs, dsp_fs: dspFs, tone_start_s: toneStartS, arrays: { x_aa: xAA, x_adc: xAdc } };
  }
}

/* FFT magnitude spectrum for display (Hann, zero-padded) -> {f, db} */
function displaySpectrum(x, fs, nfft = 4096) {
  const n = x.length, M = Math.max(nfft, nextPow2(n)), re = new Float64Array(M), im = new Float64Array(M); let sw = 0;
  for (let i = 0; i < n; i++) { const w = 0.5 - 0.5 * Math.cos(2 * Math.PI * i / n); re[i] = x[i] * w; sw += w; }
  fft(re, im); const f = [], db = [];
  for (let k = 0; k <= M / 2; k++) { f.push(k * fs / M); db.push(20 * Math.log10(Math.hypot(re[k], im[k]) * 2 / sw + 1e-9)); }
  return { f, db };
}

</script>

<script setup>
import { ref, reactive, computed, onMounted, onBeforeUnmount, nextTick, watch } from 'vue';
import AlertBanner from './components/AlertBanner.vue';
import CollapsibleSection from './components/CollapsibleSection.vue';
import KeyValueList from './components/KeyValueList.vue';
import ModalDialog from './components/ModalDialog.vue';
import NumberField from './components/NumberField.vue';
import ResultCard from './components/ResultCard.vue';
import SegmentedControl from './components/SegmentedControl.vue';

const ADC_RATES = [3000, 4000, 6000, 8000, 11025, 16000, 22050, 32000, 44100, 48000, 96000];
const TABS = ['Waveforms', 'Spectrum', 'Goertzel energy', 'Sampling', 'Reconstruction', 'AA filter', 'SNR vs accuracy'];
const DET_KEYS = ['Low frequency', 'High frequency', 'Frequency error', 'Low-frequency energy', 'High-frequency energy', 'Noise energy',
  'Estimated SNR', 'Status / confidence', 'Tone duration', 'Confirmed windows'];
const COL = { low: '#1f77b4', high: '#ff7f0e', det: '#d62728', noise: '#7f7f7f', green: '#2ca02c', purple: '#9467bd' };

const sigFields = [['dur', 'Tone duration (ms)', 20, 5000, 50], ['snr', 'SNR (dB)', -30, 60, 5], ['amp', 'Signal amplitude (0-1)', 0.001, 1, 0.05],
  ['dev', 'Frequency deviation (%)', -10, 10, 0.5], ['imb', 'Amplitude imbalance (dB)', -20, 20, 1], ['dc', 'DC offset (0-1)', -0.9, 0.9, 0.05],
  ['hd', 'Harmonic distortion (%)', 0, 50, 5], ['att', 'Attenuation (dB)', 0, 80, 5], ['fade', 'Random amplitude variation (%)', 0, 60, 5], ['bits', 'ADC bits', 4, 24, 1]];
const decFields = [['min_snr', 'Minimum SNR (dB)', -20, 30, 1], ['tnr', 'Tone-to-noise (dB)', 3, 40, 1], ['tol', 'Frequency tolerance (%)', 0.2, 5, 0.1],
  ['win', 'Analysis window (ms)', 40, 200, 10], ['K', 'Confirmation windows K', 1, 6, 1], ['min_rms', 'Min tone RMS (0-1)', 0.0001, 0.5, 0.001],
  ['twist', 'Max twist (dB)', 3, 30, 1], ['harm', 'Harmonic rejection (dB)', 3, 40, 1], ['resid', 'Max residual (ratio)', 0.05, 2, 0.05]];

/* ------------------------------ reactive UI state ------------------------------ */
const mode = ref('sim');
const sig = reactive({ char: 'A', dur: 300, snr: 20, clean: false, amp: 0.5, dev: 0, imb: 0, dc: 0, hd: 0, att: 0, fade: 0, bg_on: false, bg: -25,
  trans: false, bits: 16, adc_fs: 48000, aa: true, cmp_fs: 4000 });
const c0 = defaultConfig();
const decDefaults = () => ({ min_snr: c0.min_snr_db, tnr: c0.tone_to_noise_db, tol: c0.freq_tol_pct, win: c0.window_ms, K: c0.confirm_windows,
  min_rms: c0.min_rms, twist: c0.max_twist_db, harm: c0.harmonic_db, resid: c0.max_residual });
const dec = reactive(decDefaults());
const det = reactive({ big: '-', ...Object.fromEntries(DET_KEYS.map((k) => [k, '-'])) });
const history = ref([]);
const logLines = ref([]);
const status = ref('Ready.');
const errMsg = ref('');
const notice = ref('');
const modal = ref(null);
const tab = ref('Waveforms');
const inputs = ref([]);
const outputs = ref([]);
const selIn = ref('');
const selOut = ref('');
const listening = ref(false);
const recording = ref(false);
const decoding = ref(false);
const busy = ref(false);
const cfgVersion = ref(0);
const liveHw = ref(0);
const canSetSink = typeof AudioContext !== 'undefined' && 'setSinkId' in AudioContext.prototype;
const canvases = {};
const plotWrap = ref(null);
const logEl = ref(null);

/* ------------------------------ UI-only state (navigation + derived display values; no DSP here) ------------------------------ */
const PANELS = [{ value: 'run', label: 'Run' }, { value: 'signal', label: 'Signal' }, { value: 'decoder', label: 'Decoder' }, { value: 'details', label: 'Details' }];
const MODE_OPTIONS = [{ value: 'sim', label: 'Simulation' }, { value: 'live', label: 'Real-time' }];
const GROUP_START = new Set(['Sampling', 'SNR vs accuracy']);      // a divider is drawn before these plot tabs
const TAB_HELP = {
  'Waveforms': 'Raw and filtered signal at the decoder’s working sample rate.',
  'Spectrum': 'Frequency content of the last analysis window. Blue and orange lines mark the valid low and high tones; red marks the detected pair.',
  'Goertzel energy': 'Energy measured at every valid tone frequency, against the noise floor and the detection threshold.',
  'Sampling': 'How the selected character looks when sampled at the chosen sampling frequency (Signal tab).',
  'Reconstruction': 'Original signal versus its reconstruction at two sampling rates. A low rate shows aliasing.',
  'AA filter': 'Frequency response of the anti-aliasing filter, and how it removes an out-of-band interferer.',
  'SNR vs accuracy': 'Decoding accuracy across noise levels, using 10 random characters per point. Takes a few seconds to run.',
};
const IMPAIRMENT_KEYS = ['amp', 'dev', 'imb', 'dc', 'hd', 'att', 'fade', 'bits', 'trans', 'bg_on'];
const BASIC_SIG = ['dur', 'snr'];
const basicSigFields = sigFields.filter((f) => BASIC_SIG.includes(f[0]));
const advSigFields = sigFields.filter((f) => !BASIC_SIG.includes(f[0]));
const decGroups = [
  { title: 'Sensitivity', keys: ['min_snr', 'tnr', 'min_rms'] },
  { title: 'Timing', keys: ['win', 'K', 'tol'] },
  { title: 'Rejection rules', keys: ['twist', 'harm', 'resid'] },
].map((g) => ({ title: g.title, fields: decFields.filter((f) => g.keys.includes(f[0])) }));

const panel = ref('run');
const acc = reactive({ devices: false, impair: false, detect: true, dsp: false, log: false });   // which collapsible sections are open
const levelDb = ref(-90);
const snrDone = ref(false);
const sigDefaults = { ...sig };
const appliedDec = ref(JSON.stringify(dec));
const decDirty = computed(() => JSON.stringify(dec) !== appliedDec.value);
const panelOptions = computed(() => PANELS.map((p) => (p.value === 'decoder' && decDirty.value ? { ...p, dot: true } : p)));
const impairmentCount = computed(() => IMPAIRMENT_KEYS.filter((k) => sig[k] !== sigDefaults[k]).length);
function resetImpairments() { [...IMPAIRMENT_KEYS, 'bg'].forEach((k) => { sig[k] = sigDefaults[k]; }); }

const appState = computed(() => {
  if (recording.value) return { kind: 'rec', label: 'Recording' };
  if (listening.value) return { kind: 'live', label: 'Listening' };
  if (decoding.value) return { kind: 'busy', label: 'Decoding' };
  if (busy.value) return { kind: 'busy', label: 'Working' };
  return { kind: 'idle', label: 'Ready' };
});
const deviceSummary = computed(() => (inputs.value.length ? inName() : 'No input found'));

// Turns the decoder's raw status text into a badge + short note for the result card.
const verdict = computed(() => {
  const raw = String(det['Status / confidence'] == null ? '-' : det['Status / confidence']).trim(), u = raw.toUpperCase();
  const [head, ...rest] = raw.split(/\s{2,}/);                       // live text looks like "STATE   input level -42 dBFS"
  const tail = rest.join('  ').replace(/input level\s*-?[\d.]+\s*dBFS/i, '').trim();
  const mk = (kind, label, note = tail) => ({ badge: { kind, label }, note });
  if (!raw || raw === '-') return mk('neutral', 'Waiting for a tone', '');
  if (u.startsWith('ACCEPTED') || u.startsWith('COMMITTED')) return mk('success', 'Accepted');
  if (u.startsWith('CONFIRMED')) return mk('info', 'Confirmed', 'Waiting for the tone to end.');
  if (u.includes('TOO SHORT')) return mk('danger', 'Tone too short', 'Shorter than the minimum accepted tone length.');
  if (u.includes('OVERLONG')) return mk('danger', 'Tone too long', 'Longer than the maximum accepted tone length.');
  if (u.includes('INVALID')) return mk('danger', 'No valid signal');
  if (u.startsWith('REJECTED')) return mk('danger', 'Rejected');
  if (u.startsWith('TONE ACTIVE')) return mk('info', 'Tone detected');
  if (u.startsWith('CALIBRATING')) return mk('neutral', 'Calibrating noise floor', 'Stay quiet for a moment.');
  if (u.startsWith('LISTENING')) return mk('neutral', 'Listening');
  return mk('neutral', head);
});
const resultStats = computed(() => [
  { label: 'Low tone', value: det['Low frequency'] }, { label: 'High tone', value: det['High frequency'] },
  { label: 'SNR', value: det['Estimated SNR'] }, { label: 'Duration', value: det['Tone duration'] },
]);
watch(mode, (m) => { if (m === 'live') acc.devices = true; });      // reveal device pickers when switching to real-time

/* ------------------------------ non-reactive engine state ------------------------------ */
let cfg = defaultConfig();
let pipe = new SimulationPipeline(cfg);
let lastResult = null;      // { receiver, design, dsp_fs }
let snrReport = null;
let actx = null, stream = null, node = null, resampler = null, liveRx = null, pollTimer = null, lastDraw = 0, playCtx = null;
let recChunks = [], recStart = 0, recTimer = null, recFs = 0, droppedBlocks = 0;
let resizeObs = null;
let defaultDesign = null;

const num = (v, d, lo, hi) => { let x = Number(v); if (!Number.isFinite(x)) x = d; if (lo != null) x = Math.max(lo, x); if (hi != null) x = Math.min(hi, x); return x; };
const setError = (m) => { errMsg.value = m || ''; };
const pad2 = (n) => String(n).padStart(2, '0');
function log(msg) {
  const t = new Date();
  logLines.value = [...logLines.value.slice(-199), `${pad2(t.getHours())}:${pad2(t.getMinutes())}:${pad2(t.getSeconds())} ${msg}`];
  nextTick(() => { if (logEl.value) logEl.value.scrollTop = logEl.value.scrollHeight; });
}
const yieldUi = () => new Promise((r) => setTimeout(r, 0));

/* ------------------------------ parameters ------------------------------ */
function channelParams() {
  return { ...defaultChannel(), duration_ms: num(sig.dur, 300, 10, 6000), amplitude: num(sig.amp, 0.5, 1e-4, 1), snr_db: sig.clean ? null : num(sig.snr, 20, -40, 80),
    freq_dev_pct: num(sig.dev, 0, -20, 20), imbalance_db: num(sig.imb, 0, -40, 40), dc_offset: num(sig.dc, 0, -0.95, 0.95), harmonic_pct: num(sig.hd, 0, 0, 100),
    attenuation_db: num(sig.att, 0, 0, 120), fading_pct: num(sig.fade, 0, 0, 90), background_db: sig.bg_on ? num(sig.bg, -25) : null,
    transducer: sig.trans, adc_bits: Math.round(num(sig.bits, 16, 4, 24)) };
}
const simSettings = (keep = true) => ({ adc_fs: num(sig.adc_fs, 48000, 1000, 96000), aa_enabled: sig.aa, dsp_fs: DSP_FS_DEFAULT, keep_arrays: keep });

function applyDecoder() {
  const c = defaultConfig();
  c.min_snr_db = num(dec.min_snr, c.min_snr_db); c.tone_to_noise_db = num(dec.tnr, c.tone_to_noise_db);
  c.freq_tol_pct = num(dec.tol, c.freq_tol_pct, 0.2, 5); c.window_ms = num(dec.win, c.window_ms, 40, 200);
  c.confirm_windows = Math.round(num(dec.K, c.confirm_windows, 1, 6)); c.min_rms = num(dec.min_rms, c.min_rms, 1e-5, 0.5);
  c.max_twist_db = num(dec.twist, c.max_twist_db); c.harmonic_db = num(dec.harm, c.harmonic_db); c.max_residual = num(dec.resid, c.max_residual);
  const need = c.guard_ms + c.window_ms + (c.confirm_windows - 1) * c.hop_ms;
  notice.value = need > c.min_tone_ms - c.duration_tol_ms
    ? `Timing conflict: ${c.confirm_windows} windows of ${c.window_ms} ms need ${need} ms after onset, but the minimum accepted tone is ${c.min_tone_ms - c.duration_tol_ms} ms. ` +
      'A shortest-length (150 ms) tone can no longer be confirmed. Reduce the window or K, or accept that only longer tones decode.' : '';
  cfg = c; pipe = new SimulationPipeline(c); cfgVersion.value++;
  if (listening.value) { stopListening(); startListening(); }
  appliedDec.value = JSON.stringify(dec);
  status.value = 'Decoder settings applied.';
}
function resetDecoder() { Object.assign(dec, decDefaults()); applyDecoder(); }

/* ------------------------------ DSP info panel ------------------------------ */
const dspInfo = computed(() => {
  cfgVersion.value;
  const live = mode.value === 'live';
  try {
    const hw = live ? (liveHw.value || 48000) : num(sig.adc_fs, 48000, 1000, 96000), dsp = Math.min(DSP_FS_DEFAULT, hw), d = pipe.design(dsp), rs = new StreamResampler(hw, dsp);
    const [fp1, fp2, fs1, fs2] = d.bpf_pass, g = (v) => String(+v.toPrecision(6));
    return {
      'Hardware sample rate': `${g(hw)} Hz` + (live ? '' : '  (simulated ADC)'),
      'DSP sample rate': `${g(dsp)} Hz`,
      'Resampling': (rs.bypass ? 'Disabled  ' : 'Enabled  ') + (rs.bypass ? '' : rs.describe()),
      'Nyquist frequency': `${g(d.nyq)} Hz   (Fs > 2 Fmax: ${g(dsp)} > ${2 * F_MAX})`,
      'Maximum signal frequency': `${F_MAX} Hz nominal, ${g(d.f_max_valid)} Hz usable at this Fs` + (d.undersampled ? '   ** UNDERSAMPLED **' : ''),
      'Anti-aliasing filter': live ? 'hardware ADC anti-alias filter + digital FIR in the resampler' : pipe.aaFilter(d.aa_f_pass, hw).describe() + (sig.aa ? '' : '  [BYPASSED]'),
      'Band-pass / filter cutoff': `DC blocker ${d.dc_fc} Hz; Butterworth BPF order ${d.bpf_info.order}: ${fp1}-${fp2} Hz (-3 dB), stop ${fs1}/${fs2} Hz`,
      'Frequency tolerance': `+-${Math.min(...d.tone_tol).toFixed(1)} .. +-${Math.max(...d.tone_tol).toFixed(1)} Hz (${d.cfg.freq_tol_pct} %)`,
      'Analysis window': `${d.cfg.window_ms} ms, hop ${d.cfg.hop_ms} ms, resolution ${g(d.bin_hz)} Hz`,
      'Samples per window': String(d.N),
    };
  } catch (e) { return { 'DSP configuration error': e.message }; }
});

/* ------------------------------ detection panel / events ------------------------------ */
const f1 = (x) => x.toFixed(1), sgn = (x) => (x >= 0 ? '+' : '') + x.toFixed(1);
function setDet({ v = null, ev = null, st = '', toneMs = null, consec = null, char = null } = {}) {
  if (ev && (ev.kind === 'CONFIRMED' || ev.kind === 'COMMIT')) {
    det.big = ev.char || '-'; det['Low frequency'] = `${f1(ev.low_hz)} Hz`; det['High frequency'] = `${f1(ev.high_hz)} Hz`;
    det['Frequency error'] = `low ${sgn(ev.err_low)} Hz / high ${sgn(ev.err_high)} Hz`;
    det['Low-frequency energy'] = `${f1(db10(ev.p_low))} dB`; det['High-frequency energy'] = `${f1(db10(ev.p_high))} dB`;
    det['Noise energy'] = `${f1(db10(ev.noise))} dB (per bin)`; det['Estimated SNR'] = `${f1(ev.snr_db)} dB`;
    det['Tone duration'] = `${ev.duration_ms.toFixed(0)} ms`; det['Confirmed windows'] = `${cfg.confirm_windows} / ${cfg.confirm_windows}`;
  } else if (v) {
    det.big = char || v.char || '-';
    if (v.i_low >= 0) {
      det['Low frequency'] = `${f1(v.f_low)} Hz`; det['High frequency'] = `${f1(v.f_high)} Hz`; det['Frequency error'] = `low ${sgn(v.err_low)} Hz / high ${sgn(v.err_high)} Hz`;
      det['Low-frequency energy'] = `${f1(db10(v.p_low))} dB`; det['High-frequency energy'] = `${f1(db10(v.p_high))} dB`;
      det['Noise energy'] = `${f1(db10(v.noise_bin))} dB (per bin)`; det['Estimated SNR'] = `${f1(v.snr_db)} dB`;
    }
    if (toneMs != null) det['Tone duration'] = `${toneMs.toFixed(0)} ms`;
    if (consec != null) det['Confirmed windows'] = `${consec} / ${cfg.confirm_windows}`;
  }
  if (st) det['Status / confidence'] = st + (v && v.valid ? `  (confidence ${(100 * v.confidence).toFixed(0)} %)` : '');
}
function handleEvent(ev, src = '') {
  const k = ev.kind;
  if (k === 'CONFIRMED') { setDet({ ev, st: 'CONFIRMED - waiting for tone end' }); log(`${src}CONFIRMED '${ev.char}' after ${ev.latency_ms.toFixed(0)} ms (${ev.n_windows} windows)`); }
  else if (k === 'COMMIT') {
    setDet({ ev, st: 'ACCEPTED' }); history.value = [...history.value, ev.char];
    log(`${src}DECODED '${ev.char}'  ${ev.low_hz.toFixed(0)}/${ev.high_hz.toFixed(0)} Hz  ${ev.duration_ms.toFixed(0)} ms  SNR ${f1(ev.snr_db)} dB`);
  } else {
    det.big = '-'; det['Tone duration'] = `${ev.duration_ms.toFixed(0)} ms`;
    if (k === 'TOO_SHORT') { det['Status / confidence'] = 'TOO SHORT (< 150 ms) -> INVALID / NO SIGNAL'; log(`${src}TOO SHORT: ${ev.reason}`); }
    else if (k === 'OVERLONG') { det['Status / confidence'] = 'OVERLONG (> 1.0 s) -> INVALID / NO SIGNAL'; log(`${src}OVERLONG: ${ev.reason}`); }
    else if (k === 'INVALID') { det['Status / confidence'] = 'INVALID / NO SIGNAL'; log(`${src}INVALID / NO SIGNAL: ${ev.reason.slice(0, 110)}`); }
  }
}

/* ------------------------------ simulation ------------------------------ */
async function runSimulation() {
  busy.value = true; status.value = 'Simulating ...'; await yieldUi();
  try {
    const p = channelParams(), st = simSettings(), ch = sig.char, res = pipe.simulate(ch, p, st, Date.now() % 2 ** 31);
    lastResult = { receiver: res.receiver, design: res.design, dsp_fs: res.dsp_fs };
    det['Status / confidence'] = '-';
    res.events.forEach((e) => handleEvent(e, '[sim] '));
    if (!res.events.length) { det.big = '-'; det['Status / confidence'] = 'INVALID / NO SIGNAL'; log('[sim] INVALID / NO SIGNAL (no tone event)'); }
    const v = res.receiver.best_verdict || res.receiver.last_verdict;
    if (v && !res.events.some((e) => e.kind === 'CONFIRMED' || e.kind === 'COMMIT')) setDet({ v, st: v.valid ? '' : 'REJECTED' });
    status.value = `Simulation '${ch}': ${res.category}; adc ${res.adc_fs} Hz -> dsp ${res.dsp_fs} Hz; ${res.proc_ms.toFixed(0)} ms processing; latency ${res.latency_ms == null ? '-' : res.latency_ms.toFixed(0) + ' ms'}`;
    redrawAll();
  } catch (e) { setError('Simulation error: ' + e.message); console.error(e); }
  busy.value = false;
}

/* ------------------------------ audio devices ------------------------------ */
const DISPLAY_ID = '__display__';
async function refreshDevices(askPermission = true) {
  setError('');
  if (!navigator.mediaDevices || !navigator.mediaDevices.enumerateDevices) { setError('This browser has no Web Audio device API (use https:// or localhost in a current browser).'); return; }
  try {
    let list = await navigator.mediaDevices.enumerateDevices();
    if (askPermission && list.some((d) => d.kind === 'audioinput' && !d.label)) {   // labels are hidden until permission is granted
      try { (await navigator.mediaDevices.getUserMedia({ audio: true })).getTracks().forEach((t) => t.stop()); list = await navigator.mediaDevices.enumerateDevices(); }
      catch (e) { setError(explainAudioError(e, 'input', 'microphone')); }
    }
    const nm = (d, i, k) => d.label || `${k} ${i + 1}`;
    inputs.value = list.filter((d) => d.kind === 'audioinput').map((d, i) => ({ deviceId: d.deviceId, label: nm(d, i, 'Microphone') }));
    if (navigator.mediaDevices.getDisplayMedia) inputs.value.push({ deviceId: DISPLAY_ID, label: 'System / tab audio (screen share) [loopback]' });
    outputs.value = list.filter((d) => d.kind === 'audiooutput' && d.deviceId !== 'default').map((d, i) => ({ deviceId: d.deviceId, label: nm(d, i, 'Speaker') }));
    if (!inputs.value.some((d) => d.deviceId === selIn.value)) selIn.value = inputs.value.length ? inputs.value[0].deviceId : '';
    if (!outputs.value.some((d) => d.deviceId === selOut.value)) selOut.value = '';
    if (!inputs.value.length) setError('No audio INPUT device detected.');
  } catch (e) { setError('Could not enumerate audio devices: ' + e.message); }
}
function explainAudioError(e, role, name) {
  const n = e && e.name, m = (e && e.message) || String(e);
  if (n === 'NotAllowedError' || n === 'SecurityError') return `Access to the ${role} device '${name}' was denied (check the browser / OS microphone privacy settings; https:// or localhost is required).`;
  if (n === 'NotFoundError' || n === 'OverconstrainedError') return `The selected ${role} device '${name}' is no longer available.\nPlease press 'Refresh Devices' and select another ${role} device.`;
  if (n === 'NotReadableError' || n === 'AbortError') return `The ${role} device '${name}' is already in use by another application.`;
  return `Audio error on ${role} device '${name}': ${m}`;
}
const inName = () => (inputs.value.find((d) => d.deviceId === selIn.value) || {}).label || 'default';

/* ------------------------------ capture (AudioWorklet) ------------------------------ */
const WORKLET_SRC = `class DtCapture extends AudioWorkletProcessor {
  constructor(o){ super(); this.n=o.processorOptions.block; this.b=new Float32Array(this.n); this.i=0; }
  process(inp){ const ch=inp[0]; if(!ch||!ch.length) return true; const L=ch[0].length;
    for(let k=0;k<L;k++){ let s=0; for(let c=0;c<ch.length;c++) s+=ch[c][k]; this.b[this.i++]=s/ch.length;
      if(this.i===this.n){ this.port.postMessage(this.b,[this.b.buffer]); this.b=new Float32Array(this.n); this.i=0; } }
    return true; } }
registerProcessor('dt-capture', DtCapture);`;

async function openAudio(onBlock) {
  closeAudio();
  droppedBlocks = 0;
  if (!navigator.mediaDevices) throw Object.assign(new Error('mediaDevices unavailable'), { name: 'SecurityError' });
  if (selIn.value === DISPLAY_ID) {
    stream = await navigator.mediaDevices.getDisplayMedia({ audio: { echoCancellation: false, noiseSuppression: false, autoGainControl: false }, video: true });
    stream.getVideoTracks().forEach((t) => t.stop());
    if (!stream.getAudioTracks().length) { closeAudio(); throw new Error("No audio was shared. Choose a tab/screen and tick 'Share audio'."); }
  } else {
    stream = await navigator.mediaDevices.getUserMedia({ audio: { deviceId: selIn.value ? { exact: selIn.value } : undefined,
      echoCancellation: false, noiseSuppression: false, autoGainControl: false, channelCount: 1 } });
  }
  actx = new AudioContext({ latencyHint: 'interactive' });
  const url = URL.createObjectURL(new Blob([WORKLET_SRC], { type: 'application/javascript' }));
  try { await actx.audioWorklet.addModule(url); } finally { URL.revokeObjectURL(url); }
  node = new AudioWorkletNode(actx, 'dt-capture', { processorOptions: { block: Math.round(actx.sampleRate * 0.02) } });
  node.port.onmessage = (e) => onBlock(e.data);
  const mute = actx.createGain(); mute.gain.value = 0;                   // keep the graph pulled without audible output
  actx.createMediaStreamSource(stream).connect(node); node.connect(mute); mute.connect(actx.destination);
  stream.getAudioTracks().forEach((t) => { t.onended = () => deviceLost(); });
  await actx.resume();
  return actx.sampleRate;
}
function closeAudio() {
  try { if (node) { node.port.onmessage = null; node.disconnect(); } } catch (e) { /* ignore */ }
  if (stream) stream.getTracks().forEach((t) => { t.onended = null; t.stop(); });
  if (actx) actx.close().catch(() => {});
  node = stream = actx = null;
}
function deviceLost() {
  if (!listening.value && !recording.value) return;
  setError(`The input device '${inName()}' stopped delivering audio (disconnected or taken by another application).\nSelect another input device.`);
  if (listening.value) stopListening();
  if (recording.value) { clearInterval(recTimer); recording.value = false; closeAudio(); }
}

/* ------------------------------ real-time listening ------------------------------ */
function onLiveBlock(f32) {
  if (!liveRx) return;
  try {
    const evs = liveRx.process(resampler.process(Float64Array.from(f32)));
    evs.forEach((e) => handleEvent(e, '[live] '));
  } catch (e) { setError('DSP error: ' + e.message); }
}
async function startListening() {
  if (listening.value || recording.value || decoding.value) return;
  try {
    const hw = await openAudio(onLiveBlock), d = pipe.design(Math.min(DSP_FS_DEFAULT, hw));
    liveHw.value = hw; resampler = new StreamResampler(hw, d.fs); liveRx = new StreamingReceiver(d, true);
  } catch (e) { closeAudio(); setError(explainAudioError(e, 'input', inName())); return; }
  setError(''); listening.value = true; mode.value = 'live';
  pollTimer = setInterval(pollLive, 100);
  status.value = `Listening on: ${inName()} (${liveHw.value} Hz)`;
}
function stopListening() {
  clearInterval(pollTimer); pollTimer = null; closeAudio(); listening.value = false; liveRx = null; resampler = null;
  levelDb.value = -90; status.value = 'Stopped listening.';
}
const toggleListen = () => (listening.value ? stopListening() : startListening());
function pollLive() {
  if (!liveRx) return;
  const snap = liveRx.snapshot(), lvl = 20 * Math.log10(snap.level_rms + 1e-9);
  levelDb.value = lvl;
  setDet({ v: snap.verdict, st: `${snap.status}   input level ${lvl.toFixed(0)} dBFS`, toneMs: snap.tone_ms, consec: snap.consec });
  lastResult = { receiver: liveRx, design: liveRx.d, dsp_fs: liveRx.d.fs };
  const now = performance.now();
  if (now - lastDraw > 250) { lastDraw = now; drawTab(tab.value, snap); }
}

/* ------------------------------ record -> decode ------------------------------ */
async function toggleRecord() {
  if (recording.value) return stopAndDecode();
  try { recFs = await openAudio((f32) => { recChunks.push(f32); }); } catch (e) { closeAudio(); setError(explainAudioError(e, 'input', inName())); return; }
  recChunks = []; recStart = performance.now(); recording.value = true; setError('');
  recTimer = setInterval(() => { status.value = `Recording ... ${((performance.now() - recStart) / 1000).toFixed(1)} s captured. Press 'Stop & Decode' when you're done.`; }, 200);
  status.value = `Recording on: ${inName()} (${recFs} Hz). Press 'Stop & Decode' when you're done.`;
}
async function stopAndDecode() {
  clearInterval(recTimer); recording.value = false; closeAudio();
  let n = 0; recChunks.forEach((c) => { n += c.length; });
  const audio = new Float64Array(n); let o = 0; recChunks.forEach((c) => { audio.set(c, o); o += c.length; }); recChunks = [];
  const secs = n / recFs;
  if (secs < 0.2) { status.value = 'Recording too short to decode (less than 0.2 s).'; return; }
  decoding.value = true; status.value = `Decoding ${secs.toFixed(1)} s of recorded audio ...`; await yieldUi();
  try {
    const dsp = Math.min(DSP_FS_DEFAULT, recFs), d = pipe.design(dsp), rs = new StreamResampler(recFs, dsp), rx = new StreamingReceiver(d, true), events = [];
    // 0.4 s of silence at both ends: the noise-floor calibration needs quiet up front and a tone still sounding at the end needs a closing gap.
    const lead = Math.round(0.4 * recFs), full = new Float64Array(lead + n + lead); full.set(audio, lead);
    const step = Math.round(0.5 * recFs);
    for (let i = 0, k = 0; i < full.length; i += step, k++) {
      events.push(...rx.process(rs.process(full.subarray(i, i + step))));
      if (k % 4 === 3) { status.value = `Decoding ... ${Math.min(100, Math.round(100 * i / full.length))} %`; await yieldUi(); }
    }
    lastResult = { receiver: rx, design: d, dsp_fs: dsp };
    events.forEach((e) => handleEvent(e, '[rec] '));
    status.value = `Decoded ${events.filter((e) => e.kind === 'COMMIT').length} character(s) from a ${secs.toFixed(1)} s recording.`;
    redrawAll();
  } catch (e) { setError('Decoding the recording failed: ' + e.message); }
  decoding.value = false;
}

/* ------------------------------ playback ------------------------------ */
async function playWave(builder) {
  try {
    if (playCtx) { playCtx.close().catch(() => {}); playCtx = null; }
    const ctx = new AudioContext({ latencyHint: 'interactive' }); playCtx = ctx;
    if (selOut.value && canSetSink) { try { await ctx.setSinkId(selOut.value); } catch (e) { setError(`The selected output device is no longer available.\nPlease select another output device.`); } }
    const w = builder(ctx.sampleRate), buf = ctx.createBuffer(1, w.length, ctx.sampleRate); buf.copyToChannel(Float32Array.from(w), 0);
    const src = ctx.createBufferSource(); src.buffer = buf; src.connect(ctx.destination); src.onended = () => ctx.close().catch(() => {}); src.start();
    return ctx.sampleRate;
  } catch (e) { setError('Could not generate/play the signal: ' + e.message); return 0; }
}
async function generatePlay() {
  const ch = sig.char, p = { ...channelParams(), lead_ms: 250, tail_ms: 500 };
  const fs = await playWave((rate) => { const r = renderChannel(ch, rate, p, new Rng()).x; const o = new Float64Array(r.length); for (let i = 0; i < r.length; i++) o[i] = Math.max(-1, Math.min(1, r[i])); return o; });
  if (fs) { setError(''); status.value = `Playing '${ch}' (${p.duration_ms} ms) at ${fs} Hz` + (listening.value ? '' : "   (start listening in Real-time mode to decode it)"); }
}
function testOutput() {
  playWave((fs) => { const n = Math.floor(fs * 0.5), o = new Float64Array(n); for (let i = 0; i < n; i++) { const t = i / fs, env = Math.min(1, Math.min(t, 0.5 - t) / 0.02); o[i] = 0.3 * env * Math.sin(2 * Math.PI * 1000 * t); } return o; })
    .then((fs) => { if (fs) { setError(''); status.value = 'Test tone (1 kHz, 0.5 s) sent to the output device.'; } });
}

/* ------------------------------ tools ------------------------------ */
function showDesign() {
  const d = pipe.design(DSP_FS_DEFAULT), tbl = ['', 'FREQUENCY TABLE (rows = low tone, columns = high tone)', '       ' + HIGH_GROUP.map((h) => String(h).padStart(9)).join('')];
  LOW_GROUP.forEach((l, i) => tbl.push(String(l).padStart(7) + HIGH_GROUP.map((_, j) => CHARS[6 * i + j].padStart(9)).join('')));
  modal.value = { title: 'Engineering calculations', text: d.report() + '\n' + tbl.join('\n') };
}
function unitChecks() {
  const out = [], d = new SystemDesign(), rng = new Rng(0), N = 1280, x = rng.normals(N), fr = [725, 1900, 3125, 1234.5];
  const ref = fr.map((f) => { let re = 0, im = 0; for (let n = 0; n < N; n++) { const a = -2 * Math.PI * f * n / 16000; re += x[n] * Math.cos(a); im += x[n] * Math.sin(a); } return re * re + im * im; });
  const g = goertzelPower(x, fr, 16000), err = Math.max(...g.map((v, i) => Math.abs(v / ref[i] - 1)));
  out.push(['Goertzel equals direct DFT', err < 1e-8, `max rel err ${err.toExponential(1)}`]);
  const A = 0.3, tone = new Float64Array(N); for (let n = 0; n < N; n++) tone[n] = A * Math.sin(2 * Math.PI * 1025 * n / 16000 + 0.4);
  const an = new GoertzelDetector(d).analyze(tone);
  out.push(['Tone power scaling A^2/2', Math.abs(an.p_tone[2] / (A * A / 2) - 1) < 0.02, `${an.p_tone[2].toFixed(5)} vs ${(A * A / 2).toFixed(5)}`]);
  for (const fi of [48000, 44100]) {
    const rs = new StreamResampler(fi, 16000), s = new Float64Array(fi); for (let i = 0; i < fi; i++) s[i] = Math.sin(2 * Math.PI * 1900 * i / fi);
    const y = []; for (let i = 0; i < fi; i += 777) y.push(...rs.process(s.subarray(i, i + 777)));
    let e = 0; for (let i = 200; i < y.length - 50; i++) e = Math.max(e, Math.abs(y[i] - Math.sin(2 * Math.PI * 1900 * i / 16000)));
    out.push([`Streaming resampler ${fi}->16000`, e < 1e-3, `max error ${e.toExponential(1)}`]);
  }
  const aa = new AntiAliasFilter(d.aa_f_pass, 48000), ap = aa.response([3200])[0], as = aa.response([aa.f_stop])[0];
  out.push(['Anti-alias: <=1 dB at 3.2 kHz, >=60 dB at Fs-3.2 kHz', -20 * Math.log10(ap) <= 1.05 && -20 * Math.log10(as) >= 59.5, `${(-20 * Math.log10(ap)).toFixed(2)} dB / ${(-20 * Math.log10(as)).toFixed(1)} dB`]);
  const aaRates = [8000, 11025, 16000, 22050, 32000, 44100, 48000, 88200, 96000, 176400, 192000]; let aaBad = [];
  for (const fr2 of aaRates) { try { const f = new AntiAliasFilter(d.aa_f_pass, fr2), r = f.response([100, 1000, 3200, 20000]); if (!r.every(Number.isFinite) || -20 * Math.log10(r[2]) > 1.05) aaBad.push(fr2); } catch (e) { aaBad.push(fr2); } }
  out.push(['Anti-alias filter builds for every ADC rate 8 kHz .. 192 kHz', aaBad.length === 0, aaBad.length ? 'failed at ' + aaBad.join(', ') + ' Hz' : `${aaRates.length} rates checked`]);
  out.push(['Alias frequency of 3125 Hz at Fs=4000', Math.abs(Sampler.aliasFrequency(3125, 4000) - 875) < 1e-9, '875 Hz']);
  out.push(['36 unique (low, high) pairs', new Set([...CHARS].map((c) => charToFreqs(c).join('/'))).size === 36, '36']);
  // one clean decode per character through the full chain
  let ok = 0;
  for (const ch of CHARS) { const r = pipe.simulate(ch, { ...defaultChannel(), snr_db: 20 }, { adc_fs: 48000, aa_enabled: true, dsp_fs: DSP_FS_DEFAULT }, 7); if (r.committed === ch) ok++; }
  out.push(['All 36 characters decode (SNR 20 dB, 48 kHz)', ok === 36, `${ok}/36`]);
  return out;
}
async function runSelfTest() {
  busy.value = true; status.value = 'Running self-test ...'; await yieldUi();
  try { const r = unitChecks(); modal.value = { title: 'Self-test', text: r.map(([n, ok, t]) => `${ok ? 'PASS' : 'FAIL'}  ${n}   (${t})`).join('\n') + `\n\n${r.filter((x) => x[1]).length}/${r.length} passed` }; status.value = 'Self-test finished.'; }
  catch (e) { setError('Self-test error: ' + e.message); }
  busy.value = false;
}
async function runSnrSweep() {
  busy.value = true; const snrs = [-6, -3, 0, 3, 6, 10, 15, 20], trials = 10, rows = [], rng = new Rng(2024);
  for (let i = 0; i < snrs.length; i++) {
    let ok = 0, sub = 0, del = 0;
    for (let t = 0; t < trials; t++) {
      status.value = `SNR sweep: ${snrs[i]} dB (${i * trials + t + 1}/${snrs.length * trials}) ...`; await yieldUi();
      const ch = CHARS[Math.floor(rng.next() * 36)], r = pipe.simulate(ch, { ...defaultChannel(), snr_db: snrs[i] }, { adc_fs: 48000, aa_enabled: true, dsp_fs: DSP_FS_DEFAULT }, Math.floor(rng.next() * 1e9));
      if (r.committed === ch) ok++; else if (r.committed) sub++; else del++;
    }
    rows.push([snrs[i], 100 * ok / trials, 100 * sub / trials, 100 * del / trials]);
  }
  snrReport = rows; snrDone.value = true; status.value = `SNR sweep done (${trials} random characters per SNR point).`; busy.value = false; drawTab('SNR vs accuracy');
}
async function copyHistory() {
  const text = history.value.join(' ');
  try {
    if (navigator.clipboard && navigator.clipboard.writeText) await navigator.clipboard.writeText(text);
    else { const ta = document.createElement('textarea'); ta.value = text; ta.style.position = 'fixed'; ta.style.opacity = '0'; document.body.appendChild(ta); ta.select(); const ok = document.execCommand('copy'); ta.remove(); if (!ok) throw new Error('copy command refused'); }
    status.value = 'History copied.';
  } catch (e) { setError('Could not copy to the clipboard: ' + e.message + ' (the clipboard needs https:// or localhost).'); }
}

/* ------------------------------ demos (sampling / reconstruction / AA) ------------------------------ */
function reconstruct(samples, fs, tOut, t0, half = 32, beta = 8.6) {
  const o = new Float64Array(tOut.length), i0 = bessI0(beta);
  for (let k = 0; k < tOut.length; k++) {
    const u0 = (tOut[k] - t0) * fs; let acc = 0;
    for (let n = Math.max(0, Math.ceil(u0 - half)); n <= Math.min(samples.length - 1, Math.floor(u0 + half)); n++) {
      const u = u0 - n, w = i0 ? bessI0(beta * Math.sqrt(Math.max(0, 1 - (u / half) ** 2))) / i0 : 0;
      acc += samples[n] * (u === 0 ? 1 : Math.sin(Math.PI * u) / (Math.PI * u)) * w;
    }
    o[k] = acc;
  }
  return o;
}
function samplingDemo(ch, fs, aaOn, spanMs = 6) {
  defaultDesign = defaultDesign || new SystemDesign();
  const x = dualTone(ch, SIM_FS, 120, 0.8, 0, 0, 2), aa = new AntiAliasFilter(defaultDesign.aa_f_pass, fs), xa = aaOn ? aa.apply(x) : x, xs = Sampler.sample(xa, SIM_FS, fs);
  const t0 = 0.04, pad = 40, i0 = Math.floor(t0 * fs) - pad, n = Math.floor(spanMs * 1e-3 * fs) + 2 * pad, seg = xs.slice(i0, i0 + n);
  const a = Math.floor(t0 * SIM_FS), b = Math.floor((t0 + spanMs * 1e-3) * SIM_FS), ta = new Float64Array(b - a);
  for (let i = 0; i < ta.length; i++) ta[i] = (a + i) / SIM_FS;
  const recon = reconstruct(seg, fs, ta, i0 / fs), ts = [], xv = [];
  seg.forEach((v, k) => { const t = (k + i0) / fs; if (t >= t0 && t <= t0 + spanMs * 1e-3) { ts.push(t); xv.push(v); } });
  const [fl, fh] = charToFreqs(ch);
  return { t: ta, analog: xa.slice(a, b), original: x.slice(a, b), ts, xs: xv, recon, fs, nyq: fs / 2, aaOn, freqs: [fl, fh],
    alias: [Sampler.aliasFrequency(fl, fs), Sampler.aliasFrequency(fh, fs)], nWindow: Math.round(0.08 * fs) };
}
function updateDemos() { ['Sampling', 'Reconstruction', 'AA filter'].forEach((t) => drawTab(t)); }

/* ------------------------------ plotting (canvas) ------------------------------ */
function niceTicks(lo, hi, n = 6) {
  const span = hi - lo; if (!(span > 0)) return [lo];
  const raw = span / n, p = 10 ** Math.floor(Math.log10(raw)), m = raw / p, step = (m < 1.5 ? 1 : m < 3 ? 2 : m < 7 ? 5 : 10) * p, t = [];
  for (let v = Math.ceil(lo / step - 1e-9) * step; v <= hi + 1e-9; v += step) t.push(Math.abs(v) < step * 1e-9 ? 0 : +v.toPrecision(12));
  return t;
}
const logTicks = (lo, hi) => { const t = []; for (let k = Math.floor(Math.log10(lo)); k <= Math.ceil(Math.log10(hi)); k++) for (const m of [1, 2, 5]) { const v = m * 10 ** k; if (v >= lo && v <= hi) t.push(v); } return t; };
const fmtTick = (v) => (Math.abs(v) >= 1e4 ? (v / 1000) + 'k' : String(+v.toPrecision(4)));

function plot(canvas, rows) {
  if (!canvas) return;
  const dpr = window.devicePixelRatio || 1, W = canvas.clientWidth, H = canvas.clientHeight; if (!W || !H) return;
  canvas.width = Math.round(W * dpr); canvas.height = Math.round(H * dpr);
  const g = canvas.getContext('2d'); g.setTransform(dpr, 0, 0, dpr, 0, 0); g.fillStyle = '#fff'; g.fillRect(0, 0, W, H);
  const rh = H / rows.length; rows.forEach((r, i) => drawRow(g, r, 0, i * rh, W, rh));
}
function drawRow(g, r, X0, Y0, W, H) {
  const titleLines = r.title ? r.title.split('\n') : [], L = 60, R = 14, T = 8 + titleLines.length * 14, B = (r.xlabel ? 38 : 24) + (r.xrot ? 26 : 0);
  const px0 = X0 + L, px1 = X0 + W - R, py0 = Y0 + T, py1 = Y0 + H - B;
  g.fillStyle = '#1b2430'; g.font = '12px system-ui, sans-serif'; g.textAlign = 'center'; g.textBaseline = 'alphabetic';
  titleLines.forEach((s, i) => g.fillText(s, (px0 + px1) / 2, Y0 + 14 + i * 14));
  if (r.msg) { g.fillStyle = '#5d6b7e'; g.fillText(r.msg, (px0 + px1) / 2, (py0 + py1) / 2); return; }
  const lines = r.lines || [], stems = r.stems || [], bars = r.bars || [], vl = r.vlines || [], hl = r.hlines || [], vs = r.vspans || [];
  const ext = (get) => { let lo = Infinity, hi = -Infinity; const eat = (v) => { if (Number.isFinite(v)) { if (v < lo) lo = v; if (v > hi) hi = v; } };
    lines.forEach((l) => get(l, eat)); stems.forEach((l) => get(l, eat)); return [lo, hi]; };
  let [xlo, xhi] = r.xlim || ext((l, e) => { for (const v of l.x) e(v); });
  let [ylo, yhi] = r.ylim || (() => { const [a, b] = ext((l, e) => { for (const v of l.y) e(v); }); const m = (b - a) * 0.05 || 1; return [a - m, b + m]; })();
  if (!Number.isFinite(xlo)) { xlo = 0; xhi = 1; } if (!Number.isFinite(ylo)) { ylo = -1; yhi = 1; }
  const tx = r.xlog ? (v) => Math.log10(v) : (v) => v, a0 = tx(xlo), a1 = tx(xhi);
  const sx = (v) => px0 + (tx(v) - a0) / (a1 - a0) * (px1 - px0), sy = (v) => py1 - (v - ylo) / (yhi - ylo) * (py1 - py0);
  // grid + ticks
  g.strokeStyle = '#e8ecf1'; g.lineWidth = 1; g.fillStyle = '#4a5565'; g.textAlign = 'center';
  const xt = r.xticks ? r.xticks : (r.xlog ? logTicks(xlo, xhi) : niceTicks(xlo, xhi, 8)).map((v) => ({ x: v, label: fmtTick(v) }));
  g.font = '11px system-ui, sans-serif';
  xt.forEach((t) => { const x = sx(t.x); if (x < px0 - 1 || x > px1 + 1) return; if (!r.nogridx) { g.beginPath(); g.moveTo(x, py0); g.lineTo(x, py1); g.stroke(); }
    g.save(); g.translate(x, py1 + 13); if (r.xrot) g.rotate(-Math.PI / 4); g.textAlign = r.xrot ? 'right' : 'center'; g.fillText(t.label, 0, 0); g.restore(); });
  g.textAlign = 'right';
  niceTicks(ylo, yhi, 6).forEach((v) => { const y = sy(v); g.beginPath(); g.moveTo(px0, y); g.lineTo(px1, y); g.stroke(); g.fillText(fmtTick(v), px0 - 5, y + 4); });
  g.strokeStyle = '#b6bfca'; g.strokeRect(px0, py0, px1 - px0, py1 - py0);
  g.save(); g.beginPath(); g.rect(px0, py0, px1 - px0, py1 - py0); g.clip();
  vs.forEach((s) => { g.fillStyle = s.color || 'rgba(255,165,0,.2)'; g.fillRect(sx(s.a), py0, sx(s.b) - sx(s.a), py1 - py0); });
  bars.forEach((b) => { const x0 = sx(b.x - b.w / 2), x1 = sx(b.x + b.w / 2), y = sy(b.y), yb = sy(b.base); g.globalAlpha = 0.75; g.fillStyle = b.color; g.fillRect(x0, Math.min(y, yb), x1 - x0, Math.abs(yb - y)); g.globalAlpha = 1;
    if (b.edge) { g.strokeStyle = b.edge; g.lineWidth = 2.5; g.strokeRect(x0, Math.min(y, yb), x1 - x0, Math.abs(yb - y)); } });
  vl.forEach((v) => { g.strokeStyle = v.color; g.globalAlpha = v.alpha || 1; g.lineWidth = v.lw || 1.2; g.setLineDash(v.dash ? [5, 4] : []); const x = sx(v.x); g.beginPath(); g.moveTo(x, py0); g.lineTo(x, py1); g.stroke(); });
  hl.forEach((h) => { g.strokeStyle = h.color; g.globalAlpha = 1; g.lineWidth = 1.2; g.setLineDash(h.dash ? [5, 4] : []); const y = sy(h.y); g.beginPath(); g.moveTo(px0, y); g.lineTo(px1, y); g.stroke(); });
  g.setLineDash([]); g.globalAlpha = 1;
  lines.forEach((l) => { g.strokeStyle = l.color; g.lineWidth = l.lw || 1; g.globalAlpha = l.alpha || 1; g.beginPath(); let pen = false, py = 0;
    for (let i = 0; i < l.x.length; i++) { if (!Number.isFinite(l.y[i])) { pen = false; continue; } const x = sx(l.x[i]), y = sy(l.y[i]);
      if (!pen) { g.moveTo(x, y); pen = true; } else { if (l.step) g.lineTo(x, py); g.lineTo(x, y); } py = y; }
    g.stroke(); g.globalAlpha = 1; });
  stems.forEach((s) => { g.strokeStyle = s.color; g.fillStyle = s.color; g.lineWidth = 1; const y0 = sy(0);
    for (let i = 0; i < s.x.length; i++) { const x = sx(s.x[i]), y = sy(s.y[i]); g.beginPath(); g.moveTo(x, y0); g.lineTo(x, y); g.stroke(); g.beginPath(); g.arc(x, y, s.r || 3, 0, 7); g.fill(); } });
  g.restore();
  // axis labels
  g.fillStyle = '#1b2430'; g.textAlign = 'center'; g.font = '12px system-ui, sans-serif';
  if (r.xlabel) g.fillText(r.xlabel, (px0 + px1) / 2, Y0 + H - 6);
  if (r.ylabel) { g.save(); g.translate(X0 + 13, (py0 + py1) / 2); g.rotate(-Math.PI / 2); g.fillText(r.ylabel, 0, 0); g.restore(); }
  // legend
  const items = [...lines.filter((l) => l.label).map((l) => [l.label, l.color, l.dashSwatch]), ...hl.filter((h) => h.label).map((h) => [h.label, h.color, h.dash]),
    ...vl.filter((v) => v.label).map((v) => [v.label, v.color, v.dash]), ...vs.filter((s) => s.label).map((s) => [s.label, s.swatch || '#f5b041', false]),
    ...stems.filter((s) => s.label).map((s) => [s.label, s.color, false])];
  if (items.length) {
    g.font = '11px system-ui, sans-serif'; const lw = Math.max(...items.map((i) => g.measureText(i[0]).width)) + 34, lh = items.length * 15 + 6;
    const lx = r.legend === 'left' ? px0 + 6 : px1 - lw - 6, ly = r.legend === 'bottom-left' ? py1 - lh - 6 : py0 + 6, lx2 = r.legend === 'bottom-left' ? px0 + 6 : lx;
    g.fillStyle = 'rgba(255,255,255,.88)'; g.strokeStyle = '#d5dbe3'; g.fillRect(lx2, ly, lw, lh); g.strokeRect(lx2, ly, lw, lh); g.textAlign = 'left';
    items.forEach((it, i) => { const y = ly + 14 + i * 15; g.strokeStyle = it[1]; g.lineWidth = 2; g.setLineDash(it[2] ? [4, 3] : []); g.beginPath(); g.moveTo(lx2 + 5, y - 4); g.lineTo(lx2 + 23, y - 4); g.stroke(); g.setLineDash([]); g.fillStyle = '#1b2430'; g.fillText(it[0], lx2 + 28, y); });
  }
}

/* ------------------------------ tab drawing ------------------------------ */
const timeAxis = (n, fs) => { const t = new Float64Array(n); for (let i = 0; i < n; i++) t[i] = i / fs; return t; };
function analysisPair(snap) {
  if (snap) { const best = ['CONFIRMED', 'COMMITTED'].includes(snap.status) && snap.best_analysis; return [best ? snap.best_analysis : snap.analysis, best ? snap.best_verdict : snap.verdict]; }
  if (lastResult) { const rx = lastResult.receiver; return [rx.best_analysis || rx.last_analysis, rx.best_verdict || rx.last_verdict]; }
  return [null, null];
}
function currentDesign() {
  const hw = mode.value === 'live' && liveHw.value ? liveHw.value : num(sig.adc_fs, 48000, 1000, 96000);
  return [pipe.design(Math.min(DSP_FS_DEFAULT, hw)), hw];
}
function drawTab(name, snap = null) {
  const cv = canvases[name]; if (!cv) return;
  try {
    const [d, hw] = currentDesign(); let rows;
    if (name === 'Waveforms') {
      const src = snap || (lastResult ? lastResult.receiver.snapshot() : null), fs = lastResult && !snap ? lastResult.dsp_fs : d.fs;
      const raw = src ? src.hist_raw : [], filt = src ? src.hist_filt : [];
      rows = [{ title: 'Raw waveform (DSP rate, after ADC / resampling)', ylabel: 'amplitude', lines: raw.length ? [{ x: timeAxis(raw.length, fs), y: raw, color: COL.low, lw: 0.7 }] : [], msg: raw.length ? '' : 'No data yet. Run a simulation or start listening.' },
        { title: 'Filtered waveform (DC removal + band-pass)', xlabel: 'time (s)', ylabel: 'amplitude', lines: filt.length ? [{ x: timeAxis(filt.length, fs), y: filt, color: COL.green, lw: 0.7 }] : [], msg: filt.length ? '' : 'No data yet. Run a simulation or start listening.' }];
    } else if (name === 'Spectrum') {
      const [an, v] = analysisPair(snap), dd = !snap && lastResult ? lastResult.design : d;
      if (!an) rows = [{ msg: 'No analysis yet. Run a simulation or start listening.' }];
      else {
        const sp = displaySpectrum(an.samples, dd.fs, 4096), vl = dd.tone_freqs.map((f, i) => ({ x: f, color: i < 6 ? COL.low : COL.high, alpha: 0.4 }));
        if (v && v.i_low >= 0) [v.f_low, v.f_high].forEach((f) => vl.push({ x: f, color: COL.det, dash: true }));
        rows = [{ title: 'Spectrum of last analysis window (Hann FFT, for display only)\nblue = low group, orange = high group, red = detected', xlabel: 'frequency (Hz)', ylabel: 'amplitude (dBFS)',
          xlim: [0, Math.min(dd.nyq, 5000)], ylim: [-110, 0], lines: [{ x: sp.f, y: sp.db, color: '#111', lw: 0.9 }], vlines: vl }];
      }
    } else if (name === 'Goertzel energy') {
      const [an, v] = analysisPair(snap), dd = !snap && lastResult ? lastResult.design : d;
      if (!an) rows = [{ msg: 'No analysis yet. Run a simulation or start listening.' }];
      else {
        const p = Array.from(an.p_tone, (q) => 10 * Math.log10(Math.max(q, 1e-14))), nb = 10 * Math.log10(Math.max(an.noise_bin, 1e-14)), det2 = v && v.i_low >= 0 ? [v.i_low, v.i_high] : [];
        const xs = p.map((_, i) => i + (i >= 6 ? 0.8 : 0)), thr = cfg.tone_to_noise_db;
        let title = 'Goertzel energy at every valid frequency (peak within tolerance zone)';
        if (v) title += '\n' + (v.valid ? `ACCEPTED '${v.char}'` : 'REJECTED: ' + (v.fail.length ? v.fail.slice(0, 2).join('; ') : '-'));
        rows = [{ title, xlabel: 'valid tone frequency (Hz)  [left 6 = low group, right 6 = high group]', ylabel: 'tone power (dB re full-scale^2)', xrot: true, nogridx: true, legend: 'left',
          xlim: [-0.7, 12.5], ylim: [Math.min(-100, nb - 10), Math.max(0, Math.max(...p) + 5)], xticks: xs.map((x, i) => ({ x, label: String(dd.tone_freqs[i]) })),
          bars: p.map((y, i) => ({ x: xs[i], y, base: -100, w: 0.8, color: i < 6 ? COL.low : COL.high, edge: det2.includes(i) ? COL.det : null })),
          hlines: [{ y: nb, color: COL.noise, label: `noise floor ${nb.toFixed(1)} dB` }, { y: nb + thr, color: COL.green, dash: true, label: `detection threshold (+${thr} dB)` }] }];
      }
    } else if (name === 'Sampling') {
      const m = samplingDemo(sig.char, num(sig.adc_fs, 48000, 1000, 96000), sig.aa);
      rows = [{ title: `Sampling: Fs = ${m.fs} Hz, Nyquist = ${m.nyq} Hz, samples per 80 ms window = ${m.nWindow}\ntones ${m.freqs[0]} / ${m.freqs[1]} Hz -> apparent ${+m.alias[0].toFixed(1)} / ${+m.alias[1].toFixed(1)} Hz`,
        xlabel: 'time (ms)', ylabel: 'amplitude', legend: 'right',
        lines: [{ x: m.t.map((v) => v * 1e3), y: m.analog, color: COL.low, label: m.aaOn ? 'analog waveform (after AA filter)' : 'analog waveform (AA bypassed)' },
          { x: m.ts.map((v) => v * 1e3), y: m.xs, color: COL.green, step: true, alpha: 0.7, lw: 1, label: 'sampled waveform (zero-order hold)' }],
        stems: [{ x: m.ts.map((v) => v * 1e3), y: m.xs, color: COL.det, label: 'sampling points' }] }];
    } else if (name === 'Reconstruction') {
      const aaOn = sig.aa, demos = [samplingDemo(sig.char, num(sig.adc_fs, 48000, 1000, 96000), aaOn), samplingDemo(sig.char, num(sig.cmp_fs, 4000, 1000, 96000), aaOn)];
      rows = demos.map((m, i) => ({ title: `Fs = ${m.fs} Hz (Nyquist ${m.nyq} Hz) - ` + (m.fs > 2 * m.freqs[1] ? 'properly sampled: reconstruction matches' : `UNDERSAMPLED: ${m.freqs[1]} Hz appears as ${+m.alias[1].toFixed(1)} Hz (aliasing)`),
        xlabel: i === demos.length - 1 ? 'time (ms)' : '', ylabel: 'amplitude', legend: 'right',
        lines: [{ x: m.t.map((v) => v * 1e3), y: m.original, color: '#999', lw: 3, label: 'original' }, { x: m.t.map((v) => v * 1e3), y: m.recon, color: COL.low, lw: 1.3, label: 'reconstructed' }],
        stems: [{ x: m.ts.map((v) => v * 1e3), y: m.xs, color: COL.det, label: 'sampled', r: 3.5 }] }));
    } else if (name === 'AA filter') {
      const aa = pipe.aaFilter(d.aa_f_pass, hw), fmax = Math.min(hw, 40000), fl = [], N1 = 600;
      for (let i = 0; i < N1; i++) fl.push(10 * (fmax / 10) ** (i / (N1 - 1)));
      const dbOf = (h) => 20 * Math.log10(h + 1e-9), bf = []; for (let i = 0; i < 400; i++) bf.push(10 ** (1.3 + (Math.log10(d.nyq * 0.999) - 1.3) * i / 399));
      const fInt = hw - 2000, nT = Math.floor(0.05 * SIM_FS), x = new Float64Array(nT), canShowInt = fInt > 0 && fInt < 0.45 * SIM_FS;
      for (let i = 0; i < nT; i++) { const t = i / SIM_FS; x[i] = 0.4 * Math.sin(2 * Math.PI * 1900 * t) + (canShowInt ? 0.4 * Math.sin(2 * Math.PI * fInt * t) : 0); }
      const live = mode.value === 'live', bypassed = !live && !sig.aa, y = bypassed ? x : aa.apply(x), s0 = displaySpectrum(x, SIM_FS, 16384), s1 = displaySpectrum(y, SIM_FS, 16384);
      const afterLabel = bypassed ? 'after AA filter (BYPASSED)' : 'after AA filter', bodeTitle = aa.describe() + (live ? '\n(model of the ideal filter; the real ADC filter is inside your sound card)' : bypassed ? '\n(the AA filter switch is off: the simulated signal is NOT filtered)' : '');
      rows = [{ title: bodeTitle, xlabel: 'frequency (Hz)', ylabel: '|H| (dB)', xlog: true, xlim: [10, fmax], ylim: [-100, 5], legend: 'bottom-left',
          lines: [{ x: fl, y: aa.response(fl).map(dbOf), color: COL.low, label: 'anti-aliasing filter' }, { x: bf, y: bf.map((f) => dbOf(sosResponse(d.bpf_sos, f, d.fs))), color: COL.green, label: 'digital band-pass' }],
          vspans: [{ a: F_MIN, b: F_MAX, color: 'rgba(255,165,0,.2)', label: 'valid tones' }],
          vlines: [{ x: aa.f_stop, color: COL.det, dash: true, label: `stopband edge ${aa.f_stop} Hz` }, { x: hw / 2, color: '#000', dash: true, label: `Nyquist ${hw / 2} Hz` }] },
        { title: canShowInt ? `1.9 kHz tone + interferer at ${fInt} Hz (would alias to 2000 Hz at Fs = ${hw} Hz)` : `1.9 kHz tone only: an interferer at ${fInt} Hz is above this model's ${SIM_FS / 2000} kHz limit, so none is drawn`, xlabel: 'frequency (Hz)', ylabel: 'dB', xlim: [0, Math.min(hw, 60000)], ylim: [-100, 0], legend: 'right',
          lines: [{ x: s0.f, y: s0.db, color: '#999', label: 'before AA filter' }, { x: s1.f, y: s1.db, color: COL.low, label: afterLabel }] }];
    } else if (name === 'SNR vs accuracy') {
      rows = snrReport ? [{ title: 'Decoding accuracy vs SNR (full chain, 48 kHz, 10 random characters per point)', xlabel: 'SNR (dB, in 8 kHz reference bandwidth)', ylabel: '% of trials', ylim: [-3, 103], legend: 'right',
        lines: [{ x: snrReport.map((r) => r[0]), y: snrReport.map((r) => r[1]), color: COL.green, lw: 2, label: 'correct' }, { x: snrReport.map((r) => r[0]), y: snrReport.map((r) => r[2]), color: COL.det, lw: 2, label: 'substitution' },
          { x: snrReport.map((r) => r[0]), y: snrReport.map((r) => r[3]), color: COL.noise, lw: 2, label: 'deletion (nothing decoded)' }] }]
        : [{ msg: "Press 'Run SNR sweep' above to generate this graph." }];
    }
    plot(cv, rows);
  } catch (e) { plot(cv, [{ msg: 'plot error: ' + e.message }]); console.error(e); }
}
const redrawAll = () => TABS.forEach((t) => { if (t === tab.value) drawTab(t); });
function selectTab(t) { tab.value = t; nextTick(() => drawTab(t, listening.value && liveRx ? liveRx.snapshot() : null)); }

/* ------------------------------ lifecycle ------------------------------ */
watch(() => [sig.char, sig.adc_fs, sig.aa, sig.cmp_fs, mode.value, cfgVersion.value], () => { if (['Sampling', 'Reconstruction', 'AA filter'].includes(tab.value)) nextTick(() => drawTab(tab.value)); });
onMounted(() => {
  refreshDevices(false);
  nextTick(() => drawTab(tab.value));
  if (window.ResizeObserver && plotWrap.value) { resizeObs = new ResizeObserver(() => drawTab(tab.value, listening.value && liveRx ? liveRx.snapshot() : null)); resizeObs.observe(plotWrap.value); }
  if (navigator.mediaDevices && navigator.mediaDevices.addEventListener) navigator.mediaDevices.addEventListener('devicechange', () => { if (!listening.value && !recording.value) refreshDevices(false); });
});
onBeforeUnmount(() => { clearInterval(pollTimer); clearInterval(recTimer); closeAudio(); if (playCtx) playCtx.close().catch(() => {}); if (resizeObs) resizeObs.disconnect(); });
</script>

<style scoped>
/* ---------- shell ---------- */
.app { min-height: 100vh; }
.topbar {
  position: sticky; top: 0; z-index: 20; height: 56px; padding: 0 20px;
  display: flex; align-items: center; justify-content: space-between; gap: 12px;
  background: var(--surface); border-bottom: 1px solid var(--border);
}
.brand { display: flex; align-items: center; gap: 12px; min-width: 0; }
.logo { flex: none; }
.brand h1 { margin: 0; font-size: 16px; line-height: 1.2; font-weight: 700; letter-spacing: -.01em; }
.brand p { margin: 0; font-size: 12px; color: var(--text-muted); }

.state {
  display: inline-flex; align-items: center; gap: 8px; height: 30px; padding: 0 12px; flex: none;
  border-radius: 999px; border: 1px solid var(--border); background: var(--surface-sunken);
  font-size: 13px; font-weight: 600; color: var(--text-muted);
}
.state-dot, .dot { width: 8px; height: 8px; border-radius: 50%; background: #aab4c1; flex: none; }
.state.live { color: var(--success); background: var(--success-soft); border-color: #b9e1cd; }
.state.rec { color: var(--danger); background: var(--danger-soft); border-color: #f5c2bd; }
.state.busy { color: var(--primary); background: var(--primary-soft); border-color: #bcd8ee; }
.live .state-dot, .dot.live { background: var(--success); animation: pulse 1.4s ease-in-out infinite; }
.rec .state-dot, .dot.rec { background: var(--danger); animation: pulse 1s ease-in-out infinite; }
.busy .state-dot, .dot.busy { background: var(--primary); animation: pulse 1s ease-in-out infinite; }
@keyframes pulse { 0%, 100% { opacity: 1; } 50% { opacity: .35; } }

.banner-wrap { padding: 12px 20px 0; }

.layout {
  display: grid; grid-template-columns: minmax(340px, 410px) minmax(0, 1fr);
  gap: 16px; padding: 16px 20px; align-items: start;
}

/* ---------- left column ---------- */
.side {
  position: sticky; top: 72px; height: calc(100vh - 88px); min-height: 460px;
  display: flex; flex-direction: column; gap: 12px; min-width: 0;
}
.panel { flex: 1; min-height: 0; display: flex; flex-direction: column; overflow: hidden; }
.panel-nav { flex: none; padding: 12px; border-bottom: 1px solid var(--border); }
.panel-body { flex: 1; min-height: 0; overflow-y: auto; padding: 16px; }

.group + .group { margin-top: 20px; }
.hint + .group { margin-top: 16px; }
.group-title { margin: 0 0 10px; font-size: 12px; font-weight: 700; text-transform: uppercase; letter-spacing: .05em; color: var(--text-muted); }
.grid2 { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
.stack { display: flex; flex-direction: column; gap: 12px; }
.row { display: flex; flex-wrap: wrap; gap: 8px; }
.field-gap { margin-top: 12px; }
.section-gap { margin-top: 20px; }
.mode-help { margin-top: 10px; }
.actions { display: flex; flex-direction: column; gap: 8px; margin-top: 16px; }
.actions-hint { margin-top: 10px; }
.log {
  max-height: 240px; overflow: auto; margin: 0; padding: 8px 10px; border: 1px solid var(--border); border-radius: 6px;
  background: var(--surface-sunken); font: 11.5px/1.5 var(--mono); white-space: pre-wrap;
}

/* ---------- right column ---------- */
.stage {
  position: sticky; top: 72px; height: calc(100vh - 88px); min-height: 460px;
  display: flex; flex-direction: column; gap: 10px; min-width: 0;
}
.plot-card { flex: 1; min-height: 0; display: flex; flex-direction: column; overflow: hidden; }

.tabs { flex: none; display: flex; align-items: flex-end; gap: 2px; padding: 0 12px; border-bottom: 1px solid var(--border); overflow-x: auto; scrollbar-width: thin; }
.tab {
  flex: none; height: 46px; padding: 0 12px; border: 0; border-bottom: 2px solid transparent; margin-bottom: -1px;
  background: transparent; color: var(--text-muted); font-weight: 500; white-space: nowrap; cursor: pointer;
  transition: color .12s, border-color .12s;
}
.tab:hover:not(.on) { color: var(--text); border-bottom-color: var(--border-strong); }
.tab.on { color: var(--primary); border-bottom-color: var(--primary); font-weight: 600; }
.tab-sep { flex: none; align-self: center; width: 1px; height: 20px; margin: 0 6px; background: var(--border-strong); }

.plot-meta { flex: none; display: flex; align-items: center; justify-content: space-between; gap: 12px 16px; flex-wrap: wrap; padding: 10px 16px; }
.plot-help { margin: 0; flex: 1 1 320px; font-size: 13px; color: var(--text-muted); }
.toolbar { display: flex; align-items: center; gap: 8px; }
.toolbar-label { font-size: 12.5px; font-weight: 600; color: var(--text-muted); white-space: nowrap; }
.toolbar-select { width: 130px; height: 32px; }

.plotwrap { position: relative; flex: 1; min-height: 300px; background: #fff; border-top: 1px solid var(--border); }
.plotwrap canvas { position: absolute; inset: 0; width: 100%; height: 100%; display: block; }

.statusbar {
  flex: none; display: flex; align-items: center; gap: 10px; min-height: 38px; padding: 8px 14px;
  background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius-sm);
  font-size: 13px; color: var(--text-muted);
}
.status-text { min-width: 0; overflow-wrap: anywhere; }

/* ---------- small screens: stack, let the page scroll ---------- */
@media (max-width: 1000px) {
  .layout { grid-template-columns: minmax(0, 1fr); padding: 12px; }
  .side, .stage { position: static; height: auto; min-height: 0; min-width: 0; }
  .panel { overflow: visible; }
  .panel-body { overflow: visible; }
  .plot-card { min-height: 0; min-width: 0; }
  .plotwrap { flex: none; height: 440px; }
  .topbar { padding: 0 12px; }
  .banner-wrap { padding: 12px 12px 0; }
}
@media (max-width: 420px) {
  .brand p { display: none; }
  .grid2 { grid-template-columns: 1fr; }
}
</style>
