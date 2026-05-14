<template>
  <div
    :class="[
      'text-white flex w-fit px-2 py-1 text-xs font-semibold rounded-2xl',
      colourtoclasses[color]
    ]"
  >
    <slot />
  </div>
</template>

<script setup>
import { computed, useSlots } from "vue";

const slots = useSlots();

const statusToColor = {
  Active: "green",
  Inactive: "gray",
  Pending: "yellow",
  unpaid: "red",
  paid: "blue"
};

const colourtoclasses = {
  red: "bg-red-400",
  green: "bg-green-400",
  gray: "bg-gray-400",
  yellow: "bg-yellow-400",
  blue: "bg-blue-400"
};

const color = computed(() => {
  return statusToColor[slots.default()[0].children];
});
</script>
