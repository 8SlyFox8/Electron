<script setup>
import { inject } from 'vue'

const result = inject('result')
</script>

<template>
    <p>{{ result }}</p>
</template>

<style scoped>

</style>
