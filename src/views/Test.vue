<!-- Search Student Information Page -->
<template>
  <div class="container">
    <div style="display: flex; align-items: center; justify-content: center; gap: 1.5em; margin-bottom: 1em;">
      <img 
        src="/G.jpg"  
        style="height: 40px; object-fit: contain;" 
      />
      <h1 style="margin: 0; text-align: center; color: #084472;">Search Student Information</h1>
    </div>
    <hr style="margin-bottom: 1.2em;" />

    <div class="ui form">
      <div class="field">
        <div class="ui labeled input fluid">
          <div class="ui label grey-label">
            <i class="user icon"></i>
            <strong>Name</strong>
          </div>
          <input
            type="text"
            v-model="searchName"
            @input="validateName"
            placeholder="Please Enter Name..."
          />
        </div>
        <div v-if="nameError" class="ui red message">{{ nameError }}</div>
      </div>

      <div class="field">
        <div class="ui labeled input fluid">
          <div class="ui label grey-label">
            <i class="id card icon"></i>
            <strong>ID</strong>
          </div>
          <input
            type="text"
            v-model="searchID"
            @input="validateID"
            placeholder="Please Enter ID..."
          />
        </div>
        <div v-if="idError" class="ui red message">{{ idError }}</div>
      </div>

      <div class="button-group">
        <button class="ui button" style="background: #084472; color: white;" @click="searchByName">
          Search by Name
        </button>
        <button class="ui button" style="background: #f2711c; color: white;" @click="searchByID">
          Search by ID
        </button>
        <button class="ui button" style="background: #5a6268; color: white;" @click="clearAll">
          Clear
        </button>
      </div>

      <div v-if="students.length" class="table-wrapper">
        <table class="ui celled striped table">
          <thead>
            <tr>
              <th>Student Name</th>
              <th>Student ID</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(student, index) in students" :key="index">
              <td>{{ student.Name }}</td>
              <td>{{ student.ID }}</td>
            </tr>
          </tbody>
        </table>
      </div>

      <div v-if="singleResult" class="table-wrapper">
        <table class="ui celled table">
          <thead>
            <tr>
              <th>Student Name</th>
              <th>Student ID</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>{{ singleResult.Name }}</td>
              <td>{{ singleResult.ID }}</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>


<script>
import axios from 'axios';

export default {
  data() {
    return {
      searchName: '',
      searchID: '',
      students: [],
      singleResult: null,
      nameError: '',
      idError: ''
    };
  },
  methods: {
    validateName() {
      const specialCharRegex = /[!@#$%^&*()_+\-=\[\]{};':"\\|,.<>\/?]/;
      const hasNumber = /\d/;
      if (hasNumber.test(this.searchName)) {
        this.nameError = 'Name must be letters only.';
      } else if (specialCharRegex.test(this.searchName)) {
        this.nameError = 'Name must not include special characters.';
      } else {
        this.nameError = '';
      }
    },

    validateID() {
      const specialCharRegex = /[!@#$%^&*()_+\-=\[\]{};':"\\|,.<>\/?]/;
      if (specialCharRegex.test(this.searchID)) {
        this.idError = 'ID must not include special characters.';
      } else {
        this.idError = '';
      }
    },

    async searchByName() {
      if (!this.searchName.trim()) {
        this.nameError = 'Please enter a name.';
        return;
      }
      try {
        const res = await axios.get(`http://localhost:3001/students?name=${this.searchName}`);
        this.students = Array.isArray(res.data)
          ? res.data
          : (res.data ? [res.data] : []);
        this.singleResult = null;
        if (this.students.length === 0) {
          this.nameError = 'No student found with this name.';
        }
      } catch (err) {
        this.nameError = 'Error fetching student.';
        this.students = [];
      }
    },

    async searchByID() {
      if (!this.searchID.trim()) {
        this.idError = 'Please enter an ID.';
        return;
      }
      try {
        const res = await axios.get(`http://localhost:3001/students?id=${this.searchID}`);
        this.singleResult = res.data || null;
        this.students = [];
        if (!this.singleResult) {
          this.idError = 'No student found with this ID.';
        }
      } catch (err) {
        this.idError = 'Error fetching student.';
        this.singleResult = null;
      }
    },

    clearAll() {
      this.searchName = '';
      this.searchID = '';
      this.students = [];
      this.singleResult = null;
      this.nameError = '';
      this.idError = '';
    }
  }
};
</script>

<style scoped>
.container {
  margin: 0 auto;
  max-width: 700px;
  background: #f9f9f9;
  padding: 2.5em;
  border-radius: 12px;
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.12);
  font-size: 1.1rem;
}

.ui.form input {
  font-size: 1.1rem !important;
  padding: 0.9em 1em !important;
}

.ui.label.grey-label {
  background-color: #e5e5e5 !important;
  font-size: 1.1em !important;
  font-weight: bold;
  display: flex;
  align-items: center;
  min-width: 130px;
  justify-content: center;
}

.ui.label i.icon {
  font-size: 1.3em !important;
  margin-right: 0.5em;
}

.button-group {
  display: flex;
  justify-content: space-between;
  gap: 1em;
  margin-top: 1.5em;
}

.button-group .ui.button {
  font-size: 1.1rem;
  padding: 0.9em 1.2em;
  flex: 1;
}

.table-wrapper {
  margin-top: 2em;
  font-size: 1.1rem;
}

.ui.table th, .ui.table td {
  padding: 1em !important;
  font-size: 1.05rem !important;
}

.ui.red.message {
  font-size: 1rem;
  margin-top: 0.5em;
}
</style>
