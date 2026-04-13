<script setup>
import {ref, watch} from "vue";

const counter1 = ref(0);
const counter2 = ref(0);

watch([counter1, counter2], (c1, c2) => {
  counter1.value = c2 + 1;
  counter2.value = c1 + 1;
}, {immediate: true})
</script>

<template>
  <div>
    <div>counter1: {{counter1}}</div>
    <div>counter2: {{counter2}}</div>
  </div>
</template>
