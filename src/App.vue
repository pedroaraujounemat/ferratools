<template>
  <div>
    <Header />
    <Hero />
    <Features />
    <ToolsGrid />
    <Footer />
  </div>
</template>

<script>
import Header from './components/Header.vue'
import Hero from './components/Hero.vue'
import Features from './components/Features.vue'
import ToolsGrid from './components/ToolsGrid.vue'
import Footer from './components/Footer.vue'

export default {
  components: { Header, Hero, Features, ToolsGrid, Footer }
}
</script>
