<template>
  <Box>
    <template #header>Make an Offer</template>
    <div>
      <form>
        <input v-model.number="form.amount" type="text" class="input" />
        <input v-model.number="form.amount" type="range" :min="min" :max="max" step="10000" class="mt-2 w-full h-4 bg-gray-200 rounded-lg appearance-none cursor-pointer dark:bg-gray-700" />

        <button type="submit" class="btn-outline w-full mt-2 text-sm">Make an Offer</button>
      </form>
    </div>
  </Box>
</template>

<script setup>
import { useForm } from '@inertiajs/vue3'
import Box from '@/Components/UI/Box'

</script>