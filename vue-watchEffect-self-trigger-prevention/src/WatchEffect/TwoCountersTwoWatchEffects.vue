<script setup>
import {ref, watchEffect} from "vue"

const counter1 = ref(0)
const counter2 = ref(0)

watchEffect(() => {
  counter1.value = counter2.value + 1
})
watchEffect(() => {
  counter2.value = counter1.value + 1
})
</script>

<template>
  <div>
    <div>counter1: {{counter1}}</div>
    <div>counter2: {{counter2}}</div>
  </div>
</template>
