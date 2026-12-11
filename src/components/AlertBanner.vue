<!--
  AlertBanner.vue - inline message for errors / warnings / info.

  Props  kind: 'danger' | 'warning' | 'info'     dismissible: show a close button
  Emits  dismiss
  Slot   message text (line breaks are preserved)
-->
<script setup>
defineProps({
  kind: { type: String, default: 'info' },
  dismissible: { type: Boolean, default: false },
});
const emit = defineEmits(['dismiss']);
</script>

<template>
  <div class="ab" :class="'ab-' + kind" :role="kind === 'danger' ? 'alert' : 'status'">
    <svg class="ab-icon" width="18" height="18" viewBox="0 0 18 18" aria-hidden="true">
      <circle cx="9" cy="9" r="8" fill="none" stroke="currentColor" stroke-width="1.6" />
      <path v-if="kind !== 'info'" d="M9 4.8v5" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" />
      <path v-else d="M9 8v5" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" />
      <circle :cy="kind !== 'info' ? 12.7 : 5.4" cx="9" r="1.1" fill="currentColor" />
    </svg>
    <div class="ab-msg"><slot /></div>
    <button v-if="dismissible" type="button" class="ab-x" aria-label="Dismiss" @click="emit('dismiss')">×</button>
  </div>
</template>

<style scoped>
.ab { display: flex; align-items: flex-start; gap: 10px; padding: 10px 12px; border-radius: var(--radius-sm); border: 1px solid; font-size: 13px; line-height: 1.45; }
.ab-danger { background: var(--danger-soft); border-color: #f5c2bd; color: #8a1a10; }
.ab-warning { background: var(--warning-soft); border-color: #f0d9a0; color: #6e4600; }
.ab-info { background: var(--info-soft); border-color: #bcd8ee; color: #0b4a77; }
.ab-icon { flex: none; margin-top: 1px; }
.ab-msg { flex: 1; min-width: 0; white-space: pre-line; overflow-wrap: anywhere; }
.ab-x { flex: none; width: 24px; height: 24px; margin: -2px -4px 0 0; border: 0; border-radius: 6px; background: transparent; color: inherit; font-size: 20px; line-height: 1; cursor: pointer; opacity: .7; }
.ab-x:hover { opacity: 1; background: rgba(0, 0, 0, .06); }
</style>
