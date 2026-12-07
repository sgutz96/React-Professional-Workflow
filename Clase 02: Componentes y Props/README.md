# Clase 02 — Componentes y Props: del diseño de Figma a React

## 1. TAREA SEMANAL: Construcción de un catálogo con componentes reutilizables

> **Entrega individual · Trabajo autónomo fuera de clase**
>
> **Objetivo:** construir un catálogo digital en React mediante componentes reutilizables, utilizando `props` para presentar diferentes contenidos a partir de una estructura común.
>
> **Tiempo estimado:** 2 a 3 horas de trabajo autónomo.

### ¿Qué vas a desarrollar?

Construirás un catálogo digital basado en la temática que seleccionaste en la clase anterior o en una nueva propuesta:

- Cartelera de películas o series.
- Fichas de personajes de videojuegos o anime.
- Catálogo de una cafetería de especialidad.
- Discografía de un artista o agrupación musical.
- Portafolio de proyectos creativos.
- Catálogo de productos o servicios.

La interfaz debe presentar varios elementos con una estructura visual consistente. En lugar de construir cada tarjeta por separado, desarrollarás un componente que pueda recibir diferentes datos y representar cada elemento del catálogo.

### Antes de programar: piensa en la experiencia

Responde estas preguntas y registra tus decisiones antes de comenzar:

1. ¿Qué información necesita encontrar el usuario en este catálogo?
2. ¿Qué elementos visuales se repiten?
3. ¿Qué información cambia entre una tarjeta y otra?
4. ¿Qué partes de la interfaz permanecen iguales?
5. ¿Cómo organizarías el contenido para facilitar su exploración?
6. ¿Qué información debería tener mayor jerarquía visual?

### Requisitos de desarrollo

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

### Entregables

Al finalizar debes presentar:

1. Enlace al repositorio público de GitHub.
2. Enlace a la aplicación publicada en Vercel.
3. Captura del diseño de Figma con los componentes identificados.
4. Captura de la aplicación en escritorio.
5. Captura de la aplicación en móvil.
6. Breve explicación del árbol de componentes y de las `props` utilizadas.

### Rúbrica de evaluación

**Nota máxima: 5.0**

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

## 2. Objetivos de aprendizaje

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

## 3. Desarrollo de la sesión presencial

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

Al terminar la clase, cada estudiante debe tener una primera versión funcional de un catálogo construido con componentes reutilizables y datos estáticos.

---

## 4. Introducción: ¿por qué trabajar con componentes?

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

## 5. Fundamentos: Props y composición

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

## 6. De Figma a React: pensar en componentes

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

## 7. Laboratorio técnico: construyendo el catálogo

### Paso 1. Crear el proyecto

Repite el flujo de la clase anterior:

```bash
npm create vite@latest clase02-react -- --template react
cd clase02-react
npm install
npm run dev
```

> Si continúas sobre el proyecto de la clase anterior, crea una nueva rama o una copia de trabajo para mantener organizada la evolución de cada entrega.

### Paso 2. Organizar la estructura de carpetas

La organización del proyecto debe facilitar encontrar los componentes, los datos y los recursos:

```text
clase02-react/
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
    titulo: "Elemento 1",
    categoria: "Categoría A",
    anio: 2024,
    imagen: "/img/item-1.jpg",
    descripcion: "Descripción del primer elemento."
  },
  {
    id: 2,
    titulo: "Elemento 2",
    categoria: "Categoría B",
    anio: 2023,
    imagen: "/img/item-2.jpg",
    descripcion: "Descripción del segundo elemento."
  },
  {
    id: 3,
    titulo: "Elemento 3",
    categoria: "Categoría A",
    anio: 2022,
    imagen: "/img/item-3.jpg",
    descripcion: "Descripción del tercer elemento."
  },
  {
    id: 4,
    titulo: "Elemento 4",
    categoria: "Categoría C",
    anio: 2024,
    imagen: "/img/item-4.jpg",
    descripcion: "Descripción del cuarto elemento."
  },
  {
    id: 5,
    titulo: "Elemento 5",
    categoria: "Categoría B",
    anio: 2021,
    imagen: "/img/item-5.jpg",
    descripcion: "Descripción del quinto elemento."
  },
  {
    id: 6,
    titulo: "Elemento 6",
    categoria: "Categoría A",
    anio: 2020,
    imagen: "/img/item-6.jpg",
    descripcion: "Descripción del sexto elemento."
  }
]
```

Adapta los títulos, categorías, imágenes y descripciones a tu temática.

> **¿Por qué separar los datos?** Porque el contenido y la presentación cumplen funciones diferentes: los datos describen *qué* información queremos mostrar, mientras que los componentes determinan *cómo* se presenta. Esto permite modificar el catálogo sin reconstruir la interfaz.

### Paso 4. Crear el componente `Card`

Crea `src/components/Card.jsx`:

```jsx
import './Card.css'

function Card({ titulo, categoria, anio, imagen, descripcion }) {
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

        <p className="card__meta">{anio}</p>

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
        titulo="Mi catálogo digital"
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
              anio={item.anio}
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
    anio={item.anio}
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

## 8. Conceptos complementarios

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

---

## 9. Checklist de verificación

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

---

## 10. Errores frecuentes y solución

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

## 11. Reflexión final

Antes de finalizar, responde:

1. ¿Qué diferencias encuentras entre construir una interfaz en un solo archivo y dividirla en componentes?
2. ¿Qué ventajas tiene separar los datos de la presentación?
3. ¿Qué información necesita recibir el componente `Card` para ser reutilizable?
4. ¿Cómo se relaciona un componente de Figma con uno de React?
5. ¿Qué parte de tu interfaz podría reutilizarse en otro proyecto?

> **Pregunta de cierre:**
>
> Si mañana tuvieras que cambiar el diseño de todas las tarjetas del catálogo, ¿preferirías modificar seis elementos por separado o actualizar un único componente?
>
> En la siguiente clase trabajaremos con estado y eventos mediante `useState`. El catálogo dejará de ser una interfaz estática y comenzará a responder a las acciones del usuario, incluyendo la búsqueda y el filtrado de información.