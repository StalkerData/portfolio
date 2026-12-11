# 🌐 Marlon Duque — Portafolio Profesional & Landing Page

Sitio web personal y portafolio interactivo desarrollado con **Svelte 5** (Runes mode), **Tailwind CSS v4** y **SvelteKit**, optimizado para despliegues estáticos de alto rendimiento en **Cloudflare Pages**.

Diseñado bajo una estética oscura de inspiración táctica y post-tecnológica, con enfoque en accesibilidad, alto contraste y responsividad total.

---

## 🛠️ Stack Tecnológico

* **Framework:** [SvelteKit](https://svelte.dev/) (v3) en modo **Svelte 5** (uso estricto de Runes: `$state`, `$props`).
* **Estilos:** [Tailwind CSS](https://tailwindcss.com/) (v4) con paleta personalizada de alto contraste.
* **Lenguaje:** TypeScript.
* **Empaquetador & Servidor:** [Vite](https://vitejs.dev/) (v8).
* **Gestor de Paquetes:** [pnpm](https://pnpm.io/).
* **Adaptador de Despliegue:** `@sveltejs/adapter-static` (Generación de Sitio Estático - SSG).
* **Hosting:** Cloudflare Pages (Edge Network / CDN global).

---

## 📁 Estructura del Proyecto

```text
portfolio/
├── src/
│   ├── routes/
│   │   ├── +layout.svelte   # Layout global y contenedor de estilos
│   │   ├── +layout.ts       # Configuración SSG (prerender = true)
│   │   ├── +page.svelte     # Vista principal de la Landing Page
│   │   └── layout.css       # Importación base de Tailwind CSS v4
├── static/
│   ├── avatar.jpg           # Fotografía / Avatar de perfil optimizado
│   ├── CV.pdf               # Currículum Vitae descargable en PDF
│   └── robots.txt           # Directivas SEO básicas
├── vite.config.ts           # Configuración de Vite, Runes y Adapter-Static
├── tsconfig.json            # Configuración de TypeScript
└── package.json
```

---

## 🚀 Entorno de Desarrollo Local

### Requisitos previos
* [Node.js](https://nodejs.org/) (versión 18+ o superior recomendada)
* [pnpm](https://pnpm.io/)

### 1. Clonar el repositorio
```bash
git clone git@github.com:StalkerData/portfolio.git
cd portfolio
```

### 2. Instalar dependencias
```bash
pnpm install
```

### 3. Iniciar servidor de desarrollo
```bash
pnpm run dev --open
```
El sitio se abrirá automáticamente en `http://localhost:5173`.

### 4. Compilación estática para producción
Para generar los archivos estáticos listos para producción:
```bash
pnpm run build
```
Los archivos optimizados (HTML, CSS, JS planos) se escribirán en la carpeta `/build`.

---

## 👨‍💻 Autor

* **Marlon Duque Torrado** — Estudiante de Ingeniería de Sistemas (9.° Semestre)
* **GitHub:** [@StalkerData](https://github.com/StalkerData)
* **Enfoque:** Backend con Java / Spring Boot & Ciencia de Datos con Python

---

## 📄 Licencia

Este proyecto está bajo la Licencia [MIT](LICENSE).
