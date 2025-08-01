<!-- Attendance System Page -->
<template>
  <div class="container">
    <div style="display: flex; align-items: center; justify-content: center; gap: 2em; margin-bottom: 1em;">
      <img 
        src="g.jpg"  
        style="height: 40px; object-fit: contain;" 
      />
      <h1 style="margin: 0;">Attendance System</h1>
      
    </div>

    <div class="table-wrapper">
      <table class="custom-table">
        <thead>
          <tr>
            <th>Student Name</th>
            <th>Student ID</th>
            <th>Attendance</th>
            <th colspan="3" class="center aligned">Options</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="word in words" :key="word._id">
            <td>{{ word.Name }}</td>
            <td>{{ word.ID }}</td>
            <td>{{ word.Date }}</td>

            <td class="center aligned">
              <router-link class="btn info" :to="{ name: 'show', params: { wordId: word._id } }">
                View
              </router-link>
            </td>
            <td class="center aligned">
              <router-link class="btn edit" :to="{ name: 'edit', params: { wordId: word._id } }">
                Edit
              </router-link>
            </td>
            <td class="center aligned">
              <button class="btn delete" @click.prevent="onDestroy(word._id)">
                Delete
              </button>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>


<script>
import { api } from '../helpers/helpers';

export default {
  name: 'Words',
  data() {
    return {
      words: []
    };
  },
  async mounted() {
    const result = await api.getWords();
    this.words = result || [];
  },
  methods: {
    async onDestroy(id) {
      const sure = window.confirm("Click 'OK' if you want to delete this word?");
      if (!sure) return;
      await api.deleteWord(id);
      alert("Word deleted successfully!");
      this.words = this.words.filter(word => word._id !== id);
    }
  }
};
</script>

<style scoped>
.container {
  width: 95vw;             
  max-width: 1200px;        
  margin-left: -10vw;       
  margin-right: 0;         
  padding: 2em;
  background: #f9f9f9;
  border-radius: 10px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}


.custom-table {
  width: 100%;
  table-layout: auto;
}


h1 {
  text-align: center;
  font-size: 2rem;
  font-weight: 700;
  color: #074d82;
  letter-spacing: 1px;
  margin-bottom: 1em;
  border-bottom: 2px solid #ddd;
  padding-bottom: 0.5em;
}

.custom-table thead {
  background-color: #084472;
  color: white;
}

.custom-table th,
.custom-table td {
  padding: 1em;
  text-align: center;
}

.custom-table td:first-child,
.custom-table th:first-child {
  white-space: nowrap;
  width: 400px;
}

.custom-table tbody tr:hover {
  background-color: #f1f7ff;
}

.btn {
  padding: 0.4em 1em;
  border: none;
  border-radius: 6px;
  color: white;
  font-weight: bold;
  cursor: pointer;
  text-decoration: none;
  display: inline-block;
}

.btn.info {
  background-color: #1772cd;
}

.btn.edit {
  background-color: #df5d01;
}

.btn.delete {
  background-color: #707070;
}

.btn:hover {
  opacity: 0.85;
}

</style>
