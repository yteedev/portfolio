<script setup>
const techStacks = [
  {
    category: "Frontend",
    skills: ["Vuejs", "Tailwind CSS", "HTML/CSS", "JavaScript"],
  },
  {
    category: "Tools & Others",
    skills: ["Git", "Vite", "Figma"],
  },
  {
    category: "Currently Learning",
    skills: ["REST APIs", "React"],
  },
];
</script>

<template>
  <div class="bg-[#0a1227] px-6 py-20 text-white xl:px-35 2xl:px-44">
    <div class="mb-15 flex flex-col items-center">
      <h2 class="sm:text4xl text-3xl lg:text-5xl">Skills & Technologies</h2>
      <div
        class="mt-4 h-1 w-1/5 bg-linear-to-r from-[#6499ff] via-[#8385ff] to-[#ac4bff] lg:w-1/10"
      ></div>
    </div>

    <div class="mt-15 flex w-full flex-col justify-center gap-8 lg:flex-row">
      <div
        v-for="(techStack, index) in techStacks"
        :key="index"
        class="flex flex-col rounded-xl border border-[#314158] bg-[#121c30] p-6 lg:w-1/3"
      >
        <h3 class="mt-4 mb-2 text-xl lg:text-2xl">{{ techStack.category }}</h3>

        <div class="mt-4 flex flex-wrap gap-2">
          <div
            v-for="skill in techStack.skills"
            :key="skill"
            class="rounded-xl border border-[#314158] bg-[#233045] px-4 py-2"
          >
            <h3 class="text-[#dce2ea]">{{ skill }}</h3>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
