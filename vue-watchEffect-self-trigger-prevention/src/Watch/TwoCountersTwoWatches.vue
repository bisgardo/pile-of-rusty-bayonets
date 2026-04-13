<script setup>
import {ref, watch} from "vue"

const counter1 = ref(0)
const counter2 = ref(0)

watch(counter2, (c) => {
  counter1.value = c + 1
}, {immediate: true})
watch(counter1, (c) => {
  counter2.value = c + 1
}, {immediate: true})
</script>

<template>
  <div>
    <div>counter1: {{counter1}}</div>
    <div>counter2: {{counter2}}</div>
  </div>
</template>
