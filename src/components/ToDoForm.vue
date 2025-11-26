<template>
  <form @submit.prevent="handleSubmit">
    <label>Task:</label>
    <input type="text" v-model="todoname" @focus="clearstatus" @keypress="clearstatus"/>
    <button>Add Task</button>

    <p v-if="error" style="color:red;">Task cannot be empty</p>
    <p v-if="success" style="color:green;">Task added successfully!</p>
  </form>
</template>

<script>
export default {
  name: 'todo-form',
  data() {
    return {
      todoname: '',     
      submitting: false,
      success: false,
      error: false
    }
  },
  computed: {
    emptytask() {
      return this.todoname.trim() === '';
    }
  },
  methods: {
    handleSubmit() {
      this.submitting = true;
      this.clearstatus();

      if (this.emptytask) {
        this.error = true;
        this.submitting = false;
        return;
      }

      this.$emit('add:todoname', this.todoname);
      this.todoname = '';
      this.success = true;
      this.submitting = false;
    },
    clearstatus() {
      this.success = false;
      this.error = false;
    }
  }
}
</script>
