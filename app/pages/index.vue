<script lang="ts" setup>
  definePageMeta({
      layout: 'dashboard',
  })

  function changeLayout() {
    setPageLayout('default')
  }
</script>

<template>
  <div>
    <h1>Welcome to the Home Page</h1>
    <p>This is the main content of the index page.</p>
    <button @click="changeLayout">Change Layout to Default</button>
  </div>
</template>