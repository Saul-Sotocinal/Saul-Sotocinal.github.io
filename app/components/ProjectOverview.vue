<script setup lang="ts">
const props = defineProps<{
    paperSrc: string,
    visible: boolean
}>()

let projectName = ref("")

if (props.paperSrc.includes("magica")) {
    projectName.value = 'magica'
} else if (props.paperSrc.includes("mhbuilds")) {
    projectName.value = 'mhbuilds'
} else {
    projectName.value = 'prawn'
}
</script>

<template>
    <div id="project-overview" :class="visible ? 'visible' : ''">
        <img :src="paperSrc">
        <div v-if="projectName === 'magica'">
            <h1>Magica Project</h1>
            <p>School project for a game dev class. Game made in Godot as a final project.</p>

            <a target="_blank" href="https://github.com/Saul-Sotocinal/Project-Magica">GitHub Repository</a>
        </div>
        <div v-if="projectName === 'mhbuilds'">
            <h1>Monster Hunter Builds</h1>
            <p>School project for a App dev class. App allowing users to create builds for the game Monster Hunter World.</p>

            <a target="_blank" href="https://github.com/Saul-Sotocinal/MHW-Builds">GitHub Repository</a>
        </div>
        <div v-if="projectName === 'prawn'">
            <h1>Prawn</h1>
            <p>In progress personal project. I needed an app that would allow me to tag my files to search through my art folders easier. Hosted on codeberg because I wanted to learn to use some GitHub alternatives.</p>

            <a target="_blank" href="https://codeberg.org/Secret_FruityCat/Prawn">Codeberg Repository</a>
        </div>
    </div>
</template>

<style lang="sass" scoped>
#project-overview
    display: none
    position: absolute
    z-index: 11
    top: 50%
    left: 50%
    transform: translate(-50%, -50%)

    width: 50vw
    height: 90vh

    &.visible
        display: block
    
    img
        position: absolute
        top: 50%
        left: 50%
        transform: translate(-50%, -50%)
        height: 100%
    
    div
        position: relative
        padding: 20vw 12vw 0 12vw
        z-index: 12
</style>