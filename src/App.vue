<script setup>
import { ref } from 'vue'
import DualToneDecoder from './DualToneDecoder.vue'
import DualToneGenerator from './DualToneGenerator.vue'
import SegmentedControl from './components/SegmentedControl.vue'

// Both views stay mounted (v-show) so the decoder keeps listening / keeps its results while you
// switch to the generator, and the generator keeps playing its noise.
const view = ref('decoder')
const VIEWS = [
  { value: 'decoder', label: 'Decoder' },
  { value: 'generator', label: 'Test generator' },
]
</script>

<template>
  <DualToneDecoder v-show="view === 'decoder'">
    <template #nav>
      <div class="view-nav"><SegmentedControl v-model="view" :options="VIEWS" tabs label="App view" /></div>
    </template>
  </DualToneDecoder>
  <DualToneGenerator v-show="view === 'generator'" :active="view === 'generator'">
    <template #nav>
      <div class="view-nav"><SegmentedControl v-model="view" :options="VIEWS" tabs label="App view" /></div>
    </template>
  </DualToneGenerator>
</template>

<style scoped>
.view-nav { width: 260px; max-width: 100%; }
</style>
