<script setup lang="ts">
import { defineProps } from 'vue';

const props = defineProps<{
  todos: { id: number; text: string; done?: boolean }[],
  editingId: number | null,
  editText: string,
  editTask: (id: number) => void,
  completeEdit: (id: number) => void,
  removeTask: (id: number) => void
}>();
</script>

<template>
  <ul>
    <li v-for="todo in todos" :key="todo.id"
      class="flex justify-between items-center bg-gray-50 p-2 mb-2 rounded-lg shadow-sm w-full">
      <input :id="`taskCheck-${todo.id}`" type="checkbox" v-model="todo.done"
        class="w-4 h-4 text-blue-600 bg-gray-100 border-gray-300 rounded-sm focus:ring-blue-500 dark:focus:ring-blue-600 dark:ring-offset-gray-800 focus:ring-2 dark:bg-gray-700 dark:border-gray-600 mr-2" />
      <!-- ラベルとテキストボックスの切り替え -->
      <label v-if="editingId !== todo.id" :for="`taskCheck-${todo.id}`" class="wrap-anywhere w-full"
        :class="{ 'line-through text-gray-400': todo.done }">
        {{ todo.text }}
      </label>
      <input v-else type="text" v-model="editText"
        class="flex-1 border rounded-l-lg p-2 outline-none focus:ring-2 focus:ring-blue-400 mr-2" placeholder="編集テキスト"
        @keyup.enter="completeEdit(todo.id)" />
      <div class="flex">
        <button v-if="editingId !== todo.id"
          class="bg-green-500 text-white px-4 rounded r-lg hover:bg-green-600 min-w-16 mr-2"
          @click="editTask(todo.id)">編集</button>
        <button v-else class="bg-blue-500 text-white px-4 rounded r-lg hover:bg-blue-600 min-w-16 mr-2"
          @click="completeEdit(todo.id)">完了</button>
        <button class="bg-red-500 text-white px-4 rounded r-lg hover:bg-red-600 min-w-16"
          @click="removeTask(todo.id)">削除</button>
      </div>
    </li>
  </ul>
  <p v-if="todos.length === 0" class="text-center text-gray-500 mt-4">
    タスクがありません
  </p>
</template>
