<template>
  <div class="block" v-if="showBlock" @click="stopTimer">
    Catch Me if You Can{{ delay }}
  </div>
</template>

<script>
export default {
  name: "GameBlock",
  props: ["delay"],
  data() {
    return {
      showBlock: false,
      score: 0,
      timer: null,
    };
  },
  mounted() {
    setTimeout(() => {
      this.showBlock = true;
      this.startTimer();
    }, this.delay);
  },
  methods: {
    startTimer() {
      this.timer = setInterval(() => {
        this.score += 100;
      }, 100);
    },
    stopTimer() {
      clearInterval(this.timer);
      console.log(this.score);
      this.$emit("endGame", this.score);
    },
  },
};
</script>

<style>
.block {
  background-color: aqua;
  margin: 30px auto;
  padding-top: 30px;
  width: 300px;
  height: 300px;
}
</style>
