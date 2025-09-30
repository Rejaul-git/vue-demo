<script setup lang="ts">
import { reactive, watch } from 'vue'

const props = defineProps({
  prefillDoctor: {
    type: String,
    default: '',
  },
})
const emit = defineEmits(['booked'])

const form = reactive({
  name: '',
  phone: '',
  doctor: '',
  date: '',
  notes: '',
})

const errors = reactive({
  name: '',
  phone: '',
  doctor: '',
  date: '',
  notes: '',
})

// Watch parent prop to prefill doctor
watch(
  () => props.prefillDoctor,
  (nv) => {
    if (nv) form.doctor = nv
  },
)

function validate() {
  errors.name = form.name ? '' : 'Name is required'
  errors.phone = form.phone ? '' : 'Phone is required'
  errors.doctor = form.doctor ? '' : 'Doctor is required'
  errors.date = form.date ? '' : 'Date is required'
  errors.notes = form.notes ? '' : 'Notes is required'
  return !errors.name && !errors.phone && !errors.doctor && !errors.date && !errors.notes
}

function submit() {
  if (!validate()) return
  emit('booked', { ...form })
  form.name = form.phone = form.doctor = form.date = form.notes = ''
}
</script>

<template>
  <div class="container">
    <form @submit.prevent="submit" class="row g-3">
      <div class="col-12">
        <input type="text" v-model="form.name" class="form-control" placeholder="Name" />
        <div v-if="errors.name" class="text-danger small mt-1">{{ errors.name }}</div>
      </div>
      <div class="col-12">
        <input type="text" v-model="form.phone" class="form-control" placeholder="Phone" />
        <div v-if="errors.phone" class="text-danger small mt-1">{{ errors.phone }}</div>
      </div>
      <div class="col-12">
        <input type="text" v-model="form.doctor" class="form-control" placeholder="Doctor" />
        <div v-if="errors.doctor" class="text-danger small mt-1">{{ errors.doctor }}</div>
      </div>
      <div class="col-12">
        <input type="date" v-model="form.date" class="form-control" placeholder="Date" />
        <div v-if="errors.date" class="text-danger small mt-1">{{ errors.date }}</div>
      </div>
      <div class="col-12">
        <textarea v-model="form.notes" class="form-control" placeholder="Notes"></textarea>
        <div v-if="errors.notes" class="text-danger small mt-1">{{ errors.notes }}</div>
      </div>
      <div class="col-12">
        <button type="submit" class="btn btn-primary w-100">Book</button>
      </div>
    </form>
  </div>
</template>
