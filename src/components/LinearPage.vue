<script setup>
import { ref } from 'vue';

const chislo_a = ref("")
const chislo_b = ref("")
const rez = ref("")

rez.value = 0
chislo_a.value = 0
chislo_b.value = 0

function we_are_makin_out_this_shit() {
  if (chislo_a.value == 0) {
    if (chislo_b.value != 0) {
      rez.value = "Решений нет"
    } else {
      rez.value = "Бесконечно много решений"
    }
  } else {
    rez.value = -chislo_b.value / chislo_a.value
  }
}
</script>

<template>
  <div class="zad_1">
    <h2>ax + b = 0</h2>
    <div class="row">
      <label>a<input type="text" v-model.number="chislo_a"></label>
      <label>b<input type="text" v-model.number="chislo_b"></label>
    </div>

    <button @click="we_are_makin_out_this_shit" class="knopka">Удар по яйцам</button>

    <div class="result">{{ rez }}</div>
  </div>

</template>
