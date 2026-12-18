<script setup lang="ts">
const isBoardHovered = ref(false)
const isBoardClicked = ref(false)
const isPaperHovered = ref(false)
const isPaperClicked = ref(false)

provide("isBoardHovered", isBoardHovered)
provide("isBoardClicked", isBoardClicked)
provide("isPaperHovered", isPaperHovered)
provide("isPaperClicked", isPaperClicked)
</script>

<template>
  <div id="app">
    <ClientOnly>
      <TresCanvas shadows clear-color="#82DBC5" window-size>
        <ThreeD />
      </TresCanvas>
    </ClientOnly>

    <NewBoard :is-visible="isBoardClicked" />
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

body

  #app
    display: flex
    justify-content: center
    align-items: center
    height: 100%

#container
  width: 85%
  display: flex
  justify-content: center

div:has(> div#project-container)
    display: flex
    justify-content: center
    align-items: center
</style>
