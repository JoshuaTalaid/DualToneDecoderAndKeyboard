<!--
  NumberField.vue - labelled numeric input.

  A trailing "(unit)" in the label, e.g. "Tone duration (ms)", is shown as a muted unit.
  Emits a Number while the text parses as one, otherwise the raw string (same as v-model.number),
  so the existing num() sanitising in the decoder keeps working.
-->
<script setup>
import { computed } from 'vue';

const props = defineProps({
  label: { type: String, required: true },
  modelValue: { type: [Number, String], default: '' },
  min: { type: Number, default: undefined },
  max: { type: Number, default: undefined },
  step: { type: Number, default: undefined },
  disabled: { type: Boolean, default: false },
});
const emit = defineEmits(['update:modelValue']);

const parts = computed(() => {
  const m = /^(.*?)\s*\((.+)\)$/.exec(props.label);
  return m ? { text: m[1], unit: m[2] } : { text: props.label, unit: '' };
});

function onInput(e) {
  const raw = e.target.value, n = parseFloat(raw);
  emit('update:modelValue', Number.isFinite(n) ? n : raw);
}
</script>

<template>
  <label class="nf">
    <span class="nf-label">{{ parts.text }}<span v-if="parts.unit" class="nf-unit">{{ parts.unit }}</span></span>
    <input class="input" type="number" :value="modelValue" :min="min" :max="max" :step="step" :disabled="disabled" @input="onInput" />
  </label>
</template>

<style scoped>
.nf { display: flex; flex-direction: column; gap: 4px; min-width: 0; }
.nf-label { display: flex; align-items: baseline; gap: 6px; font-size: 12px; font-weight: 600; color: var(--text-muted); line-height: 1.25; }
.nf-unit { font-weight: 400; color: var(--text-faint); white-space: nowrap; }
</style>
