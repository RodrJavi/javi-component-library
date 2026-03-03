<script lang="ts" setup>
const props = withDefaults(
  defineProps<{
    variant?: "solid" | "outline" | "soft" | "bare";
  }>(),
  {
    variant: "outline",
  },
);

const variantClasses = {
  solid: "bg-primary text-white hover:bg-primary-hover",
  outline: "bg-transparent text-primary ring-2 ring-inset ring-primary hover:bg-primary/20",
  soft: "bg-primary/10 hover:bg-primary/20 text-primary",
  bare: "bg-transparent hover:bg-primary/20 text-primary",
};
</script>

<template>
  <button :class="['rounded py-1 px-2 w-fit transition-colors', variantClasses[variant]]">
    <slot />
  </button>
</template>
