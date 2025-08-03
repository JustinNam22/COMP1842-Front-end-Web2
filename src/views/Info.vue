<!-- View Info Page -->
<template>
    <div class="container">
      <div class="header-section">
        <img src="/G.jpg" class="logo" />
        <h1>Attendance System</h1>
      </div>
  
      <p class="description">
        This system has been implemented to facilitate the recording of student attendance.
      </p>
  
      <div class="back-button">
        <router-link to="/words" class="router-button">
          <i class="clipboard list icon"></i> Back to Lists
        </router-link>
      </div>
    </div>
  </template>
  
  <script>
  export default {
    name: 'Info'
  };
  </script>
  
  <style scoped>
  .container {
    max-width: 700px;
    margin: 0em auto;
    padding: 3em;
    background: #f9f9f9;
    border-radius: 12px;
    box-shadow: 0 6px 20px rgba(0, 0, 0, 0.08);
    border: 1px solid #e0e0e0;
    text-align: center;
  }
  
  .header-section {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 1.5em;
    margin-bottom: 2em;
  }
  
  .logo {
    height: 50px;
    object-fit: contain;
  }
  
  h1 {
    margin: 0;
    font-size: 2.2rem;
    font-weight: 800;
    color: #084472;
    letter-spacing: 1px;
    border-bottom: 2px solid #ddd;
    padding-bottom: 0.4em;
  }
  
  .description {
    font-size: 1.25em;
    color: #333;
    line-height: 1.6;
    max-width: 600px;
    margin: 0 auto 2em auto;
  }
  
  .back-button {
    margin-top: 2em;
  }
  
  .router-button {
    display: inline-block;
    background-color: #084472;
    color: #fff;
    padding: 0.8em 1.5em;
    border-radius: 6px;
    text-decoration: none;
    font-weight: bold;
    transition: background-color 0.3s;
  }
  
  .router-button:hover {
    background-color: #062d4e;
  }
  </style>
  