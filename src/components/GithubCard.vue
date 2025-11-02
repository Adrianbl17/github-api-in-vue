<script setup>
import {ref, onMounted} from "vue";

const props = defineProps({
  username: {
    type: String,
    required: true
  }
})

let user = ref();

onMounted(() => {
  fetch(`https://api.github.com/users/${props.username}`)
      .then(response => response.json())

      .then(data => {
        user.value = data;

      })
})


</script>

<template>
  <div class="card card-side bg-base-100 shadow-sm" v-if="user">
    <figure class="p-4">
      <img
          :src="user.avatar_url"
          alt="Github avatar"
          class="w-32 h-32 rounded-full object-cover"/>
    </figure>
    <div class="card-body">
      <h2 class="card-title">{{user.name}}</h2>
      <p>
        <strong>Followers {{user.followers}}</strong>
        <br />
        <strong>Followers {{user.following}}</strong>
      </p>
      <div class="card-actions justify-end">
        <a :href="user.html_url" class="btn btn-primary">View profile</a>
      </div>
    </div>
  </div>
</template>

<style scoped>

</style>