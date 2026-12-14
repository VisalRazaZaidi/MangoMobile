<script setup lang="ts">
import { openPreview } from '@/preview'
import { computed, onMounted, ref, watch } from 'vue'
import { loadMedia, refreshHistory, scan, state, toast } from '@/store'
import { formatBytes, formatDate, relativeDays, shortPath } from '@/lib/format'
import Icon from '@/components/Icon.vue'
import EmptyState from '@/components/EmptyState.vue'
import ConfirmDialog from '@/components/ConfirmDialog.vue'
import type { MediaItem } from '@shared/types'

const activeKind = computed({ get: () => state.mediaKind, set: value => { state.mediaKind = value } })
const page = ref(1)
const sort = ref('size')
const pageSize = 100
const search = ref('')
const selection = ref<string[]>([])
const showConfirm = ref(false)
const busy = ref(false)
const moveToTrash = ref(true)

const kindIcons: Record<MediaItem['kind'], string> = {
  image: 'image',
  screenshot: 'image',
  video: 'video',
  audio: 'audio',
  document: 'files',
  archive: 'layers',
  apk: 'apps',
  other: 'files'
}

onMounted(async () => {
  moveToTrash.value = state.settings?.moveToTrash ?? true
  if (state.summary && state.mediaBuckets.length === 0) await loadMedia()
})

const filters: { kind: MediaItem['kind']; label: string }[] = [
  { kind: 'image', label: 'Images' }, { kind: 'video', label: 'Videos' },
  { kind: 'audio', label: 'Audio' }, { kind: 'document', label: 'Documents' },
  { kind: 'archive', label: 'Archives' }, { kind: 'apk', label: 'Installers' },
  { kind: 'other', label: 'Other files' }
]

const totalBytes = computed(() => state.mediaBuckets.reduce((sum, bucket) => sum + bucket.totalBytes, 0))
const totalCount = computed(() => state.mediaBuckets.reduce((sum, bucket) => sum + bucket.count, 0))


const filtered = computed(() => {
  const all = state.mediaBuckets.flatMap(bucket => bucket.items)
  const base = all.filter(item => activeKind.value === 'all'
    || (activeKind.value === 'downloads' ? ['download', 'downloads'].some(folder => item.path.toLowerCase().startsWith(`${state.summary?.root.toLowerCase()}/${folder}/`))
      : activeKind.value === 'image' ? ['image', 'screenshot'].includes(item.kind) : item.kind === activeKind.value))
  const query = search.value.trim().toLowerCase()
  const matched = query ? base.filter(item => item.path.toLowerCase().includes(query) || item.group.toLowerCase().includes(query)) : base
  return matched.sort((a, b) => sort.value === 'date' ? b.mtime - a.mtime : sort.value === 'name' ? a.path.split('/').pop()!.localeCompare(b.path.split('/').pop()!) || a.path.localeCompare(b.path) : b.size - a.size)
})
const pages = computed(() => Math.max(1, Math.ceil(filtered.value.length / pageSize)))
const visible = computed(() => filtered.value.slice((page.value - 1) * pageSize, page.value * pageSize))
watch([activeKind, search, sort], () => { page.value = 1; selection.value = [] })
watch(() => state.mediaBuckets, () => { page.value = 1; selection.value = [] })

const selectedItems = computed(() => {
  const map = new Map<string, MediaItem>()
  for (const bucket of state.mediaBuckets) for (const item of bucket.items) map.set(item.path, item)
  return selection.value.map((path) => map.get(path)).filter((item): item is MediaItem => Boolean(item))
})
const selectedBytes = computed(() => selectedItems.value.reduce((sum, item) => sum + item.size, 0))

function toggle(path: string): void {
  const index = selection.value.indexOf(path)
  if (index >= 0) selection.value.splice(index, 1)
  else selection.value.push(path)
}

function selectVisible(): void {
  selection.value = visible.value.slice(0, 500).map((item) => item.path)
}

function chooseKind(kind: 'all' | 'downloads' | MediaItem['kind']): void {
  activeKind.value = kind
  selection.value = []
}

function folderLabel(path: string): string {
  const dir = path.slice(0, path.lastIndexOf('/')).replace(/^\/sdcard/, '')
  return dir || '/'
}

async function remove(): Promise<void> {
  busy.value = true
  try {
    const result = await window.api.cleanup.execute(
      selectedItems.value.map((item) => ({ path: item.path, size: item.size, mtime: item.mtime })),
      ['manual.media'],
      moveToTrash.value
    )
    toast(
      result.failedCount === 0 ? 'ok' : 'warn',
      result.failedCount === 0 ? 'Media cleaned' : 'Finished with issues',
      `${formatBytes(result.freedBytes)} recovered from ${result.deletedCount} file(s).`
    )
    selection.value = []
    showConfirm.value = false
    await Promise.all([loadMedia(), refreshHistory()])
    state.summary = await window.api.scan.cached()
  } catch (error) {
    toast('error', 'Could not remove media', error instanceof Error ? error.message : String(error))
  } finally {
    busy.value = false
  }
}
</script>

<template>
  <div class="page-head">
    <div>
      <h2 class="page-title">Media</h2>
      <p class="page-sub">Browse photos, videos, audio and documents. Click a filename to preview it.</p>
    </div>
    <button class="btn" :disabled="!state.summary" @click="loadMedia"><Icon name="refresh" :size="15" /> Refresh</button>
  </div>

  <div v-if="!state.summary" class="card">
    <EmptyState
      icon="image"
      title="No index yet"
      message="Run one scan and the media library is grouped automatically, no thumbnails are downloaded over the cable."
      action-label="Scan storage"
      @action="scan"
    />
  </div>

  <template v-else>
    <p class="muted">{{ formatBytes(totalBytes) }} in {{ totalCount.toLocaleString() }} scanned files. System and restricted app data may not be included.</p>

    <div class="card tight">
      <div class="row wrap" style="gap: 12px">
        <div class="pill-toggle" style="flex-wrap: wrap">
          <button :class="{ active: activeKind === 'all' }" @click="chooseKind('all')">All</button>
          <button :class="{ active: activeKind === 'downloads' }" @click="chooseKind('downloads')">Downloads</button>
          <button
            v-for="bucket in filters"
            :key="bucket.kind"
            :class="{ active: activeKind === bucket.kind }"
            @click="chooseKind(bucket.kind)"
          >
            {{ bucket.kind === 'image' ? 'Images' : bucket.label }}
          </button>
        </div>

        <div class="row" style="gap: 8px; flex: 1; min-width: 200px">
          <Icon name="search" :size="15" class="faint" />
          <input
            v-model="search" aria-label="Search files"
            placeholder="Filter by name or folder…"
            style="flex: 1; background: var(--panel-2); border: 1px solid var(--border); border-radius: 9px; padding: 7px 10px; color: var(--text); font-size: 13px; outline: none"
          />
        </div>

        <div class="right row" style="gap: 8px">
          <span class="muted" style="font-size: 12px">
            {{ filtered.length.toLocaleString() }} matches, {{ formatBytes(filtered.reduce((n, item) => n + item.size, 0)) }}
          </span>
          <button class="btn btn-sm" @click="selectVisible">Select shown</button>
          <button class="btn btn-sm" @click="selection = []">Clear</button>
          <button class="btn btn-sm btn-danger" :disabled="!selection.length" @click="showConfirm = true">
            Remove {{ selection.length || '' }} · {{ formatBytes(selectedBytes) }}
          </button>
        </div>
      </div>
      <div class="row wrap" style="margin-top: 16px; gap: 12px">
        <label>Sort <select v-model="sort" aria-label="Sort files"><option value="size">Largest first</option><option value="date">Newest first</option><option value="name">Name</option></select></label>
        <div class="right row" style="gap: 12px">
          <button class="btn btn-sm" :disabled="page <= 1" @click="page--">Previous</button>
          <span class="muted">Page {{ page }} of {{ pages }} · {{ visible.length }} shown</span>
          <button class="btn btn-sm" :disabled="page >= pages" @click="page++">Next</button>
        </div>
      </div>
    </div>

    <div class="card tight" style="padding: 0">
      <div class="scroll-area" style="max-height: 520px">
        <table class="table">
          <thead>
            <tr>
              <th style="width: 34px"></th>
              <th>File</th>
              <th>Source</th>
              <th>Folder</th>
              <th class="num">Size</th>
              <th class="num">Modified</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="item in visible" :key="item.path">
              <td>
                <input class="checkbox" :aria-label="`Select ${item.path.split('/').pop()}`" type="checkbox" :checked="selection.includes(item.path)" @change="toggle(item.path)" />
              </td>
              <td class="path" :title="item.path"><button class="file-link" @click="openPreview(item)">{{ item.path.split('/').pop() }}</button></td>
              <td class="faint">
                <span class="row" style="gap: 6px; white-space: nowrap">
                  <Icon :name="kindIcons[item.kind]" :size="14" /> {{ item.group }}
                </span>
              </td>
              <td class="mono faint" :title="item.path">{{ folderLabel(item.path) }}</td>
              <td class="num" style="color: var(--text); font-weight: 600">{{ formatBytes(item.size) }}</td>
              <td class="num faint" :title="formatDate(item.mtime)">{{ relativeDays(item.mtime) }}</td>
            </tr>
          </tbody>
        </table>
        <div v-if="!visible.length" class="empty">
          <h4>Nothing in this bucket</h4>
          <p>Pick another kind, clear the filter, or scan again after adding new media.</p>
        </div>
      </div>
    </div>
  </template>

  <ConfirmDialog
    :open="showConfirm"
    :danger="!moveToTrash"
    :busy="busy"
    title="Remove the selected media?"
    :confirm-label="moveToTrash ? 'Move to recycle bin' : 'Delete permanently'"
    @cancel="showConfirm = false"
    @confirm="remove"
  >
    <div class="info-box">
      {{ selection.length }} file(s), {{ formatBytes(selectedBytes) }}.
    </div>
    <label class="row" style="gap: 8px; cursor: pointer; font-size: 12.5px; color: var(--text-dim)">
      <input v-model="moveToTrash" class="checkbox" type="checkbox" />
      Move to the recycle bin (restorable for {{ state.settings?.trashRetentionDays ?? 7 }} days)
    </label>
    <div class="stack" style="gap: 3px; max-height: 180px; overflow: auto">
      <div v-for="path in selection.slice(0, 30)" :key="path" class="mono faint">{{ shortPath(path, 88) }}</div>
      <div v-if="selection.length > 30" class="faint">…and {{ selection.length - 30 }} more</div>
    </div>
  </ConfirmDialog>
</template>
