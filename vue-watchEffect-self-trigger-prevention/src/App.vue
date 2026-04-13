<script setup>
import SingleCounterSingleWatch       from "./Watch/SingleCounterSingleWatch.vue";
import SingleCounterSingleWatchEffect from "./WatchEffect/SingleCounterSingleWatchEffect.vue";
import TwoCountersSingleWatch         from "./Watch/TwoCountersSingleWatch.vue";
import TwoCountersSingleWatchEffect   from "./WatchEffect/TwoCountersSingleWatchEffect.vue";
import TwoCountersTwoWatches          from "./Watch/TwoCountersTwoWatches.vue";
import TwoCountersTwoWatchEffects     from "./WatchEffect/TwoCountersTwoWatchEffects.vue";
import {reactive} from "vue";

const enabled = reactive({
  SingleCounterSingleWatch: false,
  SingleCounterSingleWatchEffect: false,
  TwoCountersSingleWatch: false,
  TwoCountersSingleWatchEffect: false,
  TwoCountersTwoWatches: false,
  TwoCountersTwoWatchEffects: false,
})
</script>

<template>
  <div class="container">
    <div class="watchEffect">
      <h1><code>watchEffect</code></h1>
      <h2>Single counter, single <code>watchEffect</code></h2>
      <SingleCounterSingleWatchEffect v-if="enabled.SingleCounterSingleWatchEffect" />
      <div v-else>
        <button @click="enabled.SingleCounterSingleWatchEffect = true">Add</button>
      </div>

      <h2>Two counters, single <code>watchEffect</code></h2>
      <TwoCountersSingleWatchEffect v-if="enabled.TwoCountersSingleWatchEffect" />
      <div v-else>
        <button @click="enabled.TwoCountersSingleWatchEffect = true">Add</button>
      </div>

      <h2>Two counters, two <code>watchEffect</code>s</h2>
      <TwoCountersTwoWatchEffects v-if="enabled.TwoCountersTwoWatchEffects" />
      <div v-else>
        <button @click="enabled.TwoCountersTwoWatchEffects = true">Add</button>
      </div>
    </div>
    <div class="watch">
      <h1><code>watch</code></h1>
      <h2>Single counter, single <code>watch</code></h2>
      <SingleCounterSingleWatch v-if="enabled.SingleCounterSingleWatch" />
      <div v-else>
        <button @click="enabled.SingleCounterSingleWatch = true">Add</button>
      </div>

      <h2>Two counters, single <code>watch</code></h2>
      <TwoCountersSingleWatch v-if="enabled.TwoCountersSingleWatch" />
      <div v-else>
        <button @click="enabled.TwoCountersSingleWatch = true">Add</button>
      </div>

      <h2>Two counters, two <code>watch</code>es</h2>
      <TwoCountersTwoWatches v-if="enabled.TwoCountersTwoWatches" />
      <div v-else>
        <button @click="enabled.TwoCountersTwoWatches = true">Add</button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.container {
  display: flex;
  justify-content: center;
  width: 100%;
  gap: 1em;

  > * {
    width: 600px;
  }
}
</style>
