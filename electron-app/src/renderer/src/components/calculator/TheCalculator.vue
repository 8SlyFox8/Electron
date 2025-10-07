<script setup>
import { ref, provide } from 'vue';
import TheResultOutput from './resultOutput/TheResultOutput.vue'
import TheNumericPanel from './numericPanel/TheNumericPanel.vue'
import TheOperationsPanel from './operationsPanel/TheOperationsPanel.vue'

const result = ref(0)
provide('result', result)

const firstNumber = ref(0)
provide('firstNumber', firstNumber)

const secondNumber = ref(0)
provide('secondNumber', secondNumber)

const currentOperation = ref('')
provide('currentOperation', currentOperation)
</script>

<template>
    <TheResultOutput/>
    <div class="panel">
        <TheNumericPanel/>
        <TheOperationsPanel/>
    </div>
</template>

<style scoped>
.panel {
    display: flex;
    gap: 8px;
}
</style>
