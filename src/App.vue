<script setup>
import { ref } from 'vue'
import LinearPage from './components/LinearPage.vue'
import QuadraticPage from './components/QuadraticPage.vue'
import FactorsPage from './components/FactorsPage.vue'
import BasesPage from './components/BasesPage.vue'

const page = ref(1)
</script>

<template>
  <main>
    <nav>
      <button @click="page = 1" :class="{ active: page == 1 }">01 Линейное уравнение</button>
      <button @click="page = 2" :class="{ active: page == 2 }">02 Квадратное уравнение</button>
      <button @click="page = 3" :class="{ active: page == 3 }">03 Множители</button>
      <button @click="page = 4" :class="{ active: page == 4 }">04 Системы счисления</button>
    </nav>

    <LinearPage v-show="page == 1" />
    <QuadraticPage v-show="page == 2" />
    <FactorsPage v-show="page == 3" />
    <BasesPage v-show="page == 4" />
  </main>
</template>

<style>
body {
  background: #faf9f6;
  color: #141414;
  font: 16px Arial, sans-serif;
}

main {
  width: 92%;
  max-width: 1000px;
  margin: 40px auto;
}

nav,
.row {
  display: flex;
  gap: 16px;
}

button {
  background: #141414;
  color: white;
  padding: 16px 28px;
  border: none;
  font: bold 16px Arial;
  cursor: pointer;
}

nav button {
  flex: 1;
  background: transparent;
  color: #141414;
  border-top: 3px solid;
  text-align: left;
  padding: 14px 0;
}

.active,
nav button:hover,
.error {
  color: #cc2915;
}

h2 {
  font-size: 64px;
  letter-spacing: -0.05em;
  margin: 70px 0 42px;
}

.field,
.row label {
  flex: 1;
  min-width: 0;
}

input,
select {
  display: block;
  width: 100%;
  box-sizing: border-box;
  background: transparent;
  border: none;
  border-bottom: 1px solid;
  padding: 12px 0;
  margin-bottom: 28px;
  font-size: 21px;
}

.result,
.error {
  margin-top: 30px;
  font-size: 24px;
  font-weight: bold;
  overflow-wrap: anywhere;
}

@media (max-width: 800px) {
  nav {
    display: grid;
    grid-template-columns: 1fr 1fr;
  }

  h2 {
    font-size: 34px;
    margin: 40px 0 26px;
  }
}
</style>
