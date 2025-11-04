<template>
  <form>
    <label>Email: </label>

    <input type="email" required v-model="email" />

    <label>Password: </label>
    <input type="password" required v-model="password" />

    <label>Role: </label>
    <select v-model="role">
      <option value="developer">Web Developer</option>
      <option value="designer">Web Designer</option>
    </select>

    <div class="terms">
      <input type="checkbox" required v-model="terms" />
      <label>Accept terms and conditions</label>
    </div>

    <div>
      <input type="checkbox" value="mario" v-model="names" />
      <label>Mario</label>
    </div>

    <div>
      <input type="checkbox" value="luigi" v-model="names" />
      <label>Luigi</label>
    </div>

    <div>
      <input type="checkbox" value="yoshi" v-model="names" />
      <label>Yoshi</label>
    </div>
  </form>

  <p>Current Email: {{ email }}</p>
  <p>Current Password: {{ password }}</p>
  <p>Current role: {{ role }}</p>
  <!-- Display the current state of form data bindings -->
  <!-- Shows the boolean state of the terms checkbox -->
  <p>Terms accepted: {{ terms }}</p>
  <!-- 
    Displays the array of selected checkbox values
    When checkboxes are checked, their values are added to the names array
    When unchecked, their values are removed from the array
  -->
  <p>Names selected: {{ names }}</p>
</template>

<script setup>
import { ref } from "vue";

const email = ref("mario@gmail.com");
const password = ref("");
const role = ref("designer");

// terms is a reactive boolean that tracks if the terms checkbox is checked
// - true: checkbox is checked
// - false: checkbox is unchecked
const terms = ref(false);

// names is a reactive array that stores values of checked checkboxes
// - When a checkbox is checked, its value is added to this array
// - When unchecked, its value is removed from the array
// - Multiple checkboxes can be selected simultaneously
const names = ref([]);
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

input,
select {
  display: block;
  padding: 10px 6px;
  width: 100%;
  box-sizing: border-box;
  border: none;
  border-bottom: 1px solid #ddd;
  color: #555;
}

input[type="checkbox"] {
  display: inline-block;
  width: 16px;
  margin: 0 10px 0 0;
  position: relative;
  top: 2px;
}
</style>
