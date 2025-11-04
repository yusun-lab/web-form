<template>
  <form>
    <!-- Email input field -->
    <label>Email: </label>
    <!-- 
      v-model is a Vue directive that creates two-way data binding:
      1. Updates the email value when user types in the input
      2. Updates the input when the email value changes programmatically
    -->
    <input type="email" required v-model="email" />

    <!-- Password input field -->
    <label>Password: </label>
    <!-- Password field bound to password variable using v-model -->
    <input type="password" required v-model="password" />
  </form>

  <!-- Display current bound values to demonstrate two-way binding -->
  <p>Current Email: {{ email }}</p>
  <p>Current Password: {{ password }}</p>
</template>

<script setup>
// Import Vue's ref function to create reactive references
import { ref } from "vue";

// Create reactive variables using ref
// 1. email is initialized with "luigi" as default value
// 2. These values will update automatically when input changes
// 3. The input fields will update when these values change programmatically
const email = ref("mario@gmail.com");
const password = ref("");
</script>

<style scoped>
form {
  max-width: 420px;
  margin: 30px auto;
  background: white;
  text-align: left;
  padding: 40px;
  border-radius: 10px;
}

label {
  color: #aaa;
  display: inline-block;
  margin: 25px 0 15px;
  font-size: 0.6em;
  text-transform: uppercase;
  letter-spacing: 1px;
  font-weight: bold;
}

input {
  display: block;
  padding: 10px 6px;
  width: 100%;
  box-sizing: border-box;
  border: none;
  border-bottom: 1px solid #ddd;
  color: #555;
}
</style>
