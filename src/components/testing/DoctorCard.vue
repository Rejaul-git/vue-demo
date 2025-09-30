<template>
  <div class="card" style="width: 18rem">
    <img :src="doctor.image" class="card-img-top" alt="Doctor image" />
    <div class="card-body">
      <h5 class="card-title">{{ doctor.name }}</h5>
      <p class="card-text">{{ doctor.specialization }}</p>
      <p class="card-text">Fee: {{ doctor.fee }}</p>
      <p class="card-text">Rating: {{ doctor.rating }}</p>
      <button class="btn btn-primary" @click="bookDoctor">Book</button>
    </div>
  </div>
</template>

<script setup lang="ts">
const props = defineProps({
  doctor: {
    type: Object,
    required: true,
  },
})
const emit = defineEmits(['book'])
const bookDoctor = () => emit('book', props.doctor)
</script>
