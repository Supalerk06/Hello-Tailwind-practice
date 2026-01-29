<script setup>

import ProfileCard from "./assets/components/ProfileCard.vue";
import PoomProfileImg from "../public/img/profile/PoomProfile.jpg"
import LuckyProfileImg from "../public/img/profile/LuckyProfile.jpg"
import MixProfileImg from "../public/img/profile/MixProfile.jpg"
import bg1Img from "../public/img/bg/bg1.jpg"
import bg2Img from "../public/img/bg/bg2.jpg"
import bg3Img from "../public/img/bg/bg3.png"

</script>

<template>
  <div
  class="flex flex-col py-4 md:flex-row
         items-center justify-center
         gap-8 min-h-screen
         bg-gradient-to-br from-green-400 to-sky-400"
>
  <ProfileCard
    name="Jackapong Karapinvong"
    :profileimg="LuckyProfileImg"
    :background="bg3Img"
    subheading="Cat Lover"
    followers="134"
    following="122"
    projects="1M"
    IG="https://www.instagram.com/lucky_.05._/"
    facebook="https://www.facebook.com/jackrapong.kornpinwong"
    linkedin=""
  />

  <ProfileCard
    name="Supalerk Kamolnetr"
    :profileimg="PoomProfileImg"
    :background="bg2Img"
    subheading="SIT30,KMUTT"
    followers="434"
    following="2.1K"
    projects="12"
    IG="https://www.instagram.com/_spkpoom/"
    facebook="https://www.facebook.com/supalerk.kamolnetr"
    linkedin=""
  />

  <ProfileCard
    name="Natthasith Boonheng"
    :profileimg="MixProfileImg"
    :background="bg1Img"
    subheading="BKK,KMUTT"
    followers="700"
    following="441"
    projects="1.2K"
    IG="https://www.instagram.com/mix_nsth_/"
    facebook="https://www.facebook.com/natthasith.boonheng.1"
    linkedin=""
  />
  </div>
</template>

<style scoped>
</style>