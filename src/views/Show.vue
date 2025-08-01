<!-- Student Information Page -->
<template>
  <div class="container">
    <!-- Hình kế bên chữ Student Information -->
    <div style="display: flex; align-items: center; justify-content: center; gap: 1.5em; margin-bottom: 1em;">
      <img 
        src="/G.jpg"  
        style="height: 40px; object-fit: contain;" 
      />
      <h1 style="margin: 0;">Student Information</h1>
    </div>

    <div class="ui labeled input fluid">
      <div class="ui label">
        <i class="user icon"></i> Name
      </div>
      <input type="text" readonly :value="word.Name" />
    </div>

    <div class="ui labeled input fluid" style="margin-top: 1em;">
      <div class="ui label">
        <i class="id card outline icon"></i> ID
      </div>
      <input type="text" readonly :value="word.ID" />
    </div>

    <div class="ui labeled input fluid" style="margin-top: 1em;">
      <div class="ui label">
        <i></i> Attendance
      </div>
      <input type="text" readonly :value="word.Date" />
    </div>

    <div class="actions">
      <router-link
        :to="{ name: 'words' }"
        class="ui button"
      >
        <i class="arrow left icon"></i>
        Go Back
      </router-link>

      <router-link
        :to="{ name: 'edit', params: { wordId: this.$route.params.wordId }}"
        class="ui primary button"
      >
        <i class="edit icon"></i>
        Edit
      </router-link>
    </div>
  </div>
</template>



<script>
import { api } from '../helpers/helpers';

export default {
  name: 'show',
  data() {
    return {
      word: ''
    };
  },
  async mounted() {
    this.word = await api.getWord(this.$route.params.wordId);
  }
};
</script>

<style scoped>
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


.container {
  max-width: 600px;
  margin: 0em auto;
  padding: 2em;
  background: #f9f9f9;
  border-radius: 10px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.actions {
  margin-top: 1.5em;
  display: flex;
  gap: 1em;
  justify-content: space-between;
}

.actions .ui.primary.button {
  background-color: #074d82 !important;
  border-color: #074d82 !important;
  font-size: 1.2rem;
}
</style>
