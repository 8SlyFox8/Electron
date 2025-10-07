<script setup>
import { inject } from 'vue'

const result = inject('result')
const firstNumber = inject('firstNumber')
const secondNumber = inject('secondNumber')
const currentOperation = inject('currentOperation')

function inputNumber(number) {
  if (!currentOperation.value) {
    firstNumber.value = firstNumber.value * 10 + Number(number)
    result.value = firstNumber.value
  } else {
    secondNumber.value = secondNumber.value * 10 + Number(number)
    result.value = secondNumber.value
  }
}
</script>

<template>
    <div>
        <div class="line-button">
            <button @click="inputNumber('7')">7</button>
            <button @click="inputNumber('8')">8</button>
            <button @click="inputNumber('9')">9</button>
        </div>
        <div class="line-button">
            <button @click="inputNumber('4')">4</button>
            <button @click="inputNumber('5')">5</button>
            <button @click="inputNumber('6')">6</button>
        </div>
        <div class="line-button">
            <button @click="inputNumber('1')">1</button>
            <button @click="inputNumber('2')">2</button>
            <button @click="inputNumber('3')">3</button>
        </div>
        <div class="line-button">
            <button @click="inputNumber('0')">0</button>
        </div>
    </div>
</template>

<style scoped>
.line-button {
    display: flex;
    gap: 4px;
}
</style>
