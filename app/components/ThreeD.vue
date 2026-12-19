<script setup lang="ts">
import * as THREE from 'three'
import { GLTFModel } from '@tresjs/cientos'

const highlighColor = [0.8, 1.0, 0.0]
const { state: boardTexture, isLoading: boardLoaded } = useLoader(
    THREE.TextureLoader,
    '/assets/board.png'
)
const boardSize = 4
const isBoardHovered = inject<Ref<Boolean>>("isBoardHovered")!
const isBoardClicked = inject<Ref<Boolean>>("isBoardClicked")!

const boardUniforms = reactive({
    uTexture: { value: boardTexture },
    uHover: { value: 0 },
    uColor: { value: highlighColor },
    uThickness: { value: 128.0 }
})
watch(isBoardHovered, (value) => {
    boardUniforms.uHover.value = value ? 1 : 0
})

const { state: paperTexture, isLoading: paperLoaded } = useLoader(
    THREE.TextureLoader,
    '/assets/resume.png'
)
const paperSize = 1.5
const isPaperHovered = inject<Ref<Boolean>>("isPaperHovered")!
const isPaperClicked = inject<Ref<Boolean>>("isPaperClicked")!
const handlePaperClick = () => {
    window.open('/assets/resume.pdf','_blank')
}

const paperUniforms = reactive({
    uTexture: { value: paperTexture },
    uHover: { value: 0 },
    uColor: { value: highlighColor },
    uThickness: { value: 32.0 }
})
watch(isPaperHovered, (value) => {
    paperUniforms.uHover.value = value ? 1 : 0
})

const { state: torchTexture, isLoading: torchLoading } = useLoader(
    THREE.TextureLoader,
    '/assets/candle.png'
)
const torchCols = 3
const torchRows = 1
const torchFrames = torchCols * torchRows
const fps = 5
const torchUniforms = reactive({
    uTexture: { value: torchTexture },
    uTime: { value: 0 },
    uColumns: { value: torchCols },
    uRows: { value: torchRows },
    uTotalFrames: { value: torchFrames },
    uFps: { value: fps }
})

const { state: plaqueTexture, isLoading: plaqueLoading } = useLoader(
    THREE.TextureLoader,
    '/assets/nameplaque.png'
)
const isPlaqueHovered = inject<Ref<Boolean>>("isPlaqueHovered")!
const isPlaqueClicked = inject<Ref<Boolean>>("isPlaqueClicked")!
const plaqueUniforms = reactive({
    uTexture: { value: plaqueTexture },
    uHover: { value: 0 },
    uColor: { value: highlighColor },
    uThickness: { value: 64.0 }
})
watch(isPlaqueHovered, (value) => {
    plaqueUniforms.uHover.value = value ? 1 : 0
})
    
const vertShader = `
varying vec2 vUv;

void main() {
    vUv = uv;

    gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
}
`
const edgeHighlightFragShader = `
uniform sampler2D uTexture;
uniform float uHover;
uniform vec3 uColor;
uniform float uThickness;

varying vec2 vUv;

void main() {
    vec4 tex = texture2D(uTexture, vUv);

    if (tex.a < 0.01) discard;

    vec2 pixel = vec2(1.0 / uThickness);

    float left = texture2D(uTexture, vUv - vec2(pixel.x, 0.0)).a;
    float right = texture2D(uTexture, vUv + vec2(pixel.x, 0.0)).a;
    float top = texture2D(uTexture, vUv - vec2(0.0, pixel.y)).a;
    float bottom = texture2D(uTexture, vUv + vec2(0.0, pixel.y)).a;

    float topLeft = texture2D(uTexture, vUv + vec2(-pixel.x, pixel.y)).a;
    float topRight = texture2D(uTexture, vUv + vec2(pixel.x, pixel.y)).a;
    float bottomLeft = texture2D(uTexture, vUv + vec2(-pixel.x, -pixel.y)).a;
    float bottomRight = texture2D(uTexture, vUv + vec2(pixel.x, -pixel.y)).a;

    float edge = 0.0;

    edge = max(edge, 1.0 - left);
    edge = max(edge, 1.0 - right);
    edge = max(edge, 1.0 - top);
    edge = max(edge, 1.0 - bottom);

    edge = max(edge, 1.0 - topLeft);
    edge = max(edge, 1.0 - topRight);
    edge = max(edge, 1.0 - bottomLeft);
    edge = max(edge, 1.0 - bottomRight);

    vec3 color = mix(tex.rgb, uColor, edge * uHover);

    gl_FragColor = vec4(color, tex.a);
}
`

const torchFragShader = `
uniform sampler2D uTexture;
uniform float uTime;
uniform float uColumns;
uniform float uRows;
uniform float uTotalFrames;
uniform float uFps;

varying vec2 vUv;

void main() {
    float frame = mod(floor(uTime * uFps) + 0.0001, uTotalFrames);

    float col = mod(frame, uColumns);
    float row = floor(frame / uColumns);

    vec2 frameSize = vec2(1.0 / uColumns, 1.0 / uRows);

    vec2 spriteUv = vUv * frameSize;
    spriteUv.x += col * frameSize.x;
    spriteUv.y += (uRows - 1.0 - row) * frameSize.y;

    vec4 tex = texture2D(uTexture, spriteUv);

    gl_FragColor = tex;
}
`

const { onBeforeRender } = useLoop()

onBeforeRender(({ elapsed }) => {
    torchUniforms.uTime.value = elapsed
})

const showHint = (event: KeyboardEvent) => {
    if (event.key === 'Alt') {
        isBoardHovered.value = true
        isPaperHovered.value = true
        isPlaqueHovered.value = true
    }
} 
const hideHint = (event: KeyboardEvent) => {
    if (event.key === 'Alt') {
        isBoardHovered.value = false
        isPaperHovered.value = false
        isPlaqueHovered.value = false
    }
}
onMounted(() => {
    window.addEventListener("keydown", showHint)
    window.addEventListener("keyup", hideHint)
})

</script>

<template>
    <TresPerspectiveCamera :position="[5, 4, 0]" :look-at="[0, 3, 0]" :fov="48" />
    <!-- <OrbitControls :enable-damping="true" :damping-factor="0.05" :enable-zoom="true" :enable-pan="false" /> -->

    <TresAmbientLight :intensity="0.1" />
    <TresPointLight :position="[-2, 2.5, 0]" :intensity="100" color="#cc7b39" />

    <TresGroup :rotation="[0, Math.PI / 2, 0]">
        <GLTFModel path="/assets/tavern.glb" cast-shadow receive-shadow />
    </TresGroup>

    <TresMesh @pointerenter="isBoardHovered = true" @pointerleave="isBoardHovered = false"
        @pointerdown="isBoardClicked = !isBoardClicked" :position="[-9.98, 4, 3]" :rotation="[0, Math.PI / 2, 0]">
        <TresPlaneGeometry :args="[16 / 9 * boardSize, boardSize]" />
        <TresShaderMaterial v-if="boardTexture" :uniforms="boardUniforms" :vertex-shader="vertShader"
            :fragment-shader="edgeHighlightFragShader" :transparent="true" :side="THREE.DoubleSide"
            :depth-write="false" />
    </TresMesh>

    <TresMesh @pointerenter="isPaperHovered = true" @pointerleave="isPaperHovered = false"
        @pointerdown="isPaperClicked = !isPaperClicked; handlePaperClick()" :position="[1.5, 2.11, 1]"
        :rotation="[Math.PI / 2, Math.PI, -1.8]">
        <TresPlaneGeometry :args="[866 / 1080 * paperSize, paperSize]" />
        <TresShaderMaterial v-if="paperTexture" :uniforms="paperUniforms" :vertex-shader="vertShader"
            :fragment-shader="edgeHighlightFragShader" :transparent="true" :side="THREE.DoubleSide"
            :depth-write="false" />
    </TresMesh>

    <TresMesh @pointerenter="isPlaqueHovered = true" @pointerleave="isPlaqueHovered = false"
        @pointerdown="isPlaqueClicked = !isPlaqueClicked" :position="[-9.98, 5, -6]"
        :rotation="[0, Math.PI / 2, 0]">
        <TresPlaneGeometry :args="[3, 3]" />
        <TresShaderMaterial v-if="plaqueTexture" :uniforms="plaqueUniforms" :vertex-shader="vertShader"
            :fragment-shader="edgeHighlightFragShader" :transparent="true" :side="THREE.DoubleSide"
            :depth-write="false" />
    </TresMesh>

    <TresMesh :position="[-9.98, 4, -4]" :rotation="[0, Math.PI / 2, 0]">
        <TresPlaneGeometry :args="[2, 2]" />
        <TresShaderMaterial v-if="torchTexture" :uniforms="torchUniforms" :vertex-shader="vertShader"
            :fragment-shader="torchFragShader" :transparent="true" :side="THREE.DoubleSide" :depth-write="false" />
    </TresMesh>
</template>

<style lang="sass" scoped>
</style>