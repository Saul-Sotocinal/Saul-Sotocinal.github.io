<script setup lang="ts">
const isBoardHovered = ref(false)
const isBoardClicked = ref(false)
const isPaperHovered = ref(false)
const isPaperClicked = ref(false)
const isPlaqueHovered = ref(false)
const isPlaqueClicked = ref(false)

const isProject1Clicked = ref(false)
const isProject2Clicked = ref(false)
const isProject3Clicked = ref(false)

const isFirefox = ref(false)

provide("isBoardHovered", isBoardHovered)
provide("isBoardClicked", isBoardClicked)
provide("isPaperHovered", isPaperHovered)
provide("isPaperClicked", isPaperClicked)
provide("isPlaqueHovered", isPlaqueHovered)
provide("isPlaqueClicked", isPlaqueClicked)
provide("projectsStatus", [isProject1Clicked, isProject2Clicked, isProject3Clicked])

onMounted(() => {
  let browserIsFirefox;

  if (import.meta.client) {
    const userAgent = navigator.userAgent

    if (userAgent.includes('Firefox/'))
      browserIsFirefox = true
    else
      browserIsFirefox = false
  } else {
    browserIsFirefox = false
  }

  isFirefox.value = browserIsFirefox
})
</script>

<template>
  <div id="app">
    <ClientOnly>
      <TresCanvas shadows clear-color="#82DBC5" window-size>
        <ThreeD />
      </TresCanvas>
    </ClientOnly>

    <Board :is-visible="isBoardClicked" :is-firefox="isFirefox" />
    <NamePlaque :is-visible="isPlaqueClicked" />
    <div class="hint">
      <p>Hold alt to view all clickable elements</p>
      <p>Press escape to close elements</p>
    </div>
  </div>
</template>

<style lang="sass">
*
  box-sizing: border-box

:root
  font-size: 16px

html, body, #__nuxt
  width: 100%
  height: 100%
  padding: 0
  margin: 0
  overflow: hidden

body

  #app
    display: flex
    justify-content: center
    align-items: center
    height: 100%

    .hint
      position: absolute
      top: 10px
      left: 20px
      color: white
      opacity: 0.5
      font-size: 1.5rem

      p
        margin: 0px

#container
  width: 85%
  display: flex
  justify-content: center

div:has(> div#project-container)
    display: flex
    justify-content: center
    align-items: center
</style>