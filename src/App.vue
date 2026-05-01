<template>
  <div>
    <AppHeader :totalIncome="state.totalIncome" />
    <MYFrom :state="state" @add-income="AddIncome" />
    <IncomeList :state="state" @remove-item="removeItem" />
  </div>
</template>

<script>
import { reactive, computed } from 'vue';
import AppHeader from './components/AppHeader.vue';
import MYFrom from './components/MYFrom.vue';
import IncomeList from './components/IncomeList.vue';

export default {
   components: {
    AppHeader,
    MYFrom,
    IncomeList
  },
  setup() {
    const state = reactive({
      income: [],
      totalIncome: computed(() => {
        let total = 0;
        for (let i = 0; i < state.income.length; i++) {
          total += state.income[i].value;
        }
        return total;
      }),
      sortedIncome: computed(() => {
        return [...state.income].sort((a, b) => b.date - a.date);
      })
    });

    function AddIncome(obj) {
      let d = obj.date.split("-");
      let newD = new Date(d[0], d[1], d[2]);

      state.income.push({
        id: Date.now(),
        desc: obj.desc,
        value: parseInt(obj.value),
        date: newD.getTime()
      });
    }

    function removeItem(id) {
      state.income = state.income.filter(item => item.id !== id);
    }

    return {
      state,
      AddIncome,
      removeItem
    };
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'Fira Sans', sans-serif;
}

body {
  background: #EEE;
}
</style>