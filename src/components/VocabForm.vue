<template>
  <form action="#" @submit.prevent="onSubmit">
    <!-- THÔNG BÁO LỖI -->
    <p v-if="errorNameRequired" class="error">Please enter name.</p>
    <p v-else-if="errorNameFormat" class="error">Name must not contain numbers or special characters.</p>

    <p v-if="errorIDRequired" class="error">Please enter ID.</p>
    <p v-else-if="errorIDFormat" class="error">ID must be alphanumeric.</p>
    <p v-else-if="errorIDLength" class="error">ID must not exceed 9 characters.</p>

    <p v-if="errorDate" class="error">Please select attendance status.</p>

    <!-- Name -->
    <div style="margin-bottom: 1em;">
      <div class="ui labeled input fluid">
        <div class="ui label">
          <i class="user icon"></i> Name
        </div>
        <input
          type="text"
          placeholder="Please Enter Name..."
          v-model="word.Name"
        />
      </div>
    </div>

    <!-- ID -->
    <div style="margin-bottom: 1em;">
      <div class="ui labeled input fluid">
        <div class="ui label">
          <i class="id card outline icon"></i> ID
        </div>
        <input
          type="text"
          placeholder="Please Enter ID..."
          v-model="word.ID"
        />
      </div>
    </div>

    <!-- Attendance -->
    <div style="margin-bottom: 1.5em;">
      <div class="ui labeled input fluid">
        <div class="ui label">Attendance</div>
        <div class="ui buttons" style="width: 100%;">
          <button
            class="ui button"
            :class="{ active: word.Date === 'Present' }"
            @click.prevent="word.Date = 'Present'"
            style="background-color: #084472; color: white; border-radius: 0;"
          >
            Present
          </button>
          <div class="or"></div>
          <button
            class="ui button"
            :class="{ active: word.Date === 'Absent' }"
            @click.prevent="word.Date = 'Absent'"
            style="background-color: #f2711c; color: white; border-radius: 0; margin-left: 2px;"
          >
            Absent
          </button>
        </div>
      </div>
    </div>

    <!-- Save button -->
    <button class="positive ui button" style="display: flex; align-items: center; justify-content: center; width: 100%; margin-top: 1em;">
    <i class="save icon" style="margin-right: 0.5em;"></i>
    Save
    </button>

  </form>
</template>

<script>
export default {
  name: 'word-form',
  props: {
    word: {
      type: Object,
      required: false,
      default: () => ({
        Name: '',
        ID: '',
        Date: ''
      })
    }
  },
  data() {
    return {
      errorNameRequired: false,
      errorNameFormat: false,
      errorIDRequired: false,
      errorIDFormat: false,
      errorIDLength: false,
      errorDate: false
    };
  },
  methods: {
    onSubmit() {
      const name = this.word.Name.trim();
      const id = this.word.ID.trim();
      const date = this.word.Date;

      // Reset errors
      this.errorNameRequired = false;
      this.errorNameFormat = false;
      this.errorIDRequired = false;
      this.errorIDFormat = false;
      this.errorIDLength = false;
      this.errorDate = false;

      // Regex
      const nameRegex = /^[\p{L}\s]+$/u;
      const idRegex = /^[a-zA-Z0-9]+$/;

      // Validate name
      if (!name) {
        this.errorNameRequired = true;
      } else if (!nameRegex.test(name)) {
        this.errorNameFormat = true;
      }

      // Validate ID
      if (!id) {
        this.errorIDRequired = true;
      } else if (!idRegex.test(id)) {
        this.errorIDFormat = true;
      } else if (id.length > 9) {
        this.errorIDLength = true;
      }

      // Validate attendance
      if (!date) {
        this.errorDate = true;
      }

      const hasError =
        this.errorNameRequired ||
        this.errorNameFormat ||
        this.errorIDRequired ||
        this.errorIDFormat ||
        this.errorIDLength ||
        this.errorDate;

      if (!hasError) {
        this.$emit('createOrUpdate', this.word);
      }
    }
  }
};
</script>

<style scoped>
.error {
  color: red;
  margin-bottom: 1em;
  font-weight: bold;
}

.positive.ui.button {
  font-size: 1.2rem;
}

.ui.button.active {
  filter: brightness(0.7);
  font-weight: bold;
  box-shadow: 0 0 0 1px rgba(255, 255, 255, 0.3) inset;
}
</style>
