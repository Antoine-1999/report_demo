<template>
  <div id="app">
    <ReportConfig />
  </div>
</template>

<script>
import ReportConfig from './components/ReportConfig.vue'

export default {
  name: 'App',
  components: {
    ReportConfig
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  height: 100%;
  width: 100%;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  height: 100%;
  width: 100%;
}

#app {
  height: 100%;
  width: 100%;
}
</style>
