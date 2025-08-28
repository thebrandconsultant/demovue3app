<template>
  <div style="background-color: #333; padding: 10px; border-radius: 20px; color: #fff; text-align: center;" class="user-profile">
    <h2>{{ user.name }}</h2>
    <p>Email: {{ user.email }}</p>
  </div>
</template>

<script>
export default {
  name: 'UserProfile',
  data() {
    return {
      user: { name: 'John Doe', email: 'john@example.com' }
    }
  }
}
</script>