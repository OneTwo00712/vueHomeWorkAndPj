<template>
  <SignUp />
</template>

<script>
import SignUp from "./components/SignUp.vue";
export default {
  name: "app",
  components: {
    SignUp,
  },
};
</script>

<style>
#app {
  font-family: "Franklin Gothic Medium", "Arial Narrow", Arial, sans-serif;
  margin-top: 60px;
  text-align: center;
  color: black;
}
body {
  background-color: #eeee;
  margin: 0%;
}
</style>
