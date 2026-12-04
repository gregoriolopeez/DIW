# La Trastienda · UD4

Prototipo web móvil de una librería de segunda mano, desarrollado para la Unidad Didáctica 4 de Diseño de Interfaces Web (2º DAW).

## Estructura del proyecto

```text
trastienda-ud4/
├── index.html          # Página de inicio (Novedades y Recomendados)
├── carrito.html        # Página de la cesta de compra
├── css/
│   └── estilos.css     # Hoja de estilos principal (CSS puro y design tokens)
├── img/                # Recursos gráficos
├── CLAUDE.md           # Reglas y convenciones del proyecto
└── README.md           # Documentación del proyecto
```

## Tecnologías y convenciones

- **HTML5 semántico**: estructura basada en `<header>`, `<main>`, `<section>`, `<article>` y `<nav>`.
- **CSS puro**: todos los estilos se encuentran en `css/estilos.css`, sin frameworks ni librerías externas.
- **Design Tokens**: variables CSS declaradas en `:root` y utilizadas mediante `var()`.
- **Tipografía**: fuentes *Inter* y *Plus Jakarta Sans* (Google Fonts), sin unidades `px` en tamaños de fuente y con `line-height` sin unidad.
- **Diseño móvil**: contenedor de `393px` centrado, con flujo vertical en las secciones (sin Flexbox ni Grid hasta el Bloque 4.3).

## Cómo visualizarlo

Abre `index.html` directamente en tu navegador web o utiliza una extensión de servidor local (como *Live Server* en VS Code) para previsualizar el proyecto.

> **Nota:** Todos los títulos, autores y precios mostrados en esta demo son ficticios.
