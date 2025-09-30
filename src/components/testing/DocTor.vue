<script setup lang="ts">
import { ref } from 'vue'
import BookingForm from './BookingForm.vue'
import DoctorCard from './DoctorCard.vue'

const selectedDoctor = ref('')

const doctors = ref([
  {
    id: 1,
    name: 'Dr. John Doe',
    specialization: 'Cardiology',
    fee: 500,
    image: 'src/assets/man.jpg',
    rating: 4.5,
  },
  {
    id: 2,
    name: 'Dr. Jane Smith',
    specialization: 'Orthopedics',
    fee: 600,
    image: 'src/assets/man.jpg',
    rating: 4.2,
  },
  {
    id: 3,
    name: 'Dr. Michael Johnson',
    specialization: 'Neurology',
    fee: 700,
    image: 'src/assets/man.jpg',
    rating: 4.8,
  },
])

function handleBook(doctor: any) {
  selectedDoctor.value = doctor.name
}

function onBooked(payload: any) {
  alert(`Booking successful for ${payload.name} with ${payload.doctor} on ${payload.date}`)
}
</script>

<template>
  <div class="container">
    <h1>Our Specialists</h1>

    <div class="row mb-4">
      <div class="col-12">
        <BookingForm :prefillDoctor="selectedDoctor" @booked="onBooked" />
      </div>
    </div>

    <hr />

    <div class="row">
      <div class="col-md-4 mb-3" v-for="doctor in doctors" :key="doctor.id">
        <DoctorCard :doctor="doctor" @book="handleBook" />
      </div>
    </div>
  </div>
</template>
