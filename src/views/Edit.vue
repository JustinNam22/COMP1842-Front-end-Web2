<!-- Update Information Page -->
<template>
  <div class="container">
    <div style="display: flex; align-items: center; justify-content: center; gap: 1.5em; margin-bottom: 1em;">
      <img 
        src="/G.jpg"  
        style="height: 40px; object-fit: contain;" 
      />
      <h1 style="margin: 0;">Update Information</h1>
    </div>

    <word-form @createOrUpdate="createOrUpdate" :word="word"></word-form>
  </div>
</template>


<script>
import WordForm from '../components/VocabForm.vue';
import { api } from '../helpers/helpers';

export default {
  name: 'edit',
  components: {
    'word-form': WordForm
  },
  data: function() {
    return {
      word: {}
    };
  },
  async mounted() {
    this.word = await api.getWord(this.$route.params.wordId);
  },
  methods: {
    createOrUpdate: async function(word) {
      await api.updateWord(word);
      this.flash('Save Successfully!', 'success');
      this.$router.push(`/words/${word._id}`);
    }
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
  margin: 0 auto;
  padding: 2em;
  background: #f9f9f9;
  border-radius: 10px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}
</style>