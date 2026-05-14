<template>
  <Navbar :currentTab="currentTab" @change-tab="updateTab" />

  <!-- ABOUT SECTION -->
  <div v-show="currentTab === 'about'" class="m-8">
    <h1 class="font-bold text-slate-900 text-5xl">
      Dunder Mifflin Paper Company
    </h1>

    <p class="italic text-2xl text-slate-700 mt-2">
      High quality papers for all.
    </p>

    <img
      class="w-[70%] mx-auto mt-8 rounded-lg"
      src="https://images.unsplash.com/photo-1517842645767-c639042777db"
      alt="paper"
    />
  </div>

  <!-- TEAM SECTION -->
  <div v-show="currentTab === 'team'" class="m-8">
    <h2 class="font-bold text-slate-900 text-4xl">Our Team</h2>

    <p class="text-slate-700 text-xl mt-2">These people are our assets.</p>

    <List />
  </div>
</template>

<script setup>
import { ref } from "vue";
import Navbar from "./Nav.vue";
import List from "./list.vue";
import "./main.css";

const currentTab = ref("about");

function updateTab(tab) {
  currentTab.value = tab;
}
</script>
