<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

const institute = ref(null)
const loading = ref(false)

onMounted(async () => {
  loading.value = true

  const { data } = await axios.get(
    'http://pathshala.cloud/pathshala_2011_app/web/get_institute_records/ITLAB-ABCD2020'
  )

  institute.value = data.result
  loading.value = false
})
</script>

<template>
  <div v-if="loading">Loading...</div>

  <div v-else-if="institute">
    <h1>{{ institute.name }}</h1>
    <h3>{{ institute.name_bangla }}</h3>
  </div>
</template>