<template>
 <ChildComponent  @cry="comfort"/>
</template>

<script setup>
import ChildComponent from './ChildComponent.vue';
function comfort(cryingSound) {
  alert(`There, there. I know it hurts when you ${cryingSound}, but everything will be alright.`);
}
</script>
