<script setup>
import {ref, watchEffect} from "vue";

const counter = ref(0);

watchEffect(() => {
  counter.value = counter.value + 1;
})
</script>

<template>
  <div>
    <div>counter1: {{counter}}</div>
  </div>
</template>
