<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'
import viteLogo from '../assets/vite.svg'
import heroImg from '../assets/hero.png'
import vueLogo from '../assets/vue.svg'

const count = ref(0)
const speeches = ref([])
onMounted(async () => {
  try {
    const { data } = await axios.get(
      '/api/pathshala_2011_app/web/get_speech_list/ITLAB-ABCD2020'
    )

    console.log('API DATA:', data) // 👈 check this

    speeches.value = data.records
  } catch (error) {
    console.error('API ERROR:', error)
  }
})
</script>

<template>
   <div v-for="item in speeches" :key="item.id">
      <h3>{{ item.name }}</h3>
      <p>{{ item.designation_en }}</p>
    </div>

  <div class="ticks"></div>
  <section id="spacer"></section>
</template>
