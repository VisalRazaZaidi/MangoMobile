<script setup lang="ts">
import { computed } from 'vue'
import { state, go } from '@/store'
import { formatBytes } from '@/lib/format'
import Icon from './Icon.vue'
import type { MediaItem } from '@shared/types'

const categories: { kind: MediaItem['kind']; label: string; icon: string }[] = [
  { kind: 'image', label: 'Images', icon: 'image' },
  { kind: 'video', label: 'Videos', icon: 'video' },
  { kind: 'audio', label: 'Audio', icon: 'audio' },
  { kind: 'document', label: 'Documents', icon: 'files' },
  { kind: 'archive', label: 'Archives', icon: 'layers' },
  { kind: 'apk', label: 'Installers', icon: 'apps' },
  { kind: 'other', label: 'Other files', icon: 'folder' }
]
const cards = computed(() => categories.map(category => {
  const buckets = state.mediaBuckets.filter(b => b.kind === category.kind || (category.kind === 'image' && b.kind === 'screenshot'))
  return { ...category, bytes: buckets.reduce((n, b) => n + b.totalBytes, 0), count: buckets.reduce((n, b) => n + b.count, 0) }
}))
function open(kind: MediaItem['kind']): void {
  state.mediaKind = kind
  void go('media')
}
</script>

<template>
  <div v-if="state.mediaError" class="info-box" role="alert">Categories could not load. {{ state.mediaError }} <button class="btn btn-sm" @click="go('media')">Retry</button></div>
  <div v-else class="category-grid" aria-label="File categories" :aria-busy="state.mediaLoading">
    <button v-for="card in cards" :key="card.kind" class="category-card"
      :disabled="state.mediaLoading" :class="{ selected: state.view === 'media' && state.mediaKind === card.kind }"
      :aria-pressed="state.view === 'media' && state.mediaKind === card.kind" @click="open(card.kind)">
      <Icon :name="card.icon" :size="24" />
      <span class="category-copy"><span class="category-label">{{ card.label }}</span>
        <strong>{{ state.mediaLoading ? 'Loading…' : formatBytes(card.bytes) }}</strong>
        <span class="muted">{{ card.count.toLocaleString() }} files</span>
      </span>
    </button>
  </div>
</template>
