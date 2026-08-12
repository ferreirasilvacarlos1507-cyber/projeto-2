<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Aprimorando Interfaces Digitais</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <header>
    <div class="logo">UI/UX Design</div>
    <button id="theme-toggle">Alternar Tema</button>
  </header>

  <main class="hero">
    <section class="content">
      <h1>transforme seu modelo de moto</h1>
      <p>Transforme sua moto dos sonhos.</p>
      <a href="#saiba-mais" class="btn-primary">Explorar motos</a>
    </section>
  </main>

  <section id="saiba-mais" class="cards-container">
    <div class="card">
      <h3>1. motos do sonhos titan 160</h3>
      <p>Garante seu conforto é uma moto boa para andar no dia a dia e viagens.</p>
    </div>
    <div class="card">
      <h3>2. moto dos sonhos titan 150</h3>
      <p>é uma moto resistente forte e boa para se comprar.</p>
    </div>
    <div class="card">
      <h3>3. moto dos sonhos titan 125</h3>
      <p>é a melhor moto para montar para racha para quem gosta.</p>
    </div>
  </section>

  <script src="script.js"></script>
</body>
</html>
* Variáveis para controle de temas */
:root {
  --bg-color: #f4f6f9;
  --text-color: #1a1d20;
  --card-bg: #ffffff;
  --accent-color: #0066ff;
  --border-color: #e0e0e0;
}

body.dark-mode {
  --bg-color: #121214;
  --text-color: #f0f2f5;
  --card-bg: #202024;
  --accent-color: #388bfd;
  --border-color: #323238;
}

/* Reset básico */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  transition: background-color 0.3s, color 0.3s;
}

body {
  background-color: var(--bg-color);
  color: var(--text-color);
  line-height: 1.6;
}

/* Cabeçalho */
header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.5rem 2rem;
  max-width: 1200px;
  margin: 0 auto;
}

.logo {
  font-weight: bold;
  font-size: 1.2rem;
  color: var(--accent-color);
}

#theme-toggle {
  background: transparent;
  border: 1px solid var(--border-color);
  color: var(--text-color);
  padding: 0.5rem 1rem;
  border-radius: 8px;
  cursor: pointer;
}

#theme-toggle:hover {
  border-color: var(--accent-color);
}

/* Hero Section */
.hero {
  text-align: center;
  padding: 4rem 1rem;
  max-width: 800px;
  margin: 0 auto;
}

.hero h1 {
  font-size: 2.5rem;
  margin-bottom: 1rem;
}

.hero p {
  font-size: 1.1rem;
  margin-bottom: 2rem;
  opacity: 0.9;
}

.btn-primary {
  display: inline-block;
  background-color: var(--accent-color);
  color: #fff;
  padding: 0.8rem 1.5rem;
  border-radius: 6px;
  text-decoration: none;
  font-weight: 600;
  transition: transform 0.2s, opacity 0.2s;
}

.btn-primary:hover {
  transform: translateY(-2px);
  opacity: 0.9;
}

/* Cards Section */
.cards-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1.5rem;
  max-width: 1200px;
  margin: 2rem auto;
  padding: 0 1rem;
}

.card {
  background-color: var(--card-bg);
  padding: 1.5rem;
  border-radius: 8px;
  border: 1px solid var(--border-color);
}

.card h3 {
  margin-bottom: 0.5rem;
  color: var(--accent-color);
}
// Função para alternar o tema escuro/claro
themeToggleBtn.addEventListener('click', () => {
  document.body.classList.toggle('dark-mode');
  
  // Atualiza o texto do botão de acordo com o tema ativo
  if (document.body.classList.contains('dark-mode')) {
    themeToggleBtn.textContent = 'Modo Claro';
  } else {
    themeToggleBtn.textContent = 'Modo Escuro';
  }
});
