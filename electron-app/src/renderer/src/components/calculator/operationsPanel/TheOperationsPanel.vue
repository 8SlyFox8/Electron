<script setup>
import { inject } from 'vue'

const result = inject('result')
const firstNumber = inject('firstNumber')
const secondNumber = inject('secondNumber')
const currentOperation = inject('currentOperation')

function setOperation(operation) {
    if (currentOperation) {
        currentOperation.value = operation
    }
}

function clear() {
    result.value = 0
    firstNumber.value = 0
    secondNumber.value = 0
    currentOperation.value = ''
}

function getResult() {
    if (!currentOperation.value) {
        result.value = firstNumber.value;
        return;
    }

    switch (currentOperation.value) {
        case 'add':
            result.value = firstNumber.value + secondNumber.value
            break;
        case 'subtract':
            result.value = firstNumber.value - secondNumber.value
            break;
        case 'multiply':
            result.value = firstNumber.value * secondNumber.value
            break;
        case 'divide':
            if (secondNumber.value !== 0) {
                result.value = firstNumber.value / secondNumber.value
            } else {
                result.value = 0
            }
            break;
        default:
            result.value = firstNumber.value
    }

    firstNumber.value = 0
    secondNumber.value = 0
    currentOperation.value = ''
}
</script>

<template>
    <div>
        <div class="line-button">
            <button @click="setOperation('multiply')">*</button>
            <button @click="setOperation('divide')">/</button>
        </div>
        <div class="line-button">
            <button @click="setOperation('add')">+</button>
            <button @click="setOperation('subtract')">-</button>
        </div>
        <div class="line-button">
            <button @click="clear()">C</button>
            <button @click="getResult()">=</button>
        </div> 
    </div>
</template>

<style scoped>
.line-button {
    display: flex;
    gap: 4px;
}
</style>
