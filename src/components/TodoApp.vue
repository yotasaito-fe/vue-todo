<script setup lang="ts">
import { ref } from 'vue';

interface Todo {
  id: number;
  text: string;
  done?: boolean;
}
const editText = ref('');
const editingId = ref<number | null>(null); // どのタスクを編集中か

const allTodos = ref<Todo[]>([]);
const todos = ref<Todo[]>([]);

const newTodo = ref('');
const addTodo = () => {
  if (newTodo.value.trim()) {
    const todo = { id: Date.now(), text: newTodo.value.trim() };
    allTodos.value.push(todo);
    todos.value = [...allTodos.value];
    newTodo.value = '';
  }
};

const filterTask = (event: Event) => {
  const value = (event.target as HTMLInputElement).value;
  if (value === 'all') {
    todos.value = [...allTodos.value];
  } else if (value === 'active') {
    todos.value = allTodos.value.filter((todo) => !todo.done);
  } else if (value === 'completed') {
    todos.value = allTodos.value.filter((todo) => todo.done);
  }
};

const editTask = (id: number) => {
  // 編集開始
  const todo = todos.value.find((t) => t.id === id);
  if (todo) {
    editingId.value = id;
    editText.value = todo.text;
  }
};

const completeEdit = (id: number) => {
  // 編集完了
  const todo = allTodos.value.find((t) => t.id === id);
  if (todo && editText.value.trim()) {
    todo.text = editText.value.trim();
    // 表示リストも更新
    const t = todos.value.find((t) => t.id === id);
    if (t) t.text = editText.value.trim();
  }
  editingId.value = null;
  editText.value = '';
};

const removeTask = (id: number) => {
  allTodos.value = allTodos.value.filter((todo) => todo.id !== id);
  todos.value = [...allTodos.value];
};
</script>
<template>
  <div class="todo">
    <h2 class="text-3xl font-bold underline">[ToDoアプリ]</h2>
    <hr />
    <h3 class="text-2xl">タスク入力フォーム</h3>
    <div class="w-full max-w-md">
      <div class="flex mb-4">
        <input v-model="newTodo" @keyup.enter="addTodo" type="text" placeholder="新しいタスクを入力"
          class="flex-1 border rounded-l-lg p-2 outline-none focus:ring-2 focus:ring-blue-400" />
        <button @click="addTodo" class="bg-blue-500 text-white px-4 rounded-r-lg hover:bg-blue-600">
          追加
        </button>
      </div>
    </div>
    <hr />
    <label>フィルター</label>
    <div class="flex mb-4">
      <ul
        class="w-md items-center text-sm font-medium text-gray-900 bg-white border border-gray-200 rounded-lg sm:flex dark:bg-gray-700 dark:border-gray-600 dark:text-white">
        <li class="w-full border-b border-gray-200 sm:border-b-0 sm:border-r dark:border-gray-600">
          <input id="all" type="radio" name="filter" class="ml-2" value="all" @click="filterTask" checked />
          <label for="all">すべて</label>
        </li>
        <li class="w-full border-b border-gray-200 sm:border-b-0 sm:border-r dark:border-gray-600">
          <input id="active" type="radio" name="filter" class="ml-2" value="active" @click="filterTask" />
          <label for="active">未完了</label>
        </li>
        <li class="w-full border-b border-gray-200 sm:border-b-0 sm:border-r-0 dark:border-gray-600">
          <input id="completed" type="radio" name="filter" class="ml-2" value="completed" @click="filterTask" />
          <label for="completed">完了</label>
        </li>
      </ul>
    </div>
    <div class="w-full max-w-md">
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
            class="flex-1 border rounded-l-lg p-2 outline-none focus:ring-2 focus:ring-blue-400 mr-2"
            placeholder="編集テキスト" @keyup.enter="completeEdit(todo.id)" />
          <div class="flex">
            <button v-if="editingId !== todo.id" :key="todo.id"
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
    </div>
  </div>
</template>

<style scoped></style>
