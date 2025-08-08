<script setup lang="ts">
import { ref } from "vue";

const emit = defineEmits<{ addTask: [newTask: string] }>();

const newTask = ref("");
const error = ref("");

function formSubmit() {
  if (newTask.value.trim()) {
    emit("addTask", newTask.value);
    newTask.value = "";
  } else {
    error.value = "Please enter a valid task";
  }
}
</script>

<template>
  <form @submit.prevent="formSubmit">
    <label for="New Task">
      New Task
      <input
        v-model="newTask"
        type="text"
        name="newTask"
        @input="error = ''"
        :aria-invalid="!!error || undefined"
      />
      <small v-if="error" id="invalid-helper">{{ error }}</small>
    </label>
    <button>Add</button>
  </form>
</template>
