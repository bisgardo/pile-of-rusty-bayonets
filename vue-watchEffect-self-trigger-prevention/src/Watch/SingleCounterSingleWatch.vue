<script setup>
import {ref, watch} from "vue";

const counter = ref(0);

watch(counter, (c) => {
  counter.value = c + 1;
}, {immediate: true})
</script>

<template>
  <div>
    <div>counter1: {{counter}}</div>
  </div>
</template>
