<!--
  KeyValueList.vue - two-column definition list.

  Props
    items : object of { label: value }
    keys  : optional array to pick / order the rows (defaults to Object.keys(items))
-->
<script setup>
import { computed } from 'vue';

const props = defineProps({
  items: { type: Object, default: () => ({}) },
  keys: { type: Array, default: null },
});
const rows = computed(() => (props.keys || Object.keys(props.items)).map((k) => [k, props.items[k]]));
const empty = (v) => v === undefined || v === null || v === '' || v === '-';
</script>

<template>
  <dl class="kv">
    <div v-for="[k, v] in rows" :key="k" class="kv-row">
      <dt>{{ k }}</dt>
      <dd :class="{ none: empty(v) }">{{ empty(v) ? '–' : v }}</dd>
    </div>
    <p v-if="!rows.length" class="kv-empty">Nothing to show yet.</p>
  </dl>
</template>

<style scoped>
.kv { margin: 0; }
.kv-row { display: grid; grid-template-columns: minmax(110px, 40%) 1fr; gap: 12px; padding: 6px 0; border-bottom: 1px solid var(--border); }
.kv-row:last-child { border-bottom: 0; }
.kv dt { color: var(--text-muted); font-size: 12.5px; }
.kv dd { margin: 0; font-size: 12.5px; font-variant-numeric: tabular-nums; overflow-wrap: anywhere; }
.kv dd.none { color: var(--text-faint); }
.kv-empty { margin: 0; color: var(--text-faint); font-size: 12.5px; }
</style>
