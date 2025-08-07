<script setup>
import { defineProps, defineEmits } from 'vue'

const props = defineProps({
  modelValue: String,
})

const emit = defineEmits(['update:modelValue'])

const updateValue = (event) => {
  emit('update:modelValue', event.target.value)
}
</script>
<template>
  <div class="info">
    <h1 class="info__title">Репродукции</h1>

    <form class="radio-buttons" @change="updateValue">
      <input type="radio" id="fr" name="group1" value="fr" :checked="modelValue === 'fr'" />
      <label for="fr"><span>Франция</span></label>

      <input type="radio" id="ger" name="group1" value="ger" :checked="modelValue === 'ger'" />
      <label for="ger"><span>Германия</span></label>

      <input type="radio" id="en" name="group1" value="en" :checked="modelValue === 'en'" />
      <label for="en"><span>Англия</span></label>
    </form>
  </div>
</template>
<style lang="scss">
.radio-buttons {
  width: 100%;
  display: flex;
  justify-content: flex-end;
  flex-wrap: wrap;
  gap: 32px;
  @media (max-width: 780px) {
    gap: 20px;
    justify-content: start;
  }
  input[type='radio'] {
    display: none;
  }
  input[type='radio']:checked + label {
    background-color: var(--dark-green);
    border: none;
    span {
      color: var(--almost-white);
    }
  }
}
</style>
