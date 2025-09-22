<template>
  <header class="header">
    <div class="logo">⚡ FerraTools</div>
    <nav>
      <a href="#features">Funcionalidades</a>
      <a href="#tools">Ferramentas</a>
      <a href="#about">Sobre</a>
    </nav>
  </header>
</template>

<style scoped>
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 2rem;
  background: var(--secondary);
  color: var(--white);
  position: sticky;
  top: 0;
  z-index: 50;
  box-shadow: 0 2px 10px rgba(0,0,0,0.2);
}

.logo {
  font-size: 1.6rem;
  font-weight: bold;
  color: var(--accent);
}

nav a {
  margin-left: 1.5rem;
  color: var(--white);
  font-weight: 500;
  text-decoration: none;
  transition: 0.3s;
}

nav a:hover {
  color: var(--accent);
}
</style>
