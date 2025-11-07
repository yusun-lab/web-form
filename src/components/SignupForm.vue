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

    <label>Skills (Press alt + , to add): </label>
    <!-- We could use @keypress, @keydown, @keyup. -->
    <!-- The usage of alt event modifier: When we press Alt + comma, the skill will be added to the skills array, the comma doesn't actually get displayed inside the skills array, it still fires the event -->
    <input type="text" v-model="tempSkill" @keyup.alt="addSkill" />

    <div v-for="skill in skills" :key="skill" class="pill">
      <span @click="deleteSkill(skill)">
        {{ skill }}
      </span>
    </div>

    <div class="terms">
      <input type="checkbox" required v-model="terms" />
      <label>Accept terms and conditions</label>
    </div>
  </form>

  <p>Current Email: {{ email }}</p>
  <p>Current Password: {{ password }}</p>
  <p>Current role: {{ role }}</p>
  <p>Terms accepted: {{ terms }}</p>
</template>

<script setup>
// challenge:
// -when a user clicks on a skill, delete that skill from the skills array
import { ref } from "vue";

const email = ref("mario@gmail.com");
const password = ref("");
const role = ref("designer");
const terms = ref(false);
const tempSkill = ref("");
const skills = ref([]);

const addSkill = (e) => {
  // console.log(e);
  if (e.key === "," && tempSkill.value) {
    if (!skills.value.includes(tempSkill.value)) {
      skills.value.push(tempSkill.value);
    }
    tempSkill.value = "";
  }
};

const deleteSkill = (skill) => {
  // Using != instead of !== to perform type coercion
  // != allows type conversion (e.g., '5' == 5 is true)
  // !== is strict equality (no type conversion)
  // In this case, both would work since we're comparing strings
  skills.value = skills.value.filter((item) => item !== skill);
};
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

.pill {
  display: inline-block;
  margin: 20px 10px 0 0;
  padding: 6px 12px;
  border: 1px solid #eee;
  background: #eee;
  border-radius: 20px;
  font-size: 12px;
  letter-spacing: 1px;
  font-weight: bold;
  color: #777;
  cursor: pointer;
}
</style>
