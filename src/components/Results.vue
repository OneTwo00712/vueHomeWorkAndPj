<template>
  <p>The score is {{ score }}ms</p>
  <div v-if="score < 300">
    <p>You are so Fast Like a Flash</p>
  </div>
  <div v-else-if="score > 300 && score < 500">
    <p>You need to train more</p>
  </div>
  <div v-else>
    <p>You are too Slow like a Turtle</p>
  </div>
</template>

<script>
export default {
  props: ["score"],
};
</script>

<style></style>
