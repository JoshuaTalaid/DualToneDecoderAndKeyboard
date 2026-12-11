<!--
  CollapsibleSection.vue - progressive disclosure for advanced / secondary content.

  Props
    title   : section heading
    summary : short muted text on the right of the header (shown while collapsed or open)
    open    : controlled open state (use  v-model:open="..."  )
  Content is kept mounted (v-show) so refs and scroll positions inside it survive collapsing.
-->
<script setup>
import { useId } from 'vue';

defineProps({
  title: { type: String, required: true },
  summary: { type: String, default: '' },
  open: { type: Boolean, default: false },
});
const emit = defineEmits(['update:open']);
const uid = useId();
</script>

<template>
  <section class="cs" :class="{ open }">
    <button
      type="button"
      class="cs-head"
      :aria-expanded="open"
      :aria-controls="'cs-' + uid"
      @click="emit('update:open', !open)"
    >
      <svg class="cs-chev" width="14" height="14" viewBox="0 0 14 14" aria-hidden="true">
        <path d="M5 3l4 4-4 4" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round" />
      </svg>
      <span class="cs-title">{{ title }}</span>
      <span v-if="summary" class="cs-summary">{{ summary }}</span>
    </button>
    <div v-show="open" :id="'cs-' + uid" class="cs-body">
      <slot />
    </div>
  </section>
</template>

<style scoped>
.cs { border: 1px solid var(--border); border-radius: var(--radius-sm); background: var(--surface); }
.cs + .cs { margin-top: 8px; }
.cs-head {
  display: flex; align-items: center; gap: 8px; width: 100%; min-height: 40px; padding: 8px 12px;
  border: 0; background: transparent; border-radius: var(--radius-sm); cursor: pointer; text-align: left;
}
.cs-head:hover { background: var(--surface-hover); }
.cs-chev { flex: none; color: var(--text-muted); transition: transform .15s; }
.cs.open .cs-chev { transform: rotate(90deg); }
.cs-title { flex: none; font-weight: 600; white-space: nowrap; }
.cs-summary { margin-left: auto; min-width: 0; color: var(--text-muted); font-size: 12.5px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.cs-body { padding: 4px 12px 14px; border-top: 1px solid var(--border); padding-top: 12px; }
</style>
