<template>
  <div class="list">
    <div v-for="item in state.sortedIncome" :key="item.id" class="item">
      <span>{{ item.desc }}</span>
      <span>{{ item.value }} $</span>
      <button @click="removeItem(item.id)">DEL</button>
    </div>
  </div>
</template>

<script>
export default {
  props: ['state'],
  methods: {
    removeItem(id) {
      this.$emit('remove-item', id);
    }
  }
}
</script>

<style scoped>
.list {
  padding: 20px;
}
.item {
  background: white;
  padding: 10px;
  margin: 10px 0;
  border-radius: 8px;
  display: flex;
  justify-content: space-between;
}
.item button {
  background: rgb(226, 110, 199);
  color: white;
  border: none;
  padding: 5px 10px;
  border-radius: 5px;
  cursor: pointer;
}
</style>