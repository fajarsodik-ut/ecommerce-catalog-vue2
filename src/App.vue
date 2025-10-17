<template>
  <div class="page-wrapper">
    <header class="app-header">
      <div class="container header-inner">
        <div class="header-content">
          <h1 class="app-title">Toko Fashion</h1>
          <p class="header-subtitle">Temukan Gaya Anda</p>
        </div>
      </div>
    </header>

    <main class="container main">
      <ProductCard />
    </main>

    <footer class="app-footer">
      <div class="footer-content">
        <span>© {{ currentYear }} Fajar Sodik · Rakamin Core Initiative VIX Front End · </span>
        <a href="https://www.rakamin.com/virtual-internship-experience/task/front-end-developer-core-insiative/34784" target="_blank" rel="noopener noreferrer">Program Link</a>
        <span> · </span>
        <a href="https://github.com/fajarsodik-ut" target="_blank" rel="noopener noreferrer">GitHub</a>
      </div>
    </footer>
  </div>
</template>

<script>
import ProductCard from './components/ProductCard.vue'
import './assets/style/product-styles.css'

export default {
  name: 'App',
  components: { ProductCard },
  data() {
    return { currentYear: new Date().getFullYear() };
  }
}
</script>

<style>
#app {
  font-family: Inter, system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, "Apple Color Emoji", "Segoe UI Emoji";
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  min-height: 100vh;
}
.page-wrapper {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}
.container { max-width: 1100px; margin: 0 auto; padding: 0 1.25rem; }
.main { 
  padding: 1.5rem 0 2rem;
  flex: 1;
}
.app-header { 
  position: sticky; 
  top: 0; 
  z-index: 10; 
  backdrop-filter: saturate(180%) blur(12px); 
  background: linear-gradient(180deg, 
    rgba(var(--sand-4-rgb), 0.95),
    rgba(var(--sand-2-rgb), 0.92)
  );
  border-bottom: 1px solid rgba(var(--sand-1-rgb), 0.2);
  box-shadow: 
    0 4px 6px rgba(var(--sand-1-rgb), 0.1),
    0 10px 25px rgba(var(--sand-1-rgb), 0.1);
  transition: background-color 300ms ease, border-color 300ms ease, box-shadow 300ms ease;
}
.header-inner { 
  display: flex; 
  align-items: center; 
  justify-content: center; 
  min-height: 70px; 
  text-align: center;
  padding: 0.5rem 0;
}
.app-title { 
  margin: 0; 
  font-size: 1.8rem; 
  text-align: center;
  font-weight: 700;
  background: linear-gradient(135deg, var(--men-primary) 0%, var(--women-primary) 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  position: relative;
  letter-spacing: -0.02em;
}
.header-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.25rem;
}
.header-subtitle {
  margin: 0;
  font-size: 0.95rem;
  color: rgba(0,0,0,0.6);
  font-weight: 500;
  letter-spacing: 0.05em;
  text-transform: uppercase;
}
.app-footer {
  padding: 12px 0;
  background-color: rgba(0,0,0,0.02);
  border-top: 1px solid rgba(0,0,0,0.06);
  margin-top: auto;
  width: 100%;
  transition: background-color 300ms ease, border-color 300ms ease;
}
.footer-content {
  text-align: center;
  font-size: 0.75rem;
  color: rgba(0,0,0,0.7);
}
.footer-content {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 4px;
}
.footer-content a {
  color: var(--men-primary, #1F3A5F);
  text-decoration: none;
  transition: color 200ms ease;
  white-space: nowrap;
}
.footer-content a:hover {
  color: var(--women-primary, #E91E63);
  text-decoration: underline;
}
</style>
