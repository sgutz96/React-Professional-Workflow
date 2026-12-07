# Clase 02: Componentes y Props: del diseño de Figma a React

## Ficha rápida

- **Duración:** sesión de 3 a 4 horas; trabajo autónomo estimado de 2 a 3 horas.
- **Conocimientos previos:** estructura básica de un proyecto React y JSX (Clase 01).
- **Punto de partida:** proyecto nuevo creado con Vite; no reutilices archivos del proyecto de la Clase 01.
- **Herramientas:** React, Vite, Visual Studio Code, Figma, Git, GitHub y Vercel.
- **Resultado esperado:** directorio de al menos seis plantas de interior, renderizado con componentes reutilizables, `props` y `.map()`.

## Tabla de contenidos

- [Objetivo](#objetivo)
- [Tarea](#tarea)
- [Fundamentos UX/UI](#fundamentos-uxui)
- [Rúbrica de evaluación](#rúbrica-de-evaluación-nota-máxima-de-50)
- [Dinámica de clase](#dinámica-de-clase-del-diseño-de-figma-a-componentes-reutilizables)
- [Fundamentos teóricos](#fundamentos-teóricos-de-la-semana)
- [Guía paso a paso](#guía-paso-a-paso)
- [Alternativas y retos opcionales](#otras-alternativas-técnicas-y-retos-opcionales)
- [Checklist y solución de errores](#checklist-de-verificación-y-solución-rápida-de-errores)
- [Recursos y documentación](#recursos-y-documentación)
- [Ejemplos en la industria](#ejemplos-en-la-industria)
- [Reflexión final](#reflexión-final)

## Objetivo

Construir un directorio digital de plantas en React mediante componentes reutilizables, utilizando `props` para presentar diferentes plantas a partir de una estructura común.

## Tarea

### Directorio de plantas de interior con componentes reutilizables

> **Entrega individual · Trabajo autónomo fuera de clase**
>
> **Tiempo estimado:** 2 a 3 horas de trabajo autónomo.

### ¿Qué vas a desarrollar?

Crearás desde cero un directorio digital de plantas de interior. Es un proyecto nuevo, con una temática distinta al perfil personal de la Clase 01; no copies sus archivos ni continúes ese repositorio.

La interfaz debe presentar al menos seis plantas con una estructura visual consistente. En lugar de construir cada tarjeta por separado, desarrollarás un componente que pueda recibir diferentes datos y representar cada planta.

## Fundamentos UX/UI

Antes de descomponer la pantalla en componentes, observa cómo debe organizarse la información para que el usuario la pueda explorar.

- **UX:** identifica qué información busca la persona, qué elementos compara y cuáles acciones necesita realizar.
- **UI:** representa cada parte repetida con un lenguaje visual consistente: imágenes con proporciones similares, títulos alineados y categorías con el mismo tratamiento.
- **Composición:** distribuye la información en una estructura clara. En un catálogo, cada tarjeta debe seguir un patrón reconocible.
- **Jerarquía:** decide qué se muestra primero. Por ejemplo, el título puede destacar sobre la categoría y esta sobre la descripción.
- **Tamaño tipográfico:** utiliza tamaños distintos para comunicar niveles de importancia. Evita usar tamaños cercanos entre sí cuando los contenidos cumplen funciones diferentes.
- **Espaciado:** crea separación entre tarjetas y mantiene distancias interiores consistentes. El espacio ayuda a reconocer cuándo dos textos pertenecen al mismo elemento.
- **Reutilización visual:** mantener el mismo patrón reduce la carga cognitiva y permite reconocer rápidamente todas las tarjetas.
- **Consistencia móvil y escritorio:** adapta la cuadrícula sin cambiar el significado ni el orden de la información.

La descomposición de una interfaz debe respetar tanto su estructura visual como su experiencia de uso.

### Antes de programar: piensa en la experiencia

Responde estas preguntas y registra tus decisiones antes de comenzar:

1. ¿Qué información necesita encontrar el usuario en este catálogo?
2. ¿Qué elementos visuales se repiten?
3. ¿Qué información cambia entre una tarjeta y otra?
4. ¿Qué partes de la interfaz permanecen iguales?
5. ¿Cómo organizarías el contenido para facilitar su exploración?
6. ¿Qué información debería tener mayor jerarquía visual?

### Requisitos obligatorios del entregable

#### A. Diseño y descomposición en Figma
- Diseñar o adaptar una pantalla de catálogo.
- Identificar visualmente las partes que componen la interfaz.
- Marcar qué elementos se repiten y cuáles son únicos.
- Elaborar un árbol de componentes antes de programar.
- Incluir una captura del diseño en la carpeta `docs/` o un enlace público en el `README.md` del proyecto.

#### B. Componentes funcionales
Crear como mínimo cuatro componentes, cada uno en su propio archivo dentro de `src/components/`:
- `Header.jsx`
- `SearchBar.jsx`
- `Card.jsx`
- `Footer.jsx`

Condiciones:
- Utilizar nombres en `PascalCase`.
- Exportar cada componente con `export default`.
- Mantener los estilos organizados por componente.
- Utilizar `App.jsx` principalmente para componer la interfaz.

#### C. Uso de Props
El componente `Card` debe recibir como mínimo cuatro propiedades:
- `titulo`
- `categoria`
- `imagen`
- `descripcion`

Puedes incorporar otras propiedades, como `anio`, `autor`, `precio` o `etiqueta`, según la temática.

Condiciones:
- Recibir las propiedades mediante desestructuración.
- No escribir manualmente el contenido particular de cada tarjeta dentro de `Card`.
- Hacer que `Header` y `Footer` también reciban contenido mediante `props` o `children`.

#### D. Datos estáticos y renderizado de listas
- Crear un archivo de datos dentro de `src/data/`.
- Definir un arreglo con mínimo seis elementos.
- Cada elemento debe tener un `id` único.
- Renderizar las tarjetas utilizando `.map()`.
- Utilizar `key={item.id}` en el componente que se genera dentro de la lista.

#### E. Diseño y experiencia de usuario
- Mantener una jerarquía visual clara.
- Utilizar una composición consistente entre tarjetas.
- Garantizar legibilidad y contraste.
- Adaptar la cuadrícula a escritorio y dispositivos móviles.
- Incorporar imágenes pertinentes y textos alternativos descriptivos.
- Evitar que los textos largos o las imágenes desorganicen las tarjetas.

#### F. Git y publicación
- Crear un repositorio público en GitHub.
- Realizar mínimo tres commits descriptivos desde la terminal.
- Mantener el archivo `.gitignore`.
- No subir la carpeta `node_modules`.
- Publicar el proyecto en Vercel.
- Comprobar que la versión publicada refleje el último commit.

> **Alcance de esta clase:** la barra de búsqueda es únicamente visual. No debe filtrar los elementos todavía. La interacción y el filtrado mediante estado se trabajarán en la **Clase 03** con `useState`.

### Entregable de la tarea

El entregable es un directorio de plantas construido desde cero con componentes reutilizables y datos separados de la presentación. Debe demostrar que puedes descomponer una interfaz, comunicar información mediante `props` y mostrar una colección con `.map()` sin escribir cada tarjeta manualmente.

Debe incluir:

1. Enlace al repositorio público de GitHub.
2. Enlace a la aplicación publicada en Vercel.
3. Captura del diseño de Figma con los componentes identificados.
4. Captura de la aplicación en escritorio.
5. Captura de la aplicación en móvil.
6. Breve explicación del árbol de componentes y de las `props` utilizadas.

## Rúbrica de Evaluación (nota máxima: 5.0)

**Nota máxima: 5.0**

La rúbrica evalúa el diseño descompuesto, la organización de componentes, el uso de `props`, el renderizado de datos y el proceso de publicación. Cada criterio representa 1.0 punto.

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | Puntaje |
| :--- | :--- | :--- | :--- | :---: |
| **1. Diseño y descomposición** | Diseño de Figma adjunto, componentes identificados y árbol de componentes coherente con la implementación. | Adjunta el diseño, pero la descomposición es incompleta. | No hay evidencia clara del diseño o no coincide con el código. | **/1.0** |
| **2. Componentes y composición** | Mínimo cuatro componentes en archivos propios, organizados en `src/components/`, con estilos separados. `App.jsx` compone la interfaz. | Los componentes existen, pero algunos están dentro de `App.jsx` o los estilos están mezclados. | La interfaz está construida casi completamente dentro de `App.jsx`. | **/1.0** |
| **3. Uso de Props** | `Card` recibe su contenido mediante props desestructuradas, sin textos fijos. `Header` y `Footer` también reciben contenido mediante props o `children`. | Utiliza props, pero conserva contenido fijo que debería ser parametrizado. | Repite componentes con información escrita manualmente o no utiliza props. | **/1.0** |
| **4. Datos y listas** | Datos organizados en `src/data/`, mínimo seis elementos, `.map()` y `key` única basada en `id`. | Tiene datos y listas, pero presenta problemas de organización o uso de `key`. | Las tarjetas están construidas una por una, sin `.map()`. | **/1.0** |
| **5. Git y publicación** | Repositorio público organizado, mínimo tres commits descriptivos y despliegue funcional en Vercel. | Publicación funcional, pero con historial limitado o desactualizado. | El despliegue falla o no presenta los enlaces solicitados. | **/1.0** |
| **TOTAL** | | | | **/5.0** |

> **Importante:** se evaluará que comprendas por qué una interfaz se divide en componentes, qué información recibe cada uno y cómo esa organización facilita mantener y ampliar el proyecto.

---

### Fundamentos de aprendizaje

Al finalizar esta clase, el estudiante estará en capacidad de:

1. Comprender el concepto de componente funcional en React.
2. Identificar oportunidades de reutilización al analizar una interfaz.
3. Descomponer un diseño de Figma en un árbol de componentes.
4. Crear componentes que reciben información mediante `props`.
5. Comprender el uso de `children` para insertar contenido dentro de otros componentes.
6. Organizar información estática en arreglos de objetos.
7. Renderizar colecciones de elementos mediante `.map()` y utilizar `key`.
8. Comprender la relación entre componentes de diseño y componentes de desarrollo.

---

## Dinámica de clase: "Del Diseño de Figma a Componentes Reutilizables"

### Cronograma de la sesión

- **Duración:** 3 a 4 horas.

| Bloque | Actividad | Tiempo |
| :---: | :--- | :---: |
| **01** | Lectura del diseño y arquitectura de componentes | 30 min |
| **02** | Creación de componentes funcionales y uso de props | 40 min |
| **03** | Datos estáticos, `.map()` y `key` | 50 min |
| **04** | Composición de la interfaz y organización de estilos | 35 min |
| **05** | Git, revisión y retroalimentación | 25 min |
| **Total** | | **180 min** |

> La hora adicional, cuando esté disponible, se utilizará para revisar los proyectos, resolver errores, mejorar la estructura visual y realizar pruebas de usabilidad.

### Resultado esperado de la sesión

Al terminar la clase, cada estudiante debe tener una primera versión funcional de un directorio de plantas construido con componentes reutilizables y datos estáticos.

---

## Fundamentos teóricos de la semana

### ¿Por qué trabajar con componentes?

En la clase anterior construimos nuestra primera interfaz con React. Ahora vamos a cambiar la manera de pensar el desarrollo.

Una interfaz no tiene que construirse como un único bloque de código. Puede dividirse en piezas independientes que cumplen responsabilidades específicas. Por ejemplo, una página de catálogo puede tener:

- Un encabezado.
- Una barra de búsqueda.
- Una colección de tarjetas.
- Un pie de página.

Cada una de estas partes puede convertirse en un componente.

### ¿Qué es un componente?

Un componente es una función de JavaScript que devuelve JSX y representa una parte de la interfaz. Su nombre debe empezar siempre con mayúscula (`PascalCase`) para que React lo distinga de las etiquetas HTML nativas.

```jsx
function Saludo() {
  return <h1>Bienvenido a mi aplicación</h1>
}

export default Saludo
```

Podemos utilizarlo dentro de otro componente:

```jsx
import Saludo from './components/Saludo'

function App() {
  return (
    <main>
      <Saludo />
    </main>
  )
}

export default App
```

Observa que el componente se utiliza como si fuera una etiqueta HTML, pero su contenido y comportamiento están definidos en una función de JavaScript.

### ¿Cuándo debemos crear un componente?

Podemos identificar oportunidades de crear componentes cuando:

- Una sección de la interfaz se repite.
- Una parte tiene una responsabilidad específica.
- Queremos mantener una estructura visual consistente.
- Necesitamos modificar una sección sin afectar toda la aplicación.
- Queremos utilizar la misma estructura con información diferente.

> **Regla práctica:** si una pieza de la interfaz se repite o tiene una responsabilidad claramente diferenciada, evalúa convertirla en un componente.

---

### Props y composición

### ¿Qué son las Props?

Las **props** (*properties*) permiten que un componente reciba información desde otro componente. Podemos entenderlas como los datos que un componente padre entrega a un componente hijo.

```jsx
function Saludo({ nombre }) {
  return <h2>Hola, {nombre}</h2>
}

function App() {
  return (
    <main>
      <Saludo nombre="Ana" />
      <Saludo nombre="Luis" />
      <Saludo nombre="María" />
    </main>
  )
}

export default App
```

El componente `Saludo` mantiene su estructura, pero cambia su contenido según la información que recibe.

### Características de las Props

1. **Flujo unidireccional:** la información pasa del componente padre al componente hijo.
2. **Solo lectura:** el componente que recibe las props no debe modificarlas.
3. **Reutilización:** una misma estructura puede representar diferentes contenidos.
4. **Personalización:** cada instancia puede recibir información diferente.

### Desestructuración de Props

En lugar de recibir un objeto completo y acceder a sus propiedades:

```jsx
function Card(props) {
  return <h2>{props.titulo}</h2>
}
```

Podemos utilizar desestructuración directamente en los parámetros de la función:

```jsx
function Card({ titulo, categoria }) {
  return (
    <article>
      <h2>{titulo}</h2>
      <span>{categoria}</span>
    </article>
  )
}
```

Esta segunda forma hace explícito desde la primera línea qué información necesita el componente.

### Composición de componentes

Componer significa construir una interfaz más grande utilizando componentes pequeños:

```text
App
├── Header
├── Main
│   ├── SearchBar
│   └── Catalog
│       ├── Card
│       ├── Card
│       └── Card
└── Footer
```

Cada componente cumple una responsabilidad clara dentro de la interfaz.

### ¿Qué es `children`?

Además de recibir propiedades con nombre, un componente puede recibir contenido anidado mediante la prop especial `children`:

```jsx
function Footer({ children }) {
  return (
    <footer>
      {children}
    </footer>
  )
}
```

Podemos utilizarlo así:

```jsx
<Footer>
  <p>Desarrollado para la clase de React</p>
</Footer>
```

Todo el contenido escrito entre las etiquetas de apertura y cierre se recibe automáticamente mediante `children`.

---

### De Figma a React: pensar en componentes

Una de las habilidades clave de un diseñador que trabaja con desarrollo frontend es identificar cómo se construye técnicamente una interfaz. En Figma trabajamos con frames, componentes, instancias, propiedades y capas; en React encontramos equivalencias directas:

| En Figma | En React |
| :--- | :--- |
| Componente principal | Función componente (`Card.jsx`) |
| Instancia de componente | Uso del componente (`<Card />`) |
| Propiedades del componente | `props` |
| Contenido anidado | `children` |
| Frame con Auto Layout | Contenedor con Flexbox o Grid |
| Estilos de texto y color | Clases CSS y variables |
| Capas anidadas | Componentes padre e hijo |

### Ejercicio de análisis

Selecciona un diseño de catálogo en Figma y responde:

1. ¿Qué elementos aparecen una sola vez?
2. ¿Qué elementos se repiten?
3. ¿Qué información cambia en cada repetición?
4. ¿Qué elementos podrían convertirse en componentes independientes?
5. ¿Qué información debería recibirse mediante `props`?

### Ejemplo de descomposición

| Zona de la interfaz | Componente | Información que recibe |
| :--- | :--- | :--- |
| Encabezado | `Header` | Título y subtítulo |
| Barra de búsqueda | `SearchBar` | Placeholder |
| Tarjeta de contenido | `Card` | Título, categoría, imagen, descripción y año |
| Pie de página | `Footer` | Contenido mediante `children` |

**Árbol de componentes esperado:**

```text
App
├── Header
├── Main
│   ├── SearchBar
│   └── Section
│       └── Card (se repite)
└── Footer
```

---

## Guía paso a paso

### Puntos de control

| Momento | Comprueba que... |
| :--- | :--- |
| Después de organizar los archivos | Los componentes están en archivos propios y los datos están separados en `src/data/`. |
| Después de crear `Card` | La tarjeta recibe información mediante `props` y no contiene textos específicos fijos. |
| Después de renderizar la lista | Aparecen al menos seis elementos con `key` basada en un `id` único. |
| Antes de publicar | El diseño se adapta a móvil y escritorio, y GitHub/Vercel muestran la versión final. |

### Construyendo el directorio de plantas

### Paso 1. Crear el proyecto

Inicia un repositorio y una aplicación nuevos para esta tarea. No copies el proyecto anterior ni sus archivos:

```bash
npm create vite@latest plantas-interior -- --template react
cd plantas-interior
npm install
npm run dev
```

### Paso 2. Organizar la estructura de carpetas

La organización del proyecto debe facilitar encontrar los componentes, los datos y los recursos:

```text
plantas-interior/
├── docs/
│   └── diseno-figma.png
├── public/
│   ├── favicon.png
│   └── img/
│       ├── item-1.jpg
│       ├── item-2.jpg
│       └── item-3.jpg
├── src/
│   ├── components/
│   │   ├── Card.jsx
│   │   ├── Card.css
│   │   ├── Header.jsx
│   │   ├── Header.css
│   │   ├── SearchBar.jsx
│   │   ├── SearchBar.css
│   │   ├── Footer.jsx
│   │   └── Footer.css
│   ├── data/
│   │   └── items.js
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
├── .gitignore
├── index.html
└── package.json
```

**Responsabilidad de cada carpeta:**

- `components/`: componentes reutilizables de la interfaz y sus estilos específicos.
- `data/`: información estructurada que consume la aplicación.
- `assets/`: recursos que se importan desde archivos JavaScript.
- `public/`: recursos estáticos que se referencian mediante rutas públicas (como `/img/item-1.jpg`).
- `docs/`: evidencias y documentación del proyecto (captura de Figma).

Conserva `index.css` para los estilos globales (`box-sizing`, reset básico, tipografía y colores base del documento) y utiliza los archivos `.css` de cada componente para sus estilos específicos.

### Paso 3. Crear los datos estáticos

Antes de construir las tarjetas, vamos a separar la información de la presentación. Crea el archivo `src/data/items.js`:

```js
export const items = [
  {
    id: 1,
    titulo: "Monstera deliciosa",
    categoria: "Luz indirecta",
    luz: "Media",
    imagen: "/img/monstera.jpg",
    descripcion: "Planta tropical de hojas grandes; evitar el sol directo."
  },
  {
    id: 2,
    titulo: "Zamioculca",
    categoria: "Poca luz",
    luz: "Baja",
    imagen: "/img/zamioculca.jpg",
    descripcion: "Resistente y adecuada para espacios con poca luz."
  },
  {
    id: 3,
    titulo: "Pothos",
    categoria: "Luz indirecta",
    luz: "Media",
    imagen: "/img/pothos.jpg",
    descripcion: "Planta colgante de fácil cuidado."
  },
  {
    id: 4,
    titulo: "Sansevieria",
    categoria: "Poca luz",
    luz: "Baja",
    imagen: "/img/sansevieria.jpg",
    descripcion: "Tolera distintos ambientes y requiere poco riego."
  },
  {
    id: 5,
    titulo: "Calathea",
    categoria: "Luz indirecta",
    luz: "Media",
    imagen: "/img/calathea.jpg",
    descripcion: "Prefiere humedad y luz filtrada."
  },
  {
    id: 6,
    titulo: "Cactus de interior",
    categoria: "Luz brillante",
    luz: "Alta",
    imagen: "/img/cactus.jpg",
    descripcion: "Necesita abundante luz y riegos poco frecuentes."
  }
]
```

Adapta los títulos, categorías, imágenes y descripciones a tu temática.

> **¿Por qué separar los datos?** Porque el contenido y la presentación cumplen funciones diferentes: los datos describen *qué* información queremos mostrar, mientras que los componentes determinan *cómo* se presenta. Esto permite modificar el catálogo sin reconstruir la interfaz.

### Paso 4. Crear el componente `Card`

Crea `src/components/Card.jsx`:

```jsx
import './Card.css'

function Card({ titulo, categoria, luz, imagen, descripcion }) {
  return (
    <article className="card">
      <img
        className="card__image"
        src={imagen}
        alt={`Imagen de ${titulo}`}
      />

      <div className="card__body">
        <span className="card__tag">{categoria}</span>

        <h3 className="card__title">{titulo}</h3>

        <p className="card__meta">Luz: {luz}</p>

        <p className="card__text">{descripcion}</p>
      </div>
    </article>
  )
}

export default Card
```

Observa que el componente no tiene información particular de ningún elemento: todo su contenido llega mediante `props`.

> **Pregunta para comprobar el aprendizaje:** ¿qué pasaría si utilizamos este mismo componente para mostrar seis películas diferentes? La estructura no necesita cambiar; solamente cambian los datos que recibe.

### Paso 5. Crear los demás componentes

**`src/components/Header.jsx`**

```jsx
import './Header.css'

function Header({ titulo, subtitulo }) {
  return (
    <header className="header">
      <h1>{titulo}</h1>
      <p>{subtitulo}</p>
    </header>
  )
}

export default Header
```

**`src/components/SearchBar.jsx`**

```jsx
import './SearchBar.css'

function SearchBar({ placeholder }) {
  return (
    <input
      className="search"
      type="search"
      placeholder={placeholder}
      aria-label={placeholder}
    />
  )
}

export default SearchBar
```

> Por ahora, el campo es solamente visual: no realiza búsquedas ni filtra el catálogo.

**`src/components/Footer.jsx`**

```jsx
import './Footer.css'

function Footer({ children }) {
  return (
    <footer className="footer">
      {children}
    </footer>
  )
}

export default Footer
```

### Paso 6. Componer la aplicación en `App.jsx`

Reúne los componentes y los datos en `src/App.jsx`:

```jsx
import './App.css'

import Header from './components/Header'
import SearchBar from './components/SearchBar'
import Card from './components/Card'
import Footer from './components/Footer'

import { items } from './data/items'

function App() {
  return (
    <>
      <Header
        titulo="Plantas para tu espacio"
        subtitulo="Explora y descubre nuestra colección"
      />

      <main className="container">
        <SearchBar placeholder="Buscar en el catálogo..." />

        <section className="grid" aria-label="Catálogo de elementos">
          {items.map((item) => (
            <Card
              key={item.id}
              titulo={item.titulo}
              categoria={item.categoria}
              luz={item.luz}
              imagen={item.imagen}
              descripcion={item.descripcion}
            />
          ))}
        </section>
      </main>

      <Footer>
        <p>Clase 02 - React + Vite | Nombre del estudiante</p>
      </Footer>
    </>
  )
}

export default App
```

### Paso 7. Comprender `.map()` y `key`

En JavaScript, `.map()` recorre un arreglo y construye un nuevo arreglo a partir de sus elementos. En React lo utilizamos para transformar un arreglo de datos en una colección de componentes:

```jsx
{items.map((item) => (
  <Card
    key={item.id}
    titulo={item.titulo}
    categoria={item.categoria}
    luz={item.luz}
    imagen={item.imagen}
    descripcion={item.descripcion}
  />
))}
```

**¿Para qué sirve `key`?** React necesita identificar cada elemento de una lista para reconocer cuáles se agregaron, eliminaron o modificaron sin tener que volver a renderizar toda la colección. Por eso utilizamos una clave única y estable (`key={item.id}`), evitando usar el índice del arreglo cuando los datos cuentan con un identificador propio.

### Paso 8. Estilizar la interfaz

Los estilos deben mantener coherencia visual entre componentes y responder al diseño elaborado en Figma.

**`src/index.css` (estilos globales)**

```css
*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  background-color: #0f172a;
  color: #f8fafc;
  line-height: 1.5;
}
```

**`src/App.css` (layout general y cuadrícula)**

```css
.container {
  width: min(1100px, 100%);
  margin: 0 auto;
  padding: 1.5rem;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
  gap: 1.25rem;
  margin-top: 1.5rem;
}
```

**`src/components/Card.css`**

```css
.card {
  overflow: hidden;
  border: 1px solid #334155;
  border-radius: 12px;
  background: #1e293b;
}

.card__image {
  display: block;
  width: 100%;
  height: 260px;
  object-fit: cover;
}

.card__body {
  padding: 1rem;
}

.card__tag {
  display: inline-block;
  margin-bottom: 0.6rem;
  padding: 0.2rem 0.6rem;
  border-radius: 999px;
  background: #38bdf8;
  color: #0f172a;
  font-size: 0.75rem;
  font-weight: 700;
}

.card__title {
  margin-bottom: 0.3rem;
  font-size: 1.1rem;
}

.card__meta {
  margin-bottom: 0.6rem;
  color: #94a3b8;
  font-size: 0.85rem;
}

.card__text {
  color: #cbd5e1;
  font-size: 0.9rem;
  line-height: 1.5;
}
```

**`src/components/Header.css`**

```css
.header {
  padding: 2.5rem 1.5rem 1rem;
  text-align: center;
}

.header p {
  margin-top: 0.4rem;
  color: #94a3b8;
}
```

**`src/components/SearchBar.css`**

```css
.search {
  display: block;
  width: 100%;
  max-width: 480px;
  margin: 0 auto;
  padding: 0.8rem 1.1rem;
  border: 1px solid #334155;
  border-radius: 999px;
  background: #1e293b;
  color: #f8fafc;
  font-size: 1rem;
}

.search::placeholder {
  color: #94a3b8;
}
```

**`src/components/Footer.css`**

```css
.footer {
  margin-top: 2rem;
  padding: 1.5rem;
  border-top: 1px solid #334155;
  color: #94a3b8;
  text-align: center;
}
```

### Paso 9. Git y Vercel

Registra el avance del proyecto mediante commits que reflejen las etapas reales de construcción:

```bash
# 1. Crear el repositorio local
git init
git status
git add .
git commit -m "chore: inicializar proyecto base con Vite y React"

# 2. Después de crear los datos y el componente Card
git add .
git commit -m "feat: agregar datos y componente Card con props"

# 3. Después de crear los demás componentes y componer App
git add .
git commit -m "feat: componer catalogo con componentes reutilizables"
```

Conecta el repositorio remoto en GitHub y súbelo:

```bash
git status
git branch -M main
git remote add origin https://github.com/TU_USUARIO/NOMBRE_DE_TU_REPO.git
git push -u origin main
```

Importa el repositorio en Vercel:

1. Ingresa a [vercel.com](https://vercel.com/).
2. Selecciona **Add New... > Project**.
3. Importa el repositorio de GitHub.
4. Verifica que el framework detectado sea **Vite**.
5. Ejecuta el despliegue y comprueba en la URL pública que las imágenes y los componentes carguen sin errores.

---

## Otras alternativas técnicas y retos opcionales

### Organización y responsabilidad de componentes

Una buena arquitectura no consiste en crear tantos componentes como sea posible, sino en identificar responsabilidades claras y evitar duplicaciones innecesarias:

- **`Header`:** presenta la identidad y el título de la página.
- **`SearchBar`:** representa el campo de búsqueda.
- **`Card`:** presenta un elemento individual del catálogo.
- **`Footer`:** contiene información complementaria.

### Introducción a Atomic Design

**Atomic Design** es una metodología que permite pensar las interfaces mediante niveles de composición:

- **Átomos:** elementos básicos, como botones, etiquetas e inputs.
- **Moléculas:** combinaciones de elementos, como un campo de búsqueda con su etiqueta.
- **Organismos:** secciones más completas, como un encabezado o una cuadrícula de tarjetas.
- **Plantillas:** estructuras generales de una página.
- **Páginas:** implementaciones concretas con contenido real.

No es necesario implementar toda la metodología en esta clase, pero sirve como marco mental para entender cómo escalan los componentes.

### Otras formas de trabajar con Props

Además de la desestructuración explícita, existen otras alternativas en React:

- **Recibir el objeto completo:**
  ```jsx
  function Card(props) {
    return <h2>{props.titulo}</h2>
  }
  ```
- **Utilizar valores por defecto:**
  ```jsx
  function Card({ titulo, categoria = "Sin categoría" }) {
    return (
      <article>
        <h2>{titulo}</h2>
        <span>{categoria}</span>
      </article>
    )
  }
  ```
- **Pasar propiedades mediante *spread*:**
  ```jsx
  <Card key={item.id} {...item} />
  ```

Estas variantes son útiles en proyectos reales, pero primero conviene dominar el paso explícito de cada prop.


## Checklist de verificación y solución rápida de errores

### Checklist antes de entregar

### Diseño y experiencia de usuario
- [ ] Tengo un diseño de Figma.
- [ ] Identifiqué los componentes de la interfaz.
- [ ] Elaboré un árbol de componentes.
- [ ] La información tiene una jerarquía visual clara.
- [ ] Las tarjetas mantienen una composición consistente.
- [ ] La interfaz se adapta a escritorio y móvil.

### Desarrollo
- [ ] Tengo los cuatro componentes solicitados (`Header`, `SearchBar`, `Card`, `Footer`).
- [ ] Cada componente está en su propio archivo dentro de `src/components/`.
- [ ] `Card` recibe sus datos mediante `props`.
- [ ] `Header` recibe `titulo` y `subtitulo`.
- [ ] `Footer` utiliza `children`.
- [ ] Los datos están separados en `src/data/`.
- [ ] Tengo mínimo seis elementos.
- [ ] Utilizo `.map()` para construir la lista.
- [ ] Cada elemento tiene una `key` basada en su `id`.
- [ ] Las imágenes tienen textos alternativos descriptivos.
- [ ] No tengo advertencias importantes en la consola.

### Publicación
- [ ] Tengo un repositorio público en GitHub.
- [ ] Tengo mínimo tres commits descriptivos.
- [ ] No subí `node_modules`.
- [ ] Tengo una URL funcional en Vercel.
- [ ] La versión publicada corresponde al último commit.

### Entrega
- [ ] Enlace a GitHub.
- [ ] Enlace a Vercel.
- [ ] Captura del diseño de Figma.
- [ ] Captura de escritorio.
- [ ] Captura móvil.
- [ ] Explicación del árbol de componentes y las `props`.

### Prueba de aceptación antes de entregar

1. Cambia los datos de un elemento y verifica que se actualice su tarjeta sin editar `Card`.
2. Confirma que las tarjetas se generan con `.map()` y que cada una tiene una `key` única.
3. Revisa que `Header`, `Card` y `Footer` reciban el contenido mediante `props` o `children`.
4. Abre la aplicación publicada y prueba su adaptación a móvil y escritorio.

---

### Errores frecuentes

| Error | Posible causa | Solución |
| :--- | :--- | :--- |
| El componente no aparece en pantalla | El nombre comienza con minúscula (`<card />`) | Utilizar `PascalCase`, por ejemplo `<Card />`. |
| `Element type is invalid` | La exportación y la importación no coinciden | Revisar `export default` y que el `import` no lleve llaves. |
| Aparece `undefined` en la tarjeta | El nombre de la prop enviada no coincide con la recibida | Verificar la desestructuración y el nombre exacto de cada prop. |
| Advertencia de `key` en consola | Falta una clave única en la lista | Agregar `key={item.id}` directamente en el `<Card />` dentro de `.map()`. |
| Imagen rota en producción | La ruta no coincide con el archivo en `public/` | Verificar ubicación (`/img/archivo.jpg`), extensión y mayúsculas. |
| `Adjacent JSX elements must be wrapped...` | Hay elementos hermanos sin un contenedor padre | Envolver el retorno en un elemento contenedor o Fragment (`<>...</>`). |
| El contenido de las tarjetas no cambia | Los textos están escritos manualmente en el componente | Eliminar textos fijos y pasar la información mediante `props`. |

---


## Recursos y documentación

- React Components: https://react.dev/learn/your-first-component
- Importar y exportar componentes: https://react.dev/learn/importing-and-exporting-components
- Props: https://react.dev/learn/passing-props-to-a-component
- Renderizado de listas: https://react.dev/learn/rendering-lists
- MDN: estructura y semántica HTML: https://developer.mozilla.org/docs/Web/HTML
- Figma: componentes y variantes: https://help.figma.com/hc/es/articles/360056440594

## Ejemplos en la industria

- Netflix y Spotify: reutilizan tarjetas y componentes para representar colecciones.
- Catálogos de comercio electrónico: separan datos, presentación y componentes de interacción.
- Dashboards: reutilizan paneles, tablas y tarjetas con diferentes conjuntos de datos.
- Sistemas de diseño: usan componentes nombrados y documentados para mantener consistencia.

## Reflexión final

Responde:

1. ¿Qué ventajas encontró tu proyecto al dividir la interfaz en componentes?
2. ¿Qué información de la tarjeta se convierte correctamente en `props`?
3. ¿Cómo ayuda `.map()` a evitar contenido duplicado manualmente?
4. ¿Qué componente podría reutilizarse en otra aplicación sin modificaciones significativas?