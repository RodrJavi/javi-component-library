<script setup lang="ts">
import JButton from "../src/components/JButton/JButton.vue";
import JDropdown from "../src/components/JDropdown/JDropdown.vue";
import JCheckbox from "../src/components/JCheckbox/JCheckbox.vue";
import { ref } from "vue";

const dropdownItems = [
  { label: "Option 1", value: "option1" },
  { label: "Option 2", value: "option2" },
  { label: "Option 3", value: "option3" },
];
</script>

<template>
  <div class="flex flex-col w-full gap-10">
    <!-- JButton container -->
    <div class="flex flex-col w-fit items-center border-2 rounded-md p-3 gap-2">
      <h1 class="text-xl">Buttons</h1>
      <JButton variant="outline" icon="material-symbols:waving-hand-outline"
        >Hello!
      </JButton>
      <JButton
        variant="solid"
        icon="material-symbols:waving-hand-outline"
        trailing
        >Hello!</JButton
      >
      <JButton variant="soft">Hello!</JButton>
      <JButton variant="bare">Hello!</JButton>
    </div>

    <!-- JDropdown container -->
    <div class="p-5 border-2 rounded-md w-80">
      <h1 class="text-xl">Dropdowns</h1>
      <JDropdown :items="dropdownItems" />
    </div>

    <!-- JCheckbox container -->
    <div class="flex flex-col w-fit items-center border-2 rounded-md p-3 gap-2">
      <h1 class="text-xl">Checkboxes</h1>
      <JCheckbox />
    </div>
  </div>
</template>
