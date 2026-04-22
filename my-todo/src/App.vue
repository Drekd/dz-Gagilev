<template>
  <div class="todo-app">
    <h2>Мои дела</h2>

    <form @submit.prevent="createNewTask">
      <input 
        type="text" 
        v-model="newTaskText" 
        placeholder="Что нужно сделать?"
      />
      <button type="submit">Добавить</button>
    </form>

    <ul>
      <li v-for="task in tasks" :key="task.id">
        <input type="checkbox" v-model="task.completed" />
        <span :class="{ done: task.completed }">{{ task.title }}</span>
        <button @click="deleteTask(task)">X</button>
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref } from 'vue'

let nextId = ref(4)

const newTaskText = ref('')

const tasks = ref([
  { id: 1, title: 'Купить молоко', completed: false },
  { id: 2, title: 'Погулять с собакой', completed: true },
  { id: 3, title: 'Сделать уроки', completed: false }
])

function createNewTask() {
  if (newTaskText.value.trim() === '') {
    return
  }

  const newTask = {
    id: nextId.value++,
    title: newTaskText.value.trim(),
    completed: false
  }

  tasks.value.push(newTask)
  newTaskText.value = ''
}

function deleteTask(taskToRemove) {
  tasks.value = tasks.value.filter(t => t !== taskToRemove)
}
</script>

<style scoped>
.done {
  text-decoration: line-through;
}

li {
  list-style: none;
  margin: 10px 0;
}

span {
  margin: 0 10px;
}

input[type="text"] {
  margin-right: 10px;
  padding: 5px;
}

button {
  padding: 5px 10px;
  cursor: pointer;
}
</style>