<template>
  <div id="todo-table">
    <table>
      <thead>
        <tr>
          <th>Task</th>
          <th>Action</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="task in lists" :key="task.id">
          <td>
            <input v-if="editing === task.id" type="text" v-model="task.listname" />
            <span v-else>{{ task.listname }}</span>
          </td>
          <td>
            <button v-if="editing === task.id" @click="editTask(task)">Save</button>
            <button v-if="editing === task.id" @click="cancelEdit(task)">Cancel</button>
            <button v-if="editing !== task.id" @click="editMode(task)">Edit</button>
            <button v-if="editing !== task.id" @click="$emit('delete:task', task.id)">Delete</button>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script>
export default {
  name: 'todo-table',
  props: {
    lists: {
      type: Array,
      required: true
    }
  },
  data() {
    return {
      editing: null,
      cachedList: null
    };
  },
  methods: {
    editMode(task) {
      this.editing = task.id;
      this.cachedList = Object.assign({}, task);
    },
    editTask(task) {
      if (task.listname.trim() === '') return;
      this.$emit('edit:task', task);
      this.editing = null;
    },
    cancelEdit(task) {
      this.editing = null;
      Object.assign(task, this.cachedList);
    }
  }
}
</script>

<style scoped>
table {
  width: 100%;
  border-collapse: collapse;
}

th,
td {
  border: 1px solid #ccc;
  padding: 8px;
  text-align: left;
}

button {
  margin-right: 4px;
}
</style>