<template>
  <div class="card add">
    <div class="cb-container">
      <button id="add-btn" @click="AddTodoElem">+</button>
    </div>
    <div class="txt-container">
      <label for="addt">افزودن </label>
      <input
        v-model="todoTitle"
        type="text"
        class="txt-input"
        placeholder="افزودن وظیفه جدید..."
        spellcheck="false"
        autocomplete="off"
        id="addt"
        dir="rtl"
        @keypress.enter="AddTodoElem"
      />
    </div>
  </div>
</template>

<script setup>
import { toRef, defineEmits } from "vue";

const todoTitle = toRef("");
const emits = defineEmits(["addNewTodo"]);
function AddTodoElem() {
  emits("addNewTodo", todoTitle.value);
  todoTitle.value = "";
}
</script>
