# Clase 02: Componentes y Props

## Objetivo

Comprender la idea central de React: **construir interfaces a partir de componentes**. Se trabaja la creación de componentes funcionales, la composición entre ellos y el paso de datos mediante `props`. A partir de un diseño hecho en Figma, el estudiante aprende a descomponer una interfaz en piezas reutilizables (encabezado, barra de búsqueda, tarjeta y pie de página) y a alimentarlas con datos estáticos.

Esta clase conecta lo que ya sabes de diseño y Figma con la forma de pensar en React: un componente de Figma y un componente de React comparten la misma lógica de reutilización.

---

## Tarea: Catálogo con Componentes y Props

Para esta entrega semanal, construirás un **catálogo con datos estáticos** en React, basado en la **temática seleccionada durante la clase** (por ejemplo: *cartelera de películas o series, fichas de personajes de videojuego o anime, carta de una cafetería de especialidad, discos de un artista o proyectos de un portafolio*). El catálogo debe estar construido con componentes que reciben `props`.

### Requisitos obligatorios del entregable

1. **Diseño y descomposición en Figma:** Partir del diseño trabajado en clase (o de una adaptación propia) e identificar sobre el frame los componentes que lo forman. Adjuntar el diseño como captura dentro de la carpeta `docs/` del repositorio o como enlace público en el `README.md` del proyecto.
2. **Componentes funcionales y composición:** Crear como mínimo cuatro componentes, cada uno en su propio archivo dentro de `src/components/`: `Header`, `SearchBar`, `Card` y `Footer`. Los nombres van en PascalCase, cada componente se exporta con `export default` y `App.jsx` se limita a componerlos. Cada componente tiene su propio archivo de estilos.
3. **Uso de `props`:** El componente `Card` debe recibir al menos cuatro props (por ejemplo `titulo`, `categoria`, `imagen`, `descripcion`) usando desestructuración. Ningún texto de contenido puede quedar escrito a mano dentro de `Card`. `Header` y `Footer` también deben recibir su contenido por props o por `children`.
4. **Datos estáticos y renderizado de listas:** Guardar los datos en un archivo `src/data/` con un arreglo de **mínimo 6 elementos**, cada uno con un `id` único, y renderizarlos con `.map()` usando `key`.
5. **Git y despliegue:** Repositorio público con **mínimo 3 commits descriptivos** hechos desde terminal, sin `node_modules`, y despliegue en Vercel con la URL pública funcional reflejando el último commit.

> **Alcance:** la barra de búsqueda es solo visual en esta clase. Que filtre los resultados requiere estado (`useState`) y se trabajará más adelante.

---

## Rúbrica de Evaluación (nota máxima: 5.0)

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) | Puntaje |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **1. Diseño y descomposición** | Diseño de Figma adjunto con los componentes identificados y nombrados. El árbol de componentes del código coincide con el diseño. | Adjunta el diseño, pero la descomposición es incompleta o los nombres no coinciden con el código. | No hay evidencia clara del diseño o el código no refleja ninguna descomposición. | No adjunta diseño. | **/ 1.0** |
| **2. Componentes y composición** | Mínimo 4 componentes en archivos propios dentro de `src/components/`, en PascalCase y con `export default`. `App.jsx` solo compone. Estilos separados y cuadrícula adaptable. | Los componentes existen, pero alguno vive dentro de `App.jsx` o los estilos están mezclados en un solo archivo. | Todo el catálogo está en `App.jsx` o hay un solo componente. | No presenta código modificado. | **/ 1.0** |
| **3. Uso de props** | `Card` recibe todos sus datos por props desestructuradas, sin textos fijos. `Header` y `Footer` también reciben su contenido por props o `children`. | Usa props, pero deja textos o datos fijos dentro de componentes que deberían ser reutilizables. | Repite el componente con datos escritos a mano en lugar de pasar props. | No usa props. | **/ 1.0** |
| **4. Datos y listas** | Archivo en `src/data/` con mínimo 6 elementos, renderizados con `.map()` y `key` única basada en `id`. | Datos correctos, pero declarados dentro de `App.jsx`, o `key` basada en el índice, o advertencia de `key` en consola. | Las tarjetas están escritas una por una (copiar y pegar) sin `.map()`. | No presenta datos ni lista. | **/ 1.0** |
| **5. Git y Vercel** | Repositorio público limpio (sin `node_modules`), mínimo 3 commits semánticos y URL `*.vercel.app` que refleja el último commit. | Funciona, pero con commits genéricos (`subiendo tarea`), menos de 3 commits o una versión desactualizada en Vercel. | El build falla en Vercel, el proyecto es privado o los archivos se subieron manualmente desde la web de GitHub. | No entrega enlace al repositorio ni URL de despliegue. | **/ 1.0** |

---

## Dinámica de clase: "Del Frame de Figma al Árbol de Componentes"

* **Duración sugerida:** 90 a 120 minutos
* **Modalidad:** Análisis guiado de un diseño + práctica paso a paso + reto individual en aula

### Cronograma de la sesión

1. **Bloque 1: Lectura del diseño y elección de temática (20 min)**
   * Selección de la temática del catálogo.
   * Sobre el frame de Figma, dibujar rectángulos y nombrar cada pieza: qué se repite, qué cambia y qué es fijo. Esa lectura define los componentes y las props.
2. **Bloque 2: Laboratorio guiado, primer componente y props (25 min)**
   * Preparación del proyecto con Vite (el mismo flujo de la Clase 01).
   * Creación del componente `Card` y paso de datos con `props` y desestructuración.
3. **Bloque 3: Reto práctico, datos y listas (30 min)**
   * Creación del archivo de datos y renderizado con `.map()` y `key`.
   * Estilos de la tarjeta y de la cuadrícula.
   * *Checkpoint en aula:* revisión de pantallas para validar rutas de imágenes, nombres de props y advertencias de `key` en consola.
4. **Bloque 4: Resto de componentes y composición (20 min)**
   * `Header`, `SearchBar` y `Footer` (este último con `children`).
   * Composición final en `App.jsx`.
5. **Bloque 5: Git, Vercel y cierre (15 min)**
   * Commits por etapas, `git push` y comprobación del despliegue automático.

---

## Fundamentos teóricos de la semana

### ¿Qué es un componente?

Un **componente** es una función de JavaScript que devuelve JSX y representa una pieza de la interfaz. Su nombre empieza siempre con mayúscula, porque así React distingue `<Card />` (componente propio) de `<div>` (etiqueta HTML).

> **Regla práctica:** si una pieza de la interfaz se repite o podría repetirse, es un componente.

### ¿Qué son las props?

Las **props** (*properties*) son los datos que un componente padre le entrega a un componente hijo, igual que los atributos de una etiqueta HTML.

* **Fluyen en una sola dirección:** del padre al hijo.
* **Son de solo lectura:** el componente que las recibe no debe modificarlas.
* **Hacen reutilizable al componente:** el mismo `Card` muestra contenido distinto según las props que reciba.

```jsx
// El componente recibe un objeto de props y lo desestructura en los parámetros
function Saludo({ nombre }) {
  return <p>Hola, {nombre}</p>
}

// Uso: el mismo componente con datos distintos
<Saludo nombre="Ana" />
<Saludo nombre="Luis" />
```

### Composición y `children`

**Componer** es armar componentes grandes a partir de componentes pequeños. Además de props con nombre, un componente puede recibir contenido anidado a través de la prop especial `children`:

```jsx
function Footer({ children }) {
  return <footer>{children}</footer>
}

<Footer>
  <p>Contenido que decide quien lo usa</p>
</Footer>
```

### Listas con `.map()` y `key`

Para mostrar varios elementos de un arreglo, se transforma cada dato en un componente con `.map()`. React exige una prop `key` única y estable en cada elemento de la lista para identificar cuál cambió. Usa el `id` del dato, no el índice del arreglo.

### De Figma a React: un mismo modo de pensar

| En Figma | En React |
| :--- | :--- |
| Componente principal | Función componente (`Card.jsx`) |
| Instancia del componente | Uso del componente (`<Card ... />`) |
| Propiedades del componente (texto, imagen, variante) | `props` |
| Frame con Auto Layout | Contenedor con `flexbox` o `grid` en CSS |
| Estilos de texto y color | Clases CSS (o variables CSS) |
| Capas anidadas | Componentes hijos dentro de componentes padre |

---

## Guía paso a paso

### Paso 1: Crear y limpiar el proyecto

Repite el flujo de la Clase 01:

```bash
npm create vite@latest clase02-react -- --template react
cd clase02-react
npm install
npm run dev
```

Limpia la plantilla de Vite: deja `src/index.css` completamente vacío, borra el contenido de `src/App.css` y reemplaza `App.jsx` por una estructura mínima. Actualiza también el `<title>` y el favicon en `index.html`.

---

### Paso 2: Descomponer el diseño en componentes

Observa el frame de Figma y responde tres preguntas: **¿qué se repite?**, **¿qué cambia entre repeticiones?** y **¿qué se mantiene fijo?** Lo que cambia se convierte en `props`.

| Zona del diseño | Componente | Props |
| :--- | :--- | :--- |
| Encabezado de la página | `Header` | `titulo`, `subtitulo` |
| Barra de búsqueda | `SearchBar` | `placeholder` |
| Tarjeta que se repite | `Card` | `titulo`, `categoria`, `anio`, `imagen`, `descripcion` |
| Pie de página | `Footer` | `children` |

Árbol de componentes resultante:

```text
App
├── Header
├── main
│   ├── SearchBar
│   └── sección de tarjetas
│       └── Card  (se repite una vez por cada dato)
└── Footer
```

---

### Paso 3: Estructura de carpetas

```text
clase02-react/
├── docs/
│   └── diseno-figma.png        # Captura del frame con los componentes marcados
├── public/
│   ├── favicon.png
│   └── img/                    # Imágenes del catálogo
│       ├── item-1.jpg
│       └── item-2.jpg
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
│   │   └── items.js            # Datos estáticos del catálogo
│   ├── App.jsx
│   ├── App.css
│   ├── index.css               # Vacío
│   └── main.jsx
├── .gitignore
├── index.html
└── package.json
```

> **¿Por qué las imágenes van en `public/img/`?** Los datos viven en un archivo `.js` y guardan la ruta como texto (`"/img/item-1.jpg"`). Las rutas en texto se resuelven desde `public/`, sin `import`. Cuando se escribe la ruta, no se incluye la palabra `public`.

---

### Paso 4: Datos estáticos (`src/data/items.js`)

Cada elemento lleva un `id` único. Adapta los campos y el contenido a tu temática y llega a un mínimo de 6 elementos.

```js
export const items = [
  {
    id: 1,
    titulo: "Nombre del elemento 1",
    categoria: "Categoría",
    anio: 2024,
    imagen: "/img/item-1.jpg",
    descripcion: "Descripción corta y coherente con la temática de la clase.",
  },
  {
    id: 2,
    titulo: "Nombre del elemento 2",
    categoria: "Categoría",
    anio: 2023,
    imagen: "/img/item-2.jpg",
    descripcion: "Descripción corta y coherente con la temática de la clase.",
  },
  // ... hasta completar mínimo 6 elementos
]
```

---

### Paso 5: El componente `Card` (`src/components/Card.jsx`)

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

Observa que `Card` no contiene ningún dato propio: todo llega por props.

---

### Paso 6: `Header`, `SearchBar` y `Footer`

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

**`src/components/Footer.jsx`** (recibe su contenido por `children`)

```jsx
import './Footer.css'

function Footer({ children }) {
  return <footer className="footer">{children}</footer>
}

export default Footer
```

---

### Paso 7: Componer todo en `App.jsx`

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
        titulo="Título de tu catálogo"
        subtitulo="Frase corta sobre la temática"
      />

      <main className="container">
        <SearchBar placeholder="Buscar en el catálogo..." />

        <section className="grid">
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
        <p>Clase 02 - React + Vite | Tu nombre</p>
      </Footer>
    </>
  )
}

export default App
```

> Los símbolos `<>` y `</>` son un *Fragment*: permiten devolver varios elementos hermanos sin agregar un `div` extra al DOM.

---

### Paso 8: Estilos

**`src/App.css`**

```css
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: system-ui, -apple-system, sans-serif;
  background-color: #0f172a;
  color: #f8fafc;
}

.container {
  max-width: 1100px;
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
  background-color: #1e293b;
  border: 1px solid #334155;
  border-radius: 12px;
  overflow: hidden;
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
  background-color: #38bdf8;
  color: #0f172a;
  font-size: 0.7rem;
  font-weight: 700;
  padding: 0.2rem 0.6rem;
  border-radius: 999px;
  margin-bottom: 0.6rem;
}

.card__title {
  font-size: 1.1rem;
  margin-bottom: 0.2rem;
}

.card__meta {
  color: #94a3b8;
  font-size: 0.85rem;
  margin-bottom: 0.6rem;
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
  text-align: center;
  padding: 2.5rem 1.5rem 1rem;
}

.header p {
  color: #94a3b8;
  margin-top: 0.4rem;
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
  background-color: #1e293b;
  color: #f8fafc;
  border: 1px solid #334155;
  border-radius: 999px;
  font-size: 1rem;
}

.search::placeholder {
  color: #94a3b8;
}
```

**`src/components/Footer.css`**

```css
.footer {
  text-align: center;
  padding: 1.5rem;
  margin-top: 2rem;
  color: #94a3b8;
  border-top: 1px solid #334155;
}
```

---

### Paso 9: Git y Vercel

Haz un commit por cada etapa del trabajo para que el historial cuente cómo construiste el proyecto:

```bash
# 1. Inicializar Git y subir la base limpia
git init
git add .
git commit -m "chore: inicializar proyecto base con Vite y React"

# 2. Después de crear los datos y el componente Card
git add .
git commit -m "feat: agregar datos estaticos y componente Card con props"

# 3. Después de crear el resto de componentes y componer App
git add .
git commit -m "feat: agregar Header, SearchBar y Footer y componer en App"

# 4. Conectar con el repositorio remoto y subir
git status    # node_modules NO debe aparecer
git branch -M main
git remote add origin https://github.com/TU_USUARIO/NOMBRE_DE_TU_REPO.git
git push -u origin main
```

Luego importa el repositorio en [vercel.com](https://vercel.com/) (*Add New... > Project*), verifica que el *Framework Preset* diga **Vite** y despliega. Cada `git push` posterior actualiza la URL pública automáticamente.

---

## Otras alternativas técnicas

1. **Pasar el objeto completo con *spread*:** si los nombres de las props coinciden con las claves del dato, se puede escribir `<Card key={item.id} {...item} />`. Es más corto, pero conviene dominar primero la versión explícita para entender qué recibe cada componente.
2. **Acceder a las props sin desestructurar:** `function Card(props)` y usar `props.titulo`. Funciona igual, pero se vuelve repetitivo.
3. **Valores por defecto:** `function Card({ titulo, categoria = "Sin categoría" })` evita que aparezca un texto vacío cuando falta un dato.
4. **Estilos por componente:** además de un `.css` por componente, existen los **CSS Modules** (`Card.module.css`), que evitan colisiones de nombres de clases.

---

## Checklist de verificación y solución rápida de errores

### Checklist antes de entregar

- [ ] Captura o enlace del diseño de Figma incluido (carpeta `docs/` o `README.md` del proyecto).
- [ ] Mínimo 4 componentes, cada uno en su archivo dentro de `src/components/`.
- [ ] `Card` recibe todo su contenido por props, sin textos fijos.
- [ ] Datos en `src/data/` con mínimo 6 elementos y `id` único.
- [ ] Lista renderizada con `.map()` y `key={item.id}`, sin advertencias en la consola.
- [ ] Imágenes cargando correctamente, con `alt` descriptivo.
- [ ] Repositorio público con mínimo 3 commits desde terminal y sin `node_modules`.
- [ ] URL de Vercel activa reflejando el último commit.

### Errores frecuentes

* **`Each child in a list should have a unique "key" prop`:** falta `key` en el elemento que devuelve `.map()`. Agrega `key={item.id}` directamente en `<Card />`.
* **El componente no se ve o aparece como etiqueta desconocida:** el nombre del componente empieza con minúscula (`<card />`). Los componentes siempre van en PascalCase.
* **`Element type is invalid: expected a string... but got: undefined`:** no coincide la exportación con la importación. Si el archivo usa `export default Card`, se importa como `import Card from './components/Card'` (sin llaves).
* **El texto aparece vacío o `undefined`:** el nombre de la prop al usar el componente no coincide con el nombre que recibe en la función (`titulo` vs `title`), o se olvidaron las llaves de la desestructuración.
* **`Adjacent JSX elements must be wrapped in an enclosing tag`:** un componente devuelve dos elementos hermanos sin contenedor. Envuélvelos en un `<div>` o en un Fragment (`<>...</>`).
* **Imagen rota en Vercel pero visible en local:** revisa que la ruta sea `/img/archivo.jpg` (sin `public` y con la barra inicial) y que mayúsculas y extensión coincidan exactamente. Lo mismo aplica a los archivos de componentes: `Card.jsx` y `card.jsx` son distintos en Linux/Vercel.