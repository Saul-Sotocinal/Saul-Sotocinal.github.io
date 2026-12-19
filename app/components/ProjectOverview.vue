<script setup lang="ts">
const props = defineProps<{
    paperSrc: string,
    visible: boolean
}>()

let projectDescription = ref("")

if (props.paperSrc.includes("magica")) {
    projectDescription.value = "magica"
} else if (props.paperSrc.includes("mhbuilds")) {
    projectDescription.value = "mhbuilds"
} else {
    projectDescription.value = "prawn"
}
</script>

<template>
    <div id="project-overview" :class="visible ? 'visible' : ''">
        <img :src="paperSrc">
        <p>
            {{ projectDescription }}
        </p>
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
    
    p
        position: relative
        padding: 20vw 12vw 0 12vw
        z-index: 12
</style>