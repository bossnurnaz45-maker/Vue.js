<template>
  <div class="ad-slide">
    <h2>{{ title }}</h2>
    <p>{{ text }}</p>
  </div>
</template>

<script>
export default {
  props: {
    title: String,
    text: String
  }
};
</script>

<style scoped>
.ad-slide {
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.07);
  padding: 32px;
  text-align: center;
}
h2 {
  margin-bottom: 16px;
  color: #3498db;
}
p {
  color: #333;
  font-size: 1.2em;
}
</style>
