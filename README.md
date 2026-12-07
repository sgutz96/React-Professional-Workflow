# React Professional Workflow

Este repositorio contiene los materiales, ejercicios prácticos y guías del curso **React Professional Workflow**, enfocado en el desarrollo de aplicaciones web y móviles modernas con **React**. El programa lleva al estudiante desde su primera aplicación web con React y Vite, publicada en Vercel, hasta aplicaciones web y móviles que consumen servicios externos (librerías creativas, APIs y bases de datos en la nube) y, finalmente, a prácticas profesionales de arquitectura por *features*, rendimiento, tipado con TypeScript, pruebas automáticas y autenticación.

A lo largo de las 16 semanas se construye un único proyecto integrador que evoluciona en cada corte académico, permitiendo aplicar cada tema sobre una aplicación real y escalable en lugar de ejercicios aislados.

---

## Contenido

1. [Objetivo y resultados de aprendizaje](#objetivo-y-resultados-de-aprendizaje)
2. [Tecnología del curso](#tecnología-del-curso)
3. [Proyectos integradores por corte](#proyectos-integradores-por-corte)
4. [Cortes y evaluación](#cortes-y-evaluación)
5. [Lista completa de clases](#lista-completa-de-clases)
6. [Primer corte: semanas 01 a 06 (30%)](#primer-corte-semanas-01-a-06-30)
7. [Segundo corte: semanas 07 a 11 (30%)](#segundo-corte-semanas-07-a-11-30)
8. [Tercer corte: semanas 12 a 16 (40%)](#tercer-corte-semanas-12-a-16-40)
9. [Bibliografía](#bibliografía)
10. [Estructura del repositorio](#estructura-del-repositorio)
11. [Requisitos](#requisitos)
12. [Instalación](#instalación)

---

## Objetivo y resultados de aprendizaje

### Objetivo general
Formar al estudiante en el flujo profesional de diseño, desarrollo, estructuración, optimización y despliegue de aplicaciones web y móviles con React, integrando sistemas de diseño, librerías visuales, servicios externos, tipado estático y pruebas automatizadas.

### Resultados de aprendizaje (RA)
Al finalizar el curso, el estudiante estará en capacidad de:

- **RA1 — Fundamentos, UI y despliegue web:** Construir aplicaciones web multipágina con React y Vite a partir de sistemas de diseño en Figma, gestionando componentes, `props`, estado local, formularios controlados, rutas y despliegue continuo en Vercel.
- **RA2 — Servicios externos, ecosistema creativo y desarrollo móvil:** Integrar APIs RESTful, hooks personalizados, librerías visuales (D3, Three.js, p5.js) y bases de datos en la nube con Supabase, extendiendo la solución al entorno móvil con React Native y Expo.
- **RA3 — Arquitectura, rendimiento y calidad profesional:** Escalar aplicaciones mediante estado global y arquitectura por *features*, optimizar el renderizado, migrar el código a TypeScript con pruebas unitarias/de componentes e implementar gestión de datos remotos con TanStack Query y autenticación.

---

## Tecnología del curso

- **Core web y empaquetado:** React, Vite, JSX, React Router, CSS Modules y variables CSS.
- **Ecosistema visual y creativo (perfil Multimedia):** Integración con diseños de Figma, D3, Three.js (React Three Fiber) y p5.js.
- **Servicios externos y backend como servicio (BaaS):** Fetch API, variables de entorno, Supabase (PostgreSQL, Auth y Storage) y TanStack Query.
- **Desarrollo móvil:** React Native, Expo, Expo Go y Expo Router / React Navigation.
- **Arquitectura, calidad y despliegue:** Context + `useReducer`, Zustand, TypeScript, Vitest, Testing Library, React Developer Tools Profiler, Git/GitHub y Vercel.

---

## Proyectos integradores por corte

El eje práctico del curso es un **Catálogo interactivo de películas** que permite explorar títulos, buscar y filtrar, consultar detalles, marcar favoritos y valorarlos con estrellas. El proyecto evoluciona en tres hitos principales:

| Corte | Semanas | Proyecto integrador: hito y entregables |
|-------|---------|----------------------------------------|
| **Primer corte** | 01 a 06 | **Aplicación web con React y Vite:** catálogo multipágina (inicio, detalle y favoritos) construido a partir de un sistema de diseño propio, con buscador, filtros por género y año, estados vacíos, valoración con estrellas y despliegue continuo en Vercel. |
| **Segundo corte** | 07 a 11 | **Web y móvil conectadas a servicios externos:** consumo de API pública de películas con estados de carga y error, hooks personalizados, visualizaciones creativas con D3, Three.js o p5.js, persistencia en la nube con Supabase y aplicación móvil en React Native con Expo conectada al mismo backend. |
| **Tercer corte** | 12 a 16 | **Producto profesional escalable:** reorganización con estado global (Context/Zustand) y arquitectura por *features*, optimización de rendimiento (`memo`, `lazy`, `ErrorBoundary`), migración a TypeScript, suite de pruebas con Vitest y Testing Library, sincronización con TanStack Query, autenticación de usuarios con Supabase Auth y despliegue final web y móvil. |

---

## Cortes y evaluación

| Corte | Semanas | Enfoque | Peso en la nota final |
|-------|---------|---------|-----------------------|
| Primer corte | 01 a 06 | Apps web con React y Vite, build y despliegue en Vercel | 30% |
| Segundo corte | 07 a 11 | Apps web y móviles con servicios externos: librerías, APIs y bases de datos | 30% |
| Tercer corte | 12 a 16 | React avanzado: arquitectura, rendimiento, TypeScript, pruebas y autenticación | 40% |

El tercer corte concentra el mayor porcentaje (40%) porque consolida la integración completa de todas las herramientas y buenas prácticas del curso en la entrega final y su sustentación.

---

## Lista completa de clases

| Semana / Clase | Tema principal | Corte |
|----------------|----------------|-------|
| 01 | Entorno, Vite y primera app en React | Primero (30%) |
| 02 | Componentes y props | Primero (30%) |
| 03 | Estado y eventos con `useState` | Primero (30%) |
| 04 | Estilos y sistema de diseño en React | Primero (30%) |
| 05 | Listas, renderizado condicional y formularios | Primero (30%) |
| 06 | Rutas, build y despliegue en Vercel | Primero (30%) |
| 07 | Efectos y consumo de APIs | Segundo (30%) |
| 08 | Librerías externas y hooks personalizados | Segundo (30%) |
| 09 | Bases de datos en la nube con Supabase | Segundo (30%) |
| 10 | Introducción a React Native con Expo | Segundo (30%) |
| 11 | App móvil conectada a servicios externos | Segundo (30%) |
| 12 | Estado global y arquitectura por features | Tercero (40%) |
| 13 | Rendimiento y patrones avanzados | Tercero (40%) |
| 14 | TypeScript y pruebas | Tercero (40%) |
| 15 | Datos del servidor y autenticación | Tercero (40%) |
| 16 | Integración final y despliegue | Tercero (40%) |

---

## Primer corte: semanas 01 a 06 (30%)

Objetivo del corte: que el estudiante cree aplicaciones web con React y Vite, aplicando fundamentos de diseño y despliegue continuo en Vercel.

### Semana 01. Entorno, Vite y primera app en React

- **Qué es:** sesión de arranque. Se instala Node.js, se crea un proyecto con Vite, se recorre la estructura de carpetas y se introduce JSX. Se configura Git y GitHub, y se hace un primer despliegue sencillo en Vercel.
- **Cómo es:** práctica guiada. Cada estudiante crea su proyecto, lo modifica, lo sube a un repositorio y obtiene una dirección pública desde el primer día.
- **Para qué sirve:** conocer desde el inicio el ciclo completo (código, repositorio, publicación) quita el miedo al despliegue y motiva al estudiante. Además, deja listo el entorno que se usará todo el curso.
- **Entregable:** proyecto con Vite publicado en Vercel y repositorio en GitHub.

### Semana 02. Componentes y props

- **Qué es:** la idea central de React: construir interfaces con componentes. Se trabaja la creación de componentes funcionales, la composición y el paso de datos mediante `props`.
- **Cómo es:** se toma un diseño hecho en Figma y se descompone en componentes: tarjeta de película, encabezado, barra de búsqueda y pie de página.
- **Para qué sirve:** conecta los conocimientos previos de diseño y Figma con la forma de pensar en React, y crea el hábito de dividir una interfaz en piezas reutilizables.
- **Entregable:** catálogo con datos estáticos construido con componentes que reciben `props`.

### Semana 03. Estado y eventos con `useState`

- **Qué es:** gestión del estado de un componente con `useState` y manejo de eventos (`onClick`, `onChange`).
- **Cómo es:** se añaden elementos interactivos al catálogo: botón de favorito, contador y buscador por texto.
- **Para qué sirve:** es lo que hace que la interfaz reaccione al usuario, marcando la diferencia frente a la manipulación directa del DOM en JavaScript tradicional.
- **Entregable:** catálogo con favoritos y búsqueda por texto funcionales.

### Semana 04. Estilos y sistema de diseño en React

- **Qué es:** formas de aplicar estilos en un proyecto React: CSS Modules, variables CSS y organización de estilos. Se define un sistema de diseño propio con colores, tipografías y espaciados tomados de Figma.
- **Cómo es:** el estudiante traduce sus decisiones de diseño a variables y estilos reutilizables, y hace la interfaz responsiva.
- **Para qué sirve:** garantiza coherencia visual, evita estilos repetidos y aprovecha los fundamentos de diseño visual y UX.
- **Entregable:** catálogo con sistema de diseño propio, responsivo para móvil y escritorio.

### Semana 05. Listas, renderizado condicional y formularios

- **Qué es:** renderizado de listas con `map` y `key`, renderizado condicional, y formularios con componentes controlados.
- **Cómo es:** el catálogo se genera a partir de una colección de datos, con filtros por género y año, estados vacíos y un formulario para valorar una película con estrellas.
- **Para qué sirve:** casi toda aplicación muestra colecciones de datos y recibe información del usuario; esta semana cubre ambos casos con las prácticas recomendadas.
- **Entregable:** catálogo con filtros, estados vacíos y valoración con estrellas.

### Semana 06. Rutas, build y despliegue en Vercel

- **Qué es:** navegación entre páginas con React Router, generación del build de producción con Vite, variables de entorno y despliegue continuo en Vercel desde GitHub.
- **Cómo es:** la aplicación se divide en páginas (inicio, detalle y favoritos), se genera el build, se revisan sus archivos y se publica. Cada cambio subido a GitHub genera un despliegue automático, con vista previa por rama.
- **Para qué sirve:** cierra el primer corte con una aplicación completa, navegable y publicada, consolidando el flujo profesional de entrega continua.
- **Entregable:** aplicación web multipágina desplegada en Vercel, con su repositorio y un README propio.

---

## Segundo corte: semanas 07 a 11 (30%)

Objetivo del corte: crear aplicaciones web y móviles con React que consuman servicios externos: librerías creativas, APIs y bases de datos en la nube.

### Semana 07. Efectos y consumo de APIs

- **Qué es:** efectos secundarios con `useEffect`, consumo de APIs REST con `fetch`, manejo de estados de carga y error, y uso seguro de claves mediante variables de entorno.
- **Cómo es:** el catálogo deja de usar datos locales y pasa a leer películas de una API pública, con indicadores de carga y mensajes claros cuando algo falla.
- **Para qué sirve:** es el paso de una aplicación de práctica a una con datos reales, y enseña a diseñar la interfaz pensando en la latencia y posibles fallos de red.
- **Entregable:** catálogo alimentado desde una API, con estados de carga y error, desplegado en Vercel.

### Semana 08. Librerías externas y hooks personalizados

- **Qué es:** integración de librerías de terceros en React y creación de hooks personalizados para reutilizar lógica. Se trabaja la integración de librerías creativas: D3 para gráficas, Three.js (con React Three Fiber) para una escena 3D y p5.js para una pieza generativa.
- **Cómo es:** se crean hooks propios (por ejemplo, para consultar la API o manejar favoritos) y se añade al proyecto una visualización con D3, como la distribución de valoraciones, y un elemento visual con Three.js o p5.js.
- **Para qué sirve:** muestra cómo combinar React con el ecosistema de librerías visuales y cómo encapsular lógica reutilizable sin duplicar código.
- **Entregable:** hooks propios en el proyecto y al menos una visualización creativa integrada.

### Semana 09. Bases de datos en la nube con Supabase

- **Qué es:** uso de una base de datos en la nube como servicio. Se trabaja Supabase (base de datos PostgreSQL, autenticación y almacenamiento) desde React con su librería cliente. Firebase se menciona como alternativa.
- **Cómo es:** los favoritos y las valoraciones dejan de vivir en el navegador y se guardan en tablas de la base de datos, con operaciones de crear, leer, actualizar y eliminar (CRUD).
- **Para qué sirve:** permite que los datos persistan, se compartan entre dispositivos y no dependan de un servidor propio.
- **Entregable:** favoritos y valoraciones guardados en una base de datos en la nube.

### Semana 10. Introducción a React Native con Expo

- **Qué es:** introducción al desarrollo móvil con React Native y Expo. Se presentan los componentes nativos (`View`, `Text`, `Image`, `FlatList`), los estilos con `StyleSheet` y la ejecución de la app en el teléfono con Expo Go.
- **Cómo es:** se crea el proyecto móvil, se reutilizan los conceptos de componentes, props y estado ya aprendidos en la web, y se construye la pantalla principal del catálogo móvil.
- **Para qué sirve:** demuestra cómo el modelo mental de React se traslada al desarrollo móvil nativo, identificando las diferencias clave en componentes y estilizado frente a la web.
- **Entregable:** pantalla principal del catálogo ejecutándose en un teléfono con Expo Go.

### Semana 11. App móvil conectada a servicios externos

- **Qué es:** navegación en la app móvil (Expo Router o React Navigation) y conexión de la app con los mismos servicios que usa la web: la API de películas y la base de datos de Supabase.
- **Cómo es:** la app móvil muestra el catálogo, el detalle y los favoritos con los mismos datos que la versión web. Se reutiliza la lógica común (consultas y hooks) y se analiza qué cambia entre web y móvil.
- **Para qué sirve:** cierra el segundo corte con una solución multiplataforma (web + móvil) sobre un backend compartido.
- **Entregable:** app móvil funcional conectada a la API y a la base de datos, junto a la versión web actualizada.

---

## Tercer corte: semanas 12 a 16 (40%)

Objetivo del corte: llevar el proyecto a un estándar profesional, con una arquitectura modular, código tipado y probado, optimización de rendimiento y autenticación de usuarios.

### Semana 12. Estado global y arquitectura por features

- **Qué es:** gestión del estado compartido con Context y `useReducer`, y con una librería ligera como Zustand. Organización del proyecto por funcionalidades (*features*) en lugar de por tipo de archivo.
- **Cómo es:** se reorganiza el proyecto: el estado de favoritos y de filtros pasa a un almacén global y las carpetas se agrupan por funcionalidad (catálogo, favoritos, perfil).
- **Para qué sirve:** evita el *prop drilling* en árboles profundos de componentes y establece una estructura de carpetas escalable y fácil de mantener.
- **Entregable:** proyecto reorganizado con estado global y estructura por *features*, con una descripción breve de su arquitectura.

### Semana 13. Rendimiento y patrones avanzados

- **Qué es:** optimización con `React.memo`, `useMemo` y `useCallback`; carga diferida con `lazy` y `Suspense`; análisis con el Profiler. Patrones avanzados: composición de componentes, portales y límites de error (`ErrorBoundary`).
- **Cómo es:** se mide el rendimiento de la aplicación, se identifican renderizados innecesarios y se aplican optimizaciones de forma medida. También se añaden modales con portales y una pantalla de recuperación ante errores.
- **Para qué sirve:** enseña a optimizar con evidencia (midiendo antes de intervenir) y a construir componentes resilientes, especialmente crítico al integrar escenas 3D con Three.js y gráficas con D3.
- **Entregable:** reporte breve de mejoras de rendimiento y componentes con patrones avanzados aplicados.

### Semana 14. TypeScript y pruebas

- **Qué es:** introducción a TypeScript aplicado a React (tipado de props, estado, hooks y respuestas de la API) y pruebas automáticas con Vitest y Testing Library.
- **Cómo es:** se migra de forma gradual el proyecto a TypeScript y se escriben pruebas para los componentes y los hooks más importantes.
- **Para qué sirve:** el tipado estático previene errores en tiempo de desarrollo y las pruebas automatizadas brindan seguridad al refactorizar o escalar el código.
- **Entregable:** proyecto migrado a TypeScript y un conjunto de pruebas que se ejecutan con un solo comando.

### Semana 15. Datos del servidor y autenticación

- **Qué es:** gestión avanzada de datos remotos con TanStack Query (caché, reintentos, actualizaciones optimistas) y autenticación de usuarios con Supabase Auth, incluyendo rutas protegidas.
- **Cómo es:** se reemplazan las consultas manuales por TanStack Query y se añade registro e inicio de sesión. Cada usuario ve y guarda sus propios favoritos.
- **Para qué sirve:** transforma un prototipo en un producto multiusuario con sincronización inteligente de caché, respuesta optimista y control de acceso.
- **Entregable:** aplicación con inicio de sesión, rutas protegidas y favoritos por usuario.

### Semana 16. Integración final y despliegue

- **Qué es:** cierre del proyecto. Se integran las piezas del curso, se revisa la calidad del código, se automatiza la verificación (pruebas y build) antes de cada despliegue y se publica la versión final. La app móvil se compila con Expo para generar un instalable.
- **Cómo es:** cada estudiante prepara su versión final, la despliega en Vercel, genera su versión móvil y la sustenta.
- **Para qué sirve:** completa el ciclo de ingeniería de producto, desde el diseño inicial hasta una aplicación web en producción y una app móvil compilada.
- **Entregable:** aplicación web final en Vercel, app móvil compilada, repositorio documentado y sustentación.

---

## Bibliografía

### Documentación oficial y guías técnicas
- **React Official Documentation:** [https://react.dev/](https://react.dev/) — Referencia oficial sobre componentes, hooks, renderizado, rendimiento y patrones modernos.
- **Vite Documentation:** [https://vite.dev/guide/](https://vite.dev/guide/) — Guía de configuración, variables de entorno y empaquetado para producción.
- **TypeScript Handbook & React TypeScript Cheatsheet:** [https://www.typescriptlang.org/docs/](https://www.typescriptlang.org/docs/) y [https://react-typescript-cheatsheet.netlify.app/](https://react-typescript-cheatsheet.netlify.app/).
- **TanStack Query Documentation:** [https://tanstack.com/query/latest](https://tanstack.com/query/latest) — Gestión de estado asíncrono, caché y actualizaciones optimistas.
- **Supabase Documentation:** [https://supabase.com/docs](https://supabase.com/docs) — PostgreSQL en la nube, cliente JavaScript y autenticación.
- **Expo & React Native Documentation:** [https://docs.expo.dev/](https://docs.expo.dev/) — Desarrollo móvil multiplataforma, navegación y compilación.

### Libros y recursos recomendados
- Wieruch, R. (2024). *The Road to React: Your journey to master plain yet pragmatic React.js*.
- Banks, A., & Porcello, E. (2020). *Learning React: Modern Patterns for Developing React Apps* (2.ª ed.). O'Reilly Media.
- Tejas, K. (2024). *Fluent React: Build Fast, Performant, and Intuitive Web Applications*. O'Reilly Media.
- Documentación de apoyo complementario: [Vitest](https://vitest.dev/), [Testing Library](https://testing-library.com/), [React Three Fiber](https://r3f.docs.pmnd.rs/) y [D3.js](https://d3js.org/).

---

## Estructura del repositorio

El repositorio está organizado en carpetas, una por clase/semana:

```text
React-Professional-Workflow/
├── clase-01-entorno-vite/
├── clase-02-componentes-props/
├── clase-03-estado-eventos/
├── clase-04-estilos-sistema-diseno/
├── clase-05-listas-formularios/
├── clase-06-rutas-despliegue-vercel/
├── clase-07-efectos-apis/
├── clase-08-librerias-hooks/
├── clase-09-supabase/
├── clase-10-react-native-expo/
├── clase-11-app-movil-servicios/
├── clase-12-estado-global-arquitectura/
├── clase-13-rendimiento-patrones/
├── clase-14-typescript-pruebas/
├── clase-15-datos-servidor-autenticacion/
└── clase-16-integracion-final/
```

Cada carpeta contiene el código de la sesión, los ejercicios propuestos y, cuando aplica, la solución de referencia.

---

## Requisitos

- **Node.js:** versión LTS actual (20 o superior) y `npm`.
- **Git y cuenta de GitHub** para control de versiones.
- **Cuenta gratuita en Vercel** para despliegue continuo.
- **Cuenta gratuita en Supabase** para base de datos y autenticación (desde la semana 09).
- **Cuenta gratuita en Expo** y la aplicación **Expo Go** instalada en el dispositivo móvil (desde la semana 10).
- **Editor recomendado:** VS Code con las extensiones de ESLint y Prettier.
- **Navegador:** Chrome o Firefox con DevTools y la extensión **React Developer Tools**.

Para verificar que el entorno local está listo, ejecuta:

```bash
node --version
npm --version
git --version
```

---

## Instalación

Para comenzar a trabajar con el código, sigue estos pasos:

1. Clona este repositorio:

   ```bash
   git clone https://github.com/sgutz96/React-Professional-Workflow.git
   ```

2. Entra en la carpeta de la clase que quieras ejecutar:

   ```bash
   cd React-Professional-Workflow/clase-01-entorno-vite
   ```

3. Instala las dependencias:

   ```bash
   npm install
   ```

4. Ejecuta el proyecto web en modo desarrollo:

   ```bash
   npm run dev
   ```

5. Para las clases móviles (semanas 10 y 11), inicia el proyecto con Expo y escanea el código QR con Expo Go:

   ```bash
   npx expo start
   ```
