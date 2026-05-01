<template>
  <div class="form">
    <input type="text" v-model="desc" placeholder="placeholder">
    <input type="number" v-model="value" placeholder="value">
    <input type="date" v-model="date">
    <button @click="submitForm">submitForm</button>
  </div>
</template>

<script>
export default {
  props: ['state'],
  data() {
    return {
      desc: '',
      value: '',
      date: ''
    }
  },
  methods: {
    submitForm() {
      if (this.desc && this.value && this.date) {
        this.$emit('add-income', {
          desc: this.desc,
          value: this.value,
          date: this.date
        });
        this.desc = '';
        this.value = '';
        this.date = '';
      }
    }
  }
}
</script>

<style scoped>
.form {
  padding: 20px;
  background: white;
  margin: 20px;
  border-radius: 8px;
}
.form input, .form button {
  margin: 5px;
  padding: 8px;
}
</style>
