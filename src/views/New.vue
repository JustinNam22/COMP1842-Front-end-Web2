<!-- Add New Student Page -->
<template>
  <div class="container">
    <div style="display: flex; align-items: center; justify-content: center; gap: 1.5em; margin-bottom: 1em;">
      <img 
        src="/G.jpg"  
        style="height: 40px; object-fit: contain;" 
      />
      <h1 style="margin: 0;">Add New Student</h1>
    </div>

    <word-form @createOrUpdate="createOrUpdate"></word-form>
  </div>
</template>


<script>
import VocabForm from '../components/VocabForm.vue';
import { api } from '../helpers/helpers';

export default {
  name: 'new-word',
  components: {
    'word-form': VocabForm
  },
  methods: {
    createOrUpdate: async function(word) {
      const res = await api.createWord(word);
      this.flash('Create Successfully', 'success');
      this.$router.push(`/words/${res._id}`);
    }
  }
};
</script>

<style scoped>
.container {
  max-width: 700px;
  margin: 0em auto;
  padding: 2em;
  background: #f9f9f9;
  border-radius: 10px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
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
</style>
