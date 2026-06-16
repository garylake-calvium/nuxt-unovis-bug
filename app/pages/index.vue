<template>
  <div>
    <h1>Unovis SSR Bug Repro</h1>
    <VisXYContainer :data="data" :height="300">
      <VisLine :x="x" :y="y" />
    </VisXYContainer>
  </div>
</template>

<script setup lang="ts">
import { VisXYContainer, VisLine } from '@unovis/vue'

const data = [
  { x: 0, y: 10 },
  { x: 1, y: 40 },
  { x: 2, y: 20 },
  { x: 3, y: 80 },
  { x: 4, y: 50 },
]

const x = (d: { x: number; y: number }) => d.x
const y = (d: { x: number; y: number }) => d.y
</script>
