<script lang="ts" setup>
const fontWeight = ref(400)
const fontStretch = ref(100)
const isHovering = ref(false)

const style = computed(() => ({
  fontWeight: fontWeight.value,
  fontStretch: fontStretch.value + '%'
}))

const hoverStyle = computed(() =>
  isHovering.value ? style.value : {}
)
</script>

<template>
  <UPage>
    <template #left>
      <UPageAside class="p-4">
        <UFormField
          label="Font Weight"
        >
          <USlider
            v-model="fontWeight"
            :min="100"
            :max="1000"
            :step="10"
          />
        </UFormField>
        <UFormField
          label="Font Stretch"
        >
          <USlider
            v-model="fontStretch"
            :min="25"
            :max="151"
            :step="1"
          />
        </UFormField>
      </UPageAside>
    </template>
    <div class="text-center p-4">
      <span
        class="transition-all duration-400 font-roboto"
        :style
      >The quick brown fox jumps over the lazy dog.</span>
    </div>
    <div class="text-center p-4">
      <span
        class="transition-all duration-400 font-roboto"
        :style="hoverStyle"
        @mouseenter="isHovering = true"
        @mouseleave="isHovering = false"
      >The quick brown fox jumps over the lazy dog.</span>
    </div>
  </UPage>
</template>
