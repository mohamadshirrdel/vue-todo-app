<template>
  <AppHeader></AppHeader>
  <main>
    <AddTodo @addNewTodo="handlerAddTodo"></AddTodo>
    <ul class="todos">
      <ToDo
        v-for="(item, i) in getTodo"
        :key="item.id"
        :todo="item"
        @onDeleted="DeleteTodo"
        @changeStatues="changeTodoStatues"
        @dragstart="drag(i)"
        @drop="drop(i)"
        @dragover.prevent
      ></ToDo>
    </ul>
    <div class="card stat">
      <p class="corner">
        <span id="items-left">{{ getActiveTodoCount }}</span> مورد باقی مانده
      </p>
      <div class="filter">
        <button
          id="all"
          :class="{ on: activeTab == 'all' }"
          @click="changeTab('all')"
        >
          همه
        </button>
        <button
          id="active"
          :class="{ on: activeTab == 'active' }"
          @click="changeTab('active')"
        >
          فعال
        </button>
        <button
          id="completed"
          :class="{ on: activeTab == 'completed' }"
          @click="changeTab('completed')"
        >
          تکمیل
        </button>
      </div>
      <div class="corner">
        <button id="clear-completed" @click="deletedComplete">
          حذف تکمیل شده ها
        </button>
      </div>
    </div>
  </main>
  <AppFooter></AppFooter>
</template>

<script setup>
import AppHeader from "./components/AppHeader.vue";
import AppFooter from "./components/AppFooter.vue";
import AddTodo from "./components/AddTodo.vue";
import ToDo from "./components/ToDo.vue";
import { ref, computed } from "vue";
import { useToast } from "vue-toastification";
const todos = ref([]);
const dragging = ref(-1);
const activeTab = ref("all");
const toast = useToast();
const getActiveTodoCount = computed(() => {
  return todos.value.filter((f) => f.isComplete == false).length;
});
const getTodo = computed(() => {
  switch (activeTab.value) {
    case "all":
      return todos.value;
    case "active":
      return todos.value.filter((f) => f.isComplete == false);
    case "completed":
      return todos.value.filter((f) => f.isComplete == true);
    default:
      return todos.value;
  }
});

function handlerAddTodo(title) {
  if (!title) {
    toast.error("لطفا عنوان تایپ کنید !");
    return;
  }
  const id = Math.random().toString(16).slice(2);
  const todo = { id, title, isComplete: false };
  todos.value.push(todo);
  toast.success("آیتم با موفقعیت اضافه شد");
}

function DeleteTodo(id) {
  const todo = todos.value.find((f) => f.id === id);
  todos.value = todos.value.filter((f) => f.id !== id);
  toast.error(`${todo.title} با موفقیت حذف شد`);
}

function changeTodoStatues(id, statues) {
  var newTodos = [...todos.value];
  var selectedTodo = newTodos.find((f) => f.id === id);
  selectedTodo.isComplete = statues;
  todos.value = newTodos;
}

function deletedComplete() {
  if (confirm("آیا از حذف اطمینان دارید؟")) {
    var newTodos = [...todos.value];
    newTodos = newTodos.filter((f) => f.isComplete === false);
    todos.value = newTodos;
    toast.success(" آیتم های تکمیل شده با موفقعیت حذف شدند");
  }
}

function drag(index) {
  dragging.value = index;
  console.log(index);
}

function drop(index) {
  var newElem = todos.value.splice(dragging.value, 1)[0];
  todos.value.splice(index, 0, newElem);
}

function changeTab(tab) {
  activeTab.value = tab;
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
</style>
