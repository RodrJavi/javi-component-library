<script lang="ts" setup>
import { Icon } from "@iconify/vue";
import type { JDropDownItem } from "./JDropdown.types";
import { ref } from "vue";

const props = withDefaults(
  defineProps<{
    items: JDropDownItem[];
  }>(),
  {},
);

const isDropdownOpen = ref(false);
const currentValue = ref<string | null>(null);
</script>

<template>
  <div class="flex flex-col gap-1 w-full items-start">
    <button
      type="button"
      class="w-full border-2 rounded-sm p-1"
      @click="isDropdownOpen = !isDropdownOpen"
    >
      <span>{{ currentValue ?? "" }}</span>
      <Icon icon="material-symbols:arrow-drop-down" class="ml-1" />
    </button>
    <div v-if="isDropdownOpen" class="border-2 rounded-sm w-full p-1">
      <ul>
        <li v-for="item in props.items" :key="item.value">{{ item.label }}</li>
      </ul>
    </div>
  </div>
</template>
