<script setup lang="ts">
import type { TaskFilter } from "../types";

const { filter } = defineProps<{ filter: TaskFilter }>();
const emits = defineEmits<{ setFilter: [filter: TaskFilter] }>();
</script>

<template>
  <button class="secondary" @click="emits('setFilter', filter)">
    {{ filter }}
  </button>
</template>
