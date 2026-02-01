<template>
  <li class="card" draggable="true">
    <div class="cb-container">
      <input
        type="checkbox"
        class="cb-input"
        :checked="todo.isComplete ? true : null"
        @click="changeStatues"
      />
      <span class="check"></span>
    </div>
    <p class="item">
      <del v-if="todo.isComplete == true">{{ todo.title }}</del>
      <span v-else v-text="todo.title"></span>
    </p>
    <button class="clear" @click="deleteTodo">
      <img :src="Cross" alt="Clear it" />
    </button>
  </li>
</template>

<script setup>
import Cross from "../assets/icon-cross.svg";
import { defineProps, toRef, defineEmits } from "vue";
const props = defineProps({
  todo: Object,
});
const todo = toRef(props, "todo");
const emits = defineEmits(["onDeleted", "changeStatues"]);
function deleteTodo() {
  if (confirm("آیا از حذف اطمینان دارید؟")) {
    emits("onDeleted", todo.value.id);
  }
}
function changeStatues() {
  emits("changeStatues", todo.value.id, !todo.value.isComplete);
}
</script>
