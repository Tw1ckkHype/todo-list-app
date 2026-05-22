<script setup>
import { defineProps, defineEmits } from 'vue'

const props = defineProps({
  todo: {
    type: Object,
    required: true
  }
})

const emit = defineEmits(['toggle', 'delete'])

const toggle = () => emit('toggle', props.todo.id)
const deleteTodo = () => emit('delete', props.todo.id)
</script>

<template>
  <li class="todo-item" :class="{ completed: todo.completed }">
    <input 
      type="checkbox" 
      :checked="todo.completed"
      @change="toggle"
    >
    <span class="todo-text">{{ todo.text }}</span>
    <button @click="deleteTodo" class="delete-btn">✕</button>
  </li>
</template>

<style scoped>
.todo-item {
  display: flex;
  align-items: center;
  padding: 14px;
  background: #f8f9fa;
  margin-bottom: 8px;
  border-radius: 8px;
}

.todo-text {
  flex: 1;
  margin-left: 12px;
  font-size: 16px;
}

.completed .todo-text {
  text-decoration: line-through;
  color: #777;
}

.delete-btn {
  background: #e74c3c;
  color: white;
  border: none;
  width: 32px;
  height: 32px;
  border-radius: 50%;
  cursor: pointer;
  font-size: 18px;
}

.delete-btn:hover {
  background: #c0392b;
}
</style>