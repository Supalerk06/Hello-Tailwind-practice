<script setup>
defineProps([
  "name",
  "profileimg",
  "background",
  "subheading",
  "followers",
  "following",
  "projects",
  "IG",
  "facebook",
  "linkedin"
])
</script>

<template>
  <div class="bg-gray-200 shadow-lg rounded-2xl min-w-[320px] overflow-hidden text-center">
    
    <!-- Background -->
    <div
      class="relative min-h-32 bg-cover bg-center"
      :style="{ backgroundImage: `url(${background})` }"
    >
      <!-- Profile image -->
      <img
        :src="profileimg"
        alt="profile"
        class="absolute top-[50%] left-1/2 transform -translate-x-1/2
               w-32 h-32 rounded-full object-cover border-4 border-white"
      />
    </div>

    <!-- Name -->
    <div class="px-6 pt-20 pb-6">
      <h1 class="font-bold text-gray-800 text-2xl mb-2">
        {{ name }}
      </h1>
      <h3 class="text-gray-600 text-lg">
        {{ subheading }}
      </h3>
    </div>

    <div class="flex items-center justify-center gap-1 mb-2">
        <a :href="facebook" class="rounded-2xl p-1 hover:bg-gray-300 hover:scale-110 duration-500" target="_blank">
          <img src="https://www.svgrepo.com/show/503338/facebook.svg" class="max-w-11 max-h-11" alt="">
        </a>
        <a :href=IG class="rounded-2xl p-1 hover:bg-gray-300 hover:scale-110 duration-500" target="_blank">
          <img src="https://www.svgrepo.com/show/521711/instagram.svg" class="max-w-11 max-h-11"  alt="">
        </a> 
        <a :href="linkedin" class="rounded-2xl p-1 hover:bg-gray-300 hover:scale-110 duration-500" target="_blank">
          <img src="https://www.svgrepo.com/show/473701/linkedin.svg" class="max-w-11 max-h-11" alt="">
        </a>
    </div>



    <hr class="border-gray-300">
    <!-- Stats -->
    <div class="flex justify-around py-6">
      <div>
        <h2 class="text-gray-600 text-sm">Followers</h2>
        <p class="font-bold text-gray-600 text-2xl">
          {{ followers }}
        </p>
      </div>
      <div>
        <h2 class="text-gray-600 text-sm">Following</h2>
        <p class="font-bold text-gray-600 text-2xl">
          {{ following }}
        </p>
      </div>
      <div>
        <h2 class="text-gray-600 text-sm">Projects</h2>
        <p class="font-bold text-gray-600 text-2xl">
          {{ projects }}
        </p>
      </div>
    </div>

  </div>

</template>
