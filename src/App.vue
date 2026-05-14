<template>
  <h1>Welcome to My Vue</h1>
  <div v-if="showModal">
    <Modal
      :header="header"
      :content="content"
      :theme="theme"
      @close="showModal = false"
    />
  </div>
  <div v-if="openUniverse">
    <Modal
      :header="head"
      :content="coming"
      theme="delete"
      @close="openUniverse = false"
    />
  </div>
  <button @click="showModal = true">Open Modal</button>
  <button @click="openUniverse = true">Delete</button>
</template>

<script>
import Modal from "./components/AppModal.vue";
export default {
  data() {
    return {
      header: "Welcome to Vue",
      content: "it's my vue",
      theme: "success",
      showModal: false,
      openUniverse: false,
      head: "Alien World",
      coming: "Welcome area51",
    };
  },
  components: {
    Modal,
  },
};
</script>

<style scoped>
h1 {
  color: brown;
}
</style>
