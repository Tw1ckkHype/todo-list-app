<script setup>
import { ref, computed, onMounted, watch } from 'vue'
import TodoItem from './components/TodoItem.vue'

const todos = ref([])
const newTodoText = ref('')
const filter = ref('all')

const addTodo = () => {
  if (newTodoText.value.trim() === '') return
  todos.value.push({
    id: Date.now(),
    text: newTodoText.value.trim(),
    completed: false
  })
  newTodoText.value = ''
}

const toggleTodo = (id) => {
  const todo = todos.value.find(t => t.id === id)
  if (todo) todo.completed = !todo.completed
}

const deleteTodo = (id) => {
  todos.value = todos.value.filter(t => t.id !== id)
}

const clearCompleted = () => {
  todos.value = todos.value.filter(t => !t.completed)
}

const filteredTodos = computed(() => {
  if (filter.value === 'active') return todos.value.filter(t => !t.completed)
  if (filter.value === 'completed') return todos.value.filter(t => t.completed)
  return todos.value
})

const remaining = computed(() => todos.value.filter(t => !t.completed).length)

// localStorage
onMounted(() => {
  const saved = localStorage.getItem('vue-todos')
  if (saved) todos.value = JSON.parse(saved)
})

watch(todos, (newTodos) => {
  localStorage.setItem('vue-todos', JSON.stringify(newTodos))
}, { deep: true })
</script>

<template>
  <div class="todo-app">
    <h1>📋 Список Дел</h1>
    
    <form @submit.prevent="addTodo" class="add-form">
      <input 
        v-model="newTodoText"
        placeholder="Что нужно сделать?"
        class="todo-input"
      >
      <button type="submit" class="add-btn">Добавить</button>
    </form>

    <ul class="todo-list">
      <TodoItem 
        v-for="todo in filteredTodos" 
        :key="todo.id"
        :todo="todo"
        @toggle="toggleTodo"
        @delete="deleteTodo"
      />
    </ul>

    <div class="footer" v-if="todos.length > 0">
      <span>Осталось: <strong>{{ remaining }}</strong></span>
      
      <div class="filters">
        <button :class="{ active: filter === 'all' }" @click="filter = 'all'">Все</button>
        <button :class="{ active: filter === 'active' }" @click="filter = 'active'">Активные</button>
        <button :class="{ active: filter === 'completed' }" @click="filter = 'completed'">Выполненные</button>
      </div>

      <button v-if="todos.some(t => t.completed)" @click="clearCompleted" class="clear-btn">
        Удалить выполненные
      </button>
    </div>
  </div>
</template>

<style scoped>
.todo-app { max-width: 600px; margin: 40px auto; padding: 20px; font-family: system-ui, sans-serif; }
h1 { text-align: center; color: #2c3e50; }

.add-form { display: flex; gap: 10px; margin-bottom: 30px; }
.todo-input { flex: 1; padding: 14px; font-size: 16px; border: 2px solid #ddd; border-radius: 8px; }
.add-btn { padding: 14px 28px; background: #3498db; color: white; border: none; border-radius: 8px; cursor: pointer; font-weight: bold; }

.todo-list { list-style: none; padding: 0; }

.footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 15px;
  margin-top: 20px;
  padding-top: 15px;
  color: #666;
}

.filters button {
  padding: 8px 14px;
  border: 1px solid #ddd;
  background: white;
  border-radius: 6px;
  cursor: pointer;
}

.filters button.active {
  background: #3498db;
  color: white;
}

.clear-btn {
  color: #e74c3c;
  background: none;
  border: none;
  cursor: pointer;
}
</style>