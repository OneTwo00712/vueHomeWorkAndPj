<template>
  <div class="dropback" @click.self="closeModal">
    <div
      class="modal"
      :class="{ success: theme === 'success', delete: theme === 'delete' }"
    >
      <h1>{{ header }}</h1>
      <p>{{ content }}</p>
    </div>
  </div>
</template>

<script>
export default {
  props: ["header", "content", "theme", "head", "coming", "culture"],
  methods: {
    closeModal() {
      this.$emit("close");
    },
  },
};
</script>

<style scoped>
.dropback {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
}
.modal {
  background-color: white;
  padding: 20px;
  border-radius: 5px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  min-width: 300px;
  text-align: center;
}
.success {
  background: blueviolet;
  color: darkslateblue;
}
.delete {
  background-color: brown;
  color: aqua;
}
</style>
