<script setup>
import {ref} from 'vue';

const weight = ref()
const height = ref()
const BMI = ref()
function calculate(){
  BMI.value = weight.value/((height.value/100)*(height.value/100))
  console.log(BMI.value)
}
</script>
<template>
  <h1>โปรแกรมคำนวน BMI V1.0</h1>
  กรุณาป้อนนํ้าหนัก :
  <input type="text" v-model="weight"> <br>
  กรุณาป้อนส่วนสูง :
  <input type="text" v-model="height"> <br>
  <button @click="calculate">คำนวน</button>
  <h1>{{ BMI }}</h1>
</template>