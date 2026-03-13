<script lang="ts" setup>
import { Icon } from "@iconify/vue";
import type { JDropDownItem } from "./JDropdown.types";
import { ref, onMounted, onBeforeUnmount, ref as vueRef } from "vue";

const props = withDefaults(
  defineProps<{
    items: JDropDownItem[];
    modelValue?: string | number | null;
  }>(),
  {},
);

const emit = defineEmits<{
  (e: "update:modelValue", value: string | number | null): void;
}>();

function selectItem(item: JDropDownItem): void {
  currentValue.value = item;
  emit("update:modelValue", item.value);
  isDropdownOpen.value = false;
}

const isDropdownOpen = ref(false);
const currentValue = ref<JDropDownItem | null>(
  props.modelValue
    ? props.items.find((item) => item.value === props.modelValue) || null
    : null,
);

const dropdownRef = vueRef<HTMLElement | null>(null);

function handleClickOutside(event: MouseEvent) {
  if (
    isDropdownOpen.value &&
    dropdownRef.value &&
    !dropdownRef.value.contains(event.target as Node)
  ) {
    isDropdownOpen.value = false;
  }
}

onMounted(() => {
  document.addEventListener("mousedown", handleClickOutside);
});
onBeforeUnmount(() => {
  document.removeEventListener("mousedown", handleClickOutside);
});
</script>

<template>
  <div class="w-full relative" ref="dropdownRef">
    <button
      type="button"
      class="w-full border-2 rounded-sm p-1 flex justify-between items-center hover:bg-primary/10 transition-colors"
      @click="isDropdownOpen = !isDropdownOpen"
    >
      <span>{{ currentValue?.label ?? "" }}</span>
      <Icon icon="material-symbols:arrow-drop-down" class="ml-1" />
    </button>
    <ul
      v-if="isDropdownOpen"
      class="border-2 rounded-sm bg-white w-full z-1 absolute left-0 mt-1"
    >
      <li
        v-for="item in props.items"
        :key="item.value"
        @click="selectItem(item)"
        class="hover:bg-primary/10 transition-colors"
      >
        {{ item.label }}
      </li>
    </ul>
  </div>
</template>
