<script setup>
import { ref } from 'vue';

const gay = ref("");
const damn = ref("2");
const domn = ref("2");
const gen = ref("");
const error = ref("");

function toDecimal(str, fromBase) {
  let ok = true;
  let value = 0;
  let sign = 1;
  let s = str;

  if (s === "") {
    ok = false;
  } else {
    if (s[0] === "-") {
      sign = -1;
      s = s.slice(1);
    }

    if (s === "") {
      ok = false;
    } else {
      let onlyDigits = true;
      let i = 0;
      while (i < s.length && onlyDigits) {
        if (s[i] < "0" || s[i] > "9") {
          onlyDigits = false;
        } else {
          i++;
        }
      }

      if (!onlyDigits) {
        ok = false;
      } else {
        let j = 0;
        while (j < s.length && ok) {
          const digit = parseInt(s[j], 10);
          if (digit >= fromBase) {
            ok = false;
          } else {
            value = value * fromBase + digit;
            j++;
          }
        }
        value = sign * value;
      }
    }
  }

  return { ok: ok, value: value };
}

function fromDecimal(num, toBase) {
  let out;
  if (num === 0) {
    out = "0";
  } else {
    const digits = "0123456789";
    const sign = num < 0 ? "-" : "";
    let n = Math.abs(num);
    let acc = "";
    while (n > 0) {
      acc = digits[n % toBase] + acc;
      n = Math.floor(n / toBase);
    }
    out = sign + acc;
  }
  return out;
}

function never_broke_again() {
  error.value = "";
  gen.value = "";

  const fromBase = parseInt(damn.value, 10);
  const toBase = parseInt(domn.value, 10);

  const res = toDecimal(gay.value.trim(), fromBase);

  if (!Number.isSafeInteger(res.value)) {
    error.value = "Слишком большое число";
  } else if (!res.ok) {
    error.value = `Число должно быть целым и корректным для системы счисления ${fromBase}`;
  } else {
    gen.value = fromDecimal(res.value, toBase);
  }
}
</script>

<template>
  <div class="task">
    <h2 class="task-title">Перевод систем счисления</h2>

    <div class="field">
      <label class="label">Введите число</label>
      <input
        class="input"
        type="text"
        v-model="gay"
        placeholder="Например: -1011"
      >
    </div>

    <div class="row">
      <div class="field">
        <label class="label">Исходная система</label>
        <select class="select" v-model="damn">
          <option value="2">2</option>
          <option value="3">3</option>
          <option value="4">4</option>
          <option value="5">5</option>
          <option value="6">6</option>
          <option value="7">7</option>
          <option value="8">8</option>
          <option value="9">9</option>
          <option value="10">10</option>
        </select>
      </div>

      <div class="field">
        <label class="label">Целевая система</label>
        <select class="select" v-model="domn">
          <option value="2">2</option>
          <option value="3">3</option>
          <option value="4">4</option>
          <option value="5">5</option>
          <option value="6">6</option>
          <option value="7">7</option>
          <option value="8">8</option>
          <option value="9">9</option>
          <option value="10">10</option>
        </select>
      </div>
    </div>

    <button class="button" @click="never_broke_again">Перевести</button>

    <div v-if="gen !== ''" class="result">
      <span class="result-label">Простой удар по яйцам:</span>
      <span class="result-value">{{ gen }}</span>
    </div>

    <div v-if="error" class="error">{{ error }}</div>
  </div>
</template>
