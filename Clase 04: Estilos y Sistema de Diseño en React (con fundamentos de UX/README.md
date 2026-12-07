# Clase 04: Estilos y Sistema de Diseño en React (con fundamentos de UX/UI)

## Objetivo

Aprender las formas de aplicar estilos en un proyecto React (CSS global, CSS Modules y variables CSS), organizar los estilos de manera escalable y **definir un sistema de diseño propio** con colores, tipografías y espaciados tomados de Figma. Además, aplicar principios de **UX/UI** (jerarquía visual, contraste, estados de interacción, accesibilidad y diseño móvil) para que la interfaz no solo se vea bien, sino que sea clara, usable y coherente.

El estudiante traduce sus decisiones de diseño a variables y estilos reutilizables, y hace la interfaz **responsiva** para móvil y escritorio. Así se garantiza coherencia visual, se evitan estilos repetidos y se aprovechan los conceptos de diseño que ya domina, un aspecto clave en el perfil de Multimedia.

---

## Tarea: Catálogo con Sistema de Diseño Propio y Responsivo

Para esta entrega semanal, partirás del **catálogo interactivo de la Clase 03 (misma temática)** y lo rediseñarás con un sistema de diseño propio: primero lo defines en Figma, luego lo conviertes en variables CSS y finalmente reorganizas todos los estilos del proyecto con CSS Modules.

### Requisitos obligatorios del entregable

1. **Sistema de diseño en Figma y en código:** Crear una guía de estilo en Figma (paleta de colores con nombres, tipografía y escala de tamaños, espaciado, radios y sombras). Adjuntar la captura en `docs/` o el enlace público en el `README.md` del proyecto. Trasladar esas decisiones a `src/styles/tokens.css` como variables CSS con nombres equivalentes a los de Figma. Documentar el sistema en una sección "Sistema de diseño" del `README.md` del proyecto.
2. **CSS Modules y cero valores sueltos:** Cada componente debe tener su archivo `*.module.css` importado como `styles`. Los estilos globales se limitan a un reset y a la tipografía base. Fuera de `tokens.css` **no debe haber colores hexadecimales ni medidas repetidas**: todo se consume con `var(--...)`.
3. **Diseño responsivo (mobile-first):** La interfaz debe verse y funcionar bien en 360 px (móvil), 768 px (tablet) y 1280 px (escritorio), sin scroll horizontal. Los estilos se escriben primero para móvil y se amplían con `@media (min-width: ...)`. La cuadrícula cambia de columnas según el ancho.
4. **UX/UI y accesibilidad:** Aplicar jerarquía visual clara, contraste suficiente (WCAG AA), estados `hover`, `focus-visible` y `active` en todos los elementos interactivos y objetivos táctiles de **mínimo 44 px**. Documentar en el `README.md` del proyecto **tres decisiones de UX/UI** y su justificación. El informe de accesibilidad de Lighthouse debe ser de **90 o más**.
5. **Git y despliegue:** Repositorio público con **mínimo 4 commits descriptivos** hechos desde terminal, sin `node_modules`, y despliegue en Vercel con la URL pública funcional reflejando el último commit.

---

## Rúbrica de Evaluación (nota máxima: 5.0)

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) | Puntaje |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **1. Sistema de diseño y tokens** | Guía de estilo en Figma adjunta y `tokens.css` completo (colores, tipografía, espaciado, radios, sombras) con nombres equivalentes a Figma. Sección "Sistema de diseño" documentada en el README. | Hay variables, pero están incompletas (por ejemplo solo colores) o no se ve la correspondencia con Figma ni la documentación. | Variables sueltas sin un sistema identificable y sin evidencia del diseño en Figma. | No define variables ni guía de estilo. | **/ 1.0** |
| **2. Organización de estilos** | Todos los componentes usan `*.module.css`. Los estilos globales son solo reset y base. No hay colores hexadecimales ni medidas repetidas fuera de `tokens.css`. | Usa módulos en algunos componentes pero deja CSS global o varios valores sueltos. | Un único CSS global con valores repetidos, sin módulos ni variables. | No presenta estilos organizados. | **/ 1.0** |
| **3. Diseño responsivo** | Enfoque mobile-first con `min-width`. Cuadrícula adaptable, imágenes y tipografía fluidas. Probado en 360, 768 y 1280 px sin scroll horizontal. | Se adapta, pero con desbordes puntuales o pensado para escritorio y "parchado" para móvil. | Se rompe en móvil o requiere scroll horizontal. | No es responsivo. | **/ 1.0** |
| **4. UX/UI y accesibilidad** | Jerarquía visual clara, contraste AA, estados `hover`, `focus-visible` y `active`, objetivos táctiles de 44 px o más, Lighthouse de accesibilidad igual o mayor a 90 y tres decisiones de UX/UI justificadas en el README. | Cumple una parte (por ejemplo, define estados pero el contraste es bajo o no justifica sus decisiones). | Sin estados de interacción visibles, contraste deficiente o jerarquía confusa. | No aplica criterios de UX/UI. | **/ 1.0** |
| **5. Git y Vercel** | Repositorio público limpio (sin `node_modules`), mínimo 4 commits semánticos y URL `*.vercel.app` que refleja el último commit. | Funciona, pero con commits genéricos (`subiendo tarea`), menos de 4 commits o una versión desactualizada en Vercel. | El build falla en Vercel, el proyecto es privado o los archivos se subieron manualmente desde la web de GitHub. | No entrega enlace al repositorio ni URL de despliegue. | **/ 1.0** |

---

## Dinámica de clase: "Del Estilo Suelto al Sistema de Diseño"

* **Duración sugerida:** 90 a 120 minutos
* **Modalidad:** Auditoría guiada + práctica paso a paso + reto individual en aula

### Cronograma de la sesión

1. **Bloque 1: Auditoría y crítica UX/UI (15 min)**
   * Abrir el catálogo de la Clase 03 en DevTools a 360 px y buscar problemas: desbordes, textos pequeños, botones difíciles de pulsar.
   * Contar cuántos colores y medidas distintas hay en los CSS (buscar `#` y `px`). Esa repetición es el problema que resuelve un sistema de diseño.
   * Crítica en parejas usando la lista de principios de UX/UI de esta clase.
2. **Bloque 2: Laboratorio guiado, de Figma a `tokens.css` (25 min)**
   * Construcción de la guía de estilo en Figma y traducción a variables CSS.
   * Estilos globales mínimos (reset y tipografía base) y carga de la fuente.
3. **Bloque 3: Reto práctico, CSS Modules y tokens (30 min)**
   * Migración de `Card` a CSS Modules, reemplazando cada valor suelto por una variable.
   * *Checkpoint en aula:* revisar que no queden colores hexadecimales fuera de `tokens.css` y que las clases del módulo se apliquen.
4. **Bloque 4: Responsivo y estados de interacción (25 min)**
   * Migración del resto de componentes, enfoque mobile-first y cuadrícula adaptable.
   * Estados `hover`, `focus-visible` y `active`, y ajuste de objetivos táctiles.
5. **Bloque 5: Revisión, Git, Vercel y cierre (20 min)**
   * Medición con Lighthouse y verificación de contraste.
   * Documentación del sistema de diseño, commits por etapas y despliegue.

---

## Fundamentos teóricos de la semana

### Formas de aplicar estilos en React

| Enfoque | Cómo se usa | Ventajas | Límites |
| :--- | :--- | :--- | :--- |
| **CSS global** | `import './global.css'` | Simple; ideal para reset y tipografía base | Los nombres de clase colisionan cuando el proyecto crece |
| **CSS por componente** (Clases 02 y 03) | `import './Card.css'` | Un archivo por componente | Sigue siendo global: dos clases `.title` se pisan entre sí |
| **CSS Modules** | `import styles from './Card.module.css'` | Las clases tienen alcance local, sin colisiones | Se usan como `styles.nombre`; conviene escribirlas en camelCase |
| **Estilos en línea** | `style={{ color: 'red' }}` | Útiles para valores dinámicos puntuales | No permiten `:hover` ni `@media`; difíciles de mantener |
| **Tailwind o CSS-in-JS** | Clases utilitarias o librerías | Productividad y ecosistema | Dependencia adicional; se verán como alternativa |

### CSS Modules

Un archivo `*.module.css` convierte cada clase en un nombre único (Vite le agrega un identificador), de modo que `.title` en `Card.module.css` nunca choca con `.title` en `Header.module.css`.

```css
/* Card.module.css */
.card { background-color: var(--color-superficie); }
.favActivo { background-color: var(--color-primario); }
```

```jsx
import styles from './Card.module.css'

<article className={styles.card}>
  <button className={`${styles.fav} ${esFavorito ? styles.favActivo : ''}`}>
```

* Se importa el módulo completo como objeto (`styles`) y se usa cada clase con `styles.nombre`.
* Las clases con guion o BEM (`card__image`) obligan a escribir `styles['card__image']`. Por eso se recomienda camelCase (`styles.cardImage`).
* Para combinar clases o aplicar una condicional se usa una plantilla de texto, como en el ejemplo.
* Los estilos verdaderamente globales (reset, tipografía base, variables) siguen en un CSS normal.

### Variables CSS (*custom properties*)

Una variable se declara con `--nombre` y se consume con `var(--nombre)`. Si se define en `:root`, está disponible en todo el documento y cualquier cambio en un solo lugar se refleja en toda la interfaz.

```css
:root {
  --color-primario: #38bdf8;
}

.boton {
  background-color: var(--color-primario);
}
```

* Las variables **cascadean**: se pueden redefinir dentro de un contenedor para cambiar su valor solo ahí (base para temas claro y oscuro).
* Se pueden leer y modificar con CSS y JavaScript, a diferencia de las variables de Sass, que desaparecen al compilar.
* **No se pueden usar dentro de la condición de una media query** (`@media (min-width: var(--bp))` no es válido). Los puntos de quiebre se escriben como valores directos y se documentan.

### Design tokens: de Figma al código

Un **design token** es una decisión de diseño con nombre (un color, un tamaño, un espaciado) que se comparte entre diseño y código. La regla de oro es que **el nombre en Figma y el nombre en el código sean el mismo**, para que diseñadores y desarrolladores hablen el mismo idioma.

| En Figma | En CSS |
| :--- | :--- |
| Estilos de color o *Variables* de color | `--color-primario`, `--color-fondo`, `--color-texto` |
| Estilos de texto | `--fuente-base`, `--texto-sm`, `--texto-lg`, `--peso-fuerte` |
| Espaciado de Auto Layout (gap y padding) | `--espacio-2`, `--espacio-4`, `--espacio-8` |
| Radio de esquina | `--radio-md`, `--radio-pill` |
| Estilos de efecto (sombras) | `--sombra-card` |
| Transiciones de prototipo | `--transicion` |

**Nombrar por función, no por apariencia.** `--color-primario` sobrevive a un rediseño; `--azul-claro` deja de tener sentido si el color cambia a verde. Usa nombres semánticos (`--color-superficie`, `--color-texto-suave`) para el código de los componentes.

### Escalas: la base de la coherencia

* **Espaciado:** escala basada en múltiplos de 4 u 8 px (0.25, 0.5, 0.75, 1, 1.5, 2, 3 rem). Elegir siempre un valor de la escala evita decisiones arbitrarias y da ritmo visual.
* **Tipografía:** una escala de tamaños limitada (xs, sm, base, lg, xl, 2xl) y máximo **dos familias** y dos o tres pesos. Cada peso adicional que se descarga cuesta rendimiento.
* **Unidades:** usa `rem` para tipografía y espaciado, de modo que respeten el tamaño de fuente que el usuario configuró en su navegador. Reserva `px` para bordes finos y radios.
* **Tipografía fluida:** `clamp(minimo, preferido, maximo)` permite que un título crezca con la pantalla sin saltos, por ejemplo `clamp(1.75rem, 4vw + 1rem, 2.75rem)`.

### Diseño responsivo y mobile-first

**Mobile-first** significa escribir primero los estilos para la pantalla más pequeña y agregar mejoras al ensanchar la pantalla con `min-width`. Es más simple (el móvil necesita menos reglas), rinde mejor y obliga a priorizar el contenido.

```css
/* Base: móvil, una columna */
.grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--espacio-4);
}

/* Tablet: dos columnas */
@media (min-width: 600px) {
  .grid { grid-template-columns: repeat(2, 1fr); }
}

/* Escritorio: tres columnas */
@media (min-width: 900px) {
  .grid { grid-template-columns: repeat(3, 1fr); }
}
```

* Los puntos de quiebre se eligen donde **el contenido se rompe**, no por modelos de dispositivos.
* Imágenes fluidas: `max-width: 100%` y `aspect-ratio` para reservar el espacio y evitar saltos de diseño.
* Evita anchos fijos en `px` en contenedores; prefiere `max-width`, porcentajes, `fr` y `minmax()`.
* Prueba con el modo dispositivo de DevTools y también en un teléfono real.

---

### Fundamentos de UX/UI

**UX** (*User Experience*) es cómo funciona y se siente un producto: si el usuario encuentra lo que busca, entiende qué ocurre y completa su tarea sin fricción. **UI** (*User Interface*) es cómo se ve: color, tipografía, espaciado y componentes. Una buena interfaz necesita ambas cosas: un diseño atractivo que no se entiende falla igual que uno claro pero descuidado.

#### Principios de UI

* **Jerarquía visual:** el ojo debe saber qué leer primero. Se construye con tamaño, peso, color, contraste y espacio. En una tarjeta, el título domina; la categoría y el año acompañan.
* **Contraste:** diferencia entre elementos y fondo. Guía la atención y garantiza la legibilidad.
* **Consistencia y repetición:** lo mismo se ve y se comporta igual en toda la interfaz. Los tokens son la herramienta para lograrlo.
* **Alineación y espacio en blanco:** el espacio no es "vacío desperdiciado"; separa grupos y da respiro. Usa la escala de espaciado, no valores al azar.
* **Proximidad (Gestalt):** lo que está cerca se percibe como relacionado. El espacio entre tarjetas debe ser mayor que el espacio dentro de cada tarjeta.
* **Regla 60-30-10 para el color:** un color dominante (fondo), uno secundario (superficies) y uno de acento (acciones y elementos clave).
* **Legibilidad del texto:** cuerpo de texto de al menos 16 px (`1rem`), interlineado cercano a 1.5 y líneas de unos 45 a 75 caracteres.

#### Principios de UX aplicados al catálogo

| Principio | Qué significa | Cómo se ve en este catálogo |
| :--- | :--- | :--- |
| **Visibilidad del estado del sistema** | El usuario siempre sabe qué está pasando | El botón de favorito cambia de texto y color; el contador se anuncia con `aria-live` |
| **Feedback inmediato** | Cada acción tiene una respuesta visible | Transiciones de 150 ms en `hover` y `active` |
| **Consistencia y estándares** | Se respetan las convenciones conocidas | Buscador arriba, tarjetas en cuadrícula, foco visible estándar |
| **Ley de Fitts** | Los objetivos grandes y cercanos son más fáciles de pulsar | Botones de al menos 44 px de alto |
| **Ley de Hick** | Más opciones aumentan el tiempo de decisión | Una sola acción principal por tarjeta |
| **Ley de Jakob** | Los usuarios esperan que funcione como lo que ya conocen | Nada de patrones "originales" para acciones básicas |
| **Manejo de estados vacíos y errores** | Guiar al usuario cuando no hay datos | Mensaje claro cuando la búsqueda no da resultados |

#### Estados de interacción

Todo elemento interactivo tiene varios estados y cada uno debe ser distinguible:

| Estado | Cuándo ocurre | Cómo se resuelve |
| :--- | :--- | :--- |
| **Reposo** | Sin interacción | Estilo base |
| **Hover** | El puntero está encima | Cambio sutil de color o elevación |
| **Foco** (`:focus-visible`) | Navegación con teclado | Contorno visible y con buen contraste; **nunca** `outline: none` sin reemplazo |
| **Activo** (`:active`) | Mientras se pulsa | Ligera reducción de escala o color más oscuro |
| **Deshabilitado** | No disponible | Menor opacidad y `cursor: not-allowed` |

> En pantallas táctiles no existe `hover`: no escondas información ni acciones detrás de él.

#### Accesibilidad básica (WCAG)

* **Contraste de color:** relación mínima de **4.5:1** para texto normal y **3:1** para texto grande (desde 24 px, o 18.66 px en negrita) y para componentes de interfaz como bordes de campos e indicadores de foco (nivel AA).
* **No depender solo del color:** el botón de favorito cambia de color **y** de texto. Quien no distingue colores recibe la misma información.
* **Foco visible:** quien navega con teclado debe ver siempre dónde está.
* **Objetivos táctiles:** mínimo recomendado de **44 x 44 px** para botones y campos.
* **Texto alternativo y semántica:** `alt` descriptivo, `lang="es"` en el HTML y etiquetas `aria-label` en campos sin texto visible.
* **Movimiento reducido:** respetar `prefers-reduced-motion` para usuarios sensibles a las animaciones.
* **Campos de texto en móvil:** un `font-size` menor a 16 px hace que iOS amplíe la página al enfocar el campo.

#### Herramientas de verificación

* **Lighthouse** (pestaña en DevTools de Chrome): informe de accesibilidad, rendimiento y buenas prácticas.
* **WebAIM Contrast Checker** o el panel de contraste de DevTools: comprueban la relación entre dos colores.
* **Modo dispositivo de DevTools:** simulación de 360, 768 y 1280 px.
* **Complementos de Figma para contraste y accesibilidad** (por ejemplo, Stark): permiten revisar el diseño antes de escribir código.

---

## Guía paso a paso

### Paso 1: Preparar el proyecto a partir de la Clase 03

Crea una copia del proyecto de la Clase 03 con el nombre `clase04-react`, **sin** las carpetas `node_modules` ni `.git`, y repite el arranque:

```bash
cd clase04-react
npm install
npm run dev
git init
```

---

### Paso 2: Definir el sistema de diseño en Figma

Crea un frame llamado **Guía de estilo** con estas secciones y nómbralas exactamente como lo harás en el código:

| Sección | Qué definir |
| :--- | :--- |
| **Colores** | Fondo, superficie, borde, texto, texto suave, color primario y color sobre el primario (el del texto encima de un botón primario). Verifica el contraste de cada par texto y fondo |
| **Tipografía** | Una familia (máximo dos), escala de tamaños (xs a 2xl) y los pesos a usar |
| **Espaciado** | Escala de 4 u 8 px (4, 8, 12, 16, 24, 32, 48) |
| **Radios y sombras** | Dos o tres radios y una sombra para tarjetas |

Exporta una captura como `docs/guia-de-estilo.png`. Los valores de ejemplo de este README usan una paleta oscura: reemplázalos por **los de tu diseño** y verifica sus contrastes.

---

### Paso 3: Tokens de diseño (`src/styles/tokens.css`)

```css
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

---

### Paso 4: Estilos globales, fuente y punto de entrada

**`src/styles/global.css`** (solo reset y base, nada de estilos de componentes):

```css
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

/* Foco visible para quienes navegan con teclado */
:focus-visible {
  outline: 3px solid var(--color-primario);
  outline-offset: 3px;
}

/* Respeta a quienes prefieren menos movimiento */
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

**`index.html`**: agrega la fuente dentro del `<head>` (puedes usar otra familia de Google Fonts, y recuerda cambiar su nombre en `--fuente-base`):

```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link
  href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap"
  rel="stylesheet"
/>
```

**`src/main.jsx`**: importa tokens y estilos globales en lugar de `index.css`:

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

Después elimina `src/index.css` y `src/App.css` (su contenido pasa a los archivos nuevos). El orden de importación importa: los tokens van primero.

---

### Paso 5: Migrar `Card` a CSS Modules

Renombra `Card.css` a `Card.module.css` y reescríbelo **mobile-first** y solo con variables:

```css
.card {
  display: flex;
  flex-direction: column;
  background-color: var(--color-superficie);
  border: 1px solid var(--color-borde);
  border-radius: var(--radio-md);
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

/* Se repite :hover para que el estado activo no sea pisado por .fav:hover */
.favActivo,
.favActivo:hover {
  background-color: var(--color-primario);
  color: var(--color-sobre-primario);
  font-weight: var(--peso-fuerte);
}
```

Actualiza `Card.jsx` para usar el módulo (la lógica no cambia):

```jsx
import styles from './Card.module.css'

function Card({
  titulo,
  categoria,
  anio,
  imagen,
  descripcion,
  esFavorito,
  onToggleFavorito,
}) {
  return (
    <article className={styles.card}>
      <img className={styles.image} src={imagen} alt={`Imagen de ${titulo}`} />
      <div className={styles.body}>
        <span className={styles.tag}>{categoria}</span>
        <h3 className={styles.title}>{titulo}</h3>
        <p className={styles.meta}>{anio}</p>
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

---

### Paso 6: Migrar `Header`, `SearchBar`, `Footer` y `App`

Aplica el mismo patrón: renombra cada `.css` a `.module.css`, importa `styles` y usa `styles.nombre`.

**`Header.jsx`** (el contador se anuncia a lectores de pantalla con `aria-live`):

```jsx
import styles from './Header.module.css'

function Header({ titulo, subtitulo, totalFavoritos }) {
  return (
    <header className={styles.header}>
      <h1 className={styles.title}>{titulo}</h1>
      <p className={styles.subtitle}>{subtitulo}</p>
      <p className={styles.counter} aria-live="polite">
        Favoritos: {totalFavoritos}
      </p>
    </header>
  )
}

export default Header
```

**`Header.module.css`**

```css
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

**`SearchBar.jsx`** cambia solo el `import` y la clase:

```jsx
import styles from './SearchBar.module.css'

function SearchBar({ valor, onCambio, placeholder }) {
  return (
    <input
      className={styles.search}
      type="search"
      value={valor}
      onChange={(evento) => onCambio(evento.target.value)}
      placeholder={placeholder}
      aria-label={placeholder}
    />
  )
}

export default SearchBar
```

**`SearchBar.module.css`** (con `font-size` de 16 px para evitar el zoom automático en iOS):

```css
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

**`Footer.jsx`** y **`Footer.module.css`**

```jsx
import styles from './Footer.module.css'

function Footer({ children }) {
  return <footer className={styles.footer}>{children}</footer>
}

export default Footer
```

```css
.footer {
  margin-top: var(--espacio-8);
  padding: var(--espacio-6) var(--espacio-4);
  color: var(--color-texto-suave);
  border-top: 1px solid var(--color-borde);
  font-size: var(--texto-sm);
  text-align: center;
}
```

**`App.module.css`** (cuadrícula mobile-first con tres puntos de quiebre):

```css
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

**`App.jsx`**: la lógica de estado no cambia. Solo se reemplaza el import de CSS y las clases del JSX:

```jsx
import styles from './App.module.css'   // reemplaza a import './App.css'

// ... estado y funciones sin cambios ...

<main className={styles.container}>
  <SearchBar ... />

  {itemsFiltrados.length === 0 ? (
    <p className={styles.empty}>No se encontraron resultados para: {busqueda}</p>
  ) : (
    <section className={styles.grid}>
      {/* tarjetas */}
    </section>
  )}
</main>
```

---

### Paso 7: Revisión de UX/UI y accesibilidad

Antes de entregar, revisa tu proyecto con este recorrido:

1. **Auditoría de valores sueltos:** busca `#` y `px` en los archivos `*.module.css`. Deben aparecer solo valores estructurales (por ejemplo bordes de `1px` o `3px` de foco); ningún color ni espaciado fuera de `tokens.css`.
2. **Contraste:** verifica cada combinación de texto y fondo (texto, texto suave, texto sobre primario) con el panel de contraste de DevTools o WebAIM.
3. **Teclado:** navega solo con `Tab`. ¿Se ve siempre dónde está el foco? ¿Se puede activar un favorito con `Enter` o `Espacio`?
4. **Móvil:** en DevTools, modo dispositivo a 360, 768 y 1280 px. ¿Hay scroll horizontal? ¿El pulgar alcanza los botones?
5. **Lighthouse:** ejecútalo en modo móvil y apunta a una puntuación de accesibilidad de 90 o más. Corrige lo que señale (contraste, `alt`, etiquetas).
6. **Jerarquía:** entrecierra los ojos o desenfoca la pantalla. ¿Sigue siendo evidente qué es lo más importante en cada tarjeta?

---

### Paso 8: Documentar el sistema de diseño en el `README.md` del proyecto

Agrega una sección con esta estructura:

```markdown
## Sistema de diseño

![Guía de estilo](docs/guia-de-estilo.png)

### Colores
| Token | Valor | Uso | Contraste |
| :--- | :--- | :--- | :--- |
| --color-fondo | #0f172a | Fondo de la página | No aplica |
| --color-texto | #f8fafc | Texto principal sobre el fondo | (valor medido):1 |

### Tipografía
Familia, escala de tamaños y pesos usados.

### Espaciado, radios y sombras
Escala utilizada y dónde se aplica cada valor.

### Decisiones de UX/UI
1. **Decisión:** ... **Por qué:** ...
2. **Decisión:** ... **Por qué:** ...
3. **Decisión:** ... **Por qué:** ...
```

Cada decisión debe justificarse con un principio de la clase (por ejemplo: "el botón de favorito mide 44 px de alto por la Ley de Fitts, para que se pueda pulsar con el pulgar").

---

### Paso 9: Git y Vercel

Haz un commit por cada etapa:

```bash
# 1. Base copiada de la Clase 03
git add .
git commit -m "chore: copiar base del catalogo de la clase 03"

# 2. Tokens y estilos globales
git add .
git commit -m "feat: definir tokens de diseno y estilos globales"

# 3. Migración a CSS Modules
git add .
git commit -m "refactor: migrar componentes a CSS Modules con variables"

# 4. Responsivo y estados de interacción
git add .
git commit -m "feat: hacer el catalogo responsivo y mejorar estados de interaccion"

# 5. Documentación y subida
git add .
git commit -m "docs: documentar el sistema de diseno y las decisiones de UX/UI"
git status    # node_modules NO debe aparecer
git branch -M main
git remote add origin https://github.com/TU_USUARIO/NOMBRE_DE_TU_REPO.git
git push -u origin main
```

Luego importa el repositorio en [vercel.com](https://vercel.com/) (*Add New... > Project*), verifica que el *Framework Preset* diga **Vite** y despliega.

---

## Otras alternativas técnicas y retos opcionales

1. **Tema claro y oscuro:** define un segundo conjunto de tokens bajo `[data-theme="claro"]` y un botón que alterne el tema con `useState` aplicando `data-theme` en el contenedor raíz de `App`. Cuida que el fondo del `body` también cambie.
2. **Respetar la preferencia del sistema:** `@media (prefers-color-scheme: light)` redefine los tokens sin intervención del usuario.
3. **Tokens en dos capas:** valores primitivos (`--azul-400`) y tokens semánticos que los referencian (`--color-primario: var(--azul-400)`). Es la estructura de los sistemas de diseño profesionales.
4. **Container queries:** `@container` permite que un componente se adapte al ancho de su contenedor y no al de la ventana.
5. **Sass, Tailwind CSS o styled-components:** alternativas al enfoque de esta clase, con otras ventajas y costos. Conviene entender primero CSS Modules y variables, porque los conceptos se transfieren.
6. **Fuente instalada con npm:** paquetes como `@fontsource` evitan depender de un servicio externo.

---

## Checklist de verificación y solución rápida de errores

### Checklist antes de entregar

- [ ] Guía de estilo de Figma incluida (captura en `docs/` o enlace) y sección "Sistema de diseño" en el README.
- [ ] `src/styles/tokens.css` con colores, tipografía, espaciado, radios y sombras.
- [ ] Todos los componentes usan `*.module.css`; no quedan `Card.css`, `App.css` ni `index.css`.
- [ ] No hay colores hexadecimales ni espaciados sueltos fuera de `tokens.css`.
- [ ] Mobile-first: se ve bien a 360, 768 y 1280 px, sin scroll horizontal.
- [ ] Estados `hover`, `focus-visible` y `active` en botones y campos.
- [ ] Contraste AA en todos los textos y botones de 44 px de alto como mínimo.
- [ ] Lighthouse de accesibilidad de 90 o más.
- [ ] Tres decisiones de UX/UI justificadas en el README.
- [ ] Repositorio público con mínimo 4 commits desde terminal y sin `node_modules`.
- [ ] URL de Vercel activa reflejando el último commit.

### Errores frecuentes

* **`styles.card` es `undefined` y no se aplican estilos:** el archivo no se llama `*.module.css` (por ejemplo, quedó `Card.css`), la ruta del import es incorrecta o el nombre de la clase tiene un error de tipeo. Revisa en DevTools qué clases recibió el elemento.
* **`styles['card__image']` o clases con guion no funcionan:** en CSS Modules usa camelCase (`.cardImage`) y accede con `styles.cardImage`.
* **Un `var(--color-primario)` no hace nada:** el nombre de la variable está mal escrito (una variable inexistente invalida la propiedad sin avisar), `tokens.css` no se importó en `main.jsx` o la variable se declaró fuera de `:root`. Inspecciona el elemento y revisa la pestaña *Computed*.
* **`@media (min-width: var(--bp))` no funciona:** las variables no se pueden usar en las condiciones de una media query. Escribe el valor directamente (`600px`).
* **Scroll horizontal en móvil:** hay un elemento con ancho fijo en `px`, una imagen sin `max-width: 100%` o un `100vw` que incluye la barra de desplazamiento. Usa DevTools para encontrar el elemento que desborda.
* **El estado activo del favorito se pierde al pasar el puntero:** `.fav:hover` tiene mayor especificidad que `.favActivo`. Declara también `.favActivo:hover`, como en el ejemplo.
* **La página se amplía sola al tocar el buscador en iPhone:** el `font-size` del campo es menor a 16 px.
* **Los estilos del módulo "se mezclan" con otros:** estás importando el archivo como CSS normal (`import './Card.module.css'`, sin `styles`). Importa siempre `import styles from ...`.
* **La fuente no carga:** el enlace está fuera del `<head>`, el nombre en `--fuente-base` no coincide con el de la familia o faltan los pesos en la URL. Siempre deja una fuente de respaldo (`system-ui, sans-serif`).
* **Texto ilegible sobre el color primario:** falta el token `--color-sobre-primario` o su contraste es insuficiente. Verifica el par con una herramienta de contraste.