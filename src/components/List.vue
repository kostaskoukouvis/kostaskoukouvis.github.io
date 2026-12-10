<script setup lang="ts">
import { Card, CardContent, CardHeader } from '@/components/ui/card'
import { topAlbums } from '@/data'
import { computed, watch } from 'vue'
import Item from './Item.vue'

const props = defineProps<{ year: number }>()

const availableYears = Object.keys(topAlbums)
  .map(Number)
  .sort((a, b) => b - a)
const albums = computed(
  () => topAlbums[props.year]?.sort((a, b) => a.position - b.position) || []
)

// Update page title when year changes
watch(
  () => props.year,
  year => {
    document.title = `Top 25 Of ${year}`
  },
  { immediate: true }
)

const previousYear = computed(() => availableYears.find(year => year < props.year))
const nextYear = computed(() => [...availableYears].reverse().find(year => year > props.year))
</script>

<template>
  <Card>
    <CardHeader class="flex items-center p-8">
      <div class="flex items-center justify-between w-full gap-4">
        <a
          v-if="previousYear !== undefined"
          :href="`#/${previousYear}`"
          class="text-4xl transition-opacity hover:opacity-70"
          aria-label="Previous year">
          ‹
        </a>
        <button v-else disabled class="text-4xl opacity-30 cursor-not-allowed" aria-label="Previous year">‹</button>
        <div class="text-4xl">Top 25 Albums Of {{ year }}</div>
        <a
          v-if="nextYear !== undefined"
          :href="`#/${nextYear}`"
          class="text-4xl transition-opacity hover:opacity-70"
          aria-label="Next year">
          ›
        </a>
        <button v-else disabled class="text-4xl opacity-30 cursor-not-allowed" aria-label="Next year">›</button>
      </div>
    </CardHeader>
    <CardContent>
      <p v-if="!topAlbums[year]" class="text-center text-muted-foreground">
        No list is available for {{ year }}.
      </p>
      <template v-for="album in albums">
        <Item :album="album" />
      </template>
    </CardContent>
  </Card>
</template>
