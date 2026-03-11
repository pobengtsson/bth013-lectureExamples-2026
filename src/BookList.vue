<template>
  <div>
    <h1>Book List</h1>
    <input v-model="newBook.title" placeholder="Title" required />
    <input v-model.number="newBook.price" placeholder="Price" required />
    <input v-model="newBook.isbn" placeholder="ISBN" required />
    <textarea v-model="newBook.description" placeholder="Description"></textarea>
    <button @click="addBook">Add Book</button>
    <ul>
      <li v-for="(book, isbn) in books" :key="isbn">
        {{ book.title }} - {{ book.price }}
        <p>{{ book.description }}</p>
      </li>
    </ul>
  </div>
</template>

<script setup>
import { reactive, shallowReactive } from "vue"

const newBook = reactive({
  title: "",
  price: 0,
  description: "",
  isbn: ""
})

const books = shallowReactive([]);

function addBook() {
  books.push({...newBook});
  newBook.title = "";
  newBook.price = 0;
  newBook.description = "";
  newBook.isbn = "";
}
</script>
