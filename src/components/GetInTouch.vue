<script setup>
import { ref, watch } from "vue";
const gitSection = ref(null);

const scrollToSection = () => {
  if (gitSection.value) {
    gitSection.value.scrollIntoView({
      behavior: "smooth",
    });
  }
};

defineExpose({
  scrollToSection,
});

const formData = ref({
  name: "",
  email: "",
  message: "",
});

const errors = ref({
  name: "",
  email: "",
  message: "",
  nameKey: 0,
  emailKey: 0,
  messageKey: 0,
});

const animateBorder = ref({
  name: false,
  email: false,
  message: false,
});

const validateForm = () => {
  errors.value = {
    name: "",
    email: "",
    message: "",
  };

  let isValid = true;

  // NAME VALIDATION
  if (!formData.value.name.trim()) {
    errors.value.name = "Please fill out this field.";
    errors.value.nameKey++;
    animateBorder.value.name = true;
    isValid = false;
  }

  // EMAIL VALIDATION
  if (!formData.value.email.trim()) {
    errors.value.email = "Please fill out this field.";
    errors.value.emailKey++;
    animateBorder.value.email = true;
    isValid = false;
  } else if (
    !/^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/.test(
      formData.value.email,
    )
  ) {
    errors.value.email = "Please enter a valid email address.";
    errors.value.emailKey++;
    isValid = false;
  }

  //MESSAGE VALIDATION
  if (!formData.value.message.trim()) {
    errors.value.message = "Please fill out this field.";
    errors.value.messageKey++;
    animateBorder.value.message = true;
    isValid = false;
  }

  // DEBUG - Check if errors are being set
  console.log("Errors:", errors.value);
  console.log("Is Valid:", isValid);

  return isValid;
};

const handleSubmit = () => {
  // Reset animation triggers first
  animateBorder.value = { name: false, email: false, message: false };

  // Small delay to allow reset, then validate
  setTimeout(() => {
    if (validateForm()) {
      console.log("Form submitted:", formData.value);
      formData.value = { name: "", email: "", message: "" };
    }
  }, 10);
};

const clearError = (field) => {
  errors.value[field] = "";
};

watch(
  () => animateBorder.value.name,
  (newVal) => {
    if (newVal && errors.value.name) {
      // Keep blue while error exists
      return;
    }
    if (!errors.value.name) {
      animateBorder.value.name = false;
    }
  },
);
watch(
  () => animateBorder.value.email,
  (newVal) => {
    if (newVal && errors.value.email) {
      return;
    }
    if (!errors.value.email) {
      animateBorder.value.email = false;
    }
  },
);

watch(
  () => animateBorder.value.message,
  (newVal) => {
    if (newVal && errors.value.message) {
      return;
    }
    if (!errors.value.message) {
      animateBorder.value.message = false;
    }
  },
);
</script>

<template>
  <div
    ref="gitSection"
    class="bg-[#0a1227] px-6 py-15 text-white lg:py-20 xl:px-35 2xl:px-44"
  >
    <div class="mb-15 flex flex-col items-center text-center">
      <h2 class="sm:text4xl text-3xl lg:text-5xl">Get In Touch</h2>
      <div
        class="mt-4 h-1 w-1/5 bg-linear-to-r from-[#6499ff] via-[#8385ff] to-[#ac4bff] lg:w-1/10"
      ></div>
      <p class="mt-4">
        I'm always open to discussing new projects, creative ideas, or
        opportunities to be part of your <br class="hidden md:block" />vision.
      </p>
    </div>

    <!-- LET'S TALK -->
    <div class="gap-10 md:flex">
      <!-- CONTAINER 1 -->
      <div class="flex flex-col md:w-1/2">
        <h3 class="text-2xl">Let's talk</h3>
        <div class="mt-6 flex flex-col gap-8">
          <div class="flex gap-4">
            <div class="flex items-center rounded-xl bg-[#112141] p-3">
              <img
                src="/icon/icons8-email-100-blue.png"
                alt=""
                class="size-6"
              />
            </div>

            <div>
              <h3 class="font-bold">Email</h3>
              <p class="text-slate-400">mogajiyetunde9772@gmail</p>
            </div>
          </div>

          <div class="flex gap-4">
            <div class="flex items-center rounded-xl bg-[#112141] p-3">
              <img src="/icon/icons8-location-100.png" alt="" class="size-6" />
            </div>
            <div>
              <h3 class="font-bold">Location</h3>
              <p class="text-slate-400">Lagos, Nigeria</p>
            </div>
          </div>
        </div>
      </div>

      <!-- CONTAINER 2 -->
      <div class="flex flex-col max-lg:flex-1 max-md:mt-12 md:w-1/2">
        <!-- NAME -->
        <div class="relative mb-6">
          <label for="name" class="mb-2 block text-base">Name</label>
          <input
            v-model="formData.name"
            type="email"
            @input="clearError('name')"
            placeholder="Your name"
            :class="[
              'w-full rounded-xl border bg-[#1d293d] px-4 py-3 text-base font-[350] transition-all duration-200 placeholder:text-slate-400 focus:border focus:border-[#2b80ff] focus:outline-none',
              ,
              animateBorder.name
                ? 'border-animate-blue'
                : errors.name
                  ? 'border-[#2b80ff]'
                  : 'border-[#314158] focus:border-[#2b80ff]',
            ]"
          />

          <!--NAME ERRORMESSAGE -->
          <transition name="error-pop">
            <div
              v-if="errors.name"
              :key="errors.nameKey"
              class="absolute -bottom-13 left-1/2 z-50 -translate-x-1/2 lg:-bottom-21"
            >
              <div
                class="flex items-center gap-2 rounded-lg bg-[#3b3b3b] px-4 py-3 shadow-2xl"
              >
                <span
                  class="flex h-6 w-6 items-center justify-center rounded bg-orange-500 text-sm font-bold text-white"
                  >!</span
                >
                <span
                  class="text-sm whitespace-nowrap text-white lg:text-base"
                  >{{ errors.name }}</span
                >
              </div>
            </div>
          </transition>
        </div>

        <!-- EMAIL -->
        <div class="relative mb-6">
          <label for="email" class="mb-2 block text-base">Email</label>
          <input
            v-model="formData.email"
            type="email"
            name=""
            @input="clearError('email')"
            id=""
            placeholder="your.email@example.com"
            :class="[
              'sm:pu-4 w-full rounded-xl border bg-[#1d293d] px-4 py-3 text-base font-[350] transition-all duration-200 placeholder:text-slate-400 focus:border focus:border-[#2b80ff] focus:outline-none',
              ,
              animateBorder.email
                ? 'border-animate-blue'
                : errors.email
                  ? 'border-[#2b80ff]'
                  : 'border-[#314158] focus:border-[#2b80ff]',
            ]"
          />

          <!--EMAIL ERRORMESSAGE -->
          <transition name="error-pop">
            <div
              v-if="errors.email"
              :key="errors.emailKey"
              class="absolute -bottom-13 left-1/2 z-50 -translate-x-1/2 lg:-bottom-21"
            >
              <div
                class="flex items-center gap-2 rounded-lg bg-[#3b3b3b] px-4 py-3 shadow-2xl"
              >
                <span
                  class="flex h-6 w-6 items-center justify-center rounded bg-orange-500 text-sm font-bold text-white"
                  >!</span
                >
                <span
                  class="text-sm whitespace-nowrap text-white lg:text-base"
                  >{{ errors.email }}</span
                >
              </div>
            </div>
          </transition>
        </div>

        <!--MESSAGE -->
        <div class="relative mb-6 flex flex-col md:mb-8">
          <label for="email" class="mb-2 block text-base">Message</label>
          <textarea
            v-model="formData.message"
            name=""
            id=""
            @input="clearError('message')"
            rows="5"
            placeholder="Tell me about your project..."
            :class="[
              'overrflow-hidden custom-scrollbar size-full resize-none rounded-xl border bg-[#1d293d] px-4 pt-4 text-base font-[350] transition-all duration-200 placeholder:text-slate-400 focus:border focus:border-[#2b80ff] focus:outline-none',
              animateBorder.message
                ? 'border-animate-blue'
                : errors.message
                  ? 'border-[#2b80ff]'
                  : 'border-[#314158] focus:border-[#2b80ff]',
            ]"
          ></textarea>

          <!-- MESSAGE ERROR MESSAGE -->
          <transition name="error-pop">
            <div
              v-if="errors.message"
              :key="errors.messageKey"
              class="absolute -bottom-14 left-1/2 z-50 -translate-x-1/2"
            >
              <div
                class="flex items-center gap-2 rounded-lg bg-[#3b3b3b] px-4 py-3 shadow-2xl"
              >
                <span
                  class="flex h-6 w-6 items-center justify-center rounded bg-orange-500 text-sm font-bold text-white"
                  >!</span
                >
                <span
                  class="text-sm whitespace-nowrap text-white lg:text-base"
                  >{{ errors.message }}</span
                >
              </div>
            </div>
          </transition>
        </div>

        <!-- SEND BTN -->
        <button
          @click="handleSubmit"
          class="flex cursor-pointer items-center justify-center gap-2 rounded-xl bg-[#2b7fff] py-4 transition-colors hover:bg-[#155dfc]"
        >
          <img src="/icon/icons8-send-100.png" alt="" class="size-5" />
          <h3>Send Message</h3>
        </button>
      </div>
    </div>
  </div>
</template>
<style scoped>
.custom-scrollbar::-webkit-scrollbar-thumb:hover {
  background: #6a7d92; /* Lighter on hover */
  background-clip: padding-box;
}

/* Firefox */
.custom-scrollbar {
  scrollbar-color: #5b6b7f rgba(91, 107, 127, 0.2);
}

.error-pop-enter-active,
.error-pop-leave-active {
  transition:
    opacity 0.15s ease,
    transform 0.15s ease;
}

.error-pop-enter-from,
.error-pop-leave-to {
  opacity: 0;
  transform: scale(0.95);
}

.error-pop-enter-to,
.error-pop-leave-from {
  opacity: 1;
  transform: scale(1);
}

.border-animate-blue {
  animation: borderFlash 0.2s ease-out forwards;
}

@keyframes borderFlash {
  0% {
    border-color: #314158; /* Grey */
  }
  100% {
    border-color: #2b80ff; /* Blue */
  }
}
</style>
