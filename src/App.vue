<script setup >
import { ref } from 'vue'

const weight = ref()
const height = ref()
const bmi = ref()
function calculate(){
  bmi.value = weight.value / ((height.value / 100) * (height.value / 100))
  console.log

}
</script>

<template>
  <h1>โปรแกรมคำนวน BMI V1.0</h1>
  กรุณาป้อนน้ำหนักของคุณ
  <input type="text" v-model="weight"> <br>
  กรุณาป้อนส่วนสูงของคุณ
  <input type="text" v-model="height"> <br>
  <button @click="calculate">คำนวน</button>


<h1>{{bmi}}</h1>
</template>