<script setup>
import { ref } from 'vue';

const chisl_a = ref("")
const chisl_b = ref("")
const chisl_c = ref("")
const discr = ref("")
const rez_21 = ref("")
const rez_22 = ref("")

rez_21.value = 0
chisl_a.value = 0
chisl_b.value = 0
chisl_c.value = 0

function casino_cheesecake() {
  discr.value = chisl_b.value ** 2 - 4 * chisl_a.value * chisl_c.value

  rez_22.value = ""
  if (chisl_a.value == 0) {
    if (chisl_b.value != 0) {
      rez_21.value = -chisl_c.value / chisl_b.value
    } else if (chisl_c.value == 0) {
      rez_21.value = "Бесконечно много решений"
    } else {
      rez_21.value = "Решений нет"
    }
  } else if (discr.value < 0) {
    rez_21.value = "Нет действительных корней"
  } else if (discr.value == 0) {
    rez_21.value = -chisl_b.value / (2 * chisl_a.value)
    rez_22.value = ""
  } else {
    rez_21.value = (-chisl_b.value - Math.sqrt(discr.value)) / (2 * chisl_a.value)
    rez_22.value = (-chisl_b.value + Math.sqrt(discr.value)) / (2 * chisl_a.value)
  }
}
</script>

<template>
  <div class="zad_2">
    <h2>ax² + bx + c = 0</h2>
    <div class="row">
      <label>a<input type="text" v-model.number="chisl_a"></label>
      <label>b<input type="text" v-model.number="chisl_b"></label>
      <label>c<input type="text" v-model.number="chisl_c"></label>
    </div>

    <button @click="casino_cheesecake" class="knopka">Двойной удар по яйцам</button>

    <div class="result">{{ rez_21 }}</div>
    <div class="result">{{ rez_22 }}</div>

  </div>
</template>
