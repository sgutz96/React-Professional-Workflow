# Desarrollo con React - Curso Multimedia

Este repositorio contiene los materiales y ejercicios del curso de React. El curso lleva al estudiante desde su primera aplicación web con React y Vite, publicada en Vercel, hasta aplicaciones web y móviles que consumen servicios externos (librerías, APIs y bases de datos) y, finalmente, a prácticas avanzadas de arquitectura, rendimiento, tipado y pruebas.

A lo largo de las 16 clases se construye un único proyecto integrador que crece clase a clase, de modo que cada tema se aplica sobre una aplicación real y no sobre ejercicios aislados.

---

## Contenido

1. [Punto de partida de los estudiantes](#punto-de-partida-de-los-estudiantes)
2. [Proyecto integrador](#proyecto-integrador)
3. [Cortes y evaluación](#cortes-y-evaluación)
4. [Lista completa de clases](#lista-completa-de-clases)
5. [Primer corte: clases 01 a 06](#primer-corte-clases-01-a-06-30)
6. [Segundo corte: clases 07 a 11](#segundo-corte-clases-07-a-11-30)
7. [Tercer corte: clases 12 a 16](#tercer-corte-clases-12-a-16-40)
8. [Temas complementarios](#temas-complementarios)
9. [Estructura del repositorio](#estructura-del-repositorio)
10. [Requisitos](#requisitos)
11. [Instalación](#instalación)

---

## Punto de partida de los estudiantes

El curso asume que el estudiante ya domina los siguientes temas, por lo que no se enseñan desde cero:

- HTML, CSS y JavaScript
- Figma y fundamentos de UX
- Conceptos de diseño
- Librerías creativas: p5.js, Canvas JS, Three.js y D3

Estos conocimientos no quedan al margen: el curso los reutiliza dentro de React. Los diseños de Figma se convierten en componentes, los conceptos de diseño se traducen en un sistema de estilos propio, y p5.js, Three.js y D3 se integran como piezas visuales de la aplicación.

---

## Proyecto integrador

**Catálogo interactivo de películas.** Aplicación que permite explorar un catálogo, buscar y filtrar títulos, ver el detalle de cada uno, marcar favoritos y valorarlos con estrellas.

El proyecto evoluciona durante el curso:

| Corte | Clases | Resultado |
|-------|--------|-----------|
| Primer corte | 01 a 06 | Aplicación web con React y Vite: catálogo, buscador, filtros, detalle y favoritos, publicada en Vercel |
| Segundo corte | 07 a 11 | Versión web y versión móvil que consumen una API de películas y una base de datos en la nube, con visualizaciones creativas |
| Tercer corte | 12 a 16 | Versión avanzada: estado global, TypeScript, pruebas, autenticación, optimización y despliegue final |

---

## Cortes y evaluación

| Corte | Clases | Enfoque | Peso en la nota final |
|-------|--------|---------|-----------------------|
| Primer corte | 01 a 06 | Apps web con React y Vite, build y despliegue en Vercel | 30% |
| Segundo corte | 07 a 11 | Apps web y móviles con servicios externos: librerías, APIs y bases de datos | 30% |
| Tercer corte | 12 a 16 | React avanzado | 40% |

El tercer corte tiene el mayor peso porque concentra la integración de todo lo aprendido y la entrega del proyecto final.

Cada corte se evalúa con los entregables del proyecto integrador correspondientes a sus clases. El tercer corte incluye además la entrega del proyecto final completo y su sustentación.

---

## Lista completa de clases

| Clase | Tema principal | Corte |
|-------|----------------|-------|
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

## Primer corte: clases 01 a 06 (30%)

Objetivo del corte: que el estudiante cree aplicaciones web con React y Vite, y las publique en Internet mediante el build y el despliegue en Vercel.

### Clase 01. Entorno, Vite y primera app en React

- **Qué es:** sesión de arranque. Se instala Node.js, se crea un proyecto con Vite, se recorre la estructura de carpetas y se introduce JSX. Se configura Git y GitHub, y se hace un primer despliegue sencillo en Vercel.
- **Cómo es:** práctica guiada. Cada estudiante crea su proyecto, lo modifica, lo sube a un repositorio y obtiene una dirección pública desde el primer día.
- **Para qué sirve:** conocer desde el inicio el ciclo completo (código, repositorio, publicación) quita el miedo al despliegue y motiva al estudiante. Además, deja listo el entorno que se usará todo el curso.
- **Entregable:** proyecto con Vite publicado en Vercel y repositorio en GitHub.

### Clase 02. Componentes y props

- **Qué es:** la idea central de React: construir interfaces con componentes. Se trabaja la creación de componentes funcionales, la composición y el paso de datos mediante `props`.
- **Cómo es:** se toma un diseño hecho en Figma y se descompone en componentes: tarjeta de película, encabezado, barra de búsqueda y pie de página.
- **Para qué sirve:** conecta lo que el estudiante ya sabe de diseño y Figma con la forma de pensar en React, y crea el hábito de dividir una interfaz en piezas reutilizables.
- **Entregable:** catálogo con datos estáticos construido con componentes que reciben `props`.

### Clase 03. Estado y eventos con `useState`

- **Qué es:** gestión del estado de un componente con `useState` y manejo de eventos (`onClick`, `onChange`).
- **Cómo es:** se añaden elementos interactivos al catálogo: botón de favorito, contador y buscador por texto.
- **Para qué sirve:** es lo que hace que la interfaz reaccione al usuario. Marca la diferencia con el JavaScript manipulando el DOM que los estudiantes ya conocen.
- **Entregable:** catálogo con favoritos y búsqueda por texto funcionales.

### Clase 04. Estilos y sistema de diseño en React

- **Qué es:** formas de aplicar estilos en un proyecto React: CSS Modules, variables CSS y organización de estilos. Se define un sistema de diseño propio con colores, tipografías y espaciados tomados de Figma.
- **Cómo es:** el estudiante traduce sus decisiones de diseño a variables y estilos reutilizables, y hace la interfaz responsiva.
- **Para qué sirve:** garantiza coherencia visual, evita estilos repetidos y aprovecha los conceptos de diseño que el estudiante ya domina, un aspecto clave en el perfil de Multimedia.
- **Entregable:** catálogo con sistema de diseño propio, responsivo para móvil y escritorio.

### Clase 05. Listas, renderizado condicional y formularios

- **Qué es:** renderizado de listas con `map` y `key`, renderizado condicional, y formularios con componentes controlados.
- **Cómo es:** el catálogo se genera a partir de una colección de datos, con filtros por género y año, estados vacíos y un formulario para valorar una película con estrellas.
- **Para qué sirve:** casi toda aplicación muestra colecciones de datos y recibe información del usuario; esta clase cubre ambos casos con las prácticas correctas.
- **Entregable:** catálogo con filtros, estados vacíos y valoración con estrellas.

### Clase 06. Rutas, build y despliegue en Vercel

- **Qué es:** navegación entre páginas con React Router, generación del build de producción con Vite, variables de entorno y despliegue continuo en Vercel desde GitHub.
- **Cómo es:** la aplicación se divide en páginas (inicio, detalle y favoritos), se genera el build, se revisan sus archivos y se publica. Cada cambio subido a GitHub genera un despliegue automático, con vista previa por rama.
- **Para qué sirve:** cierra el primer corte con una aplicación completa, navegable y publicada, y enseña el flujo profesional de entrega que se usará hasta el final del curso.
- **Entregable:** aplicación web multipágina desplegada en Vercel, con su repositorio y un README propio.

---

## Segundo corte: clases 07 a 11 (30%)

Objetivo del corte: crear aplicaciones web y móviles con React que consuman servicios externos: librerías, APIs y bases de datos.

### Clase 07. Efectos y consumo de APIs

- **Qué es:** efectos secundarios con `useEffect`, consumo de APIs REST con `fetch`, manejo de estados de carga y error, y uso seguro de claves mediante variables de entorno.
- **Cómo es:** el catálogo deja de usar datos locales y pasa a leer películas de una API pública, con indicadores de carga y mensajes claros cuando algo falla.
- **Para qué sirve:** es el paso de una aplicación de práctica a una con datos reales, y enseña a diseñar la interfaz pensando en que la red puede fallar.
- **Entregable:** catálogo alimentado desde una API, con estados de carga y error, desplegado en Vercel.

### Clase 08. Librerías externas y hooks personalizados

- **Qué es:** integración de librerías de terceros en React y creación de hooks personalizados para reutilizar lógica. Se trabaja la integración de las librerías creativas que el estudiante ya conoce: D3 para gráficas, Three.js (con React Three Fiber) para una escena 3D y p5.js para una pieza generativa.
- **Cómo es:** se crean hooks propios (por ejemplo, para consultar la API o manejar favoritos) y se añade al proyecto una visualización con D3, como la distribución de valoraciones, y un elemento visual con Three.js o p5.js.
- **Para qué sirve:** muestra cómo combinar React con el ecosistema de librerías y cómo reutilizar lógica sin duplicar código. Conecta directamente con las habilidades del perfil de Multimedia.
- **Entregable:** hooks propios en el proyecto y al menos una visualización creativa integrada.

### Clase 09. Bases de datos en la nube con Supabase

- **Qué es:** uso de una base de datos en la nube como servicio. Se trabaja Supabase (base de datos PostgreSQL, autenticación y almacenamiento) desde React con su librería cliente. Firebase se menciona como alternativa.
- **Cómo es:** los favoritos y las valoraciones dejan de vivir en el navegador y se guardan en tablas de la base de datos, con operaciones de crear, leer, actualizar y eliminar.
- **Para qué sirve:** permite que los datos persistan, se compartan entre dispositivos y no dependan de un servidor propio. Reutiliza los conocimientos de SQL y de bases de datos del estudiante.
- **Entregable:** favoritos y valoraciones guardados en una base de datos en la nube.

### Clase 10. Introducción a React Native con Expo

- **Qué es:** introducción al desarrollo móvil con React Native y Expo. Se presentan los componentes nativos (`View`, `Text`, `Image`, `FlatList`), los estilos con `StyleSheet` y la ejecución de la app en el teléfono con Expo Go.
- **Cómo es:** se crea el proyecto móvil, se reutilizan los conceptos de componentes, props y estado ya aprendidos en la web, y se construye la pantalla principal del catálogo móvil.
- **Para qué sirve:** muestra que el conocimiento de React se traslada a las aplicaciones móviles, con diferencias claras en los componentes y los estilos respecto a la web.
- **Entregable:** pantalla principal del catálogo ejecutándose en un teléfono con Expo Go.

### Clase 11. App móvil conectada a servicios externos

- **Qué es:** navegación en la app móvil (Expo Router o React Navigation) y conexión de la app con los mismos servicios que usa la web: la API de películas y la base de datos de Supabase.
- **Cómo es:** la app móvil muestra el catálogo, el detalle y los favoritos con los mismos datos que la versión web. Se reutiliza la lógica común (consultas y hooks) y se compara qué cambia entre web y móvil.
- **Para qué sirve:** cierra el segundo corte con una solución completa de web más móvil sobre un backend compartido, que es la arquitectura habitual de un producto real.
- **Entregable:** app móvil funcional conectada a la API y a la base de datos, junto a la versión web actualizada.

---

## Tercer corte: clases 12 a 16 (40%)

Objetivo del corte: llevar el proyecto a un nivel profesional, con una arquitectura sólida, código tipado y probado, buen rendimiento y autenticación.

### Clase 12. Estado global y arquitectura por features

- **Qué es:** gestión del estado compartido con Context y `useReducer`, y con una librería como Zustand. Organización del proyecto por funcionalidades (features) en lugar de por tipo de archivo.
- **Cómo es:** se reorganiza el proyecto: el estado de favoritos y de filtros pasa a un almacén global y las carpetas se agrupan por funcionalidad (catálogo, favoritos, perfil).
- **Para qué sirve:** evita pasar datos por muchos niveles de componentes y deja un proyecto ordenado que escala sin volverse inmanejable.
- **Entregable:** proyecto reorganizado con estado global y estructura por features, con una descripción breve de su arquitectura.

### Clase 13. Rendimiento y patrones avanzados

- **Qué es:** optimización con `React.memo`, `useMemo` y `useCallback`; carga diferida con `lazy` y `Suspense`; análisis con el Profiler. Patrones avanzados: composición de componentes, portales y límites de error (`ErrorBoundary`).
- **Cómo es:** se mide el rendimiento de la aplicación, se identifican renderizados innecesarios y se aplican las optimizaciones solo donde aportan. También se añaden modales con portales y una pantalla de recuperación ante errores.
- **Para qué sirve:** enseña a optimizar con criterio, midiendo antes de cambiar, y a construir componentes flexibles y resistentes a fallos. Es especialmente útil con escenas de Three.js y visualizaciones de D3, que consumen muchos recursos.
- **Entregable:** reporte breve de mejoras de rendimiento y componentes con patrones avanzados aplicados.

### Clase 14. TypeScript y pruebas

- **Qué es:** introducción a TypeScript aplicado a React (tipado de props, estado, hooks y respuestas de la API) y pruebas automáticas con Vitest y Testing Library.
- **Cómo es:** se migra de forma gradual el proyecto a TypeScript y se escriben pruebas para los componentes y los hooks más importantes.
- **Para qué sirve:** el tipado detecta errores antes de ejecutar la aplicación y las pruebas dan confianza para cambiar el código sin romper lo que ya funciona.
- **Entregable:** proyecto migrado a TypeScript y un conjunto de pruebas que se ejecutan con un solo comando.

### Clase 15. Datos del servidor y autenticación

- **Qué es:** gestión avanzada de datos remotos con TanStack Query (caché, reintentos, actualizaciones optimistas) y autenticación de usuarios con Supabase Auth, incluyendo rutas protegidas.
- **Cómo es:** se reemplazan las consultas manuales por TanStack Query y se añade registro e inicio de sesión. Cada usuario ve y guarda sus propios favoritos.
- **Para qué sirve:** es lo que diferencia una demostración de una aplicación real: datos sincronizados, respuesta inmediata en la interfaz y contenido personalizado por usuario.
- **Entregable:** aplicación con inicio de sesión, rutas protegidas y favoritos por usuario.

### Clase 16. Integración final y despliegue

- **Qué es:** cierre del proyecto. Se integran las piezas del curso, se revisa la calidad del código, se automatiza la verificación (pruebas y build) antes de cada despliegue y se publica la versión final. La app móvil se compila con Expo para generar un instalable.
- **Cómo es:** cada estudiante prepara su versión final, la despliega en Vercel, genera su versión móvil y la presenta.
- **Para qué sirve:** cierra el ciclo completo de un producto, desde la idea hasta una aplicación web publicada y una app móvil instalable.
- **Entregable:** aplicación web final en Vercel, app móvil compilada, repositorio documentado y sustentación.

---

## Temas complementarios

Estos temas no forman parte de la secuencia principal, pero pueden trabajarse como ampliación o proyecto final:

- Next.js: renderizado en servidor y rutas por carpetas.
- Aplicaciones web progresivas (PWA).
- Animaciones con Framer Motion.
- Tailwind CSS como alternativa a CSS Modules.
- Documentación de componentes con Storybook.

---

## Estructura del repositorio

El repositorio está organizado en carpetas, una por clase:

```
curso-react/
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

Cada carpeta contiene el código de la clase, los ejercicios propuestos y, cuando aplica, la solución de referencia.

---

## Requisitos

- **Node.js:** versión LTS actual (20 o superior) y npm
- **Git y cuenta de GitHub**
- **Cuenta gratuita en Vercel** para el despliegue
- **Cuenta gratuita en Supabase** para la base de datos (desde la clase 09)
- **Cuenta gratuita en Expo** y la aplicación **Expo Go** instalada en el teléfono (desde la clase 10)
- **Editor recomendado:** VS Code con las extensiones de ESLint y Prettier
- **Navegador:** Chrome o Firefox con las herramientas de desarrollo y la extensión React Developer Tools

Para verificar que el entorno está listo, ejecuta:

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
   git clone https://github.com/tuusuario/curso-react.git
   ```

2. Entra en la carpeta de la clase que quieras ejecutar:

   ```bash
   cd curso-react/clase-01-entorno-vite
   ```

3. Instala las dependencias:

   ```bash
   npm install
   ```

4. Ejecuta el proyecto web en modo desarrollo:

   ```bash
   npm run dev
   ```

5. Para las clases móviles (10 y 11), inicia el proyecto con Expo y escanea el código QR con Expo Go:

   ```bash
   npx expo start
   ```

Reemplaza `tuusuario` por el nombre de usuario del repositorio real antes de publicarlo.