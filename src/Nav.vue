<template>
  <nav class="m-8">
    <ul class="flex gap-8 list-none">
      <li>
        <button
          @click="changeTab('about')"
          class="border-2 border-lime-300 text-lime-900 px-3 py-2 rounded-lg text-xl hover:bg-lime-600 hover:text-lime-100 transition active:scale-95 active:bg-lime-700"
        >
          About
        </button>
      </li>

      <li>
        <button
          @click="changeTab('team')"
          class="border-2 border-lime-300 text-lime-900 px-3 py-2 rounded-lg text-xl hover:bg-lime-600 hover:text-lime-100 transition active:scale-95 active:bg-lime-700"
        >
          Team
        </button>
      </li>
    </ul>
  </nav>
</template>

<script setup>
const emit = defineEmits(["change-tab"]);

function changeTab(tab) {
  emit("change-tab", tab);
}
</script>
