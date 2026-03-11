<template>
  <input type="text" v-model="message" placeholder="Enter a message to your child" />
  <button @click="cry">Cry</button>
</template>

<script setup>
  import { defineEmits, ref } from 'vue';
  const emit = defineEmits(['cry']);
  const message = ref('sob');
  function cry() {
    emit('cry', message.value);
  }
</script>
