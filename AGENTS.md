# AGENTS.md — adri-app-react (Portfolio Personal)

## Descripción

Web personal/portfolio de Adri. Diseño minimalista con efectos visuales (Three.js y animaciones CSS). Secciones: Home, Formación, Proyectos, Recursos.

## Stack

- **Frontend:** React 19 + TypeScript + Vite
- **Animaciones:** clases CSS de `src/styles/global.css` y Three.js (WaveEffect). Framer Motion está instalado, pero sin usar
- **Routing:** React Router v7
- **Estilos:** CSS Modules
- **Despliegue:** Cloudflare Pages, proyecto `adri-app-react`. Un push a `main` lanza `.github/workflows/deploy.yml` y publica; si Actions no arranca, a mano. `wrangler.jsonc` no interviene en `pages deploy`

## Comandos

```bash
npm run dev        # Servidor local Vite
npm run build      # Build producción
npm run lint       # ESLint
npx wrangler pages deploy dist --project-name=adri-app-react --branch=main  # Publicar en producción, tras el build
```

## Estructura

```
public/                # Minijuegos y presentaciones HTML independientes (tabu, ruleta, figueroa…)
src/
  main.tsx             # Monta <App />
  App.tsx              # Router, rutas y Layout
  components/
    Layout.tsx         # Shell con navegación
    Logo.tsx           # Logo SVG
    WaveEffect.tsx     # Efecto Three.js en background
  pages/
    Home.tsx           # Landing con presentación
    Formacion.tsx      # Formación académica
    Proyectos.tsx      # Portfolio de proyectos
    Recursos.tsx       # Recursos útiles
  styles/              # Estilos globales
```

## Convenciones

- CSS Modules (`*.module.css`) para cada componente/página
- Diseño siguiendo `adri-style` (minimalista, tema dual, Inter, espaciado generoso)
- Animaciones sutiles con las clases CSS existentes (`animate-fade-in-up`, `animate-delay-*`)
- Three.js solo para el efecto de fondo (WaveEffect), no para contenido interactivo
- Mobile-first responsive
- No regenerar `CLAUDE.md` con `autoskills`: las instrucciones viven en este archivo
