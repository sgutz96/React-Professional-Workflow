# Clase 06: Rutas, Build y Despliegue Profesional (con publicación responsable)

## Ficha rápida

- **Duración:** sesión sugerida de 120 a 150 minutos o dos sesiones.
- **Conocimientos previos:** catálogo con JSON, filtros, formularios y estado (Clase 05); uso básico de Git y GitHub.
- **Punto de partida:** proyecto nuevo creado con Vite; no reutilices archivos ni datos de otras clases.
- **Herramientas:** React, Vite, React Router, Git, GitHub, Vercel y una segunda plataforma de despliegue.
- **Resultado esperado:** aplicación multipágina con build verificado, configuración por entorno, despliegue continuo y documentación de publicación responsable.

## Tabla de contenidos

- [Objetivo](#objetivo)
- [Tarea](#tarea-aplicación-multipágina-publicada-con-flujo-profesional)
- [Fundamentos UX/UI](#fundamentos-uxui)
- [Rúbrica de evaluación](#rúbrica-de-evaluación-nota-máxima-de-50)
- [Dinámica de clase](#dinámica-de-clase-de-git-push-a-la-url-pública-paso-a-paso)
- [Fundamentos teóricos](#fundamentos-teóricos-de-la-semana)
- [Guía paso a paso](#guía-paso-a-paso)
- [Alternativas y retos opcionales](#otras-alternativas-técnicas-y-retos-opcionales)
- [Checklist y solución de errores](#checklist-de-verificación-y-solución-rápida-de-errores)
- [Recursos y documentación](#recursos-y-documentación)
- [Ejemplos en la industria](#ejemplos-en-la-industria)
- [Reflexión final](#reflexión-final)

## Objetivo

Cerrar el primer corte con una **aplicación completa, navegable y publicada**, y entender qué ocurre detrás de la URL pública. Se trabaja la navegación entre páginas con **React Router**, la generación y revisión del **build de producción** con Vite, las **variables de entorno**, el **despliegue continuo** con ramas y vistas previas, un **comparativo de plataformas de hosting** más allá de Vercel y las **implicaciones técnicas, de seguridad, legales y éticas** de publicar algo en Internet.

En la Clase 01 ya publicaste una página en Vercel: allí el objetivo era ver el ciclo completo funcionando. Hoy el objetivo es **dominarlo**: saber qué hace cada paso, cómo se configura por entorno, cómo se revierte un error, cuándo conviene otra plataforma y qué responsabilidades asumes cuando tu trabajo queda disponible para cualquier persona.

---

## Tarea: Aplicación Multipágina Publicada con Flujo Profesional

Para esta entrega crearás desde cero una **guía multipágina de cafeterías locales**, con sus propios datos, componentes, estilos y estados. Es un proyecto independiente y su temática es distinta al catálogo de películas de la Clase 05. Implementarás inicio, detalle, favoritos y 404, además de revisar el build, configurar entornos, practicar ramas y vistas previas, desplegar en dos plataformas y documentar el proceso en un `README.md` propio.

> **Desde cero:** crea una aplicación y un repositorio nuevos. No copies el proyecto, componentes, datos ni estilos de otras clases. Puedes aplicar las técnicas aprendidas, pero vuelve a escribir la solución para la guía de cafeterías.

## Fundamentos UX/UI

En una aplicación multipágina, la experiencia también depende de que la navegación conserve orientación, contexto y continuidad.

- **UX:** el usuario debe entender dónde está, cómo volver y qué ocurrió cuando una ruta no existe o el detalle no puede encontrarse.
- **UI:** el menú, la página actual, los botones de salida y los estados de error deben presentarse con patrones consistentes.
- **Jerarquía:** conserva un encabezado compartido, un área principal clara y acciones secundarias separadas del contenido.
- **Tamaño tipográfico:** el título de cada página debe ser mayor que los subtítulos y el texto principal debe mantener una medida cómoda.
- **Navegación visible:** la página activa debe distinguirse además del color, por ejemplo mediante texto adicional, subrayado o `aria-current`.
- **Estados de ruta:** carga, detalle encontrado, detalle inexistente y 404 necesitan mensajes específicos y una acción de salida.
- **Accesibilidad:** incluye un enlace para saltar al contenido, navegación operable con teclado y títulos diferentes en cada página.
- **Responsabilidad visual:** mantén consistencia al cambiar de ruta sin perder el estado compartido ni recargar la aplicación.

Una URL no es solo una dirección técnica: representa una ubicación y una experiencia dentro del producto.

### Requisitos obligatorios del entregable

1. **Aplicación multipágina con React Router:** crea desde cero una colección JSON propia de al menos 10 cafeterías locales ficticias y las rutas `/` (guía de cafeterías), `/item/:id` (detalle), `/favoritos` y `*` (404 útil). Usa un `Layout` compartido con `Outlet`, navegación con `NavLink` que indique la página actual, enlace para saltar al contenido y título de pestaña distinto por página. El detalle debe manejar un `id` inexistente. Los favoritos y las valoraciones se comparten entre páginas. Ninguna navegación interna usa `<a href>`.
2. **Build y variables de entorno:** `npm run build` sin errores y `npm run preview` probado. Revisar la carpeta `dist/` y documentar su contenido (archivos con hash, tamaños). Usar variables `VITE_*` a través de un archivo `src/config.js`, con un `.env.example` versionado y los archivos `.env` reales ignorados por Git. Comprobar con una prueba que una variable sin prefijo `VITE_` no llega al build. La variable de entorno debe tener un valor distinto en Production y en Preview.
3. **Flujo de despliegue profesional:** Repositorio nuevo con `main` como rama de producción. Mínimo **2 Pull Requests fusionados**, cada uno desde una rama `feature/*` y con su URL de vista previa registrada en el README (o en una captura). Un `vercel.json` (o equivalente) para que **recargar** `/favoritos` y `/item/3` funcione en producción. Un error provocado a propósito y revertido con `git revert`, que debe quedar visible en el historial.
4. **Comparativo y publicación responsable:** Desplegar **el mismo repositorio en una segunda plataforma** (Netlify, Cloudflare Pages u otra) y documentar en el README una tabla comparativa propia (mínimo 5 criterios, con datos reales de tu experiencia) y la decisión justificada. Incluir una sección de **publicación responsable**: licencias y créditos de imágenes y fuentes, un archivo `LICENSE` en el repositorio, una declaración de qué datos recoge la aplicación y un análisis breve de qué normas aplicarían si el sitio fuera real (datos personales, derechos de autor, accesibilidad, delitos informáticos).
5. **README propio y calidad de entrega:** `README.md` completo siguiendo la plantilla de esta clase (sin emojis), con URL de producción, capturas, scripts, variables de entorno, rutas, flujo de trabajo y decisiones. Metadatos básicos (`description` y etiquetas Open Graph) y un informe de Lighthouse en producción con **Accesibilidad y Buenas prácticas de 90 o más**, reportando también Rendimiento y SEO.

---

### Entregable de la tarea

El entregable es una guía de cafeterías nueva y multipágina que demuestra el ciclo profesional de desarrollo: construcción desde cero, diseño de rutas, generación del build, configuración por entorno, despliegue por ramas y publicación responsable.

Debe incluir:

1. Repositorio público y URL de producción reflejando el último cambio.
2. Navegación entre inicio, detalle y favoritos, con diseño de 404 y estado compartido.
3. Build revisado, variables de entorno documentadas y segunda plataforma de despliegue.
4. Pull Requests con vistas previas, reescritura SPA y evidencia de `git revert`.
5. README propio, capturas, Lighthouse, licencia, créditos y declaración de publicación responsable.

## Rúbrica de Evaluación (nota máxima: 5.0)

La rúbrica evalúa las rutas, el build y las variables, el flujo de despliegue, la comparación de plataformas y la publicación responsable. Cada criterio representa 1.0 punto.

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) | Puntaje |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **1. Rutas y navegación** | Rutas `/`, `/item/:id`, `/favoritos` y `*` con `Layout` y `Outlet`. `NavLink` con página actual, enlace de salto, título por página, 404 útil y detalle que maneja `id` inexistente. Estado compartido sin perderse al navegar. Sin `<a href>` internos. | Las rutas funcionan, pero falta alguno de estos elementos: 404 útil, título por página, manejo de `id` inexistente o indicación de página actual. | Usa `<a href>` (la página se recarga y se pierde el estado) o las rutas no están organizadas en un layout. | No hay navegación entre páginas. | **/ 1.0** |
| **2. Build y variables de entorno** | Build sin errores, `dist/` revisado y documentado, `preview` probado. `config.js` con variables `VITE_*`, `.env.example` versionado, `.env` ignorado, prueba que demuestra que solo `VITE_*` llega al bundle y valores distintos por entorno. | Build correcto y variables usadas, pero sin `.env.example`, sin la prueba de exposición o sin valores distintos por entorno. | Valores escritos directamente en el código, `.env` subido al repositorio o algún secreto en el historial. | No hay evidencia de build ni de configuración de entorno. | **/ 1.0** |
| **3. Flujo de despliegue** | Mínimo 2 PR fusionados desde `feature/*`, cada uno con su vista previa registrada. Recargar rutas internas funciona en producción. `git revert` documentado en el historial. `main` siempre desplegable. | Usa ramas o PR, pero hay solo uno, no registra las vistas previas o falta el `git revert`. | Todo se sube directamente a `main` y recargar una ruta interna da 404 en producción. | No hay despliegue. | **/ 1.0** |
| **4. Comparativo y publicación responsable** | Despliegue en una segunda plataforma, tabla comparativa con experiencia propia (mínimo 5 criterios) y decisión justificada. `LICENSE`, créditos de imágenes y fuentes, declaración de datos y análisis de normas aplicables bien fundamentado. | Compara con datos copiados de la documentación (sin experiencia propia) o la sección de publicación responsable está incompleta. | Solo menciona otras plataformas sin desplegar en ninguna, o ignora licencias y datos. | No presenta comparativo ni sección de publicación responsable. | **/ 1.0** |
| **5. README y calidad de entrega** | README completo con la plantilla, capturas, scripts, variables y rutas. Metadatos y Open Graph. Lighthouse de Accesibilidad y Buenas prácticas de 90 o más, con Rendimiento y SEO reportados. | README correcto pero con secciones faltantes, o Lighthouse reportado sin llegar a 90 en alguna categoría. | README con solo el texto de la plantilla de Vite o sin URL de producción. | No entrega README ni URL. | **/ 1.0** |

---

## Dinámica de clase: "De `git push` a la URL Pública, Paso a Paso"

* **Duración sugerida:** 120 a 150 minutos (o dos sesiones: rutas y estado en la primera; build, despliegue y comparativo en la segunda)
* **Modalidad:** Demostración guiada + práctica por parejas + discusión de casos

### Cronograma de la sesión

1. **Bloque 1: ¿Qué pasa entre `git push` y la URL? (10 min)**
   * Dibujar en el tablero el recorrido que ya hicieron en la Clase 01 y completar lo que no saben: ¿quién descarga el código?, ¿quién ejecuta `npm run build`?, ¿dónde queda el resultado?, ¿por qué la URL cambia con cada despliegue?
2. **Bloque 2: Rutas con React Router (35 min)**
   * Instalación, `BrowserRouter`, `Routes`, `Route`, `Link` y `NavLink`.
   * Layout con `Outlet`, parámetro `:id` con `useParams` y ruta `*`.
   * *Checkpoint en aula:* navegar con el botón "atrás" del navegador, recargar en `/favoritos` en el servidor local y comprobar que los favoritos no se pierden al cambiar de página.
3. **Bloque 3: Build, `dist/` y variables de entorno (30 min)**
   * `npm run build` y `npm run preview`. Revisión de `dist/`.
   * Variables `VITE_*`, `.env.example` y la prueba de exposición en el bundle.
4. **Bloque 4: Despliegue profesional (30 min)**
   * Primera publicación, rama `feature/*`, Pull Request y vista previa.
   * Falla provocada: recargar `/favoritos` en producción, diagnóstico y `vercel.json`.
   * Variables distintas para Production y Preview. Error provocado y `git revert`.
5. **Bloque 5: Comparativo y marco legal (30 min)**
   * Cada pareja despliega el mismo repositorio en una segunda plataforma y llena la tabla comparativa.
   * Discusión de casos: ¿puede un estudiante publicar un portafolio con ofertas de trabajo en Vercel Hobby? ¿Qué pasa si el sitio incluye fotos de personas o un formulario de contacto?
6. **Bloque 6: README y cierre (15 min)**
   * Plantilla de README, revisión con la lista de comprobación y Lighthouse.

---

## Fundamentos teóricos de la semana

### Qué cambia respecto a la Clase 01

En la Clase 01 aprendiste que `git push` publica tu sitio. Ahora se abre la caja negra: **el despliegue es un proceso con entradas** (tu código, tu configuración y tus variables de entorno), **pasos** (instalar, compilar, publicar) **y salidas** (archivos estáticos servidos por una red de distribución). Cuando algo falla, o cuando quieres cambiar de plataforma, entender ese proceso es lo que te permite resolverlo en minutos y no a ciegas.

---

### Enrutamiento en el cliente

**Aplicaciones de una página (SPA) y de varias páginas (MPA)**

| Modelo | Cómo cambia de página | Ventajas | Límites |
| :--- | :--- | :--- | :--- |
| **MPA tradicional** | El navegador pide un HTML nuevo al servidor en cada enlace | SEO simple, funciona sin JavaScript | Recarga completa, el estado de la interfaz se pierde |
| **SPA** (lo que construimos con Vite) | JavaScript cambia lo que se dibuja y actualiza la URL con la API History, sin recargar | Navegación fluida, el estado se conserva | El HTML inicial está casi vacío (SEO y GEO más difíciles), exige configuración del servidor |
| **SSR o SSG** (Next.js, Astro, modo framework de React Router) | El servidor o el build entregan HTML ya generado | Mejor SEO y primera carga | Más infraestructura y complejidad |

**Idea clave:** la URL es parte del estado de la aplicación. Una buena URL se puede copiar, compartir, guardar en favoritos y recargar. Lo que debería sobrevivir a una recarga (qué elemento estás viendo, qué filtro aplicaste) debería vivir en la URL, no solo en el estado de React.

**Por qué un SPA necesita ayuda del servidor**

Cuando escribes `https://mi-sitio.app/favoritos` en el navegador y presionas Enter, **el servidor recibe esa petición**, no React. Si en el servidor no existe un archivo `favoritos`, responde 404. La solución es una **regla de reescritura (*rewrite*)**: "para cualquier ruta que no sea un archivo existente, entrega `index.html`", y entonces React Router lee la URL y dibuja la página correcta. Cada plataforma lo configura de forma distinta (ver el comparativo).

**React Router: versiones y modos**

* La versión actual de React Router es la **v8**. La v7 sigue recibiendo actualizaciones de seguridad y la v6 llegó al final de su ciclo de soporte en 2026.
* El paquete se llama **`react-router`**. El paquete `react-router-dom`, que aparece en la mayoría de tutoriales antiguos, **fue eliminado en la v8** (en la v7 existía solo como reexportación). Todo se importa desde `react-router`.
* La v8 exige **Node 22.22 o superior** y **React 19.2.7 o superior**. Si tu entorno es anterior, puedes instalar la v7 (`npm i react-router@7`) y el código de esta clase funciona igual.
* Tiene tres modos, que se suman unos a otros:

| Modo | Se configura con | Qué agrega | Cuándo usarlo |
| :--- | :--- | :--- | :--- |
| **Declarativo** (el de esta clase) | `<BrowserRouter>` con `<Routes>` y `<Route>` | Solo emparejar URL con componentes | Un SPA que necesita rutas |
| **De datos** | `createBrowserRouter` y `RouterProvider` | Carga de datos (`loader`) y acciones (`action`) | Apps con mucha carga de datos |
| **Framework** | Plugin de Vite | Renderizado en servidor, tipos y más | Proyectos que necesitan SSR o SSG |

**Piezas del modo declarativo**

| Pieza | Para qué sirve |
| :--- | :--- |
| `BrowserRouter` | Activa el enrutamiento usando la API History del navegador. Va una sola vez, en `main.jsx` |
| `Routes` y `Route` | Declaran qué componente se muestra para cada ruta (`path` y `element`) |
| `Route index` | La ruta por defecto dentro de un layout (la que corresponde a `/`) |
| `Route path="item/:id"` | Ruta con **parámetro**: `:id` toma el valor de la URL |
| `Route path="*"` | Coincide con cualquier ruta no declarada: la página 404 |
| `Link` | Enlace interno sin recarga. Reemplaza a `<a href>` para rutas de la app |
| `NavLink` | Como `Link`, pero sabe si su ruta está activa (agrega `aria-current="page"` y permite estilos) |
| `Outlet` | Marca dónde se dibuja la ruta hija dentro de un layout |
| `useParams()` | Lee los parámetros de la URL. **Siempre devuelven texto** |
| `useOutletContext()` | Lee lo que el layout comparte a través de `Outlet context` |
| `useNavigate()` | Navega desde el código (por ejemplo, tras guardar un formulario) |
| `useSearchParams()` | Lee y escribe el texto después de `?` en la URL (filtros compartibles) |

**`Link` frente a `<a href>`:** un `<a href="/favoritos">` hace una petición completa al servidor, recarga la página y **destruye todo el estado de React** (tus favoritos desaparecen). `Link` cambia la URL y el contenido sin recargar. Para enlaces a otros sitios externos sí se usa `<a>`.

**`BrowserRouter` o `HashRouter`:** `HashRouter` guarda la ruta después del símbolo `#` (`/#/favoritos`), que el servidor nunca recibe. Sirve en alojamientos que no permiten reescrituras (como GitHub Pages sin configuración extra), pero produce URLs menos limpias y peores para SEO.

**Estado de React frente a URL**

| Dato | ¿Dónde vive? | Razón |
| :--- | :--- | :--- |
| Qué elemento se está viendo | **URL** (`/item/3`) | Se comparte, se guarda y sobrevive a la recarga |
| Favoritos y valoraciones (en esta clase) | **Estado de React** (en el `Layout`) | Es información del usuario; **se pierde al recargar** (la persistencia se verá más adelante) |
| Texto de búsqueda y filtros | Estado local (por ahora) | Mejora posible: `useSearchParams`, para que el enlace conserve los filtros |

**SEO y GEO en un SPA con rutas:** como vimos en la Clase 01, el HTML inicial de un SPA está casi vacío. Lo que se puede hacer sin cambiar de arquitectura es: un `<title>` distinto por página (React 19 permite escribir `<title>` dentro de cualquier componente y lo mueve al `<head>`), una `description` y etiquetas **Open Graph** en `index.html` (los rastreadores de redes sociales como WhatsApp o Facebook **no ejecutan JavaScript**, por eso esas etiquetas deben estar en el HTML estático), un `robots.txt` y URLs legibles. Para SEO exigente se recurre a SSR o SSG.

**UX y accesibilidad de la navegación**

* **Indica dónde estás:** el enlace activo se distingue por forma (subrayado) además de color. `NavLink` agrega `aria-current="page"` para lectores de pantalla.
* **El botón "atrás" debe funcionar** como el usuario espera: es una de las convenciones más arraigadas (Ley de Jakob). No lo rompas con redirecciones innecesarias.
* **Enlace para saltar al contenido:** un enlace visible solo al recibir foco con el teclado, que permite saltar el menú.
* **Una página 404 útil:** explica qué pasó y ofrece una salida (volver al inicio), no un callejón sin salida.
* **Estados "no encontrado" dentro de una ruta válida:** `/item/999` es una ruta válida con un dato inexistente, y necesita su propio mensaje.
* **Cambio de página y lectores de pantalla:** como la página no se recarga, un lector de pantalla no anuncia que hubo navegación. La documentación de React Router describe prácticas de accesibilidad (por ejemplo, mover el foco al encabezado de la nueva página).
* **Enlaces y botones tienen funciones distintas:** un enlace **navega**, un botón **ejecuta una acción**. Un enlace con apariencia de botón (para "Volver a la guía") sigue siendo un `Link`.

---

### Build de producción con Vite

**Desarrollo frente a producción**

| | `npm run dev` | `npm run build` |
| :--- | :--- | :--- |
| **Propósito** | Programar con recarga instantánea | Generar lo que se publica |
| **Código** | Módulos sin empaquetar, legibles, con mensajes de ayuda | Empaquetado, minificado y optimizado |
| **Resultado** | Un servidor en memoria | La carpeta `dist/` |
| **Variables de entorno** | Modo `development` | Modo `production` |

**Qué hace el build**

* **Transforma** JSX y sintaxis moderna en JavaScript que entiende el navegador.
* **Empaqueta** cientos de módulos en pocos archivos (menos peticiones).
* **Minifica:** elimina espacios, comentarios y acorta nombres.
* ***Tree-shaking*:** descarta el código que nadie usa.
* **Divide el código (*code splitting*)** cuando hay importaciones dinámicas.
* **Agrega un hash al nombre** de cada archivo (`index-4f3a9c.js`). Si el contenido cambia, el nombre cambia, y así el navegador nunca usa una versión vieja guardada en caché.
* **Incrusta imágenes muy pequeñas** (por defecto, menos de 4 KB) en el propio archivo.
* **Copia `public/` tal cual** a la raíz de `dist/`.
* **Reemplaza `import.meta.env.*`** por sus valores, de forma estática.

**Anatomía de `dist/`**

```text
dist/
├── index.html                  # Entrada: enlaza los archivos con hash
├── favicon.png                 # Copiado desde public/
├── img/                        # Copiado desde public/
└── assets/
    ├── index-4f3a9c.js         # Tu código y React, empaquetados
    ├── index-b81d2e.css        # Todos los estilos (tokens, módulos)
    └── logo-9c0e7a.svg         # Recursos importados desde src/
```

**Qué NO hace el build:** no hace funcionar tu aplicación por arte de magia. Un error de lógica sigue siendo un error. Y la carpeta `dist/` **nunca se sube a Git** (el `.gitignore` de Vite ya la excluye): se genera de nuevo en cada despliegue.

**`npm run preview`:** levanta un servidor local que sirve `dist/` (por defecto en `http://localhost:4173`). Sirve para comprobar el resultado real **antes** de publicar. No es un servidor para producción.

**Qué revisar en un build**

* ¿Terminó sin errores? Las **advertencias** también importan (por ejemplo, un archivo mayor a 500 KB).
* ¿Cuánto pesan los archivos? La salida muestra el tamaño y el tamaño comprimido (*gzip*).
* ¿Funciona en `preview` igual que en `dev`? Algunas diferencias solo aparecen en producción: mayúsculas en nombres de archivos, rutas de imágenes, variables de entorno.

**Rendimiento: lo básico**

* **Imágenes:** suelen ser lo más pesado. Usa formatos modernos (WebP o AVIF), dimensiones adecuadas, `loading="lazy"` en las que no se ven al inicio y atributos `width` y `height` para evitar que la página "salte".
* **Carga diferida de rutas:** `React.lazy` con `Suspense` hace que cada página se descargue solo cuando se visita (ver retos).
* **Métricas de experiencia (*Core Web Vitals*):** LCP (qué tan rápido aparece el contenido principal), INP (qué tan rápido responde a la interacción) y CLS (cuánto se desplaza el diseño mientras carga). Lighthouse las estima.
* **Reproducibilidad:** `package-lock.json` fija las versiones exactas y `npm ci` instala exactamente eso. Fija también la versión de Node (campo `engines` de `package.json` o la configuración del proyecto en la plataforma). Así se evita el clásico "en mi computador funciona".

---

### Variables de entorno y secretos

**Idea central:** la **configuración** (URLs, nombres, claves, modo) **se separa del código**. El mismo código se despliega en distintos entornos (tu computador, una vista previa, producción) con valores diferentes. Es uno de los principios de las aplicaciones de doce factores (ver más abajo).

**Archivos `.env` en Vite**

| Archivo | Se versiona en Git | Uso |
| :--- | :---: | :--- |
| `.env.example` | **Sí** | Plantilla con los nombres de las variables y valores de ejemplo. Documenta qué hace falta configurar |
| `.env` | No | Valores comunes locales |
| `.env.local` | No | Valores propios de tu computador. Prioridad sobre `.env` |
| `.env.production` | Según el caso | Valores para `npm run build` |

El `.gitignore` de la plantilla de Vite ignora los archivos `*.local`, pero **no** ignora `.env`. Revísalo y agrega `.env` y `.env.*` (con la excepción `!.env.example`).

**La regla de oro: todo lo que lleva el prefijo `VITE_` es público**

* Vite solo expone al código del navegador las variables que empiezan por `VITE_`. Las demás no llegan al bundle.
* Pero **lo que sí llega queda escrito, en texto plano, dentro de los archivos JavaScript** que descarga cualquier visitante. Cualquiera puede leerlo con las herramientas del navegador.
* Por tanto, **un secreto nunca debe llevar `VITE_`** (contraseñas, claves privadas o con permisos de escritura, tokens de administración). Los secretos viven en un servidor o en una función serverless, nunca en una aplicación que corre en el navegador.
* Algunas claves están **diseñadas para ser públicas** (por ejemplo, la clave anónima de Supabase con reglas de seguridad por fila bien configuradas, o una clave de mapas restringida por dominio). Esa es una decisión de diseño del servicio, no una licencia para exponer cualquier clave.

**Detalles que producen errores**

* Los valores son **siempre texto**: `"true"` no es `true`, `"3"` no es `3`.
* Se reemplazan de forma **estática** durante el build: `import.meta.env[nombre]` (acceso dinámico) **no funciona**. Hay que escribir el nombre completo.
* En desarrollo, hay que **reiniciar** el servidor si cambias un `.env`.
* **En producción, cambiar una variable en la plataforma no cambia el sitio publicado**: los valores se incrustaron durante el build. Hay que **volver a desplegar**.
* `import.meta.env.MODE`, `DEV`, `PROD` y `BASE_URL` existen siempre y no necesitan configuración.
* En `index.html` se pueden usar con la sintaxis `%VITE_NOMBRE%`.

**En Vercel (y en la mayoría de plataformas):** las variables se configuran en el panel del proyecto y pueden asignarse a **entornos distintos**: Production, Preview y Development. Así una vista previa puede apuntar a servicios de prueba y producción a los reales. El comando `vercel env pull` descarga las variables de desarrollo a tu `.env.local`.

**Si se filtra un secreto (protocolo):**

1. **Revócalo y genera uno nuevo de inmediato.** Es lo primero y lo único que realmente protege.
2. Después, limpia el repositorio. Borrar el archivo en un commit nuevo **no basta**: el secreto sigue en el historial de Git.
3. Revisa si alguien lo usó (registros del servicio).
4. Activa herramientas que lo detecten antes: GitHub ofrece escaneo de secretos y protección en el `push`.

---

### De `git push` a la URL: despliegue continuo en detalle

**El recorrido completo**

```text
git push
   └─> GitHub avisa a la plataforma (webhook)
         └─> La plataforma clona el repositorio en una máquina temporal
               └─> Instala dependencias        (npm install / npm ci)
                     └─> Ejecuta el build      (npm run build, con las variables del entorno)
                           └─> Publica la carpeta dist/ en una red de distribución (CDN)
                                 └─> Asigna una URL (de producción o de vista previa)
```

* **CI (integración continua):** verificar automáticamente cada cambio (lint, pruebas, build).
* **CD (entrega o despliegue continuo):** publicar automáticamente lo verificado.
* **Despliegues inmutables:** cada despliegue es una copia completa y fija de tu sitio, con su propia URL. La URL de producción es un **alias** que apunta al despliegue actual. Por eso revertir es rápido: basta con que el alias apunte al despliegue anterior, sin reconstruir nada.
* **Los registros (*logs*) del build** son la primera fuente de información cuando algo falla. Léelos de abajo hacia arriba.

**Flujo de ramas profesional**

```text
main  ─────●────────────●──────────────●──────>  produccion (siempre desplegable)
            \          /                /
feature/rutas ●──●──●─┘   feature/readme ●──●─┘
               │ push                      │ push
               └─> vista previa            └─> vista previa
                   (URL propia)                (URL propia)
```

1. **`main` es producción:** todo lo que llegue a `main` se publica. Por eso debe estar siempre en buen estado.
2. **Cada cambio nace en una rama** (`feature/rutas`, `fix/titulo-404`, `docs/readme`).
3. **Cada `push` a una rama genera una vista previa** con una URL propia que se actualiza con cada nuevo `push`.
4. **El Pull Request (PR)** pide fusionar la rama en `main`. Es el momento de revisar el código y de probar la vista previa. La plataforma suele comentar la URL en el propio PR.
5. **Al fusionar**, `main` cambia y se despliega producción. La rama se elimina.
6. **Las vistas previas pueden ser accesibles públicamente** por URL según la configuración de protección del proyecto. Revisa esa opción antes de subir algo que no quieras mostrar.

El primer despliegue de un proyecto nuevo en Vercel es siempre de producción, aunque lo hagas desde otra rama. Lo habitual es importar el repositorio con `main` ya subida.

**Revertir un error: dos caminos distintos**

| Camino | Qué hace | Cuándo usarlo |
| :--- | :--- | :--- |
| **Rollback en la plataforma** | Apunta la URL de producción a un despliegue anterior, sin tocar Git | Urgencia: el sitio está roto y hay que restaurarlo ya |
| **`git revert`** | Crea un commit nuevo que deshace otro. El historial se conserva y se despliega como cualquier cambio | La corrección definitiva; la que debe quedar en el código |

El rollback de la plataforma **no cambia tu rama `main`**: si no corriges el código después, el siguiente despliegue vuelve a publicar el error. Lee en la documentación de tu plataforma cómo afecta un rollback a los despliegues siguientes. Nunca reescribas el historial de `main` (`git push --force`) para "esconder" un error.

**Integración continua propia (opcional):** GitHub Actions puede ejecutar el lint y el build en cada PR, independientemente de la plataforma de hosting (ver retos). Así un PR con un build roto se detecta antes de fusionarse.

**Dominio propio, DNS y HTTPS**

* Un **dominio** se alquila anualmente a un registrador. Se conecta a la plataforma con registros **DNS**: un `CNAME` para subdominios (`www`) y un `A` o `ALIAS` para el dominio raíz, según indique la plataforma.
* El **certificado HTTPS** lo genera y renueva la plataforma automáticamente. HTTPS no es opcional: sin él los navegadores marcan el sitio como "no seguro".
* Planifica **quién renueva el dominio** y dónde queda registrado a nombre de quién. Perder un dominio por no renovar es una de las causas más comunes de pérdida de sitios.

---

### Comparativo de plataformas de despliegue

> Los datos de planes y políticas de esta sección se consultaron en diciembre de 2026. Cambian con frecuencia: antes de decidir, lee las condiciones vigentes en las páginas oficiales (ver la sección de fuentes al final).

**Modelos de alojamiento**

| Modelo | Qué es | Ejemplo |
| :--- | :--- | :--- |
| **Hosting estático con CDN** | Solo sirve archivos (`dist/`) desde una red global | Vercel, Netlify, Cloudflare Pages, GitHub Pages, Firebase Hosting |
| **PaaS** | Ejecuta tu aplicación con servidor, sin que administres la máquina | Render y plataformas similares |
| **Serverless / funciones** | Pequeñas funciones de servidor que se ejecutan por petición | Funciones de Vercel, Netlify o Cloudflare Workers |
| **VPS / infraestructura propia** | Un servidor que tú configuras y mantienes | DigitalOcean, Hetzner u otro proveedor, con Nginx o Caddy, Docker o Coolify |

Un SPA con datos en un JSON es **solo archivos estáticos**: cualquiera del primer grupo sirve. Cuando necesites base de datos propia, autenticación o secretos reales, hace falta un servidor (propio o de un servicio gestionado como Supabase).

**Comparativo de plataformas para un SPA de Vite**

| Plataforma | Despliegue desde Git y vistas previas | Uso comercial en el plan gratuito | Reescritura para SPA | A tener en cuenta |
| :--- | :--- | :--- | :--- | :--- |
| **Vercel** | Sí, con vista previa por rama y por PR | **No**: el plan Hobby es solo de uso personal y no comercial. Lo comercial exige un plan de pago | `rewrites` en `vercel.json` | Excelente experiencia de desarrollo. La definición de "comercial" es amplia: incluye anuncios, cobros o recibir pago por construir o mantener el sitio |
| **Netlify** | Sí, con *Deploy Previews* | Sus términos no restringen el plan gratuito a uso no comercial. Prohíben revender el servicio o usarlo solo como almacenamiento | `/* /index.html 200` en `_redirects`, o `netlify.toml` | Las cuotas del plan gratuito han cambiado de modelo: verifícalas |
| **Cloudflare Pages / Workers** | Sí, con vistas previas | Sí. La restricción es de contenido: servir video y grandes volúmenes de archivos pesados por su CDN requiere servicios de pago | Automático en Pages si no hay `404.html`. En Workers: `not_found_handling = "single-page-application"` | Ecosistema integrado (DNS, seguridad, analítica) |
| **GitHub Pages** | Con GitHub Actions. Sin vistas previas por PR de forma nativa | **No** como hosting gratuito de un negocio en línea ni de una tienda | No hay reescrituras: usar un `404.html`, `HashRouter` y la opción `base` de Vite | Límites suaves: 1 GB por sitio, 100 GB de transferencia al mes y 10 compilaciones por hora |
| **Firebase Hosting** | Con CLI o GitHub Actions. Canales de vista previa | Revisa los términos del plan vigente | `rewrites` hacia `/index.html` en `firebase.json` | Se integra con otros servicios de Google |
| **Render** | Sí | Permitido, pero sus instancias gratuitas **no son para producción**: se suspenden tras 15 minutos sin tráfico | Regla de reescritura en el panel | Útil cuando necesitas un servidor, no solo estáticos |
| **VPS propio** | Lo configuras tú (CI, scripts, Coolify) | Total libertad, total responsabilidad | `try_files $uri /index.html;` en Nginx | HTTPS, parches de seguridad, copias de seguridad y monitoreo son tuyos |

**Configuración equivalente en cada plataforma**

| Plataforma | Comando de build | Carpeta de salida | Dónde se declara el fallback del SPA | Dónde se configuran las variables |
| :--- | :--- | :--- | :--- | :--- |
| Vercel | `npm run build` | `dist` | `vercel.json` | Panel: Settings, Environment Variables |
| Netlify | `npm run build` | `dist` | `public/_redirects` | Panel: Site configuration, Environment variables |
| Cloudflare Pages | `npm run build` | `dist` | Automático (sin `404.html`) | Panel del proyecto: Variables |
| GitHub Pages | `npm run build` en un workflow | `dist` (publicada por Actions) | `404.html` o `HashRouter` | Variables y *secrets* del repositorio |
| Firebase Hosting | `npm run build` | `dist` | `firebase.json` | Archivos `.env` en el build o variables de la CI |

**Criterios para elegir**

1. **Términos de uso y fin comercial:** ¿tu proyecto es personal o tiene fin económico (anuncios, ventas, cliente que paga)? Es el criterio que más veces se pasa por alto.
2. **Costo y cuotas:** transferencia mensual, número de compilaciones, tiempo de build, qué pasa cuando te pasas (en algunos planes se pausa el servicio, en otros se cobra).
3. **Experiencia de desarrollo:** vistas previas, rollback, registros, integración con GitHub.
4. **Rendimiento y cercanía:** una CDN con presencia cercana a tus usuarios reduce la latencia. Pruébalo con Lighthouse desde tu ubicación.
5. **Portabilidad (*lock-in*):** usar funciones propias de una plataforma (funciones, formularios, bases de datos) te ata a ella. Un SPA estático es muy portable.
6. **Datos y cumplimiento:** dónde se almacenan y procesan los datos de tus usuarios (relevante para la normativa de datos personales).
7. **Operación:** monitoreo, alertas, soporte, quién responde cuando algo falla.

**Guía rápida de decisión**

| Situación | Opciones razonables |
| :--- | :--- |
| Trabajo de clase o portafolio personal sin fin económico | Vercel, Netlify, Cloudflare Pages o GitHub Pages |
| Sitio con fin comercial (cliente, anuncios, ventas) | Netlify o Cloudflare (leyendo sus términos), o un plan de pago de la plataforma. No Vercel Hobby ni GitHub Pages para un negocio o tienda |
| Necesitas base de datos, autenticación o secretos reales | Un servicio gestionado (como Supabase) o un servidor en un PaaS o VPS |
| Requisitos de control total o de ubicación de los datos | VPS o infraestructura propia |
| Sitio de una entidad pública | Cumplir la Resolución 1519 de 2020 y los lineamientos de GOV.CO. La infraestructura depende de la política de la entidad |

---

### Qué implica publicar algo en Internet

Subir un sitio no es solo "dejarlo disponible": es **asumir responsabilidades** sobre algo que existe ante terceros las 24 horas.

| Dimensión | Qué implica | Cómo se aborda en esta clase |
| :--- | :--- | :--- |
| **Disponibilidad** | El sitio debe funcionar cuando alguien lo visite. Hay que saber si se cae | Despliegues inmutables, rollback, vistas previas antes de producción |
| **Operación** | Alguien mantiene el sitio: actualiza dependencias, renueva el dominio, responde por fallos | README con el responsable, flujo de ramas, historial limpio |
| **Costos y cuotas** | Los planes gratuitos tienen límites y condiciones. Pasarse puede pausar el sitio o generar cobros | Comparativo de plataformas |
| **Seguridad** | HTTPS, secretos fuera del código, dependencias sin vulnerabilidades, cabeceras de seguridad | Variables de entorno, `.gitignore`, `npm audit`, cabeceras (reto) |
| **Privacidad** | Qué datos recoge el sitio, con qué finalidad y con qué autorización | Declaración de datos en el README, marco legal |
| **Propiedad intelectual** | Imágenes, fuentes, íconos, música y código de terceros se usan con licencia | Créditos y `LICENSE` |
| **Accesibilidad e inclusión** | Que personas con distintas capacidades puedan usar el sitio | Lighthouse, teclado, `NavLink`, enlace de salto |
| **Reputación e integridad** | Lo que publicas queda asociado a tu nombre. Las vistas previas y los historiales de Git son públicos | Revisión de PR, repositorio sin secretos ni datos personales |
| **Trazabilidad** | Poder explicar qué se publicó, cuándo y por qué | Commits semánticos, PR, `git revert` |

**Seguridad: lo esencial para un SPA**

* **La validación en el navegador es experiencia de usuario, no seguridad.** Cualquiera puede saltarse tu JavaScript. La validación que protege debe repetirse en el servidor.
* **React escapa por defecto** el contenido que insertas con `{}`, lo que previene gran parte de los ataques XSS. `dangerouslySetInnerHTML` desactiva esa protección: evítalo.
* **Dependencias:** cada paquete de npm es código de terceros que se ejecuta en tu sitio. Ejecuta `npm audit`, actualiza con criterio, desconfía de paquetes desconocidos y fija versiones con el *lockfile*. Los ataques a la cadena de suministro de npm son reales.
* **Cabeceras de seguridad** (`X-Content-Type-Options`, `Referrer-Policy`, `X-Frame-Options`, y la más compleja, `Content-Security-Policy`) se configuran en la plataforma (ver retos).
* **Source maps en producción:** Vite no los genera por defecto en producción. Si los activas, expones tu código fuente original.
* **Un repositorio público es público para siempre:** nunca subas `.env`, claves, datos personales de compañeros, ni archivos del curso con información privada.

---

### Marco legal: qué normas pueden aplicar a un sitio publicado

> **Aviso:** esta sección es informativa y educativa, está orientada a Colombia y **no constituye asesoría jurídica**. Las normas se modifican y su aplicación depende de cada caso. Para consultar los textos vigentes usa fuentes oficiales (Gestor Normativo de la Función Pública, SUIN-Juriscol, Superintendencia de Industria y Comercio, Dirección Nacional de Derecho de Autor). Si el proyecto tiene fin comercial o maneja datos de personas reales, consulta a un abogado.

**Normas colombianas relevantes**

| Norma | Qué regula | Qué implica para tu sitio |
| :--- | :--- | :--- |
| **Constitución Política, arts. 15 y 20** | Derecho a la intimidad y al *habeas data* (art. 15). Libertad de expresión (art. 20) | Fundamento de la protección de datos y de la responsabilidad por lo que se publica |
| **Ley 1581 de 2012** y su reglamentación (Decreto 1074 de 2015, que compila el Decreto 1377 de 2013) | Protección de datos personales (régimen general de *habeas data*) | Si tu sitio recoge datos de personas (formularios, registros, comentarios con nombre, analítica que identifica): **autorización previa, expresa e informada**, finalidad clara, política de tratamiento, y garantizar a los titulares los derechos de conocer, actualizar, rectificar y suprimir. Los datos de niños, niñas y adolescentes y los datos sensibles tienen un tratamiento reforzado |
| **Superintendencia de Industria y Comercio (SIC)** | Autoridad de protección de datos y del consumidor | Puede investigar y sancionar. La Ley 1581 prevé multas de hasta 2.000 salarios mínimos mensuales, entre otras medidas. Ciertos responsables deben inscribir sus bases de datos en el Registro Nacional de Bases de Datos (RNBD) |
| **Ley 1273 de 2009** | Delitos informáticos (adiciona el Título VII Bis al Código Penal) | **Acceso abusivo a un sistema informático** (art. 269A), obstaculizar sistemas (269B), interceptar datos (269C), daño informático (269D), software malicioso (269E), violación de datos personales (269F), **suplantación de sitios web para capturar datos personales** (269G, el *phishing*), hurto por medios informáticos (269I). Implica: no probar vulnerabilidades en sistemas que no son tuyos sin autorización escrita (incluidos los de la universidad o los de tus compañeros), ni clonar sitios o crear páginas engañosas, ni siquiera "como ejercicio" |
| **Ley 23 de 1982**, **Decisión Andina 351 de 1993** y **Ley 1915 de 2018** | Derecho de autor y derechos conexos | La protección nace con la creación, sin necesidad de registro. Imágenes, fotografías, ilustraciones, música, videos, textos, fuentes y software tienen autor. **Que algo aparezca en un buscador no significa que sea libre de uso**. Se requiere licencia o autorización, y casi siempre atribución |
| **Ley 527 de 1999** | Mensajes de datos, firmas electrónicas y comercio electrónico | Reconoce validez jurídica a lo electrónico. Relevante si tu sitio formaliza acuerdos o transacciones |
| **Ley 1480 de 2011** (Estatuto del Consumidor) | Protección del consumidor, incluido el comercio electrónico | Si vendes: información clara y veraz, derecho de retracto en ventas a distancia, reversión de pagos. Además, obligaciones tributarias y mercantiles que conviene consultar con un contador |
| **Ley 1618 de 2013, Ley 1712 de 2014 y Resolución 1519 de 2020 (MinTIC)** | Derechos de las personas con discapacidad, transparencia y accesibilidad web de las entidades públicas | La Resolución 1519 de 2020 adopta WCAG 2.1 y obliga a los sujetos de la Ley 1712 (entidades públicas). Aunque tu sitio no sea de una entidad, es el estándar de referencia de buena práctica en el país |

**Casos recientes que ilustran el control de la SIC:** según reportó la prensa, en 2026 la SIC ordenó el cierre inmediato de las operaciones de World Foundation y Tools for Humanity en Colombia por presuntas infracciones a la Ley 1581, y un tribunal respaldó a la SIC frente a Google, que alegaba no estar obligada a cumplir la ley por estar domiciliada en el exterior. Lección práctica: tener el servidor en otro país no exime del cumplimiento si recoges datos de personas en Colombia.

**Normas y estándares de referencia internacional**

| Norma | A quién aplica | Idea clave |
| :--- | :--- | :--- |
| **GDPR** (Unión Europea) | A quien ofrece servicios a personas en la UE o monitorea su comportamiento, esté donde esté | Consentimiento, derechos de los titulares, notificación de incidentes. Incluye las reglas de cookies y trazadores |
| **CCPA/CPRA** (California) | Negocios que cumplen ciertos umbrales y tratan datos de residentes de California | Derecho a saber, borrar y excluirse de la venta de datos |
| **COPPA** (Estados Unidos) | Sitios dirigidos a menores de 13 años o que los conocen | Consentimiento parental verificable |
| **LGPD** (Brasil) | Tratamiento de datos de personas en Brasil | Similar en espíritu al GDPR |
| **WCAG 2.1 / 2.2** (W3C) | Estándar técnico de accesibilidad web | Niveles A, AA y AAA. El nivel AA es el objetivo habitual |

**Licencias: lo que puedes y no puedes copiar**

| Tipo | Ejemplos | Qué permite |
| :--- | :--- | :--- |
| **Todos los derechos reservados** (por defecto) | Cualquier obra sin licencia explícita. **También un repositorio sin `LICENSE`** | Nadie más puede reutilizarla legalmente sin permiso |
| **Dominio público / CC0** | Obras cuyos derechos expiraron o fueron cedidos | Uso libre |
| **Creative Commons** | CC BY, CC BY-SA, CC BY-NC, CC BY-ND | Con atribución y según la variante (SA: compartir igual; NC: no comercial; ND: sin obras derivadas) |
| **Licencias de bancos de imágenes** | Unsplash, Pexels, Pixabay (cada una con su propia licencia) | Uso gratuito con sus condiciones. Lee la licencia: hay restricciones (por ejemplo, no revender las imágenes sueltas) |
| **Software libre permisivo** | MIT, Apache 2.0, ISC | Usar, modificar y distribuir, conservando el aviso de licencia |
| **Copyleft** | GPL | Las obras derivadas deben mantenerse con la misma licencia |
| **Fuentes tipográficas** | SIL Open Font License (muchas de Google Fonts) | Uso libre incluso comercial, con sus condiciones |

**Qué hacer con tu propio código:** agrega un archivo `LICENSE` con la licencia que elijas (MIT es habitual para trabajos de clase que se quieren compartir). Sin licencia, tu código es legalmente de "todos los derechos reservados" aunque el repositorio sea público.

**Los términos de la plataforma también son un contrato.** Al crear una cuenta aceptas sus condiciones de uso y su política de uso aceptable. Pueden prohibir ciertos contenidos y actividades, limitar el uso comercial (como Vercel Hobby) y permitirle suspender tu sitio.

**Documentos que exigiría un sitio real:** política de privacidad o de tratamiento de datos personales, términos y condiciones, aviso sobre cookies y analítica si las usas, datos de contacto del responsable. Y si el sitio incluye contenido generado por usuarios (por ejemplo, las **valoraciones con comentarios** de tu catálogo, el día que se guarden en un servidor), aparecen deberes de moderación y de manejo de datos personales.

**Qué aplica a tu entrega de esta clase**

| Elemento | Qué hacer |
| :--- | :--- |
| **Imágenes y fuentes** | Usa material con licencia abierta o propio. Anota autor, fuente y licencia en el README |
| **Datos personales** | No publiques datos reales de nadie (compañeros, familiares). Usa datos ficticios. Si hay fotos de personas reales, necesitas su autorización (y la de sus representantes si son menores) |
| **Código** | Incluye un `LICENSE`. Revisa que el historial no tenga secretos |
| **Privacidad** | Declara en el README qué datos recoge la aplicación (en esta clase, ninguno: favoritos y valoraciones viven solo en la memoria del navegador) |
| **Seguridad y ética** | No pruebes vulnerabilidades en sitios ajenos. No crees páginas que imiten a otras |

---

### Leyes y principios del oficio

Además de las normas jurídicas, el desarrollo de software ha generado reglas empíricas que sirven de guía:

| Principio | Idea | Aplicación en esta clase |
| :--- | :--- | :--- |
| **Ley de Murphy** | Si algo puede salir mal, saldrá mal | Por eso existen las vistas previas, el rollback y no desplegar cambios importantes sin revisar (la cultura de "no desplegar un viernes por la tarde") |
| **Aplicación de doce factores** | Principios para aplicaciones desplegables. Entre ellos: la configuración va en el entorno, las dependencias son explícitas, los entornos se parecen, los registros son un flujo | Variables de entorno, `package-lock.json`, `npm ci`, logs del build |
| **Ley de Hyrum** | Con suficientes usuarios, alguien dependerá de cualquier comportamiento observable de tu sistema | Cuidado al cambiar URLs publicadas: enlaces viejos que dejan de funcionar rompen a quien los guardó |
| **Ley de Postel** | Sé estricto con lo que envías y flexible con lo que recibes | Aceptar mayúsculas y espacios en la búsqueda |
| **Ley de Conway** | La estructura de un sistema refleja la forma de comunicarse de quien lo construye | Ramas y PR como mecanismo de comunicación del equipo |
| **Ley de Jakob** (UX) | Los usuarios esperan que tu sitio funcione como los que ya conocen | Botón "atrás", menú arriba, enlaces subrayados |

---

## Guía paso a paso

### Puntos de control

| Momento | Comprueba que... |
| :--- | :--- |
| Después de crear las rutas | Navegas entre inicio, detalle, favoritos y 404 sin recarga completa; el estado compartido se conserva. |
| Después de configurar el build y el entorno | `npm run build` y `npm run preview` funcionan; la variable privada no aparece en el bundle. |
| Después del primer despliegue | Las rutas internas funcionan al recargar y los valores de entorno corresponden al entorno desplegado. |
| Antes de cerrar la entrega | Los PR, vistas previas, `git revert`, segundo hosting, README y Lighthouse están documentados. |

### Paso 1: Crear la aplicación nueva

Inicia una aplicación Vite nueva con el tema de cafeterías locales. No copies archivos ni el repositorio de ninguna clase anterior:

```bash
npm create vite@latest cafes-del-barrio -- --template react
cd cafes-del-barrio
npm install
git init
node -v        # React Router v8 requiere 22.22 o superior
```

Abre `package.json` y revisa la versión de `react` y `react-dom`. Si es anterior a 19.2.7 y quieres usar la v8 del enrutador, actualízalas (`npm i react@latest react-dom@latest`). Si prefieres no cambiar nada, usa `react-router@7` en el siguiente paso.

---

### Paso 2: Instalar React Router y activar el enrutador

```bash
npm i react-router
```

(o `npm i react-router@7` si tu entorno es anterior). Envuelve la aplicación en `BrowserRouter` en **`src/main.jsx`**:

```jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import { BrowserRouter } from 'react-router'
import './styles/tokens.css'
import './styles/global.css'
import App from './App.jsx'

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </StrictMode>,
)
```

> Si encuentras tutoriales con `import ... from 'react-router-dom'`, son de versiones anteriores. En la v8 ese paquete ya no existe.

---

### Paso 3: Estructura del proyecto

```text
cafes-del-barrio/
├── docs/                       # Capturas y documentación
├── public/
│   ├── img/
│   ├── favicon.png
│   └── robots.txt
├── src/
│   ├── components/
│   │   ├── Layout.jsx          # Estructura común + estado compartido
│   │   ├── Header.jsx          # Barra de navegación
│   │   ├── ListaCards.jsx      # Cuadrícula reutilizable (inicio y favoritos)
│   │   ├── EnlaceBoton.jsx     # Enlace con apariencia de botón
│   │   └── ...                 # componentes propios de la guía de cafeterías
│   ├── pages/
│   │   ├── Inicio.jsx
│   │   ├── Detalle.jsx
│   │   ├── Favoritos.jsx
│   │   └── NoEncontrada.jsx
│   ├── data/cafeterias.json
│   ├── styles/
│   ├── config.js               # Lectura centralizada de variables de entorno
│   ├── App.jsx                 # Solo declara las rutas
│   └── main.jsx
├── .env.example
├── .gitignore
├── LICENSE
├── README.md
├── vercel.json
└── package.json
```

Crea `src/data/cafeterias.json` con al menos 10 cafeterías ficticias y los campos consistentes `id`, `nombre`, `tipo`, `barrio`, `imagen` y `descripcion`. Usa imágenes propias o con licencia adecuada y evita incluir direcciones o datos personales reales.

---

### Paso 4: Configuración de entorno (`src/config.js`, `.env.example`)

**`.env.example`** (se versiona; los archivos reales no):

```text
# Copia este archivo a .env.local y ajusta los valores
VITE_APP_NAME=Catalogo de Peliculas
VITE_APP_ENV=local
VITE_SITE_URL=http://localhost:5173
```

Copia el archivo a `.env.local` y deja esos valores. Agrega esto al final del **`.gitignore`**:

```text
# Variables de entorno reales
.env
.env.*
!.env.example
```

**`src/config.js`** (un único lugar donde se lee el entorno, con valores por defecto):

```js
export const config = {
  nombre: import.meta.env.VITE_APP_NAME ?? 'Catálogo',
  entorno: import.meta.env.VITE_APP_ENV ?? 'local',
  urlSitio: import.meta.env.VITE_SITE_URL ?? '',
}
```

> Recuerda: todo lo que lleva `VITE_` termina escrito en el JavaScript que descarga cualquier visitante. Aquí solo hay nombres y URLs, nunca secretos.

---

### Paso 5: Layout, estado compartido y rutas

**`src/components/Layout.jsx`** guarda el estado que debe sobrevivir al cambiar de página y lo comparte con las rutas hijas mediante `Outlet`:

```jsx
import { useState } from 'react'
import { Outlet } from 'react-router'
import Header from './Header'
import Footer from './Footer'
import { config } from '../config'
import styles from './Layout.module.css'

function Layout() {
  const [favoritos, setFavoritos] = useState([])
  const [valoraciones, setValoraciones] = useState({})

  function alternarFavorito(id) {
    setFavoritos((actuales) =>
      actuales.includes(id)
        ? actuales.filter((favId) => favId !== id)
        : [...actuales, id]
    )
  }

  function guardarValoracion(id, valoracion) {
    setValoraciones((actuales) => ({ ...actuales, [id]: valoracion }))
  }

  return (
    <>
      <a href="#contenido" className={styles.saltar}>
        Saltar al contenido
      </a>

      <Header nombreSitio={config.nombre} totalFavoritos={favoritos.length} />

      <main id="contenido" className={styles.container}>
        <Outlet
          context={{ favoritos, valoraciones, alternarFavorito, guardarValoracion }}
        />
      </main>

      <Footer>
        <p>
          {config.nombre} | Entorno: {config.entorno} | Tu nombre
        </p>
      </Footer>
    </>
  )
}

export default Layout
```

**`Layout.module.css`**

```css
.container {
  max-width: var(--ancho-max);
  margin: 0 auto;
  padding: var(--espacio-4);
}

/* Enlace de salto: invisible hasta que recibe foco con el teclado */
.saltar {
  position: absolute;
  top: -100vh;
  left: var(--espacio-4);
  z-index: 10;
  padding: var(--espacio-2) var(--espacio-4);
  background-color: var(--color-primario);
  color: var(--color-sobre-primario);
  border-radius: var(--radio-sm);
  font-weight: var(--peso-fuerte);
}

.saltar:focus {
  top: var(--espacio-2);
}

@media (min-width: 600px) {
  .container {
    padding: var(--espacio-6);
  }
}
```

**`src/App.jsx`** ahora solo declara las rutas:

```jsx
import { Routes, Route } from 'react-router'
import Layout from './components/Layout'
import Inicio from './pages/Inicio'
import Detalle from './pages/Detalle'
import Favoritos from './pages/Favoritos'
import NoEncontrada from './pages/NoEncontrada'

function App() {
  return (
    <Routes>
      <Route element={<Layout />}>
        <Route index element={<Inicio />} />
        <Route path="item/:id" element={<Detalle />} />
        <Route path="favoritos" element={<Favoritos />} />
        <Route path="*" element={<NoEncontrada />} />
      </Route>
    </Routes>
  )
}

export default App
```

---

### Paso 6: `Header` con `NavLink`

**`src/components/Header.jsx`** (crea este componente para la nueva aplicación; el título de cada página pasa a ser el `h1` de la propia página):

```jsx
import { Link, NavLink } from 'react-router'
import styles from './Header.module.css'

// NavLink entrega { isActive }; la página actual se marca por forma (subrayado), no solo por color
function claseEnlace({ isActive }) {
  return `${styles.enlace} ${isActive ? styles.activo : ''}`
}

function Header({ nombreSitio, totalFavoritos }) {
  return (
    <header className={styles.header}>
      <Link to="/" className={styles.marca}>
        {nombreSitio}
      </Link>

      <nav aria-label="Principal">
        <ul className={styles.lista}>
          <li>
            {/* "end" evita que "/" quede activo en todas las rutas */}
            <NavLink to="/" end className={claseEnlace}>
              Inicio
            </NavLink>
          </li>
          <li>
            <NavLink to="/favoritos" className={claseEnlace}>
              Favoritos ({totalFavoritos})
            </NavLink>
          </li>
        </ul>
      </nav>
    </header>
  )
}

export default Header
```

**`Header.module.css`**

```css
.header {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: var(--espacio-2) var(--espacio-4);
  padding: var(--espacio-2) var(--espacio-4);
  background-color: var(--color-superficie);
  border-bottom: 1px solid var(--color-borde);
}

.marca {
  display: inline-flex;
  align-items: center;
  min-height: var(--objetivo-minimo);
  color: var(--color-texto);
  font-size: var(--texto-lg);
  font-weight: var(--peso-fuerte);
  text-decoration: none;
}

.lista {
  display: flex;
  gap: var(--espacio-2);
  list-style: none;
}

.enlace {
  display: inline-flex;
  align-items: center;
  min-height: var(--objetivo-minimo);
  padding: 0 var(--espacio-3);
  color: var(--color-texto-medio);
  border-bottom: 3px solid transparent;
  font-size: var(--texto-sm);
  font-weight: var(--peso-medio);
  text-decoration: none;
}

.enlace:hover {
  color: var(--color-texto);
}

.activo {
  color: var(--color-texto);
  border-bottom-color: var(--color-primario);
}
```

---

### Paso 7: Componentes de apoyo: `ListaCards`, `EnlaceBoton` y `Card` con enlace

**`src/components/ListaCards.jsx`** (la cuadrícula que antes vivía en `App`, ahora reutilizable):

```jsx
import Card from './Card'
import styles from './ListaCards.module.css'

function ListaCards({
  items,
  favoritos,
  valoraciones,
  onToggleFavorito,
  onGuardarValoracion,
}) {
  return (
    <section className={styles.grid}>
      {items.map((item) => (
        <Card
          key={item.id}
          id={item.id}
          titulo={item.nombre}
          categoria={item.tipo}
          barrio={item.barrio}
          imagen={item.imagen}
          descripcion={item.descripcion}
          esFavorito={favoritos.includes(item.id)}
          onToggleFavorito={() => onToggleFavorito(item.id)}
          valoracion={valoraciones[item.id]}
          onGuardarValoracion={(valoracion) => onGuardarValoracion(item.id, valoracion)}
        />
      ))}
    </section>
  )
}

export default ListaCards
```

**`ListaCards.module.css`** (las reglas de la cuadrícula salen de `App.module.css`, que ya no se usa):

```css
.grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--espacio-4);
  margin-top: var(--espacio-6);
}

@media (min-width: 600px) {
  .grid {
    grid-template-columns: repeat(2, 1fr);
    gap: var(--espacio-6);
  }
}

@media (min-width: 900px) {
  .grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

@media (min-width: 1200px) {
  .grid {
    grid-template-columns: repeat(4, 1fr);
  }
}
```

**`src/components/EnlaceBoton.jsx`** (navegar es un enlace, aunque se vea como botón):

```jsx
import { Link } from 'react-router'
import styles from './Boton.module.css'

function EnlaceBoton({ to, children, variante = 'primario' }) {
  return (
    <Link to={to} className={`${styles.boton} ${styles[variante]}`}>
      {children}
    </Link>
  )
}

export default EnlaceBoton
```

En **`Boton.module.css`**, agrega estas líneas dentro de `.boton` para que también funcione en un enlace:

```css
  display: inline-flex;
  align-items: center;
  justify-content: center;
  text-decoration: none;
```

**`Card.jsx`**: crea una tarjeta propia para cada cafetería. Recibe `id` y el nombre pasa a ser un enlace al detalle.

```jsx
import { Link } from 'react-router'
// ... resto de imports sin cambios

function Card({ id, titulo, categoria, barrio, imagen, descripcion, /* ... */ }) {
  // ... estado y funciones sin cambios

  return (
    <article className={styles.card}>
      <img className={styles.image} src={imagen} alt={`Imagen de ${titulo}`} />
      <div className={styles.body}>
        <span className={styles.tag}>{categoria} · {barrio}</span>
        <h3 className={styles.title}>
          <Link to={`/item/${id}`} className={styles.enlace}>
            {titulo}
          </Link>
        </h3>
        {/* ... resto sin cambios */}
      </div>
    </article>
  )
}
```

Agrega a `Card.module.css`:

```css
.enlace {
  color: inherit;
  text-decoration: none;
}

.enlace:hover {
  text-decoration: underline;
}
```

> Las imágenes deben empezar por `/` (`/img/item-1.jpg`). Una ruta relativa como `img/item-1.jpg` funciona en `/` pero se rompe en `/item/3`, porque el navegador la busca en `/item/img/item-1.jpg`.

---

### Paso 8: Las cuatro páginas

**`src/pages/Inicio.jsx`**: crea la página de inicio de la guía. Implementa la búsqueda, los filtros y los estados vacíos para las cafeterías; toma favoritos y valoraciones del `Outlet` y declara su propio `<title>`.

```jsx
import { useState } from 'react'
import { useOutletContext } from 'react-router'
import cafes from '../data/cafeterias.json'
import SearchBar from '../components/SearchBar'
import Filtros from '../components/Filtros'
import EstadoVacio from '../components/EstadoVacio'
import Boton from '../components/Boton'
import ListaCards from '../components/ListaCards'
import { config } from '../config'
import styles from './Inicio.module.css'

const tipos = [...new Set(cafes.map((cafe) => cafe.tipo))].sort((a, b) =>
  a.localeCompare(b, 'es')
)
const barrios = [...new Set(cafes.map((cafe) => cafe.barrio))].sort((a, b) =>
  a.localeCompare(b, 'es')
)

function Inicio() {
  const { favoritos, valoraciones, alternarFavorito, guardarValoracion } =
    useOutletContext()

  const [busqueda, setBusqueda] = useState('')
  const [tipo, setTipo] = useState('todos')
  const [barrio, setBarrio] = useState('todos')

  function limpiarFiltros() {
    setBusqueda('')
    setTipo('todos')
    setBarrio('todos')
  }

  const hayFiltros = busqueda !== '' || tipo !== 'todos' || barrio !== 'todos'
  const texto = busqueda.trim().toLowerCase()

  const cafesFiltrados = cafes.filter((cafe) => {
    const coincideTexto = cafe.nombre.toLowerCase().includes(texto)
    const coincideTipo = tipo === 'todos' || cafe.tipo === tipo
    const coincideBarrio = barrio === 'todos' || cafe.barrio === barrio
    return coincideTexto && coincideTipo && coincideBarrio
  })

  let contenido
  if (cafes.length === 0) {
    contenido = (
      <EstadoVacio
        titulo="Todavía no hay elementos"
        mensaje="La guía no tiene cafeterías para mostrar por ahora."
      />
    )
  } else if (cafesFiltrados.length === 0) {
    contenido = (
      <EstadoVacio
        titulo="No encontramos resultados"
        mensaje="Ningún elemento coincide con tu búsqueda y los filtros actuales."
      >
        <Boton variante="primario" onClick={limpiarFiltros}>
          Limpiar filtros
        </Boton>
      </EstadoVacio>
    )
  } else {
    contenido = (
      <ListaCards
        items={cafesFiltrados}
        favoritos={favoritos}
        valoraciones={valoraciones}
        onToggleFavorito={alternarFavorito}
        onGuardarValoracion={guardarValoracion}
      />
    )
  }

  return (
    <>
      <title>{`Inicio | ${config.nombre}`}</title>

      <section className={styles.intro}>
        <h1>Cafeterías del barrio</h1>
        <p>Encuentra un lugar para tu próxima pausa.</p>
      </section>

      <SearchBar
        valor={busqueda}
        onCambio={setBusqueda}
        placeholder="Buscar cafeterías..."
      />

      <Filtros
        tipos={tipos}
        barrios={barrios}
        tipo={tipo}
        barrio={barrio}
        onTipo={setTipo}
        onBarrio={setBarrio}
        onLimpiar={limpiarFiltros}
        hayFiltros={hayFiltros}
      />

      <p className={styles.resultados} aria-live="polite">
        Mostrando {cafesFiltrados.length} de {cafes.length} cafeterías
      </p>

      {contenido}
    </>
  )
}

export default Inicio
```

**`Inicio.module.css`**

```css
.intro {
  padding: var(--espacio-6) 0;
  text-align: center;
}

.intro h1 {
  font-size: var(--texto-2xl);
  line-height: 1.15;
}

.intro p {
  margin-top: var(--espacio-2);
  color: var(--color-texto-suave);
}

.resultados {
  margin-top: var(--espacio-4);
  color: var(--color-texto-suave);
  font-size: var(--texto-sm);
  text-align: center;
}
```

> Observa un efecto de usar estado local: si buscas algo, entras a un detalle y vuelves, **los filtros se reinician**. Es un buen caso para el reto de `useSearchParams` (guardar los filtros en la URL).

**`src/pages/Detalle.jsx`**: lee el `id` de la URL, busca el elemento y maneja el caso de que no exista.

```jsx
import { Link, useOutletContext, useParams } from 'react-router'
import cafes from '../data/cafeterias.json'
import Estrellas from '../components/Estrellas'
import Boton from '../components/Boton'
import EstadoVacio from '../components/EstadoVacio'
import EnlaceBoton from '../components/EnlaceBoton'
import { config } from '../config'
import styles from './Detalle.module.css'

function Detalle() {
  const { id } = useParams()   // los parámetros de la URL siempre son texto
  const { favoritos, valoraciones, alternarFavorito } = useOutletContext()

  const item = cafes.find((cafeteria) => cafeteria.id === Number(id))

  if (!item) {
    return (
      <>
        <title>{`Cafetería no encontrada | ${config.nombre}`}</title>
        <EstadoVacio
          titulo="No encontramos esta cafetería"
          mensaje="El enlace puede estar incompleto o la cafetería ya no existe."
        >
          <EnlaceBoton to="/">Volver a la guía</EnlaceBoton>
        </EstadoVacio>
      </>
    )
  }

  const esFavorito = favoritos.includes(item.id)
  const valoracion = valoraciones[item.id]

  return (
    <article className={styles.detalle}>
      <title>{`${item.nombre} | ${config.nombre}`}</title>

      <Link to="/" className={styles.volver}>
        Volver a la guía
      </Link>

      <img className={styles.imagen} src={item.imagen} alt={`Imagen de ${item.nombre}`} />

      <div className={styles.info}>
        <p className={styles.meta}>
          {item.tipo} | {item.barrio}
        </p>
        <h1 className={styles.titulo}>{item.nombre}</h1>
        <p className={styles.descripcion}>{item.descripcion}</p>

        {valoracion ? (
          <Estrellas valor={valoracion.puntaje} />
        ) : (
          <p className={styles.meta}>Sin valoración todavía</p>
        )}

        <Boton
          onClick={() => alternarFavorito(item.id)}
          aria-pressed={esFavorito}
        >
          {esFavorito ? 'Quitar de favoritos' : 'Agregar a favoritos'}
        </Boton>
      </div>
    </article>
  )
}

export default Detalle
```

**`Detalle.module.css`**

```css
.detalle {
  display: grid;
  gap: var(--espacio-6);
}

.volver {
  display: inline-flex;
  align-items: center;
  min-height: var(--objetivo-minimo);
  color: var(--color-primario);
}

.imagen {
  width: 100%;
  max-width: 420px;
  aspect-ratio: var(--proporcion-imagen);
  object-fit: cover;
  border-radius: var(--radio-md);
}

.info {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: var(--espacio-3);
}

.titulo {
  font-size: var(--texto-2xl);
  line-height: 1.15;
}

.meta {
  color: var(--color-texto-suave);
}

.descripcion {
  max-width: 65ch;
  color: var(--color-texto-medio);
}

@media (min-width: 900px) {
  .detalle {
    grid-template-columns: minmax(0, 420px) 1fr;
    align-items: start;
  }
}
```

**`src/pages/Favoritos.jsx`**

```jsx
import { useOutletContext } from 'react-router'
import cafes from '../data/cafeterias.json'
import ListaCards from '../components/ListaCards'
import EstadoVacio from '../components/EstadoVacio'
import EnlaceBoton from '../components/EnlaceBoton'
import { config } from '../config'

function Favoritos() {
  const { favoritos, valoraciones, alternarFavorito, guardarValoracion } =
    useOutletContext()

  const marcados = cafes.filter((cafeteria) => favoritos.includes(cafeteria.id))

  return (
    <>
      <title>{`Favoritos | ${config.nombre}`}</title>
      <h1>Mis favoritos</h1>

      {marcados.length === 0 ? (
        <EstadoVacio
          titulo="Aún no tienes favoritos"
          mensaje="Marca cafeterías con el botón de favorito y aparecerán aquí."
        >
          <EnlaceBoton to="/">Explorar cafeterías</EnlaceBoton>
        </EstadoVacio>
      ) : (
        <ListaCards
          items={marcados}
          favoritos={favoritos}
          valoraciones={valoraciones}
          onToggleFavorito={alternarFavorito}
          onGuardarValoracion={guardarValoracion}
        />
      )}
    </>
  )
}

export default Favoritos
```

**`src/pages/NoEncontrada.jsx`** (la página 404 de la ruta `*`):

```jsx
import EstadoVacio from '../components/EstadoVacio'
import EnlaceBoton from '../components/EnlaceBoton'
import { config } from '../config'

function NoEncontrada() {
  return (
    <>
      <title>{`Página no encontrada | ${config.nombre}`}</title>
      <EstadoVacio
        titulo="Página no encontrada"
        mensaje="La dirección que escribiste no existe o cambió de lugar."
      >
        <EnlaceBoton to="/">Ir al inicio</EnlaceBoton>
      </EstadoVacio>
    </>
  )
}

export default NoEncontrada
```

Prueba en el servidor local: navega por los enlaces, usa el botón "atrás" del navegador, entra a `/item/999` y a `/ruta-que-no-existe`. Comprueba también que los favoritos se conservan al cambiar de página (no al recargar).

---

### Paso 9: Metadatos y archivos públicos

En **`index.html`**, completa el `<head>`. La sintaxis `%VITE_SITE_URL%` hace que Vite sustituya el valor de la variable durante el build; las etiquetas Open Graph deben estar aquí, en el HTML estático, porque los rastreadores de redes sociales no ejecutan JavaScript.

```html
<meta name="description" content="Catálogo interactivo de [tu temática]: explora, filtra, valora y guarda tus favoritos." />
<meta name="theme-color" content="#0f172a" />

<meta property="og:type" content="website" />
<meta property="og:title" content="Catálogo de [tu temática]" />
<meta property="og:description" content="Explora, filtra, valora y guarda tus favoritos." />
<meta property="og:image" content="%VITE_SITE_URL%/og.png" />
```

Coloca una imagen `og.png` (alrededor de 1200 x 630 px, con licencia que puedas usar) en `public/`. Y crea **`public/robots.txt`**:

```text
User-agent: *
Allow: /
```

---

### Paso 10: Reescritura para el SPA (`vercel.json`)

Crea **`vercel.json`** en la raíz del proyecto (junto a `package.json`):

```json
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
}
```

Las plataformas sirven primero los archivos reales (`/assets/...`, `/img/...`) y aplican la regla solo a lo que no existe. Más adelante, en el Paso 13, verás qué pasa **sin** este archivo.

---

### Paso 11: Build, `dist/` y prueba de exposición de variables

```bash
npm run build
npm run preview
```

Revisa la salida del build (archivos generados, tamaños y advertencias) y abre `http://localhost:4173`. Luego inspecciona `dist/`:

```bash
ls -lh dist dist/assets
```

**Prueba de exposición (hazla y luego bórrala):**

1. Agrega temporalmente estas líneas a tu `.env.local`:

```text
CLAVE_PRIVADA_PRUEBA=valor-secreto-abc123
VITE_CLAVE_PUBLICA_PRUEBA=valor-publico-xyz789
```

2. Muestra ambas en cualquier componente temporal: `console.log(import.meta.env.CLAVE_PRIVADA_PRUEBA, import.meta.env.VITE_CLAVE_PUBLICA_PRUEBA)`.
3. Ejecuta `npm run build` y busca los valores en el resultado:

```bash
grep -r "valor-secreto-abc123" dist || echo "La variable sin VITE_ NO llegó al bundle"
grep -r "valor-publico-xyz789" dist && echo "La variable VITE_ SI quedó escrita en el bundle"
```

4. Elimina las líneas de prueba y el `console.log`. Anota el resultado en tu README: es la demostración de por qué los secretos no pueden vivir en el frontend.

Documenta en el README: el tamaño total de `dist/`, los nombres de los archivos con hash y qué advertencias (si hubo) apareció.

---

### Paso 12: Repositorio, primera publicación y variables por entorno

1. Crea un **repositorio nuevo y vacío** en GitHub con el nombre de tu proyecto (sin README ni `.gitignore`).
2. Verifica antes del primer commit que no se suba nada indebido:

```bash
git init
git status            # No deben aparecer node_modules, dist ni .env.local
git add .
git commit -m "chore: crear base de la guia multipagina"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/NOMBRE_DE_TU_REPO.git
git push -u origin main
```

3. En [vercel.com](https://vercel.com/), importa el repositorio (**Add New... > Project**). Verifica *Framework Preset*: **Vite**, *Build Command*: `npm run build`, *Output Directory*: `dist`.
4. **Antes de desplegar**, en *Environment Variables* agrega:

| Variable | Production | Preview |
| :--- | :--- | :--- |
| `VITE_APP_NAME` | `Catalogo de Peliculas` | `Catalogo de Peliculas` |
| `VITE_APP_ENV` | `produccion` | `vista previa` |
| `VITE_SITE_URL` | `https://tu-proyecto.vercel.app` | (la de la vista previa, o déjala igual) |

   Marca el entorno correspondiente para cada valor (puedes crear una variable distinta por entorno).
5. Despliega. Abre la URL y comprueba en el pie de página que dice `Entorno: produccion`.

> Si cambias una variable después, **tienes que volver a desplegar** para que se aplique: los valores se incrustan en el build.

---

### Paso 13: Flujo de ramas, Pull Request, vista previa y falla provocada

**13.1: Primera rama: probar qué pasa sin `vercel.json`**

En la rama de trabajo haz el cambio y súbelo **sin** el `vercel.json` (si ya lo creaste, bórralo en este commit para la demostración):

```bash
git checkout -b feature/rutas
# ... implementa las rutas (Pasos 2 a 8) y commitea por partes
git add .
git commit -m "feat: agregar rutas con React Router y layout compartido"
git push -u origin feature/rutas
```

Abre un **Pull Request** en GitHub. Vercel comentará con la URL de **vista previa**. Ábrela, navega a `/favoritos` con los enlaces (funciona) y luego **recarga la página con F5**: aparece un 404. Es el síntoma de un SPA sin reescritura. Anota la URL y la captura.

**13.2: Corregir**

```bash
# Agrega vercel.json (Paso 10)
git add vercel.json
git commit -m "fix: agregar reescritura para recargar rutas internas del SPA"
git push
```

La vista previa se actualiza sola. Comprueba que `/favoritos` y `/item/3` ya sobreviven a la recarga. Fusiona el PR (**Merge pull request**), elimina la rama y actualiza tu copia local:

```bash
git checkout main
git pull
```

**13.3: Segunda rama: variables, build y documentación**

```bash
git checkout -b feature/entorno-y-build
# ... config.js, .env.example, metadatos, documentación del build
git add .
git commit -m "feat: agregar configuracion por entorno y metadatos"
git push -u origin feature/entorno-y-build
```

Abre el PR, verifica en la vista previa que el pie dice `Entorno: vista previa` y fusiona. Comprueba que producción dice `Entorno: produccion`.

**13.4: Error provocado y `git revert`**

1. En una rama `fix/prueba-revert`, introduce un error visible (por ejemplo, cambia un texto de forma incorrecta o rompe un import), fusiónalo y comprueba que producción se rompe o cambia.
2. Revierte con Git (no con el panel de la plataforma):

```bash
git checkout main
git pull
git log --oneline            # Identifica el commit a deshacer
git revert <hash-del-commit>
git push
```

3. Comprueba que producción se restaura y que el historial conserva ambos commits (el error y su reversión). Anota en el README qué hiciste y por qué se prefirió `git revert` para la corrección definitiva.

---

### Paso 14: Segunda plataforma y tabla comparativa

Despliega **el mismo repositorio** en una segunda plataforma. Ejemplos de configuración:

**Netlify:** *Add new site > Import an existing project*, elige tu repositorio, *Build command*: `npm run build`, *Publish directory*: `dist`. Crea `public/_redirects` con:

```text
/*    /index.html   200
```

**Cloudflare Pages:** crea un proyecto conectado a GitHub, *Build command*: `npm run build`, *Build output directory*: `dist`. Si no hay un `404.html` en el proyecto, la plataforma trata el sitio como SPA automáticamente.

En ambas, configura las mismas variables `VITE_*` y observa qué diferencias encuentras. Registra en una tabla de tu README datos **de tu propia experiencia**:

| Criterio | Vercel | Plataforma 2 |
| :--- | :--- | :--- |
| Tiempo desde el `push` hasta la URL activa | | |
| Pasos de configuración necesarios | | |
| Cómo se resolvió el fallback del SPA | | |
| Vistas previas por rama o PR | | |
| Configuración de variables por entorno | | |
| Términos de uso comercial del plan gratuito (con enlace a la fuente) | | |
| Claridad de los registros del build | | |
| Qué te pareció más cómodo o más confuso | | |

Cierra con un párrafo: **¿cuál elegirías para este proyecto y por qué?** ¿Y si el proyecto tuviera un cliente que paga?

---

### Paso 15: Plantilla de README del proyecto

Reemplaza el README de la plantilla de Vite por uno propio. Sin emojis ni adornos decorativos:

````markdown
# Nombre del proyecto

Descripción breve (2 o 3 líneas): qué es, para quién y qué problema resuelve.

**URL de producción:** https://tu-proyecto.vercel.app
**Segunda plataforma (comparativo):** https://tu-proyecto.netlify.app

![Captura de la página de inicio](docs/captura-inicio.png)

## Funcionalidades

- Catálogo generado desde un archivo JSON, con búsqueda y filtros por género y año.
- Página de detalle por elemento y página de favoritos.
- Valoración con estrellas y comentario, con validación.
- (Lo que tu proyecto tenga)

## Tecnologías

React, Vite, React Router, CSS Modules (con las versiones de tu package.json).

## Rutas

| Ruta | Página |
| :--- | :--- |
| `/` | Catálogo con búsqueda y filtros |
| `/item/:id` | Detalle de un elemento |
| `/favoritos` | Elementos marcados como favoritos |
| `*` | Página no encontrada |

## Instalación y scripts

    npm install
    npm run dev        # servidor de desarrollo
    npm run build      # build de produccion en dist/
    npm run preview    # servir dist/ localmente

Requiere Node 22.22 o superior (indica la versión que usaste).

## Variables de entorno

Copia `.env.example` a `.env.local`. Todas las variables con prefijo `VITE_` son públicas y quedan visibles en el código del navegador: no se deben usar para secretos.

| Variable | Descripción | Ejemplo |
| :--- | :--- | :--- |
| `VITE_APP_NAME` | Nombre mostrado en la interfaz | `Catalogo de Peliculas` |
| `VITE_APP_ENV` | Entorno (local, vista previa, produccion) | `local` |
| `VITE_SITE_URL` | URL base del sitio (metadatos Open Graph) | `http://localhost:5173` |

## Estructura del proyecto

(Árbol de carpetas comentado)

## Flujo de trabajo y despliegue

- `main` es la rama de producción; cada push a `main` despliega.
- Cada cambio se hace en una rama `feature/*`, se revisa en un Pull Request y se prueba en su vista previa.
- Vistas previas de los PR: (enlaces o capturas)
- Error provocado y revertido con `git revert`: (commit del error y de la reversión)

## Build

Tamaño de `dist/`, archivos generados y advertencias. Resultado de la prueba de exposición de variables (qué llegó al bundle y qué no).

## Comparativo de plataformas

(Tu tabla y tu decisión justificada)

## Calidad

Resultados de Lighthouse en producción: Rendimiento, Accesibilidad, Buenas prácticas y SEO (con fecha y captura).

## Publicación responsable

- **Licencias y créditos de imágenes y fuentes:** autor, fuente y licencia de cada recurso.
- **Datos personales:** qué datos recoge la aplicación (ninguno, en esta versión) y dónde se almacenan.
- **Normas que aplicarían si el sitio fuera real:** análisis breve (datos personales, derechos de autor, accesibilidad, delitos informáticos).
- **Licencia del código:** ver `LICENSE`.

## Autor

Nombre y contacto.
````

También crea el archivo **`LICENSE`** (por ejemplo, el texto de la licencia MIT con tu nombre y el año).

---

### Paso 16: Auditoría final antes de entregar

1. **Producción:** recarga `/`, `/favoritos` y `/item/3` con F5. Entra a una ruta inexistente. Prueba el botón "atrás".
2. **Teclado:** `Tab` por toda la aplicación, usa el enlace de salto y comprueba que la página actual se distingue en el menú.
3. **Entornos:** el pie dice `Entorno: produccion` en producción y `vista previa` en la vista previa.
4. **Secretos:** `git log -p` o `git grep` buscando cualquier clave o `.env`. Si encuentras algo, **revócalo primero**.
5. **Repositorio:** que no estén `node_modules`, `dist` ni `.env.local`. Que exista `LICENSE` y `.env.example`.
6. **Lighthouse en la URL de producción:** modo móvil. Accesibilidad y Buenas prácticas de 90 o más; anota Rendimiento y SEO.
7. **Compartir:** pega tu URL en un chat para ver la tarjeta de vista previa (título, descripción, imagen).
8. **README:** una persona que no conoce el proyecto debería poder ejecutarlo y entender cómo se publica solo leyéndolo.

---

## Otras alternativas técnicas y retos opcionales

1. **Integración continua con GitHub Actions:** un flujo que ejecute el lint y el build en cada PR, independiente de la plataforma. Crea `.github/workflows/ci.yml` (usa las versiones vigentes de las acciones):

   ```yaml
   name: CI
   on:
     pull_request:
     push:
       branches: [main]
   jobs:
     build:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v4
         - uses: actions/setup-node@v4
           with:
             node-version: 22
             cache: npm
         - run: npm ci
         - run: npm run lint
         - run: npm run build
   ```

2. **Protección de la rama `main`:** en GitHub (*Settings > Branches*), exige Pull Request y que el CI pase antes de fusionar.
3. **Filtros en la URL con `useSearchParams`:** que `/?tipo=especialidad&barrio=Centro` conserve los filtros al compartir el enlace, recargar o volver desde un detalle.
4. **Carga diferida de rutas:** que cada página se descargue solo cuando se visita.

   ```jsx
   import { lazy, Suspense } from 'react'

   const Detalle = lazy(() => import('./pages/Detalle'))
   // ...
   <Suspense fallback={<p>Cargando...</p>}>
     <Routes>{/* ... */}</Routes>
   </Suspense>
   ```

   Compara los archivos de `dist/assets` antes y después.
5. **Cabeceras de seguridad** en `vercel.json`:

   ```json
   "headers": [
     {
       "source": "/(.*)",
       "headers": [
         { "key": "X-Content-Type-Options", "value": "nosniff" },
         { "key": "Referrer-Policy", "value": "strict-origin-when-cross-origin" },
         { "key": "X-Frame-Options", "value": "DENY" }
       ]
     }
   ]
   ```

   Verifícalas con las herramientas de desarrollo del navegador (pestaña Red). Una `Content-Security-Policy` es más potente pero requiere ajustar las fuentes externas.
6. **GitHub Pages:** requiere la opción `base: '/nombre-del-repo/'` en `vite.config.js`, `<BrowserRouter basename={import.meta.env.BASE_URL}>`, un workflow de Actions que publique `dist/` y un `404.html` (copia de `index.html`) o `HashRouter`.
7. **Dominio propio:** conecta un dominio o subdominio y comprueba el certificado HTTPS.
8. **Analítica respetuosa de la privacidad** (por ejemplo, la que ofrece la propia plataforma) y su efecto en la declaración de datos.
9. **Monitoreo:** un servicio de comprobación de disponibilidad (*uptime*) que te avise si el sitio se cae, y un servicio de seguimiento de errores del navegador.
10. **Dependabot o `npm audit` programado:** actualizaciones y alertas de seguridad de dependencias.
11. **Modo de datos de React Router o Next.js/Astro:** explora el modo de datos (`createBrowserRouter`) o un framework con renderizado en servidor para comparar SEO y arquitectura.
12. **Docker y Nginx:** empaqueta `dist/` en una imagen con Nginx y la regla `try_files $uri /index.html;` para entender el despliegue en un servidor propio.

---

## Checklist de verificación y solución rápida de errores

### Checklist antes de entregar

- [ ] Rutas `/`, `/item/:id`, `/favoritos` y `*` funcionando, con `Layout` y `Outlet`.
- [ ] Navegación con `Link` y `NavLink`; ningún `<a href>` interno; enlace de salto; título distinto por página.
- [ ] `/item/999` y una ruta inexistente muestran mensajes útiles con una salida.
- [ ] `npm run build` sin errores y `npm run preview` probado; `dist/` revisado y documentado.
- [ ] `src/config.js` con variables `VITE_*`; `.env.example` versionado; `.env` y `.env.local` ignorados.
- [ ] Prueba de exposición realizada y documentada (variable sin `VITE_` ausente del bundle).
- [ ] Valor distinto de `VITE_APP_ENV` en Production y Preview.
- [ ] Mínimo 2 PR fusionados desde `feature/*`, con sus vistas previas registradas.
- [ ] Recargar `/favoritos` y `/item/3` funciona en producción (`vercel.json` o equivalente).
- [ ] Error provocado revertido con `git revert`, visible en el historial.
- [ ] Segunda plataforma desplegada y tabla comparativa con datos propios, con decisión justificada.
- [ ] `LICENSE`, créditos de imágenes y fuentes, declaración de datos y análisis de normas aplicables.
- [ ] Sin secretos, `.env`, `dist` ni `node_modules` en el repositorio ni en su historial.
- [ ] README propio completo, con URL de producción y capturas.
- [ ] Metadatos (`description` y Open Graph) y `robots.txt`.
- [ ] Lighthouse en producción: Accesibilidad y Buenas prácticas de 90 o más; Rendimiento y SEO reportados.

### Prueba de aceptación antes de entregar

1. Abre inicio, detalle, favoritos y una ruta inexistente; cada ruta debe mostrar contenido adecuado.
2. Recarga directamente `/favoritos` y `/item/3` en producción y verifica que no haya 404.
3. Comprueba navegación con teclado, enlace de salto, página activa y título de pestaña por ruta.
4. Ejecuta build y preview; revisa `dist/` y confirma que no se expongan secretos.
5. Verifica los PR y sus vistas previas, el despliegue en la segunda plataforma y el `git revert` registrado.

### Errores frecuentes

* **404 al recargar una ruta interna en producción (pero funciona al navegar con los enlaces):** falta la regla de reescritura. En Vercel, agrega `vercel.json` con `rewrites`; en Netlify, `public/_redirects`. Si ya lo tienes y no funciona, revisa que esté en la **raíz** del proyecto, que esté commiteado y que no haya opciones como `cleanUrls` que alteren el destino.
* **`Cannot find module 'react-router-dom'` o importaciones que no existen:** estás siguiendo un tutorial antiguo. Con la v8 todo se importa de `react-router` (y `RouterProvider` de `react-router/dom`).
* **El proyecto no instala o falla con React Router v8:** la v8 exige Node 22.22 o superior y React 19.2.7 o superior. Actualiza o instala `react-router@7`.
* **`useHref() may be used only in the context of a <Router> component`:** usaste `Link`, `NavLink` o un hook del enrutador fuera de `BrowserRouter`. Revisa `main.jsx`.
* **Los favoritos desaparecen al navegar:** estás usando `<a href>` (recarga la página) o el estado vive dentro de una página en lugar del `Layout`.
* **Los favoritos desaparecen al recargar (F5):** es lo esperado, porque viven en la memoria de la aplicación. La persistencia se verá más adelante.
* **`item` es `undefined` en el detalle aunque el `id` existe:** `useParams()` devuelve texto y los `id` del JSON son números. Compara con `Number(id)`.
* **`useOutletContext()` devuelve `undefined` o falla al desestructurar:** la página no se está renderizando dentro de un `Outlet` con `context`. Revisa que la ruta sea hija del `Layout`.
* **Las imágenes no cargan en `/item/3` pero sí en `/`:** la ruta es relativa (`img/foto.jpg`). Usa una ruta que empiece por `/`.
* **Todos los enlaces del menú aparecen activos (o `Inicio` siempre activo):** falta la propiedad `end` en el `NavLink` de `/`.
* **`import.meta.env.VITE_X` es `undefined`:** el nombre no empieza con `VITE_`, hay un error de tipeo, el archivo `.env` no está en la raíz del proyecto o no reiniciaste el servidor.
* **`process.env` no está definido:** Vite no usa `process.env` en el navegador. Usa `import.meta.env`.
* **Cambié una variable en Vercel y el sitio muestra el valor viejo:** las variables se incrustan durante el build. Vuelve a desplegar.
* **En local funciona, pero el build falla en la plataforma:** causas habituales: mayúsculas y minúsculas distintas en nombres de archivos (Linux las distingue), una dependencia instalada solo en tu computador y ausente en `package.json`, una versión de Node diferente, una variable necesaria para el build que no está configurada, o un `package-lock.json` desactualizado.
* **Aparece una advertencia de archivos mayores a 500 KB:** revisa imágenes importadas desde `src/` y considera la carga diferida de rutas.
* **La vista previa pide iniciar sesión:** la protección de despliegues de la plataforma está activa para las vistas previas. Es una opción del proyecto, no un error.
* **`npm run preview` muestra una versión vieja:** sirve lo que hay en `dist/`. Ejecuta `npm run build` de nuevo.
* **Subí un `.env` o una clave a GitHub:** **revoca la clave primero** y genera una nueva. Borrar el archivo en un commit posterior no elimina el secreto del historial.
* **Pantalla en blanco en producción:** abre la consola del navegador. Suele ser una ruta de recursos incorrecta (por ejemplo, `base` mal configurado en GitHub Pages) o un error de JavaScript que solo aparece en el build.
* **La plataforma no despliega al hacer `push`:** revisa que el repositorio y la rama de producción correctos estén conectados, que la integración con GitHub esté activa y los registros del último despliegue.
* **`git revert` pide resolver conflictos:** otros commits posteriores tocaron las mismas líneas. Resuélvelos como en una fusión (`git status` indica los archivos) y continúa con `git revert --continue`.

---

## Recursos y documentación

Los planes, términos y normas cambian. Para decisiones reales, consulta siempre la versión vigente en:

* **React Router:** reactrouter.com (instalación en modo declarativo, guía de actualización a la v8 y guía de accesibilidad).
* **Vite:** vite.dev/guide/env-and-mode (variables de entorno) y vite.dev/guide/static-deploy (despliegue de sitios estáticos).
* **Vercel:** vercel.com/docs/deployments/environments (entornos y vistas previas) y vercel.com/docs/limits/fair-use-guidelines (uso justo y uso comercial).
* **Netlify:** netlify.com/legal/acceptable-use-policy y sus condiciones de uso.
* **Cloudflare Pages:** developers.cloudflare.com/pages/configuration/serving-pages y sus términos específicos de servicio.
* **GitHub Pages:** docs.github.com, sección de límites de GitHub Pages.
* **Normativa colombiana:** Gestor Normativo de la Función Pública (funcionpublica.gov.co/eva/gestornormativo), SUIN-Juriscol (suin-juriscol.gov.co), Superintendencia de Industria y Comercio (sic.gov.co, protección de datos personales y RNBD) y Dirección Nacional de Derecho de Autor.
* **Accesibilidad:** W3C WAI (w3.org/WAI) y la Resolución 1519 de 2020 del MinTIC.

## Ejemplos en la industria

- Plataformas de streaming: usan rutas de catálogo y detalle sin recargar toda la aplicación.
- Tiendas en línea: mantienen carrito y navegación entre categorías y fichas de producto.
- Herramientas SaaS: combinan rutas protegidas, vistas previas y despliegues por entorno.
- Servicios públicos: requieren accesibilidad, metadatos claros y manejo responsable de datos.

## Reflexión final

Responde:

1. ¿Qué diferencia existe entre navegar con recarga completa y navegar mediante React Router?
2. ¿Qué pasos ejecuta una plataforma al generar una URL pública?
3. ¿Qué información puede exponer accidentalmente una variable mal configurada?
4. ¿Qué criterios utilizaste para elegir una segunda plataforma de despliegue?
5. ¿Qué responsabilidad técnica y legal asumimos al publicar una aplicación en Internet?