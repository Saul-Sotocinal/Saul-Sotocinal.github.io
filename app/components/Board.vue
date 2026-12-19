<script setup lang="ts">
import boardBackground from "@@/public/assets/wood_texture.png"
import boardSide from "@@/public/assets/board_side.png"

const props = defineProps<{
    isVisible: boolean,
    isFirefox: boolean
}>()

const isBoardClicked = inject<Ref<boolean>>("isBoardClicked")!
const projectsStatus: [Ref<boolean>] = inject("projectsStatus")!

const handleKeyPress = (e: KeyboardEvent) => {
    if (e.key === 'Escape') {
        isBoardClicked.value = false
        for (let i = 0; i < projectsStatus.length; i++) {
            projectsStatus[i]!.value = false
        }
    }
}

const headerWidth = props.isFirefox ? '120%' : '100%'

onMounted(() => {
    window.addEventListener('keydown', handleKeyPress)
})
</script>

<template>
    <div id="project-container" class="reveal" :class="{ visible: isVisible }" title="Click to view Projects">
        <div id="header">
            <img src="/assets/board_top.png">
            <h1>PROJECTS</h1>
        </div>
        <div id="board-content" :style="{ backgroundImage: `url(${boardBackground})` }">
            <div class="board-side" :style="{ backgroundImage: `url(${boardSide})` }"></div>
            <div class="content">
                <ProjectPaper :index="0" :thumbnailSrc="'/assets/magica_thumbnail.png'"
                    :paperSrc="'/assets/magica_paper.png'" />
                <ProjectPaper :index="1" :thumbnailSrc="'/assets/mhbuilds_thumbnail.png'"
                    :paperSrc="'/assets/mhbuilds_paper.png'" />
                <ProjectPaper :index="2" :thumbnailSrc="'/assets/prawn_thumbnail.png'"
                    :paperSrc="'/assets/prawn_paper.png'" />
            </div>
            <div class="board-side" :style="{ backgroundImage: `url(${boardSide})` }"></div>
        </div>

        <img id="btm" src="/assets/board_btm.png">
    </div>
</template>

<style scoped lang="sass">
#project-container
    position: absolute
    z-index: 10
    top: 0
    display: flex
    flex-direction: column
    align-items: center
    align-self: center
    justify-content: center
    width: 66%
    overflow: visible

    #board-content
        display: flex
        flex-direction: row
        justify-content: space-between
        width: 100%

        .board-side
            width: 2.5vw
            background-size: 100% auto
            background-position: center
            background-repeat: repeat-y

        .content
            display: flex
            flex-direction: row
            justify-content: space-evenly
            align-items: center

            width: 100%
            height: 63vh
            overflow: hidden
            margin-top: 5vh
            text-align: justify
            padding-bottom: 20px

    
    #btm
        width: 105%

        position: relative
        bottom: 10px

    #header
        position: relative
        display: flex
        justify-content: center
        align-items: center
        top: 3.2vh
        width: v-bind(headerWidth)

        h1
            position: absolute
            width: 100%
            text-align: center
            top: 20%
            font-size: 2.2vw

        img
            width: 120%

.reveal
    display: none
    opacity: 0
    transform: translateY(150vh)
    transition: opacity 0.4s ease, transform 0.8s cubic-bezier(0.16, 1, 0.3, 1)

.reveal.visible
    display: block
    opacity: 1
    transform: translateY(0px)
</style>