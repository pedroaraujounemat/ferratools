<template>
  <section id="features" class="features">
    <h2>✨ Diferenciais do FerraTools</h2>
    <div class="features-grid">
      <div v-for="f in feats" :key="f" class="card">
        {{ f }}
      </div>
    </div>
  </section>
</template>

<script>
export default {
  data() {
    return {
      feats: [
        "✔️ Centralização: tudo em um só site",
        "✔️ Interface simples e amigável",
        "✔️ Acessível em qualquer dispositivo",
        "✔️ Velocidade e praticidade",
        "✔️ 100% gratuito"
      ]
    }
  }
}
</script>

<style scoped>
.features h2 {
  text-align: center;
  margin-bottom: 2rem;
}

.features-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1.5rem;
}

.card {
  background: var(--white);
  padding: 1.5rem;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.08);
  text-align: center;
  font-weight: 500;
  transition: transform 0.3s;
}

.card:hover {
  transform: translateY(-5px);
}
</style>
