<template>
  <q-page class="q-pa-md">
    <div class="q-gutter-md" style="max-width: 400px">
      <q-input filled v-model="name" label="Your name" />
      <q-input filled type="email" v-model="email" label="Your email" />
      <q-input filled type="password" v-model="password" label="Password" />
      <q-btn label="Submit" color="primary" @click="submitForm" />
    </div>
  </q-page>
</template>

<script setup>
import { ref } from 'vue'

const name = ref('')
const email = ref('')
const password = ref('')

function submitForm() {
  console.log('Name:', name.value)
  console.log('Email:', email.value)
  console.log('Password:', password.value)
}
</script>