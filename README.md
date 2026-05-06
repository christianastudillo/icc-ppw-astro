#  Astro Campus

Proyecto desarrollado como parte de la asignatura **Programación y Plataformas Web**, enfocado en el aprendizaje progresivo del framework Astro para el desarrollo web moderno.

---

##  Descripción

**Astro Campus** es un proyecto base que se irá construyendo por módulos a lo largo del curso. En este repositorio se desarrollan las primeras dos prácticas, donde se configura el entorno de trabajo y se implementan los fundamentos principales de Astro.

El objetivo es comprender cómo funciona Astro desde cero, aplicando conceptos como estructura de archivos, componentes reutilizables, props tipados y renderizado dinámico.

---

##  Tecnologías utilizadas

* Astro
* Node.js
* pnpm
* TypeScript
* HTML + CSS

---

##  Instalación y ejecución

### 1. Instalar dependencias

```bash
pnpm install
```

---

### 2. Ejecutar en modo desarrollo

```bash
pnpm dev
```

Abrir en el navegador:

```
http://localhost:4321
```

---

### 3. Build de producción

```bash
pnpm build
pnpm preview
```

---

#  Práctica 01: Instalación y Configuración

##  Objetivo

Configurar el entorno de desarrollo y crear el proyecto base en Astro, verificando que todo funcione correctamente en modo desarrollo y producción.

---

##  Actividades realizadas

* Instalación y verificación de Node.js y pnpm
* Creación del proyecto con Astro CLI
* Configuración inicial del archivo `astro.config.mjs`
* Creación de la página principal (`index.astro`)
* Ejecución del servidor local
* Generación del build de producción

---

##  Evidencias

###  Creación del proyecto

![Instalación](assets/01-instalacion.png)

---

###  Información del entorno

![Astro Info](assets/01-astro-info.png)

---

###  Sitio en ejecución

![Localhost](assets/01-localhost.png)

---

###  Build de producción

![Build](assets/01-build.png)

---

#  Práctica 02: Fundamentos de Astro

##  Objetivo

Comprender la estructura de los archivos `.astro` y aplicar conceptos clave como componentes reutilizables, props tipados y renderizado dinámico.

---

##  Actividades realizadas

* Creación del componente `RecursoCard.astro`
* Uso de props tipados en componentes
* Integración del componente en la página principal
* Creación de la página `about.astro`
* Implementación de renderizado dinámico con `.map()`
* Uso de renderizado condicional
* Manejo de variables de entorno (modo desarrollo / producción)

---

##  Funcionalidades implementadas

* Visualización de recursos mediante tarjetas reutilizables
* Sección de herramientas generada dinámicamente
* Página "Acerca de" con información del proyecto y equipo
* Navegación entre páginas
* Mensajes condicionales según el entorno de ejecución

---

##  Evidencias

###  Página principal con recursos y herramientas

![Index](assets/02-index.png)

---

###  Página Acerca de

![About](assets/02-about.png)

---

###  Validación del proyecto

![Check](assets/02-check.png)

---

##  Estado del proyecto

✔ Proyecto funcional en entorno de desarrollo
✔ Navegación entre páginas operativa
✔ Componentes reutilizables implementados
✔ Renderizado dinámico funcionando correctamente
✔ Build de producción generado sin errores

---


