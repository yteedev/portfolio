<script setup>
import Footer from "@/components/Footer.vue";
import GetInTouch from "@/components/GetInTouch.vue";
import HeroSection from "@/components/HeroSection.vue";
import ProfessionalSummary from "@/components/ProfessionalSummary.vue";
import SkillsAndTechnologies from "@/components/SkillsAndTechnologies.vue";
import { ref } from "vue";

const getInTouchRef = ref(null);
const professionalSummaryRef = ref(null);

// Handle the scroll event from Hero
const handleScrollToContact = () => {
  if (getInTouchRef.value) {
    getInTouchRef.value.scrollToSection();
  }
};

const handleScrollToProfessionalSummary = () => {
  if (professionalSummaryRef.value) {
    professionalSummaryRef.value.$el.scrollIntoView({
      behavior: "smooth",
      block: "start",
    });
  }
};
</script>

<template>
  <div class="px-2/10">
    <!-- HERO SECTION -->
    <HeroSection
      @scroll-to-contact="handleScrollToContact"
      @scroll-to-professional-summary="handleScrollToProfessionalSummary"
    />

    <!-- PROFESSIONAL SUMMARY SECTION-->
    <ProfessionalSummary ref="professionalSummaryRef" />

    <!-- SKILS & TECHNOLOGIES -->
    <SkillsAndTechnologies />

    <!-- GET IN TOUCH -->
    <GetInTouch ref="getInTouchRef" />

    <!-- FOOTER -->
    <Footer />
  </div>
</template>
