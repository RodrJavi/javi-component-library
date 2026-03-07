<script lang="ts" setup>
import { Icon } from "@iconify/vue";

const props = withDefaults(
  defineProps<{
    variant?: "solid" | "outline" | "soft" | "bare";
    icon?: string;
    trailing?: boolean;
  }>(),
  {
    variant: "outline",
    trailing: false,
  },
);

const variantClasses = {
  solid: "bg-primary text-white hover:bg-primary-hover",
  outline:
    "bg-transparent text-primary ring-2 ring-inset ring-primary hover:bg-primary/20",
  soft: "bg-primary/10 hover:bg-primary/20 text-primary",
  bare: "bg-transparent hover:bg-primary/20 text-primary",
};
</script>

<template>
  <button
    type="button"
    :class="[
      'rounded py-1 px-2 w-fit transition-colors flex items-center gap-1',
      variantClasses[variant],
    ]"
  >
    <slot name="icon" v-if="icon && !trailing">
      <Icon :icon="icon" />
    </slot>
    <slot />
    <slot name="icon-trailing" v-if="trailing && icon">
      <Icon :icon="icon" />
    </slot>
  </button>
</template>
