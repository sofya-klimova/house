<script setup>
import { watch, ref, onMounted } from 'vue'
import axios from 'axios'
import Header from './components/Header.vue'
import BannerPromo from './components/BannerPromo.vue'
import CardList from './components/CardList.vue'
import Banner from './components/Banner.vue'
import AboutUs from './components/AboutUs.vue'
import Footer from './components/Footer.vue'
import Filters from './components/Filters.vue'
const items = ref([])
const selectedCountry = ref(null)
function shuffleArray(items) {
  return items
    .map((item) => ({ item, sort: Math.random() }))
    .sort((a, b) => a.sort - b.sort)
    .map(({ item }) => item)
}

const fetchItems = async () => {
  try {
    const params = {}
    if (selectedCountry.value) {
      params.madeIn = selectedCountry.value
    }

    const { data } = await axios.get('https://0b7a86159d70e7db.mokky.dev/items', {
      params,
    })

    const randomized = shuffleArray(data).slice(0, 6)
    items.value = randomized.map((obj) => ({
      ...obj,
      isAdded: false,
    }))
  } catch (err) {
    console.log(err)
  }
}

watch(selectedCountry, async () => {
  await fetchItems()
})

onMounted(async () => {
  await fetchItems()
})
</script>

<template>
  <div class="wrapper">
    <Header />
    <main>
      <div class="section-container">
        <BannerPromo />
        <section class="itemsCards">
          <Filters v-model="selectedCountry" />
          <CardList :items="items" />
        </section>
      </div>
      <Banner />
      <div class="section-container">
        <AboutUs />
      </div>
    </main>
    <Footer />
  </div>
</template>
<style lang="scss"></style>
