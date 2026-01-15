<script setup>
const year = new Date().getFullYear();
</script>

<template>
  <div class="bg-[#0a1227]">
    <div
      class="mx-6 border-t border-[#1d293d] text-center md:mx-44 xl:mx-35 2xl:mx-44"
    >
      <h1>
        <p class="pt-12 pb-20 text-slate-400">
          &#169; {{ year }} Mogaji Yetunde. Built with Vuejs & Tailwind CSS.
        </p>
      </h1>
    </div>
  </div>
</template>
