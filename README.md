# 🎨 Arte y Difusión — Portafolio de Eventos

Sitio web de la comunidad **Arte y Difusión** (1KW) que presenta sus proyectos y eventos: murales escolares, eventos de boxeo y colaboraciones.

## ✨ Contenido del sitio

- **Nuestros Proyectos:** lista de eventos con su estado:
  - **COMUNIDAD ARTE Y DIFUSIÓN — Murales Escolares, México se pinta** (Terminado)
  - **CHINTOLOLO 2026 — Evento de boxeo** (Terminado)
  - **COLABORACIONES**
- Secciones de galería, participantes, patrocinadores, premios, calendario y videos de entrenamientos.
- Integración con videos de TikTok.

## 🛠️ Tecnologías

- **Framework:** Astro 6.3.7
- **Lenguaje:** Astro / HTML / CSS / JavaScript
- **Node.js:** 22.12.0 o superior
- Sin dependencias adicionales.

## 📋 Requisitos

- Node.js 22.12.0 o superior
- npm

## 🚀 Instalación y ejecución

```bash
# Clona el repositorio
git clone https://github.com/Bernrevill22/pagweb1kw.git
cd pagweb1kw

# Instala las dependencias
npm install

# Servidor de desarrollo (http://localhost:4321)
npm run dev

# Compila el sitio para producción (salida en ./dist/)
npm run build

# Previsualiza la versión compilada
npm run preview
```

## 📁 Estructura del proyecto

```
├── public/            # Imágenes de portada y recursos
├── src/
│   ├── components/    # Hero, HeroCampeon, Avances, Bardas, Calendario,
│   │                  # GaleriaCollage, Participantes, Patrocinadores,
│   │                  # Premios, TikTokVideo, VideoPrincipal, Footer, etc.
│   ├── layouts/       # Layout.astro
│   └── pages/         # index, black-magic, campeon-chintolo, colaboraciones
├── astro.config.mjs
└── package.json
```

## 👤 Autor

**Bernardo Hernández Bernal** — Ingeniero en Sistemas Computacionales

- GitHub: https://github.com/Bernrevill22
