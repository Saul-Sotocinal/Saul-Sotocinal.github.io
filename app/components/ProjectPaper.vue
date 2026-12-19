<script setup lang="ts">
const props = defineProps<{
    index: number,
    thumbnailSrc: string
    paperSrc: string
}>()

const projectsStatus: [Ref<boolean>] = inject("projectsStatus")!

const minRange = -20
const maxRange = 20
const rotationScale = 4

const xOffset = `${Math.random() * (maxRange - minRange) + minRange}px`
const yOffset = `${Math.random() * (maxRange - minRange) + minRange}px`
const rotationOffset = `${Math.random() * (maxRange / rotationScale - minRange / rotationScale) + minRange / rotationScale}deg`

const handleClick = () => {
    for (let i = 0; i < projectsStatus.length; i++) {
        if (i === props.index) {
            projectsStatus[i]!.value = true
        } else {
            projectsStatus[i]!.value = false
        }
    }
}

const handleKeyPress = (e: KeyboardEvent) => {
    if (e.key === 'Escape') {
        if (projectsStatus.every((project) => project.value === false)) {
            console.log('called 3')
            return
        }

        for (let i = 0; i < projectsStatus.length; i++) {
            projectsStatus[i]!.value = false
        }
        e.stopImmediatePropagation()
    }
}

onMounted(() => {
    window.addEventListener("keydown", handleKeyPress)
})
</script>

<template>
    <div id="project-paper" @click="handleClick" :class="{ selected: projectsStatus[props.index]!.value }">
        <img id="paper-bg" :src="thumbnailSrc" />
    </div>
    <ProjectOverview :paper-src="paperSrc" :visible="projectsStatus[props.index]!.value" />
</template>

<style lang="sass" scoped>
#project-paper
    width: 30%
    position: relative
    transform: translate(v-bind(xOffset), calc(v-bind(yOffset))) rotate(v-bind(rotationOffset))
    transition-duration: 0.05s
    transition-timing-function: ease-out

    &.selected
        opacity: 0

    p
        position: relative
        z-index: 1
        padding: 40px
        opacity: 0

    #paper-bg
        position: absolute
        top: 50%
        left: 0
        z-index: 0
        width: 100%
        transform: translateY(-50%)

    &:hover
        --glow-color: rgb(204, 255, 0)
        filter: drop-shadow(0 0 2px var(--glow-color)) drop-shadow(0 0 6px var(--glow-color)) drop-shadow(0 0 10px var(--glow-color))
</style>