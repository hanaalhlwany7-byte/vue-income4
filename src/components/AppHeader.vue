<template>
  <div class="header">
    <h1>income manager</h1>
    <p>total income: {{ totalIncome }} $</p>
  </div>
</template>

<script>
export default {
  props: ['totalIncome']
}
</script>

<style scoped>
.header {
  background: #bb38b5;
  color: white;
  padding: 30px;
  text-align: center;
  margin:10px ;
}
</style>