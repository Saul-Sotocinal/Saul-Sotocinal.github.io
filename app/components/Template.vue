<script setup lang="ts">
import boardBackground from '@@/public/assets/wood_texture.png'
</script>

<template>
    <div id="container">
        <div id="header">
            <h1>Saul Sotocinal</h1>
            <h2>Computer Science Student</h2>
        </div>
        <div id="content">
            <div id="about">
                <h3>About Me</h3>
                <p>Lorem ipsum dolor sit amet consectetur, adipisicing elit. Corrupti dolorum veritatis quidem, non
                    pariatur
                    porro, ab doloribus et tempore a beatae aspernatur laborum quae praesentium ad tenetur at
                    repudiandae
                    fugit.</p>
            </div>
            <div id="skills">
                <h3>Skills</h3>
                <p>Lorem ipsum, dolor sit amet consectetur adipisicing elit. Quas et laboriosam expedita pariatur iure
                    voluptatum, numquam voluptatem tenetur nulla perspiciatis repellat assumenda quia aspernatur, labore
                    voluptas optio cum impedit non?</p>
            </div>
        </div>
        <div id="projects-container">
            <!-- <Board/> -->
             <NewBoard />
        </div>
    </div>
</template>

<style scoped lang="sass">
#container
    width: 100%
    padding: 20px

    display: flex
    flex-direction: column
    justify-content: center
    align-items: center

    #header
        text-align: center

        h1
            font-size: 3rem
            margin-bottom: 1rem
        h2
            font-size: 2rem
            margin-top: 1rem
    
    #content
        display: flex
        flex-direction: row
        justify-content: center
        align-items: center
        gap: 8rem

        &>div
            width: 40%

        #about, #skills
            h3
                font-size: 2rem
                margin-bottom: 1rem
                text-align: center

            p
                font-size: 1.2rem
                text-align: center
    
    #projects-container
        display: flex
        flex-direction: column
        justify-content: center
        align-items:center
        width: 85%
</style>