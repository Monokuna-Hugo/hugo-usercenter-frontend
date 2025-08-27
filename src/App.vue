<script setup lang="ts">
import BasicLayout from '@/layouts/BasicLayout.vue'
import { useLoginUserScore } from '@/store/user.ts'

const loginUserStore = useLoginUserScore();
loginUserStore.fetchLoginUser();
</script>

<template>
  <div id="app">
    <BasicLayout/>
  </div>
</template>

<style scoped>
#app{

}
</style>
