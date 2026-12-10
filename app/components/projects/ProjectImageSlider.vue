<script setup lang="ts">
const props = withDefaults(
  defineProps<{
    images: string[]
    alt: string
    /** Compact modal layout vs full detail page */
    size?: 'modal' | 'page'
  }>(),
  { size: 'modal' },
)

const index = ref(0)
const track = ref<HTMLElement | null>(null)
const touchStartX = ref<number | null>(null)
const touchDeltaX = ref(0)

const slides = computed(() => (props.images.length ? props.images : []))
const count = computed(() => slides.value.length)
const canSlide = computed(() => count.value > 1)
const isModal = computed(() => props.size === 'modal')

watch(
  () => props.images,
  () => {
    index.value = 0
  },
)

function go(next: number) {
  if (!count.value) return
  index.value = ((next % count.value) + count.value) % count.value
}

function prev() {
  go(index.value - 1)
}

function next() {
  go(index.value + 1)
}

function onKey(e: KeyboardEvent) {
  if (!canSlide.value) return
  const tag = (e.target as HTMLElement | null)?.tagName
  if (tag === 'INPUT' || tag === 'TEXTAREA' || tag === 'SELECT' || (e.target as HTMLElement | null)?.isContentEditable) {
    return
  }
  if (e.key === 'ArrowLeft') {
    e.preventDefault()
    prev()
  } else if (e.key === 'ArrowRight') {
    e.preventDefault()
    next()
  }
}

function onTouchStart(e: TouchEvent) {
  if (!canSlide.value) return
  touchStartX.value = e.changedTouches[0]?.clientX ?? null
  touchDeltaX.value = 0
}

function onTouchMove(e: TouchEvent) {
  if (touchStartX.value == null) return
  const x = e.changedTouches[0]?.clientX ?? touchStartX.value
  touchDeltaX.value = x - touchStartX.value
}

function onTouchEnd() {
  if (touchStartX.value == null) return
  const threshold = 48
  if (touchDeltaX.value > threshold) prev()
  else if (touchDeltaX.value < -threshold) next()
  touchStartX.value = null
  touchDeltaX.value = 0
}

onMounted(() => window.addEventListener('keydown', onKey))
onBeforeUnmount(() => window.removeEventListener('keydown', onKey))
</script>

<template>
  <div
    class="project-slider relative flex flex-col bg-ink-soft select-none"
    :class="isModal ? 'h-full min-h-0 px-2 sm:px-2.5' : 'border border-white/10'"
    role="region"
    :aria-roledescription="canSlide ? 'carousel' : undefined"
    :aria-label="`${alt} gallery`"
  >
    <div
      ref="track"
      class="relative w-full overflow-hidden"
      :class="isModal ? 'flex-1 min-h-0 mt-2 sm:mt-2.5' : 'aspect-[16/10] max-h-[520px]'"
      @touchstart.passive="onTouchStart"
      @touchmove.passive="onTouchMove"
      @touchend.passive="onTouchEnd"
    >
      <div
        class="absolute inset-0 flex transition-transform duration-300 ease-out"
        :style="{ transform: `translateX(calc(-${index * 100}% + ${touchDeltaX}px))` }"
      >
        <figure
          v-for="(img, i) in slides"
          :key="img"
          class="relative shrink-0 w-full h-full m-0 bg-ink overflow-hidden"
          :aria-hidden="i !== index"
        >
          <img
            :src="img"
            :alt="i === index ? `${alt} screenshot ${i + 1} of ${count}` : ''"
            class="absolute inset-0 w-full h-full"
            :class="isModal ? 'object-cover object-top' : 'object-contain object-center'"
            :loading="i === 0 ? 'eager' : 'lazy'"
            decoding="async"
            draggable="false"
          >
        </figure>
      </div>

      <template v-if="canSlide">
        <button
          type="button"
          class="absolute left-1.5 top-1/2 -translate-y-1/2 z-[2] w-8 h-8 md:w-9 md:h-9 inline-flex items-center justify-center border border-white/25 bg-ink/75 text-white hover:border-accent hover:text-accent transition-colors"
          aria-label="Previous image"
          @click="prev"
        >
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" aria-hidden="true">
            <path d="M15 6L9 12l6 6" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" />
          </svg>
        </button>
        <button
          type="button"
          class="absolute right-1.5 top-1/2 -translate-y-1/2 z-[2] w-8 h-8 md:w-9 md:h-9 inline-flex items-center justify-center border border-white/25 bg-ink/75 text-white hover:border-accent hover:text-accent transition-colors"
          aria-label="Next image"
          @click="next"
        >
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" aria-hidden="true">
            <path d="M9 6l6 6-6 6" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" />
          </svg>
        </button>
      </template>

      <p
        v-if="canSlide"
        class="absolute bottom-2 right-2 z-[2] text-[10px] tracking-wider uppercase text-white/70 bg-ink/70 px-2 py-1"
        aria-live="polite"
      >
        {{ index + 1 }} / {{ count }}
      </p>
    </div>

    <div
      v-if="canSlide"
      class="flex flex-col gap-1.5 shrink-0"
      :class="isModal ? 'px-0 py-2' : 'p-3'"
    >
      <div class="flex justify-center gap-1.5" role="tablist" :aria-label="`${alt} slides`">
        <button
          v-for="(_, i) in slides"
          :key="`dot-${i}`"
          type="button"
          class="w-2 h-2 rounded-full transition-colors"
          :class="i === index ? 'bg-accent' : 'bg-white/30 hover:bg-white/55'"
          :aria-label="`Go to image ${i + 1}`"
          :aria-selected="i === index"
          role="tab"
          @click="go(i)"
        />
      </div>
      <div class="flex gap-1.5 overflow-x-auto pb-0.5">
        <button
          v-for="(img, i) in slides"
          :key="`thumb-${img}`"
          type="button"
          class="shrink-0 w-14 h-10 border overflow-hidden bg-ink"
          :class="i === index ? 'border-accent' : 'border-white/20 hover:border-white/40'"
          :aria-label="`Thumbnail ${i + 1}`"
          :aria-current="i === index ? 'true' : undefined"
          @click="go(i)"
        >
          <img
            :src="img"
            alt=""
            class="w-full h-full object-cover object-top"
            loading="lazy"
            decoding="async"
            draggable="false"
          >
        </button>
      </div>
    </div>
  </div>
</template>
