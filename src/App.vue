<script setup>
  import { ref } from 'vue';
import BookList from './BookList.vue';
import Parent from './Parent.vue';
  const comedyClub = { objProperty: "The Comedy Cellar" }
  const message = ref('Something rather nice to hear!')
  const imgPath = ref('src/screenshot.png')
  const showImage = ref(true)
  const favoriteFoodList = ref([
    {'name': 'Pizza', key: 'a'},
    {'name': 'Sushi', key: 'b'},
    {'name': 'Tacos', key: 'c'},
    {'name': 'Tacos', key: 'd'}])
</script>

<template>
<Parent />

  <BookList />

  <h1>You did it!</h1>
  <div v-for="x in 3" :key="'loop-x-' + x">
    <p>{{ x }}</p>
    <span v-for="n in 5" :key="'loop-n-' + n"> __ {{ n }}</span>
  </div>
  <div v-for="(food) in favoriteFoodList" :key="food.key">
    <p>{{ food.name }}</p>
  </div>
  <input v-model="imgPath"></input>
  <input type="checkbox" v-model="showImage">Show Image</input>
  <img v-bind:src="imgPath" v-show="showImage"/>
  <input v-model="message"></input>
  <p> {{ comedyClub }} is the best comedy club in the world.</p>
  <div v-text="message"></div>
</template>

<style scoped>
  img {
    width: 150px;
    height: auto;
  }
</style>
