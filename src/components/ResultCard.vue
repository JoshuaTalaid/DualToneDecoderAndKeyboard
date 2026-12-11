<!--
  ResultCard.vue - the always-visible answer to "what was decoded?".

  Props
    char      : decoded character ('-' when none)
    badge     : { kind: 'success'|'info'|'danger'|'neutral', label }
    note      : small secondary status text (e.g. input level)
    stats     : [{ label, value }]  quick facts about the last detection
    history   : array of decoded characters (oldest -> newest)
    listening : show the live input-level meter
    levelDb   : input level in dBFS (meter range -80 .. 0)
  Emits  copy, clear
-->
<script setup>
import { computed, onBeforeUnmount, ref } from 'vue';

const props = defineProps({
  char: { type: String, default: '-' },
  badge: { type: Object, default: () => ({ kind: 'neutral', label: 'Waiting for a tone' }) },
  note: { type: String, default: '' },
  stats: { type: Array, default: () => [] },
  history: { type: Array, default: () => [] },
  listening: { type: Boolean, default: false },
  levelDb: { type: Number, default: -90 },
});
const emit = defineEmits(['copy', 'clear']);

const hasChar = computed(() => props.char && props.char !== '-');
const recent = computed(() => props.history.slice(-24));
const hiddenCount = computed(() => Math.max(0, props.history.length - recent.value.length));
const levelPct = computed(() => Math.max(0, Math.min(100, ((props.levelDb + 80) / 80) * 100)));
const hot = computed(() => props.levelDb > -3);

const copied = ref(false);
let copiedTimer = null;
function onCopy() {
  emit('copy');
  copied.value = true;
  clearTimeout(copiedTimer);
  copiedTimer = setTimeout(() => { copied.value = false; }, 1500);
}
onBeforeUnmount(() => clearTimeout(copiedTimer));
</script>

<template>
  <section class="rc card" aria-label="Decoded result">
    <div class="rc-top">
      <div class="rc-char" :class="[hasChar ? 'has' : 'none', hasChar && badge.kind]" aria-live="polite" :aria-label="hasChar ? 'Decoded character ' + char : 'No character decoded'">
        {{ hasChar ? char : '·' }}
      </div>
      <div class="rc-meta">
        <span class="badge" :class="'badge-' + badge.kind">{{ badge.label }}</span>
        <p v-if="note" class="rc-note">{{ note }}</p>
        <p v-else-if="!hasChar && !history.length" class="rc-note">Run a simulation or start listening to decode a tone.</p>
      </div>
    </div>

    <div v-if="listening" class="rc-level" role="meter" aria-label="Input level" :aria-valuenow="Math.round(levelDb)" aria-valuemin="-80" aria-valuemax="0">
      <span class="rc-level-label">Input level</span>
      <span class="rc-level-track"><span class="rc-level-fill" :class="{ hot }" :style="{ width: levelPct + '%' }"></span></span>
      <span class="rc-level-val">{{ levelDb <= -80 ? '-∞' : Math.round(levelDb) }} dBFS</span>
    </div>

    <dl class="rc-stats">
      <div v-for="s in stats" :key="s.label" class="rc-stat">
        <dt>{{ s.label }}</dt>
        <dd>{{ s.value && s.value !== '-' ? s.value : '–' }}</dd>
      </div>
    </dl>

    <div class="rc-hist">
      <div class="rc-hist-head">
        <span class="rc-hist-title">History <span v-if="history.length" class="rc-count">{{ history.length }}</span></span>
        <span class="rc-hist-actions">
          <button type="button" class="btn btn-ghost btn-sm" :disabled="!history.length" @click="onCopy">{{ copied ? 'Copied ✓' : 'Copy' }}</button>
          <button type="button" class="btn btn-ghost btn-sm" :disabled="!history.length" @click="emit('clear')">Clear</button>
        </span>
      </div>
      <div v-if="history.length" class="rc-chips">
        <span v-if="hiddenCount" class="rc-more">+{{ hiddenCount }}</span>
        <span v-for="(c, i) in recent" :key="i + c" class="rc-chip" :class="{ last: i === recent.length - 1 }">{{ c }}</span>
      </div>
      <p v-else class="hint">Decoded characters will appear here.</p>
    </div>
  </section>
</template>

<style scoped>
.rc { padding: 14px 16px; flex: none; }
.rc-top { display: flex; align-items: center; gap: 14px; }
.rc-char {
  flex: none; width: 76px; height: 76px; display: grid; place-items: center;
  border-radius: 14px; border: 2px dashed var(--border-strong); background: var(--surface-sunken);
  font: 700 46px/1 var(--font); color: var(--text-faint); transition: background-color .2s, border-color .2s, color .2s;
}
.rc-char.has { border-style: solid; color: var(--primary); border-color: #bcd8ee; background: var(--info-soft); }
.rc-char.has.success { color: var(--success); border-color: #b9e1cd; background: var(--success-soft); }
.rc-char.has.danger { color: var(--danger); border-color: #f5c2bd; background: var(--danger-soft); }
.rc-meta { min-width: 0; display: flex; flex-direction: column; align-items: flex-start; gap: 6px; }
.rc-note { margin: 0; font-size: 12.5px; color: var(--text-muted); line-height: 1.4; overflow-wrap: anywhere; }

.rc-level { display: grid; grid-template-columns: auto 1fr auto; align-items: center; gap: 10px; margin-top: 12px; font-size: 12px; color: var(--text-muted); }
.rc-level-track { height: 8px; border-radius: 999px; background: #e4e9ef; overflow: hidden; }
.rc-level-fill { display: block; height: 100%; background: var(--success); border-radius: 999px; transition: width .1s linear; }
.rc-level-fill.hot { background: var(--danger); }
.rc-level-val { min-width: 74px; text-align: right; font-variant-numeric: tabular-nums; }

.rc-stats { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 8px; margin: 14px 0 0; }
.rc-stat { padding: 8px; border-radius: var(--radius-sm); background: var(--surface-sunken); border: 1px solid var(--border); min-width: 0; }
.rc-stat dt { font-size: 11px; font-weight: 600; text-transform: uppercase; letter-spacing: .04em; color: var(--text-faint); }
.rc-stat dd { margin: 2px 0 0; font-size: 12.5px; font-weight: 600; font-variant-numeric: tabular-nums; line-height: 1.3; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }

.rc-hist { margin-top: 14px; padding-top: 10px; border-top: 1px solid var(--border); }
.rc-hist-head { display: flex; align-items: center; justify-content: space-between; margin-bottom: 6px; }
.rc-hist-title { font-size: 12px; font-weight: 600; text-transform: uppercase; letter-spacing: .04em; color: var(--text-muted); }
.rc-count { margin-left: 4px; padding: 1px 6px; border-radius: 999px; background: #e9edf2; font-size: 11px; letter-spacing: 0; }
.rc-hist-actions { display: flex; gap: 2px; margin-right: -6px; }
.rc-chips { display: flex; flex-wrap: wrap; gap: 5px; max-height: 76px; overflow: auto; }
.rc-chip { min-width: 28px; height: 28px; padding: 0 6px; display: inline-grid; place-items: center; border-radius: 6px; background: #eef2f6; border: 1px solid var(--border); font: 600 14px/1 var(--mono); }
.rc-chip.last { background: var(--primary-soft); border-color: #bcd8ee; color: var(--primary); }
.rc-more { align-self: center; font-size: 12px; color: var(--text-faint); padding-right: 2px; }
</style>
