<script setup lang="ts">
  import {ref} from 'vue'

  //数据
  let person = ref('魈宝')
</script>

<template>
  <div>
    <h2>父组件</h2>
    原神角色: {{ person }}
  </div>
</template>

<style scoped>

</style>
