<!--
  SegmentedControl.vue - a compact pill-style switcher.

  Props
    modelValue : currently selected option value
    options    : [{ value, label, dot? }]   (dot = show a small "attention" marker)
    tabs       : true  -> ARIA tablist semantics (navigation between panels)
                 false -> ARIA radiogroup semantics (choosing one setting)
    label      : accessible name for the group
  Emits  update:modelValue
  Arrow keys move the selection, Home/End jump to the ends.
-->
<script setup>
import { ref } from 'vue';

const props = defineProps({
  modelValue: { type: [String, Number], default: '' },
  options: { type: Array, required: true },
  tabs: { type: Boolean, default: false },
  label: { type: String, default: '' },
});
const emit = defineEmits(['update:modelValue']);
const btns = ref([]);

function select(i) {
  emit('update:modelValue', props.options[i].value);
}
function onKey(e, i) {
  const n = props.options.length;
  let next = null;
  if (e.key === 'ArrowRight' || e.key === 'ArrowDown') next = (i + 1) % n;
  else if (e.key === 'ArrowLeft' || e.key === 'ArrowUp') next = (i - 1 + n) % n;
  else if (e.key === 'Home') next = 0;
  else if (e.key === 'End') next = n - 1;
  if (next === null) return;
  e.preventDefault();
  select(next);
  btns.value[next] && btns.value[next].focus();
}
</script>

<template>
  <div class="seg" :role="tabs ? 'tablist' : 'radiogroup'" :aria-label="label || undefined">
    <button
      v-for="(o, i) in options"
      :key="o.value"
      :ref="(el) => (btns[i] = el)"
      type="button"
      class="seg-btn"
      :class="{ on: o.value === modelValue }"
      :role="tabs ? 'tab' : 'radio'"
      :aria-selected="tabs ? o.value === modelValue : undefined"
      :aria-checked="tabs ? undefined : o.value === modelValue"
      :tabindex="o.value === modelValue ? 0 : -1"
      @click="select(i)"
      @keydown="onKey($event, i)"
    >
      {{ o.label }}<span v-if="o.dot" class="seg-dot" title="Unapplied changes"></span>
    </button>
  </div>
</template>

<style scoped>
.seg { display: flex; gap: 2px; padding: 3px; background: #e9edf2; border-radius: 10px; }
.seg-btn {
  position: relative; flex: 1 1 0; min-width: 0; height: 32px; padding: 0 10px;
  border: 0; border-radius: 8px; background: transparent; color: var(--text-muted);
  font-weight: 500; cursor: pointer; white-space: nowrap;
  transition: background-color .12s, color .12s, box-shadow .12s;
}
.seg-btn:hover:not(.on) { color: var(--text); background: rgba(255, 255, 255, .55); }
.seg-btn.on { background: var(--surface); color: var(--primary); font-weight: 600; box-shadow: 0 1px 3px rgba(16, 24, 40, .14); }
.seg-dot { position: absolute; top: 7px; right: 7px; width: 7px; height: 7px; border-radius: 50%; background: #e08a00; }
</style>
