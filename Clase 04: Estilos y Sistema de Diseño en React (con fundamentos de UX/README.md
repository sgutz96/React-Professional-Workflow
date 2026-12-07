# Clase 04: Estilos y sistema de diseño en React (con fundamentos de UX/UI)

## Ficha rápida

- **Duración:** sesión de 3 horas, con una cuarta hora opcional; trabajo autónomo estimado de 3 a 4 horas.
- **Conocimientos previos:** componentes, `props`, `useState` y CSS básico (Clases 02–03).
- **Punto de partida:** proyecto nuevo creado con Vite; no reutilices archivos ni estilos de otras clases.
- **Herramientas:** React, Vite, CSS Modules, Figma, navegador con DevTools, Lighthouse, Git y Vercel.
- **Resultado esperado:** agenda de eventos culturales con sistema de diseño propio, tokens CSS, estilos modulares, diseño mobile-first y accesibilidad verificada.

## Tabla de contenidos

- [Objetivo](#objetivo)
- [Tarea](#tarea)
- [Fundamentos UX/UI](#fundamentos-uxui)
- [Rúbrica de evaluación](#rúbrica-de-evaluación-nota-máxima-de-50)
- [Dinámica de clase](#dinámica-de-clase-de-una-agenda-cultural-a-un-sistema-de-diseño)
- [Fundamentos teóricos](#fundamentos-teóricos-de-la-semana)
- [Guía paso a paso](#guía-paso-a-paso)
- [Alternativas y retos opcionales](#otras-alternativas-técnicas-y-retos-opcionales)
- [Checklist y solución de errores](#checklist-de-verificación-y-solución-rápida-de-errores)
- [Recursos y documentación](#recursos-y-documentación)
- [Ejemplos en la industria](#ejemplos-en-la-industria)
- [Reflexión final](#reflexión-final)

## Objetivo

Construir desde cero una agenda digital de eventos culturales y definir un sistema de diseño propio, accesible y responsivo en Figma, trasladándolo a React con variables CSS y CSS Modules.

## Tarea

### Crear una agenda cultural con un sistema de diseño propio

> **Entrega individual · Trabajo autónomo fuera de clase**
>
> **Punto de partida:** aplicación y repositorio nuevos creados con Vite. La temática de esta clase es una agenda de eventos culturales, distinta a las de las clases anteriores.
>
> **Tiempo estimado de trabajo autónomo:** 3 a 4 horas.

### ¿Qué vas a desarrollar?

Crearás una agenda de eventos culturales desde cero, con al menos seis eventos de ejemplo, componentes propios y una interacción de búsqueda y favoritos implementada nuevamente. Definirás reglas visuales compartidas para todo el proyecto.

Cada evento debe tener como mínimo un nombre, fecha, categoría, ubicación, imagen y descripción para poder diseñar tarjetas útiles y coherentes.

No se trata solamente de elegir colores o mejorar la apariencia. Diseñarás la experiencia de la agenda, definirás una guía de estilo en Figma, traducirás esas reglas a design tokens (`src/styles/tokens.css`), crearás los componentes y sus CSS Modules (`*.module.css`) consumiendo variables, aplicarás una estrategia *mobile-first* y comprobarás la accesibilidad.

## Fundamentos UX/UI

Un sistema de diseño convierte decisiones visuales repetibles en reglas compartidas.

- **UX:** diseña el recorrido y elimina inconsistencias que obligan al usuario a volver a aprender cómo funciona cada elemento.
- **UI:** establece reglas para color, tipografía, tamaños, espaciado, bordes, sombras e interacción.
- **Tamaño tipográfico:** el tamaño ayuda a distinguir niveles de lectura. Una escala tipográfica limita saltos arbitrarios y mantiene títulos, subtítulos y texto cuerpo en proporciones coherentes.
- **Jerarquía visual:** combina tamaño, peso, contraste y posición para indicar qué información es principal.
- **Espaciado:** una escala consistente hace que relaciones cercanas sean fáciles de reconocer y evita medir cada margen de forma aislada.
- **Contraste:** garantiza que texto y componentes sean legibles según criterios WCAG. El contraste no debe depender solamente de la impresión visual.
- **Estados:** reposo, `hover`, `focus-visible`, `active` y deshabilitado deben tener una diferencia visible y predecible.
- **Tamaño táctil:** botones y campos deben ofrecer áreas de interacción cómodas, especialmente en dispositivos móviles.
- **Sistema escalable:** los tokens permiten cambiar una decisión visual una vez y actualizar todos los componentes que la utilizan.

Figma documenta la decisión; React la convierte en variables y estilos reutilizables.

### Requisitos obligatorios del entregable

#### 1. Sistema de diseño en Figma

* Crear una guía de estilo organizada dentro de un *frame* llamado **`Guía de estilo`**.

* Incluir como mínimo:
  * **Paleta de colores:** fondo, superficie, bordes, texto, texto secundario y color primario (además del color de texto sobre el color primario).
  * **Tipografía:** familia tipográfica, escala de tamaños y pesos.
  * **Escala de espaciados.**
  * **Radios de borde.**
  * **Sombras.**
  * **Estados de interacción.**

* Exportar una captura en `docs/guia-de-estilo.png` y/o incluir el enlace público de Figma en el `README.md`.

#### 2. Implementación de tokens CSS

* Crear el archivo `src/styles/tokens.css`.

* Convertir las decisiones visuales de Figma en variables CSS dentro de `:root`.

* Los nombres de los tokens deben corresponder con los definidos en la guía de Figma.

* Cada estudiante debe definir su propia identidad visual (los ejemplos de código son una base de referencia).

#### 3. Organización con CSS Modules

* Migrar los estilos de los componentes a archivos independientes:
  * `Card.module.css`
  * `Header.module.css`
  * `SearchBar.module.css`
  * `Footer.module.css`
  * `App.module.css`

* Cada componente debe importar su módulo mediante `styles`.

* Los estilos globales (`src/styles/global.css`) deben limitarse a un *reset* y reglas base generales.

* Fuera de `tokens.css`, los colores, tipografías, espaciados, radios y sombras deben consumirse mediante `var(--...)` (se permiten valores estructurales puntuales como grosores de borde o puntos de quiebre en *media queries*).

#### 4. Diseño responsivo (*mobile-first*)

* Escribir primero los estilos base para móvil y ampliar con `@media (min-width: ...)`.

* Verificar el funcionamiento y adaptación de la cuadrícula, elementos y distribución en:
  * **360 px:** móvil.
  * **768 px:** tablet.
  * **1280 px:** escritorio.

* No debe existir desplazamiento horizontal involuntario en ninguno de los tamaños probados.

#### 5. UX/UI y accesibilidad

* Garantizar jerarquía visual clara y contraste suficiente según **WCAG AA**.

* Implementar estados visibles de `hover`, `focus-visible` y `active` en elementos interactivos.

* Asegurar objetivos táctiles de al menos **44 × 44 px** en botones y campos.

* Verificar navegación completa mediante teclado (`Tab`, `Enter`, `Espacio`), textos alternativos (`alt`) en imágenes, mensajes comprensibles en estados vacíos y respeto por `prefers-reduced-motion`.

* Obtener una puntuación de **accesibilidad de Lighthouse igual o superior a 90**.

* Documentar en el `README.md` **tres decisiones de UX/UI** tomadas durante la creación de la agenda, justificadas con principios vistos en clase.

#### 6. GitHub y publicación en Vercel

* Mantener un repositorio público en GitHub.

* Registrar **mínimo 4 commits descriptivos** realizados desde la terminal.

* No incluir `node_modules` en el repositorio.

* Desplegar la aplicación en Vercel y comprobar que la URL pública refleje el último commit.

### Entregable de la tarea

El entregable es una agenda cultural nueva, responsiva e interactiva. Debe demostrar que las decisiones visuales nacen de una guía en Figma y se convierten en tokens y CSS Modules; no se reutiliza el código de las clases anteriores.

Debe incluir:

1. Enlace al repositorio público de GitHub.

2. URL pública de la aplicación desplegada en Vercel.

3. Enlace público de Figma y/o captura de la guía de estilo.

4. Carpeta `docs/` con la evidencia del sistema de diseño (incluyendo `docs/guia-de-estilo.png`).

5. `README.md` actualizado con la documentación de tokens, tres decisiones de UX/UI justificadas, resultados de accesibilidad y preguntas de reflexión final.

6. Capturas de la interfaz en móvil (360 px), tablet (768 px) y escritorio (1280 px).

7. Evidencia del resultado de Lighthouse (accesibilidad $\ge 90$).

## Rúbrica de Evaluación (nota máxima: 5.0)

**Nota máxima: 5.0** (cada criterio equivale a 1.0 punto; el nivel no entregado corresponde a 0.0).

La rúbrica evalúa la correspondencia entre Figma y React, la organización de estilos, el diseño responsive, la experiencia de usuario y el despliegue profesional. Cada uno de los cinco criterios representa 1.0 punto.

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) | Puntaje |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **1. Sistema de diseño y tokens** | Guía de estilo en Figma completa y `tokens.css` organizado (colores, tipografía, espaciado, radios, sombras) con correspondencia clara y documentada en el `README.md`. | Define variables, pero están incompletas o falta correspondencia con Figma o documentación. | Variables sueltas sin sistema identificable ni evidencia en Figma. | No presenta guía ni tokens. | **/1.0** |
| **2. Organización de estilos** | Todos los componentes usan `*.module.css`; `global.css` solo tiene reset y base; sin colores hexadecimales ni medidas repetidas fuera de `tokens.css`. | Usa CSS Modules parcialmente o deja reglas globales/valores repetidos en componentes. | Un único CSS global con valores repetidos, sin módulos ni tokens. | No presenta estilos organizados. | **/1.0** |
| **3. Diseño responsivo** | Estrategia *mobile-first* con `min-width`, cuadrícula adaptable y pruebas en 360, 768 y 1280 px sin *scroll* horizontal. | Se adapta, pero presenta desbordes puntuales o enfoque pensado primero en escritorio. | Se rompe en móvil o genera desplazamiento horizontal. | No es responsivo. | **/1.0** |
| **4. UX/UI y accesibilidad** | Jerarquía clara, contraste AA, estados `hover`/`focus-visible`/`active`, objetivos $\ge 44$ px, Lighthouse $\ge 90$ y 3 decisiones de UX/UI justificadas. | Cumple parcialmente los criterios o no justifica adecuadamente sus decisiones de UX/UI. | Sin estados visibles, contraste deficiente o jerarquía confusa. | No aplica criterios de UX/UI ni accesibilidad. | **/1.0** |
| **5. Git y Vercel** | Repositorio público limpio (sin `node_modules`), mínimo 4 commits descriptivos desde terminal y URL de Vercel actualizada al último commit. | Funciona, pero con menos de 4 commits, mensajes genéricos o despliegue desactualizado. | Build fallido en Vercel, repo privado o subida manual sin historial adecuado. | No entrega enlaces. | **/1.0** |
| **TOTAL** | | | | | **/5.0** |

### Competencia central

Construir interfaces React visualmente coherentes, escalables y accesibles a partir de un sistema de diseño definido previamente.

Al finalizar esta clase, el estudiante estará en capacidad de:

1. Diferenciar CSS global, CSS por componente y CSS Modules.

2. Comprender qué es un sistema de diseño y cómo se relaciona con la construcción de interfaces.

3. Crear y utilizar variables CSS como *design tokens*.

4. Traducir decisiones visuales de Figma a código.

5. Organizar los estilos de una aplicación React mediante módulos.

6. Aplicar diseño responsivo con una estrategia *mobile-first*.

7. Reconocer y aplicar principios básicos de UX/UI y accesibilidad.

## Dinámica de clase: "De una Agenda Cultural a un Sistema de Diseño"

* **Duración de sesión presencial:** 3 horas (180 minutos), con una cuarta hora opcional de profundización y acompañamiento.

### Enfoque pedagógico de la sesión

1. **Partir del problema antes de presentar la solución:** primero se define qué información necesita una persona para elegir un evento y se diseña la agenda; luego se comprende el valor de los *design tokens* y CSS Modules.

2. **Figma como origen real de las decisiones:** no es un paso decorativo. Cada variable creada en `tokens.css` debe responder a una decisión registrada en la guía de estilo.

3. **Proyecto independiente:** la agenda se crea desde un Vite limpio. Se aplican conocimientos previos de componentes y estado, pero se vuelve a implementar la solución y sus estilos para esta temática.

### Cronograma de la sesión

| Bloque | Actividad y alcance en clase | Tiempo |
| :--- | :--- | :---: |
| **01** | **Definición UX/UI:** revisar el problema de la agenda cultural y planear su estructura para móvil; decidir qué información debe destacar. | 25 min |
| **02** | **Diseño en Figma:** estructurar el *frame* `Guía de estilo` (colores, tipografía, espaciado, radios, sombras y estados) y definir nombres de tokens. | 35 min |
| **03** | **Laboratorio React (base y tarjeta de evento):** crear `tokens.css` y `global.css`, configurar fuentes y crear la tarjeta de evento con su CSS Module. | 45 min |
| **04** | **Diseño responsivo y módulos:** crear los componentes de la agenda y sus CSS Modules aplicando *mobile-first* y estados de interacción. | 35 min |
| **05** | **Evaluación y Git:** revisar contraste, foco con teclado, Lighthouse y realizar los primeros commits descriptivos desde terminal. | 25 min |
| **06** | **Cierre:** socializar hallazgos y organizar el plan de trabajo autónomo semanal. | 15 min |
| **Total** | | **180 min** |

### Cuarta hora opcional (profundización y acompañamiento)

* Pruebas guiadas de accesibilidad con Lighthouse y corrección de hallazgos.

* Revisión individual del código y resolución de desbordes en 360 px, 768 px y 1280 px.

* Exploración de temas claro y oscuro mediante redefinición de tokens.

### Separación: sesión en clase vs. trabajo autónomo

* **Durante la clase (3–4 h):** se define la agenda, se traza la guía en Figma, se crea la base del proyecto y se construye al menos un componente clave (`Card`) con `tokens.css` y `global.css`; se prueban cuadrícula *mobile-first*, estados y accesibilidad inicial.

* **Trabajo autónomo (3–4 h):** se completa la guía de estilo en Figma con verificación de contraste, se exporta `docs/guia-de-estilo.png`, se crean los CSS Modules de todos los componentes sin valores sueltos, se auditan los anchos clave y Lighthouse ($\ge 90$), se documenta el sistema y las 3 decisiones de UX/UI en el `README.md`, se completan los commits en Git y se publica en Vercel.

## Fundamentos teóricos de la semana

### ¿Por qué necesitamos un sistema de diseño?

En las clases anteriores aprendimos a construir interfaces con componentes, *props*, estados y eventos. Al crecer una interfaz como la agenda cultural, aparece un problema habitual: los estilos empiezan a repetirse y a volverse inconsistentes.

Por ejemplo:

* Una tarjeta usa un tono de color, un botón usa otro ligeramente distinto y el encabezado emplea un tercero.

* Los espaciados no siguen una escala común.

* Los bordes, radios y tamaños de botones varían sin criterio compartido.

Un **sistema de diseño** establece reglas visuales compartidas para que todos los componentes mantengan coherencia, previsibilidad y escalabilidad.

| Decisión en Figma | Implementación en React |
| :--- | :--- |
| Color primario / superficies / texto | Variables CSS (`--color-*`) |
| Familia tipográfica y escala de tamaños | Variables CSS (`--fuente-*`, `--texto-*`, `--peso-*`) |
| Escala de espaciado (*gap*, *padding*, *margin*) | Variables CSS (`--espacio-*`) |
| Radio de esquinas y sombras | Variables CSS (`--radio-*`, `--sombra-*`) |
| Componente y variantes de estado | Componente React + `*.module.css` (`styles.*`) |
| Comportamiento adaptable | Estrategia *mobile-first* y *media queries* con `min-width` |

> **Pregunta para iniciar la discusión:** ¿qué sucede cuando cinco personas construyen componentes diferentes sin compartir las mismas reglas visuales?

### 5.1. Formas de aplicar estilos en React

| Enfoque | Uso habitual | Ventajas | Limitaciones |
| :--- | :--- | :--- | :--- |
| **CSS global** | `import './global.css'` | Sencillo; ideal para *reset* y tipografía base | Las clases pueden colisionar al crecer el proyecto |
| **CSS por componente** | `import './Card.css'` | Separa archivos por componente | Sigue siendo global: clases como `.title` se pisan entre sí |
| **CSS Modules** | `import styles from './Card.module.css'` | Alcance local por módulo; evita colisiones de nombres | Requiere usar el objeto `styles` (conviene *camelCase*) |
| **Estilos en línea** | `style={{ ... }}` | Útiles para valores dinámicos puntuales | No admiten `:hover`, `:focus-visible` ni *media queries* |
| **Tailwind / CSS-in-JS** | Clases utilitarias o librerías | Rapidez y ecosistema propio | Requieren herramientas o dependencias adicionales |

En esta clase trabajamos con **CSS Modules** y **variables CSS nativas**.

### 5.2. ¿Qué son los CSS Modules?

Un archivo `*.module.css` genera nombres de clase con alcance local durante la compilación en Vite. Así, `.title` en `Card.module.css` no entra en conflicto con `.title` en `Header.module.css`.

```css
/* Card.module.css */
.card {
  background-color: var(--color-superficie);
  border-radius: var(--radio-md);
}

.cardTitle {
  font-size: var(--texto-lg);
}
```

```jsx
import styles from './Card.module.css'

function Card({ titulo }) {
  return (
    <article className={styles.card}>
      <h3 className={styles.cardTitle}>{titulo}</h3>
    </article>
  )
}

export default Card
```

* Se importa el módulo como objeto (`styles`) y se accede a cada clase con `styles.nombreClase`.

* Usar *camelCase* (`.cardTitle`, `.favActivo`) evita acceder con notación de corchetes para nombres con guiones o BEM.

* Para combinar clases estáticas y condicionales se emplean *template literals*.

### 5.3. Variables CSS y *design tokens*

Las variables CSS se declaran con `--nombre` y se consumen con `var(--nombre)`. Definidas en `:root`, permiten centralizar decisiones y propagar cambios de forma consistente.

```css
:root {
  --color-primario: #38bdf8;
  --color-fondo: #0f172a;
}

.botonPrincipal {
  background-color: var(--color-primario);
}
```

* Un **design token** es una decisión visual con nombre compartida entre diseño y desarrollo.

* **Nombrar por función, no por apariencia:** `--color-primario` o `--color-texto-suave` resisten mejor un cambio de paleta que `--azul-claro` o `--gris-400`.

* Las variables CSS **no pueden usarse dentro de la condición de una `@media`** (por ejemplo, `@media (min-width: var(--bp))` no es válido); los *breakpoints* se escriben directamente y se documentan.

### 5.4. Escalas y estrategia *mobile-first*

* **Espaciado:** escalas consistentes basadas en múltiplos de 4 px o 8 px (`0.25rem`, `0.5rem`, `0.75rem`, `1rem`, `1.5rem`, `2rem`, `3rem`).

* **Tipografía:** escala de tamaños acotada (`xs` a `2xl`), pocas familias y pesos necesarios, prefiriendo `rem` para respetar la configuración del navegador y `clamp()` para títulos adaptables, por ejemplo `clamp(1.75rem, 4vw + 1rem, 2.75rem)`.

* **Mobile-first:** se definen primero los estilos para pantallas pequeñas y se amplían progresivamente con `@media (min-width: ...)`, evitando desbordamientos horizontales y priorizando el contenido.

Los estilos no son solo decoración: organizan la lectura, comunican el estado del sistema y facilitan las acciones.

### Fundamentos de UX/UI y accesibilidad

### Principios de UI y UX aplicados a la agenda

| Principio / Criterio | Aplicación en la agenda |
| :--- | :--- |
| **Jerarquía visual** | El título principal y los títulos de tarjeta destacan claramente sobre metadatos y descripciones. |
| **Visibilidad del estado** | El botón de favorito cambia de texto y apariencia; el contador se actualiza y anuncia con `aria-live="polite"`. |
| **Feedback inmediato** | Transiciones breves en `hover` y `active` que responden a la interacción. |
| **Ley de Fitts** | Botones y campos con altura/objetivo táctil de al menos **44 × 44 px** para facilitar su pulsación. |
| **Ley de Hick y Jakob** | Una acción clara por tarjeta y patrones familiares de búsqueda y favoritos. |
| **Estados vacíos** | Mensaje claro e informativo cuando la búsqueda no arroja coincidencias. |

### Estados de interacción y accesibilidad (WCAG AA)

* Todo elemento interactivo debe distinguir sus estados: **reposo**, **hover**, **foco (`:focus-visible`)**, **activo (`:active`)** y **deshabilitado** cuando aplique. Nunca elimines el foco sin ofrecer un indicador visible de alto contraste.

* En pantallas táctiles no existe necesariamente `hover`: ninguna acción esencial debe depender solo de pasar el puntero.

* **Contraste:** mínimo **4.5:1** para texto normal y **3:1** para texto grande o componentes/bordes relevantes (nivel AA). No dependas únicamente del color para transmitir estado.

* **Móvil y teclado:** evita `font-size` menor a `16px` (`1rem`) en campos de texto para prevenir zooms indeseados en iOS, mantén `alt` descriptivo en imágenes, soporta navegación con `Tab`, `Enter` y `Espacio`, y respeta `@media (prefers-reduced-motion: reduce)`.

* **Herramientas de verificación:** Chrome DevTools (modo dispositivo y panel de contraste), Lighthouse, WebAIM Contrast Checker y complementos de contraste en Figma (como Stark).

## Guía paso a paso

### Puntos de control

| Momento | Comprueba que... |
| :--- | :--- |
| Después de diseñar en Figma | La guía define paleta, tipografía, escala de espaciado, radios, sombras y estados. |
| Después de crear tokens | Los nombres y valores de `tokens.css` corresponden con la guía y están disponibles en los estilos. |
| Después de crear componentes | Cada componente usa su CSS Module; los estilos globales se limitan a reglas base. |
| Antes de publicar | Se probó 360, 768 y 1280 px, teclado, contraste y Lighthouse; no hay scroll horizontal. |

### Paso 1. Crear la aplicación nueva

Inicia un proyecto y repositorio nuevos para la agenda cultural. No copies archivos, estilos ni la carpeta `.git` de otras clases:

```bash
npm create vite@latest agenda-cultural -- --template react
cd agenda-cultural
npm install
git init
npm run dev
```

### Paso 2. Planear la agenda cultural

Antes de programar, revisa el prototipo de la agenda en Figma (incluyendo 360 px) y verifica:

1. ¿Hay colores repetidos o tonos inconsistentes?

2. ¿Existe jerarquía visual clara entre encabezado, tarjetas, metadatos y botones?

3. ¿Las imágenes mantienen proporciones estables y los botones alcanzan al menos 44 px?

4. ¿Los espaciados siguen una escala coherente?

5. ¿Existe desplazamiento horizontal en 360 px?

6. ¿El foco de teclado es visible y lógico?

### Paso 3. Crear la guía de estilo en Figma

En Figma, crea un *frame* llamado **`Guía de estilo`** organizado con tus propias decisiones visuales:

* **Colores:** fondo, superficie, bordes, texto principal, texto intermedio/secundario, color primario y texto sobre el color primario (verificando contrastes WCAG AA).

* **Tipografía:** familia tipográfica, escala de tamaños, pesos y alturas de línea.

* **Espaciado:** escala en múltiplos de 4/8 px.

* **Radios y sombras:** radios de esquinas, sombras y transiciones/estados.

Exporta una captura en `docs/guia-de-estilo.png` y guarda el enlace público del archivo para tu documentación.

### Paso 4. Crear `src/styles/tokens.css` y `src/styles/global.css`

Crea la carpeta `src/styles/` con `tokens.css` (adaptando los valores a tu guía de Figma) y `global.css`:

```css
/* src/styles/tokens.css */
:root {
  /* Colores */
  --color-fondo: #0f172a;
  --color-superficie: #1e293b;
  --color-borde: #334155;
  --color-texto: #f8fafc;
  --color-texto-medio: #cbd5e1;
  --color-texto-suave: #94a3b8;
  --color-primario: #38bdf8;
  --color-sobre-primario: #0f172a;

  /* Tipografía */
  --fuente-base: 'Inter', system-ui, -apple-system, sans-serif;
  --texto-xs: 0.75rem;
  --texto-sm: 0.875rem;
  --texto-base: 1rem;
  --texto-lg: 1.25rem;
  --texto-xl: 1.5rem;
  --texto-2xl: clamp(1.75rem, 4vw + 1rem, 2.75rem);
  --peso-normal: 400;
  --peso-medio: 600;
  --peso-fuerte: 700;
  --interlineado-base: 1.6;

  /* Espaciado */
  --espacio-1: 0.25rem;
  --espacio-2: 0.5rem;
  --espacio-3: 0.75rem;
  --espacio-4: 1rem;
  --espacio-6: 1.5rem;
  --espacio-8: 2rem;
  --espacio-12: 3rem;

  /* Radios, sombras y movimiento */
  --radio-sm: 8px;
  --radio-md: 12px;
  --radio-pill: 999px;
  --sombra-card: 0 10px 25px rgba(0, 0, 0, 0.35);
  --transicion: 150ms ease;

  /* Layout y usabilidad */
  --ancho-max: 1100px;
  --objetivo-minimo: 44px;
  --proporcion-imagen: 4 / 5;
}
```

```css
/* src/styles/global.css */
*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: var(--fuente-base);
  font-size: var(--texto-base);
  line-height: var(--interlineado-base);
  background-color: var(--color-fondo);
  color: var(--color-texto);
}

img {
  display: block;
  max-width: 100%;
}

button,
input {
  font: inherit;
}

:focus-visible {
  outline: 3px solid var(--color-primario);
  outline-offset: 3px;
}

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

### Paso 5. Cargar tipografía e importar estilos en `src/main.jsx`

Incluye la fuente elegida en `index.html` y en `src/main.jsx` importa primero `tokens.css` y luego `global.css` (retirando importaciones obsoletas de estilos globales anteriores):

```jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import './styles/tokens.css'
import './styles/global.css'
import App from './App.jsx'

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <App />
  </StrictMode>,
)
```

### Paso 6. Crear la tarjeta de evento y `Card.module.css`

Crea `Card.jsx` y `Card.module.css`, consume tokens mediante `var(--...)` y define estados de interacción:

```css
/* src/components/Card.module.css */
.card {
  display: flex;
  flex-direction: column;
  background-color: var(--color-superficie);
  border: 1px solid var(--color-borde);
  border-radius: var(--radio-md);
  box-shadow: var(--sombra-card);
  overflow: hidden;
  transition: transform var(--transicion), border-color var(--transicion);
}

.card:hover {
  transform: translateY(-4px);
  border-color: var(--color-primario);
}

.image {
  width: 100%;
  aspect-ratio: var(--proporcion-imagen);
  object-fit: cover;
}

.body {
  display: flex;
  flex: 1;
  flex-direction: column;
  gap: var(--espacio-2);
  padding: var(--espacio-4);
}

.tag {
  align-self: flex-start;
  padding: var(--espacio-1) var(--espacio-3);
  background-color: var(--color-primario);
  color: var(--color-sobre-primario);
  border-radius: var(--radio-pill);
  font-size: var(--texto-xs);
  font-weight: var(--peso-fuerte);
}

.title {
  font-size: var(--texto-lg);
  font-weight: var(--peso-fuerte);
  line-height: 1.3;
}

.meta {
  color: var(--color-texto-suave);
  font-size: var(--texto-sm);
}

.text {
  color: var(--color-texto-medio);
  font-size: var(--texto-sm);
}

.fav {
  min-height: var(--objetivo-minimo);
  margin-top: auto;
  padding: var(--espacio-2) var(--espacio-4);
  background-color: transparent;
  color: var(--color-texto);
  border: 1px solid var(--color-primario);
  border-radius: var(--radio-sm);
  font-size: var(--texto-sm);
  font-weight: var(--peso-medio);
  cursor: pointer;
  transition: background-color var(--transicion), transform var(--transicion);
}

.fav:hover {
  background-color: var(--color-borde);
}

.fav:active {
  transform: scale(0.98);
}

.favActivo,
.favActivo:hover {
  background-color: var(--color-primario);
  color: var(--color-sobre-primario);
  font-weight: var(--peso-fuerte);
}
```

```jsx
/* src/components/Card.jsx */
import styles from './Card.module.css'

function Card({
  titulo,
  categoria,
  fecha,
  ubicacion,
  imagen,
  descripcion,
  esFavorito,
  onToggleFavorito,
}) {
  return (
    <article className={styles.card}>
      <img
        className={styles.image}
        src={imagen}
        alt={`Imagen de ${titulo}`}
      />
      <div className={styles.body}>
        <span className={styles.tag}>{categoria}</span>
        <h3 className={styles.title}>{titulo}</h3>
        <p className={styles.meta}>{fecha}</p>
        <p className={styles.meta}>{ubicacion}</p>
        <p className={styles.text}>{descripcion}</p>

        <button
          type="button"
          className={`${styles.fav} ${esFavorito ? styles.favActivo : ''}`}
          onClick={onToggleFavorito}
          aria-pressed={esFavorito}
        >
          {esFavorito ? 'Quitar de favoritos' : 'Agregar a favoritos'}
        </button>
      </div>
    </article>
  )
}

export default Card
```

### Paso 7. Crear `Header`, `SearchBar`, `Footer` y `App` (*mobile-first*)

Implementa la búsqueda y los favoritos para la agenda y organiza los estilos de cada componente en su respectivo `*.module.css`:

```css
/* src/components/Header.module.css */
.header {
  padding: var(--espacio-8) var(--espacio-4) var(--espacio-4);
  text-align: center;
}

.title {
  font-size: var(--texto-2xl);
  line-height: 1.15;
}

.subtitle {
  margin-top: var(--espacio-2);
  color: var(--color-texto-suave);
}

.counter {
  display: inline-block;
  margin-top: var(--espacio-4);
  padding: var(--espacio-1) var(--espacio-4);
  background-color: var(--color-superficie);
  border: 1px solid var(--color-borde);
  border-radius: var(--radio-pill);
  font-size: var(--texto-sm);
}
```

```css
/* src/components/SearchBar.module.css */
.search {
  display: block;
  width: 100%;
  max-width: 480px;
  min-height: var(--objetivo-minimo);
  margin: 0 auto;
  padding: var(--espacio-3) var(--espacio-4);
  background-color: var(--color-superficie);
  color: var(--color-texto);
  border: 1px solid var(--color-borde);
  border-radius: var(--radio-pill);
  font-size: var(--texto-base);
}

.search::placeholder {
  color: var(--color-texto-suave);
}
```

```css
/* src/components/Footer.module.css */
.footer {
  margin-top: var(--espacio-8);
  padding: var(--espacio-6) var(--espacio-4);
  color: var(--color-texto-suave);
  border-top: 1px solid var(--color-borde);
  font-size: var(--texto-sm);
  text-align: center;
}
```

```css
/* src/App.module.css */
.container {
  max-width: var(--ancho-max);
  margin: 0 auto;
  padding: var(--espacio-4);
}

.grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--espacio-4);
  margin-top: var(--espacio-6);
}

.empty {
  margin-top: var(--espacio-8);
  color: var(--color-texto-suave);
  text-align: center;
}

@media (min-width: 600px) {
  .container {
    padding: var(--espacio-6);
  }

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

### Paso 8. Verificación de UX/UI, accesibilidad y documentación en `README.md`

Antes de publicar, comprueba en DevTools los anchos **360 px**, **768 px** y **1280 px** (sin *scroll* horizontal), recorre la interfaz solo con `Tab`, `Enter` y `Espacio`, revisa contrastes WCAG AA y ejecuta **Lighthouse** en modo móvil apuntando a una puntuación de accesibilidad **$\ge 90$**.

Documenta en `README.md` la sección **Sistema de diseño** (con `docs/guia-de-estilo.png` y/o enlace a Figma, tabla de tokens, tipografía, espaciado, radios y sombras, resultados de accesibilidad/Lighthouse y **tres decisiones de UX/UI** justificadas con principios de clase), además de responder las preguntas de reflexión final.

### Paso 9. Git y despliegue en Vercel

Registra commits descriptivos por etapa desde la terminal y sube a un repositorio público sin `node_modules`:

```bash
git add .
git commit -m "chore: crear base de agenda cultural"

git add .
git commit -m "feat: definir tokens de diseno y estilos globales"

git add .
git commit -m "feat: crear componentes con CSS Modules y variables"

git add .
git commit -m "feat: hacer la agenda responsiva y mejorar estados de interaccion"

git add .
git commit -m "docs: documentar sistema de diseno, ux/ui y accesibilidad"

git status
git branch -M main
git remote add origin https://github.com/TU_USUARIO/NOMBRE_DE_TU_REPO.git
git push -u origin main
```

Importa el repositorio en [Vercel](https://vercel.com/) (*Add New → Project*), verifica el *preset* de Vite y comprueba que la URL pública refleje el último commit.

---

## Otras alternativas técnicas y retos opcionales

1. **Tema claro y oscuro:** redefinir tokens bajo `[data-theme="claro"]` y alternar con estado en React.

2. **Preferencia del sistema:** aplicar `@media (prefers-color-scheme: light)` para adaptar el tema automáticamente.

3. **Tokens en dos capas:** separar primitivos (`--color-azul-400`) de tokens semánticos (`--color-primario: var(--color-azul-400)`).

4. **Container queries:** usar `@container` para adaptar componentes según el ancho de su contenedor.

5. **Otras herramientas:** comparar CSS Modules + variables nativas frente a Tailwind CSS, Sass o CSS-in-JS.

6. **Fuentes locales:** instalar una tipografía vía `npm` (por ejemplo con `@fontsource`) para reducir dependencias externas.

---

## Checklist de verificación y solución rápida de errores

### Checklist antes de entregar

* [ ] La agenda presenta eventos de una temática propia e implementa búsqueda y favoritos en este proyecto nuevo.

* [ ] *Frame* `Guía de estilo` creado en Figma, exportado en `docs/guia-de-estilo.png` y/o enlazado en `README.md`.

* [ ] `src/styles/tokens.css` y `src/styles/global.css` creados e importados en `src/main.jsx`.

* [ ] Todos los componentes migran a `*.module.css` usando `styles` y consumen variables CSS sin valores sueltos de color o espaciado.

* [ ] Diseño *mobile-first* verificado a 360 px, 768 px y 1280 px sin *scroll* horizontal.

* [ ] Estados `hover`, `focus-visible` y `active` implementados, con objetivos táctiles $\ge 44$ px y contraste WCAG AA.

* [ ] Accesibilidad en Lighthouse $\ge 90$.

* [ ] `README.md` actualizado con sistema de diseño, tres decisiones de UX/UI justificadas y reflexión final.

* [ ] Repositorio público con mínimo 4 commits descriptivos desde terminal, sin `node_modules`, y desplegado en Vercel al día.

### Prueba de aceptación antes de entregar

1. Compara los tokens CSS con la guía de Figma y confirma que se utilizan en los componentes.
2. Prueba la interfaz a 360, 768 y 1280 px; no debe haber desbordamiento horizontal.
3. Navega con teclado y verifica estados visibles de foco, interacción y movimiento reducido.
4. Comprueba que Lighthouse alcance accesibilidad igual o superior a 90 y que búsqueda y favoritos sigan funcionando.

### Errores frecuentes

| Problema / Error | Causa probable | Solución |
| :--- | :--- | :--- |
| `styles.card` es `undefined` | Archivo no nombrado `*.module.css` o ruta incorrecta | Renombrar a `*.module.css` e importar como `import styles from ...` |
| Clases con guiones o BEM fallan | Acceso por punto con guiones en JS | Usar *camelCase* (`.cardImage`) y acceder con `styles.cardImage` |
| `var(--token)` no aplica | Nombre mal escrito, falta importar `tokens.css` en `main.jsx` o fuera de `:root` | Verificar ortografía, orden de importación y declaración en `:root` |
| `@media (min-width: var(--bp))` falla | Variables CSS no son válidas en condiciones de *media query* | Escribir el valor de ancho directamente (ej. `600px`) |
| Desplazamiento horizontal en móvil | Ancho fijo en `px`, imagen sin `max-width: 100%` o `100vw` con *scrollbar* | Inspeccionar en DevTools qué elemento desborda y ajustar con *mobile-first* |
| Estado activo pierde estilo en *hover* | `.fav:hover` supera o iguala especificidad sin estado activo | Declarar `.favActivo, .favActivo:hover` |
| Zoom automático al enfocar en móvil | Tamaño de fuente menor a `16px` (`1rem`) en `<input>` | Usar al menos `1rem` (`16px`) en el campo de búsqueda |
| Puntuación de Lighthouse menor a 90 | Bajo contraste, falta de `alt`, etiquetas ausentes o foco oculto | Corregir contrastes (AA), textos alternativos, `aria-label` y `:focus-visible` |

## Recursos y documentación

- CSS Modules: https://github.com/css-modules/css-modules
- Variables CSS: https://developer.mozilla.org/docs/Web/CSS/Using_CSS_custom_properties
- Figma: sistemas de diseño: https://help.figma.com/hc/es/sections/4408200233111
- WCAG: contraste y contenido: https://www.w3.org/WAI/standards-guidelines/wcag/
- Lighthouse: https://developer.chrome.com/docs/lighthouse/
- WebAIM Contrast Checker: https://webaim.org/resources/contrastchecker/

## Ejemplos en la industria

- Material Design y Carbon: utilizan tokens semánticos y estados documentados.
- Interfaces bancarias: priorizan legibilidad, contraste y retroalimentación clara.
- Plataformas SaaS: mantienen una apariencia uniforme mediante CSS Modules o sistemas similares.
- Aplicaciones móviles: aplican componentes, escalas de espaciado y objetivos táctiles consistentes.

## Reflexión final

1. ¿Qué diferencia existe entre definir un color directamente en un componente y utilizar un *token*?

2. ¿Qué ventajas tiene CSS Modules frente a un archivo CSS global?

3. ¿Qué problema de experiencia de usuario identificaste al diseñar la agenda para móvil?

4. ¿Qué decisión de diseño tuvo mayor impacto en la claridad de la interfaz?

5. ¿Cómo facilita un sistema de diseño el trabajo entre diseñadores y desarrolladores?

> **Cierre:** un sistema de diseño permite transformar decisiones visuales individuales en reglas compartidas. En React, esas reglas se convierten en piezas reutilizables y accesibles que preparan la interfaz para incorporar listas de datos, filtros avanzados y formularios en la **Clase 05**.