<script setup lang="ts">
const isVisible = inject<Ref<boolean>>("isPlaqueClicked")!

const handleKey = (event: KeyboardEvent) => {
    if (event.key === 'Escape') {
        isVisible.value = false
    }
}

onMounted(() => {
    window.addEventListener('keydown', handleKey)
})
</script>

<template>
<div id="plaque" v-if="isVisible">
    <img src="/assets/nameplaque_empty.png" >
    <div id="content">
        <p>Comp Sci student with an interest in UI/UX, art and game design. Everything on this website was drawn and modeled by me.</p>
        <p>No AI was Used.</p>
        <p>Email:  <a href="mailto:Sotocinal.Saul@gmail.com">Sotocinal.Saul@gmail.com</a></p>
        <p>GitHub: <a href="https://github.com/Saul-Sotocinal">Saul-Sotocinal</a></p>
        <p>LinkedIn: <a href="https://www.linkedin.com/in/saul-sotocinal-9ab107327/">Saul Sotocinal</a></p>
    </div>
</div>
</template>

<style lang="sass" scoped>
#plaque
    position: absolute
    top: 50%
    left: 50%
    transform: translate(-50%, -50%)
    z-index: 10

    width: 50vw
    height: 100vh

    img
        position: absolute
        top: 50%
        bottom: 50%
        transform: translate(0, -50%)
        height: 100%

    #content
        position: relative
        padding: 45vh 14vw 0 14vw
        z-index: 12
</style>