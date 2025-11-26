<template>
  <div>
    <h1>To Do App</h1>
   
    <ToDoForm @add:todoname="addtoDo" />
     <todo-table :lists="lists" @delete:task="deleteTask"
     @edit:task= "editTask"/>
  </div>
</template>

<script>
import ToDoForm from './components/ToDoForm.vue'
import todoTable from './components/ToDoList.vue'

export default {
  name: 'App',
  components: { todoTable, ToDoForm },
  data() {
    return {
      lists: [
        { id: 1, listname: 'Wash Vessels' },
        { id: 2, listname: 'Swim' },
        { id: 3, listname: 'play carrom' }
      ]
    }
  },
  methods: {
  addtoDo(todoname) {
    this.lists.push({
      id: this.lists.length + 1,
      listname: todoname
    });
  },
  deleteTask(id){
    this.lists = this.lists.filter(list => list.id !== id);
  },
  editTask(updatedTask){
    this.lists = this.lists.map(list => 
      list.id === updatedTask.id ? updatedTask : list
    );
  }
}

}
</script>
