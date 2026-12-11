<!--
  ModalDialog.vue - monospace report viewer (engineering calculations, self-test).

  Props  title, text
  Emits  close
  Closes on Esc, on backdrop click and via the Close button; focus moves into the dialog while open.
-->
<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue';

const props = defineProps({
  title: { type: String, default: '' },
  text: { type: String, default: '' },
});
const emit = defineEmits(['close']);

const closeBtn = ref(null);
const copied = ref(false);
let previouslyFocused = null, copiedTimer = null;

function onKey(e) { if (e.key === 'Escape') emit('close'); }
async function copy() {
  try { await navigator.clipboard.writeText(props.text); copied.value = true; clearTimeout(copiedTimer); copiedTimer = setTimeout(() => { copied.value = false; }, 1500); }
  catch (e) { /* clipboard unavailable - ignore */ }
}
onMounted(() => {
  previouslyFocused = document.activeElement;
  document.addEventListener('keydown', onKey);
  if (closeBtn.value) closeBtn.value.focus();
});
onBeforeUnmount(() => {
  document.removeEventListener('keydown', onKey);
  clearTimeout(copiedTimer);
  if (previouslyFocused && previouslyFocused.focus) previouslyFocused.focus();
});
</script>

<template>
  <div class="md-backdrop" @click.self="emit('close')">
    <div class="md-card" role="dialog" aria-modal="true" :aria-label="title">
      <header class="md-head">
        <h2>{{ title }}</h2>
        <span class="md-actions">
          <button type="button" class="btn btn-sm" @click="copy">{{ copied ? 'Copied ✓' : 'Copy' }}</button>
          <button ref="closeBtn" type="button" class="btn btn-sm btn-primary" @click="emit('close')">Close</button>
        </span>
      </header>
      <pre class="md-body">{{ text }}</pre>
    </div>
  </div>
</template>

<style scoped>
.md-backdrop { position: fixed; inset: 0; z-index: 50; display: grid; place-items: center; padding: 16px; background: rgba(16, 24, 40, .5); backdrop-filter: blur(2px); }
.md-card { display: flex; flex-direction: column; width: min(900px, 100%); max-height: 88vh; background: var(--surface); border-radius: var(--radius); box-shadow: var(--shadow-lg); overflow: hidden; }
.md-head { display: flex; align-items: center; justify-content: space-between; gap: 12px; padding: 12px 16px; border-bottom: 1px solid var(--border); }
.md-head h2 { margin: 0; font-size: 16px; }
.md-actions { display: flex; gap: 8px; }
.md-body { margin: 0; padding: 14px 16px; overflow: auto; font: 12.5px/1.5 var(--mono); background: var(--surface-sunken); }
</style>
