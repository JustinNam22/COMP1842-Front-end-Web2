<template>
  <div id="app">
    <!-- Navbar -->
    <div class="ui inverted segment navbar">
      <div class="ui center aligned container">
        <div class="ui large secondary inverted pointing menu compact">
          <router-link to="/words" exact class="item">
            <i class="clipboard list icon"></i> List of Students
          </router-link>
          <router-link to="/words/new" class="item">
            <i class="plus circle icon"></i> Add New Student
          </router-link>
          <router-link to="/test" class="item">
            <i class="search icon"></i> Search Student Information
          </router-link>
          <router-link to="/info" class="item">
            <i class="info circle icon"></i> View Info
          </router-link>
        </div>
      </div>
    </div>

    <!-- Main Content -->
    <div class="ui text container">
      <div class="ui one column grid">
        <div class="column">
          <router-view />
          <!-- Flash message-->
          <flash-message class="myFlash"></flash-message>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'app'
};
</script>

<style>
/* Navbar */
#app > div.navbar {
  margin-bottom: 1.5em;
}

.navbar {
  background-color: #084472 !important;
  padding: 2em 0;
}

.navbar .menu .item {
  font-size: 1.3em;
  padding: 1em 1.5em;
}

.navbar .icon {
  font-size: 1.4em !important;
  margin-right: 0.5em;
}

.myFlash {
  width: 100%;
  max-width: 400px;
  margin: 20px auto 0 auto;
  position: relative;
}

input {
  width: 300px;
}

div.label {
  width: 120px;
}

div.input {
  margin-bottom: 10px;
}

button.ui.button {
  margin-top: 15px;
  display: block;
}
</style>
