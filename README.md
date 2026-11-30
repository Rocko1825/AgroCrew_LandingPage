# AgroCrew · Landing page

Landing de AgroCrew hecha con **Angular 22** y **Angular Material 22**.

## Sobre el proyecto

**AgroCrew** es una plataforma web, desarrollada por estudiantes de Ingeniería de Sistemas de Información de la UPC
(curso Arquitectura de Aplicaciones Web, 2026-20), que ayuda a pequeños productores agrícolas del Perú a decidir
qué cultivar. Cruza datos públicos de suelo (MIDAGRI), riesgo hídrico (ANA) y clima (Open-Meteo) para cada predio y
entrega una lista de cultivos compatibles, con una explicación en lenguaje sencillo y alertas de riesgo hídrico.
Las recomendaciones son referenciales y no reemplazan a un ingeniero agrónomo.

El proyecto tiene tres partes:

| Parte | Descripción | Repositorio |
|---|---|---|
| Landing page (este repositorio) | Sitio público que presenta la propuesta de valor, el equipo y los enlaces a la app y a la API | [AgroCrew_LandingPage](https://github.com/Rocko1825/AgroCrew_LandingPage) |
| Aplicación web | Interfaz en Angular para productores, asesores y administradores | [AgroCrew_FrontEnd](https://github.com/Rocko1825/AgroCrew_FrontEnd) |
| Backend | API REST en Spring Boot desplegada en AWS | [Agrocrew-backend](https://github.com/jorize04/Agrocrew-backend) |

## Equipo y usuarios de GitHub

Cada integrante trabaja con su propio usuario de GitHub, de modo que sus commits se ven con su nombre de usuario en la pestaña **Commits** del repositorio.

| Integrante | Usuario GitHub | Qué hizo |
|---|---|---|
| Adrian Eduardo Estrada Ochoa | `Eduarslost` | Botón para volver arriba. |
| Axel Yerico De La Cruz Huamán | `Axlyeri` | Cabecera, pie, página de inicio, términos y condiciones, tema claro/oscuro e idiomas. |
| Ronaldo Torres Lizana | `Rocko6944` | Configuración inicial, tipografía, colores y logo. |

## Comandos

```bash
npm install        # solo la primera vez
npm start          # servidor de desarrollo en http://localhost:4200
npm run build      # build de producción en dist/agrocrew-landing-material/browser
```

Para desplegar en Netlify, publica la carpeta `dist/agrocrew-landing-material/browser`.
El archivo `public/_redirects` hace que cualquier ruta cargue `index.html`.

## Estructura

```
src/
  environments/entorno.ts      Enlaces externos (app, Swagger, repositorios)
  styles.scss                  Tema de Angular Material + colores de la marca
  _theme-colors.scss           Paletas generadas con `ng generate @angular/material:theme-color`
  app/
    core/i18n.ts               Traducciones ES → EN y pipe `t`
    core/iconos.ts             Íconos SVG registrados en MatIconRegistry
    core/tema.service.ts       Modo claro / oscuro
    core/titulo.strategy.ts    Título de la pestaña traducido
    layout/cabecera.*          mat-toolbar, mat-menu (móvil), matTooltip
    layout/pie.*               Pie de página
    paginas/inicio/*           Portada y secciones
    paginas/terminos/*         Términos y condiciones (mat-nav-list como índice)
    shared/topografia.ts       Mapa de curvas de nivel del hero
```

## Componentes de Angular Material usados

`mat-toolbar`, `mat-button` / `mat-flat-button` / `mat-stroked-button` / `mat-icon-button`,
`mat-icon`, `mat-menu`, `matTooltip`, `mat-card`, `mat-chip-set`, `mat-progress-bar`,
`mat-divider`, `mat-tab-group`, `mat-list`, `mat-nav-list`.

## Idioma y tema

Se guardan en `localStorage` con las mismas claves que la app web
(`agrocrew.idioma` y `agrocrew.tema`), así que la preferencia se mantiene al pasar a la app.
Para agregar un texto traducible, úsalo en la plantilla con `{{ 'Texto en español' | t }}`
y agrega su traducción en `src/app/core/i18n.ts`.
