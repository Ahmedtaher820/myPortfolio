<script setup lang="ts">
import type { ProjectItem } from '../../../shared/types/portfolio'

const props = defineProps<{
  project: ProjectItem | null
}>()

const emit = defineEmits<{ close: [] }>()

watch(
  () => props.project,
  () => {
    if (props.project) {
      document.body.style.overflow = 'hidden'
    } else {
      document.body.style.overflow = ''
    }
  },
)

onBeforeUnmount(() => {
  document.body.style.overflow = ''
})

function onKey(e: KeyboardEvent) {
  if (e.key === 'Escape') emit('close')
}

onMounted(() => window.addEventListener('keydown', onKey))
onBeforeUnmount(() => window.removeEventListener('keydown', onKey))
</script>

<template>
  <Teleport to="body">
    <div
      v-if="project"
      class="fixed inset-0 z-[300] flex items-center justify-center p-3 sm:p-4 md:p-6 bg-black/80 backdrop-blur-sm"
      role="dialog"
      aria-modal="true"
      :aria-label="project.name"
      @click.self="emit('close')"
    >
      <div
        class="relative w-full max-w-5xl h-[min(74vh,640px)] max-h-[74vh] overflow-hidden bg-ink border border-white/10 flex flex-col md:grid md:grid-cols-2"
      >
        <button
          type="button"
          class="absolute top-3 right-3 z-20 text-white text-2xl leading-none hover:text-accent"
          aria-label="Close project details"
          @click="emit('close')"
        >
          ×
        </button>

        <div class="min-h-0 h-[38%] md:h-auto md:min-h-0 md:max-h-full shrink-0 md:shrink">
          <ProjectsProjectImageSlider
            :images="project.images.length ? project.images : [project.cover]"
            :alt="project.name"
            size="modal"
          />
        </div>

        <div class="min-h-0 flex-1 overflow-y-auto overscroll-contain p-4 sm:p-5 md:p-6 space-y-3 md:space-y-3.5 border-t md:border-t-0 md:border-l border-white/10">
          <p class="text-accent font-display tracking-widest text-sm m-0">{{ project.number }}</p>
          <h3 class="text-2xl sm:text-3xl text-white m-0 pr-8 leading-tight">{{ project.name }}</h3>
          <p class="text-fog text-sm m-0">{{ project.company }} · {{ project.industry }}</p>
          <p class="text-white/85 text-sm sm:text-[0.95rem] leading-relaxed m-0">{{ project.description }}</p>
          <div>
            <h4 class="text-accent text-xs uppercase tracking-wider mb-1.5">Role</h4>
            <p class="text-sm text-white/80 m-0">{{ project.role }}</p>
          </div>
          <div>
            <h4 class="text-accent text-xs uppercase tracking-wider mb-1.5">Contributions</h4>
            <ul class="space-y-1.5 text-sm text-white/80 m-0 pl-0 list-none">
              <li v-for="(c, i) in project.contributions" :key="i">{{ c }}</li>
            </ul>
          </div>
          <div class="flex flex-wrap gap-1.5">
            <span
              v-for="t in project.tech"
              :key="t"
              class="text-[11px] border border-accent/40 text-accent px-2 py-0.5"
            >{{ t }}</span>
          </div>
          <div class="flex flex-wrap gap-2 pt-1">
            <a
              v-if="project.liveUrl"
              :href="project.liveUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="btn-outline"
            >
              Live Preview
            </a>
            <a
              v-if="project.repoUrl"
              :href="project.repoUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="btn-outline"
            >
              GitHub
            </a>
          </div>
        </div>
      </div>
    </div>
  </Teleport>
</template>
