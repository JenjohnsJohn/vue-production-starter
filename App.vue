<script setup>
import {ref,computed} from 'vue'
const queue=ref(['Repair','Collection'])
const count=computed(()=>queue.value.length)
</script>
<template><main><h1>Service desk</h1><p aria-live="polite">{{count}} waiting</p>
<button :disabled="!count" @click="queue.shift()">Serve next</button>
<ol><li v-for="item in queue" :key="item">{{item}}</li></ol></main></template>
