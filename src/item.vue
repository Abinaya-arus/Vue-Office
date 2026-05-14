<template>
  <li class="flex flex-col">
    <img
      :src="props.image"
      alt="Profile"
      class="w-full h-64 object-cover object-top rounded-lg"
    />

    <h2 class="text-2xl font-bold text-slate-700 mt-3">
      {{ props.name }}
    </h2>
  </li>
</template>

<script setup>
const props = defineProps({
  name: String,
  image: String
});
</script>
