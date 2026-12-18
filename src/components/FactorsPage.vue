<script setup>
import { ref } from 'vue';

const input = ref("");
const factors = ref([]);
const error = ref("");
const done = ref(false);

function factorize() {
  error.value = "";
  factors.value = [];
  done.value = false;

  const raw = input.value.trim();

  let onlyDigits = true;
  let i = 0;
  while (i < raw.length && onlyDigits) {
    if (raw[i] < "0" || raw[i] > "9") {
      onlyDigits = false;
    } else {
      i++;
    }
  }

  if (raw === "") {
    error.value = "Введите число";
  } else if (!onlyDigits) {
    error.value = "Число должно быть целым положительным";
  } else {
    let n = parseInt(raw, 10);

    if (!Number.isSafeInteger(n)) {
      error.value = "Слишком большое число";
    } else if (n === 1) {
      error.value = "У единицы нет простых множителей";
    } else if (n <= 0) {
      error.value = "Число должно быть больше нуля";
    } else {
      const result = [];
      let d = 2;

      while (d * d <= n) {
        if (n % d === 0) {
          result.push(d);
          n = n / d;
        } else {
          d++;
        }
      }

      if (n > 1) {
        result.push(n);
      }

      factors.value = result;
      done.value = true;
    }
  }
}
</script>

<template>
  <div class="task">
    <h2 class="task-title">Разложение на простые множители</h2>

    <div class="field">
      <label class="label">Введите целое положительное число</label>
      <input
        class="input"
        type="text"
        v-model="input"
        placeholder="Например: 360"
      >
    </div>

    <button class="button" @click="factorize">Разложить</button>

    <div v-if="done" class="result">
      <span class="result-label">Множители:</span>
      <span class="result-value">
        {{ factors.join(" × ") }}
      </span>
    </div>

    <div v-if="error" class="error">{{ error }}</div>
  </div>
</template>
