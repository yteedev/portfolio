<script setup>
const skills = [
  {
    icon: "/icon/icons8-source-code-100.png",
    title: "Clean Code",
    descripption: "Writing maintainable, scalable, and well-documented code",
  },
  {
    icon: "/icon/icons8-paint-palette-100.png",
    title: "Pixel Perfect",
    descripption: "Translating designs into flawless user interfaces",
  },
  {
    icon: "/icon/icons8-lightning-bolt-100.png",
    title: "Performance",
    descripption: "Optimizing for speed and seamless user experiences",
  },
];
</script>

<template>
  <div
    class="flex flex-col items-center bg-[#070f22] px-6 pb-20 text-white xl:px-35 2xl:px-44"
  >
    <div class="mt-20 mb-15 flex flex-col items-center">
      <h2 class="sm:text4xl text-3xl lg:text-5xl">Professional Summary</h2>
      <div
        class="mt-4 h-1 w-2/5 bg-linear-to-r from-[#6499ff] via-[#8385ff] to-[#ac4bff]"
      ></div>
    </div>

    <div class="items-center justify-center gap-10 md:flex">
      <!-- IMAGE -->
      <img src="\bg-image.jpg" alt="" class="rounded-xl md:h-138 md:w-1/2" />
      <!-- TEXT -->
      <div class="mt-20 flex-1 space-y-4 text-justify leading-8 lg:mt-0">
        <p>
          Recent Building graduate (GPA: 4.23) with a strong passion for
          front-end development and modern web technologies. Self-taught in
          HTML, CSS, JavaScript, and Vue.js with hands-on experience building
          responsive, user-focused web applications.
        </p>
        <p>
          Combines analytical problem-solving skills from engineering background
          with creative technical expertise. Eager to contribute to innovative
          projects and grow as a front-end developer through a challenging
          internship opportunity.
        </p>
      </div>
    </div>

    <!-- SKILLS -->
    <div class="mt-15 flex w-full flex-col justify-center gap-8 md:flex-row">
      <div
        v-for="(skill, index) in skills"
        :key="index"
        class="flex w-full flex-col rounded-xl border border-[#314158] bg-[#121c30] p-6 lg:w-1/3"
      >
        <div class="w-fit rounded-lg bg-[#142543] p-3">
          <img :src="skill.icon" alt="" class="size-6" />
        </div>
        <h3 class="mt-4 mb-2 text-xl">{{ skill.title }}</h3>
        <p class="text-base text-slate-400">{{ skill.descripption }}</p>
      </div>
    </div>
  </div>
</template>
