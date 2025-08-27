<script setup lang="ts" generic="T extends any, O extends any">
import { ref } from 'vue'

defineOptions({
  name: 'IndexPage',
})

const name = ref('')

const router = useRouter()

const video = ref<HTMLVideoElement | null>(null)
const canvas = ref<HTMLCanvasElement | null>(null)
const photo = ref<string | null>(null)
let stream: MediaStream | null = null

function go() {
  if (name.value)
    router.push(`/hi/${encodeURIComponent(name.value)}`)
}

async function startCamera() {
  try {
    stream = await navigator.mediaDevices.getUserMedia({ video: true })
    if (video.value) {
      video.value.srcObject = stream
    }
  }
  catch (err) {
    console.error(new Error('Nie można uzyskać dostępu do kamery!', err))
  }
}

function takePhoto() {
  if (video.value && canvas.value) {
    const ctx = canvas.value.getContext('2d')
    if (ctx) {
      ctx.drawImage(video.value, 0, 0, canvas.value.width, canvas.value.height)
      photo.value = canvas.value.toDataURL('image/png')
    }
  }
}
</script>

<template>
  <div>
    <div i-carbon-campsite text-4xl inline-block />
    <p>
      <a rel="noreferrer" href="https://github.com/antfu-collective/vitesse-lite" target="_blank">
        Vitesse Lite
      </a>
    </p>
    <p>
      <em text-sm op75>Opinionated Vite Starter Template</em>
    </p>

    <div py-4 />

    <TheInput
      v-model="name"
      placeholder="What's your name?"
      autocomplete="false"
      @keydown.enter="go"
    />

    <div>
      <button
        class="text-sm m-3 btn"
        :disabled="!name"
        @click="go"
      >
        Go
      </button>
    </div>
    <!-- Kamera i zdjęcie -->
    <div style="margin-top:2em;">
      <video ref="video" autoplay playsinline width="320" height="240" style="border:1px solid #ccc;" />
      <canvas ref="canvas" width="320" height="240" style="display:none;" />
      <div>
        <button @click="startCamera">
          Włącz kamerę
        </button>
        <button @click="takePhoto">
          Zrób zdjęcie
        </button>
      </div>
      <div v-if="photo">
        <h3>Zdjęcie:</h3>
        <img :src="photo" alt="Zdjęcie z kamery" style="margin-top:8px; border:1px solid #ccc;">
      </div>
    </div>
  </div>
</template>
