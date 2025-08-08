<script lang="ts" setup>
import { TransitionGroup } from "vue";
import type { Task } from "../types";
const { tasks } = defineProps<{ tasks: Task[] }>();
const emits = defineEmits<{
  toggleDone: [id: string];
  removeTask: [id: string];
}>();
</script>

<template>
  <TransitionGroup name="list" tag="div">
    <article v-for="task in tasks" :key="task.id" class="task">
      <label for="">
        <input
          @input="emits('toggleDone', task.id)"
          :checked="task.done"
          type="checkbox"
        />

        <span :class="{ done: task.done }">
          {{ task.title }}
        </span>
      </label>
      <button @click="emits('removeTask', task.id)" class="outline">
        Remove
      </button>
    </article>
  </TransitionGroup>
</template>

<style scoped>
.done {
  text-decoration: line-through;
}

.task {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.list-enter-active,
.list-leave-active {
  transition: all 0.5s ease;
}

.list-enter-from,
.list-leave-to {
  opacity: 0;
  transform: translateX(300px);
}
</style>
