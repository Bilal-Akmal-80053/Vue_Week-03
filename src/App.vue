<template>
  <ul>
   <TodoItem 
  v-for="todo in todos"
  :key="todo.id"
  :text="todo.text"
  @delete="removeTodo(todo.id)"
/>
  </ul>
</template>

<script>
import TodoItem from './components/TodoItem.vue'

export default {
  components: { TodoItem },

  data() {
    return {
      todos: [
        { id: 1, text: "Learn Vue" },
        { id: 2, text: "Practice" },
        { id: 3, text: "Moew" },
      ]
    }
  },
  methods: {
  removeTodo(id) {
    this.todos = this.todos.filter(t => t.id !== id)
  },
  
},
mounted() {
  console.log("App loaded 🚀")
}
}

</script>