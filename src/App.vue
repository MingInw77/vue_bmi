<template>
  <h1>โปรเเกรมคำนวน BMI V1.0</h1>
  กรุณาป้อนน้ำหนัก
  <input type="textbox" v-model="weight">
  <br><br>
  กรุณาป้อนส่วนสูง
  <input type="textbox" v-model="height">
  <br><br>
  <button @click="calculate">คำนวน</button>
  <h1>{{ BMI }}</h1>
</template>

<script setup>
import { ref } from 'vue'

const weight = ref()
const height = ref()
const BMI = ref()

function calculate() {
  BMI.value = weight.value / ((height.value / 100) * (height.value / 100))
  console.log(BMI.value)
}

</script>
