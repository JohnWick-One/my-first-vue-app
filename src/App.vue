<template>
  <div>
    <h1>我的第一个Vue应用 - {{ student.name }}</h1>
  </div>
</template>

<script>
export default {
  data() {
    return {
      student: {
        name: "32605150635张开豪"
      }
    }
  }
}
</script>

<style>
#app {
  text-align: center;
  color: red;
}
</style>
