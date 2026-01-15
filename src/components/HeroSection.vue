<script setup>
const emit = defineEmits(["scrollToContact", "scrollToProfessionalSummary"]);

const scrollToGitSection = () => {
  emit("scrollToContact");
};

const scrollToProfessionalSummary = () => {
  emit("scrollToProfessionalSummary");
};
</script>

<template>
  <div
    class="relative flex h-screen flex-col items-center justify-center bg-[#070f22] px-6 text-[#FFFFFF] lg:px-44"
  >
    <div
      class="mb-6 rounded-full border border-[#122e60] bg-[#0a1a38] px-4 py-2 text-base font-normal text-[#478fd9] lg:mb-4"
    >
      <h3>Frontend Developer</h3>
    </div>

    <div class="text-center">
      <h1
        class="leading-20sm:leading-24 mb-6 text-5xl sm:mb-8 sm:text-6xl lg:text-8xl"
      >
        Hi, I'm
        <span
          class="bg-linear-to-r from-[#6499ff] via-[#8385ff] to-[#ac4bff] bg-clip-text text-transparent"
          >Mogaji Yetunde</span
        >
      </h1>
      <p class="text-lg text-[#cad5e2] sm:mx-4 sm:text-xl lg:mx-4">
        Passionate front-end developer creating responsive web applications
        with<br class="hidden lg:block" />
        modern technologies and clean code
      </p>
    </div>

    <!-- GET IN TOUCH & VIEW WORK BTNS -->

    <div class="mt-12 flex gap-4 sm:mt-14">
      <button
        @click="scrollToGitSection"
        class="cursor-pointer rounded-lg bg-[#2b80ff] px-8 py-4 text-base hover:bg-[#155dfc]"
      >
        Get in Touch
      </button>
      <button
        class="cursor-pointer rounded-lg border border-[#314158] bg-[#1d293d] px-8 py-4 text-base hover:border-none hover:bg-[#314158]"
      >
        View Work
      </button>
    </div>

    <!-- SOCIAL MEDIA LINKS -->
    <div class="mt-12 flex items-center justify-center gap-6 sm:mt-14">
      <a
        href="https://github.com/yteedev"
        target="_blank"
        rel="noopener noreferrer"
      >
        <img
          src="/icon/icons8-github-96.png"
          alt="github icon"
          class="size-6"
        />
      </a>
      <a
        href="https://www.linkedin.com/in/yetunde-mogaji-4801a4234/"
        target="_blank"
        rel="noopener noreferrer"
        ><img
          src="/icon/icons8-linkedin-2-100.png"
          alt="linkedin icon"
          class="size-6"
      /></a>
      <a href="mailto:mogajiyetunde9772@gmail.com"
        ><img src="/icon/icons8-email-100.png" alt="email icon" class="size-6"
      /></a>
    </div>

    <!-- NEXTPAGE ARROW BTN -->
    <div class="absolute bottom-10">
      <button
        @click="scrollToProfessionalSummary"
        class="group relative size-6"
      >
        <img
          src="/icon/icons8-expand-arrow-100.png"
          alt="linkedin icon"
          class="absolute block size-6 animate-bounce cursor-pointer object-cover group-hover:hidden"
        />
        <img
          src="/icon/icons8-expand-arrow-100-hover.png"
          alt="linkedin icon"
          class="absolute hidden size-6 animate-bounce cursor-pointer object-cover group-hover:block"
        />
      </button>
    </div>
  </div>
</template>
