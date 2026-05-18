<template>
  <form @submit.prevent="summitted">
    <label for="">Email</label>
    <input type="email" required v-model="email" />

    <label for="">Password</label>
    <input type="password" required v-model="password" />
    <p v-if="errorMsg">{{ errorMsg }}</p>
    <label for="">Confirm Password</label>
    <input type="password" required v-model="confirmPassword" />

    <label for="">Role:</label>
    <select v-model="role">
      <option value="developer">Web Developer</option>
      <option value="designer">Web Designer</option>
    </select>
    <div>
      <label for="">Skills Set</label>
      <input type="text" @keyup="addSkills" v-model="skill" />
    </div>
    <div v-for="skill in skills" :key="skill">
      <p>
        {{ skill
        }}<span class="cross" @click="deleteSkill(skill)">&#9986;</span>
      </p>
    </div>
    <div>
      <input type="checkbox" v-model="accept" />
      <label for="">Accept terms and conditions</label>
    </div>
    <div class="align">
      <button class="create">Submit</button>
    </div>
  </form>
</template>

<script>
export default {
  data() {
    return {
      email: "",
      password: "",
      confirmPassword: "",
      role: "",
      accept: false,
      skills: [],
      skill: "",
      errorMsg: "",
    };
  },
  methods: {
    addSkills(e) {
      if (e.key === "Enter" && this.skill) {
        this.skills.push(this.skill);
        this.skill = "";
      }
    },
    deleteSkill(skill) {
      this.skills = this.skills.filter((loopSkill) => {
        return loopSkill !== skill;
      });
    },
    summitted() {
      if (this.password.length < 6) {
        this.errorMsg = "Password must be at least 6 characters long";
      }
    },
  },
};
</script>

<style>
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
  cursor: pointer;
  top: 10px;
}
.cross {
  cursor: pointer;
  color: chocolate;
}
.create {
  background-color: royalblue;
  color: white;
  padding: 10px;
  border-radius: 10px;
  cursor: pointer;
  font-weight: bold;
}
.align {
  text-align: center;
}
</style>
