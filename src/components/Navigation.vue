<template>
    <nav>
        <router-link to="/">Home</router-link>
        <router-link to="/about">About</router-link>
    </nav>
</template>
<style scoped>
nav {
  background-color: #333;
  color: white;
  padding: 1rem;
}
nav a {
  color: white;
  text-decoration: none;
  margin: 0 1rem;
}
nav a:hover {
  text-decoration: underline;
}
</style>
