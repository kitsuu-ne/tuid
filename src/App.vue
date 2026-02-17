<template>
  <v-app>
    <v-main class="pa-6">
      <div class="mx-auto text-center pb-2">
        <h1 class="text-title-medium">Unique Identifier Generator</h1>
        <p class="text-body-medium mt-n2">Generate unique, human-friendly IDs for any use cases.</p>
      </div>
      <tuid-gen-card></tuid-gen-card>
    </v-main>
  </v-app>
</template>

<script setup lang="ts">
import TuidGenCard from './components/tuidGenCard.vue';

</script>
