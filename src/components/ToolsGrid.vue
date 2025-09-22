<template>
  <section id="tools" class="tools">
    <h2>🧰 Ferramentas</h2>
    <div class="grid">
      <div class="tool-card" v-for="tool in tools" :key="tool.name">
        <h3>{{ tool.name }}</h3>
        <p>{{ tool.desc }}</p>
        <button>Em breve</button>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  data() {
    return {
      tools: [
        { name: "Conversor PNG ⇆ JPG", desc: "Converta imagens facilmente entre formatos." },
        { name: "MP4 ⇆ MP3", desc: "Extraia áudio de vídeos ou converta músicas." },
        { name: "PDF ⇆ Word", desc: "Edite seus documentos com praticidade." },
        { name: "Cortar Vídeo", desc: "Selecione trechos de forma rápida." },
        { name: "Aumentar Volume", desc: "Potencialize o áudio dos seus arquivos." },
        { name: "Marca d'água", desc: "Proteja suas imagens com logotipo." }
      ]
    }
  }
}
</script>

<style scoped>
.tools h2 {
  text-align: center;
  margin-bottom: 2rem;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1.5rem;
}

.tool-card {
  background: var(--white);
  padding: 1.5rem;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
  text-align: center;
  transition: transform 0.3s;
}

.tool-card:hover {
  transform: translateY(-5px);
}

.tool-card h3 {
  margin-bottom: 0.5rem;
  color: var(--primary);
}
</style>
