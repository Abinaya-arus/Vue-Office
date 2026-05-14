<template>
  <ul class="grid grid-cols-4 gap-x-14 gap-y-10 mt-10">
    <Item v-for="item in data" :name="item.full_name" :image="item.image" />
  </ul>
</template>

<script setup>
import Item from "./item.vue";
import { onMounted, ref } from "vue";

const data = ref([]);

const OFFICE_API = "http://localhost:3000/office";

onMounted(() => {
  fetch(OFFICE_API)
    .then((r) => r.json())
    .then((message) => {
      data.value = message.data;
    });
});
</script>
