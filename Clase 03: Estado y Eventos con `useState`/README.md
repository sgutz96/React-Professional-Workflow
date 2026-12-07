# Clase 03: Estado y eventos: interfaces interactivas con `useState`

## Ficha rápida

- **Duración:** sesión de 3 a 4 horas; trabajo autónomo estimado de 2 a 3 horas.
- **Conocimientos previos:** componentes, `props`, listas y datos estáticos (Clase 02).
- **Punto de partida:** proyecto nuevo creado con Vite; no reutilices archivos ni el repositorio de la Clase 02.
- **Herramientas:** React, Vite, Visual Studio Code, Git, GitHub y Vercel.
- **Resultado esperado:** guía de senderos con favoritos, contador sincronizado y búsqueda controlada; los cambios se reflejan sin recargar la página.

## Tabla de contenidos

- [Objetivo](#objetivo)
- [Tarea](#tarea)
- [Fundamentos UX/UI](#fundamentos-uxui)
- [Rúbrica de evaluación](#rúbrica-de-evaluación-nota-máxima-de-50)
- [Dinámica de clase](#dinámica-de-clase-interfaces-interactivas-con-usestate)
- [Fundamentos teóricos](#fundamentos-teóricos-de-la-semana)
- [Guía paso a paso](#guía-paso-a-paso)
- [Alternativas y retos opcionales](#otras-alternativas-técnicas-y-retos-opcionales)
- [Checklist y solución de errores](#checklist-de-verificación-y-solución-rápida-de-errores)
- [Recursos y documentación](#recursos-y-documentación)
- [Ejemplos en la industria](#ejemplos-en-la-industria)
- [Reflexión final](#reflexión-final)

## Objetivo

Construir desde cero una guía interactiva de senderos locales utilizando `useState`, eventos y comunicación entre componentes mediante `props`.

## Tarea

### Crear una guía interactiva de senderos locales

> **Entrega individual · Trabajo autónomo fuera de clase**
>
> **Tiempo estimado:** 2 a 3 horas de trabajo autónomo.

### ¿Qué vas a desarrollar?

Crearás un proyecto nuevo e independiente, con una temática distinta al directorio de plantas de la Clase 02. La guía presentará al menos seis senderos locales y permitirá que el usuario pueda:

- Marcar elementos como favoritos.
- Quitar elementos de favoritos.
- Consultar el total de favoritos seleccionados.
- Buscar elementos por su título.
- Ver los resultados de búsqueda en tiempo real.
- Recibir retroalimentación visual cuando interactúa con la interfaz.

La finalidad no es solamente agregar botones y campos de texto. Debes lograr que la interfaz responda de manera clara y consistente a las acciones del usuario.

## Fundamentos UX/UI

Una interfaz interactiva debe explicar qué cambió después de cada acción del usuario.

- **UX:** anticipa las necesidades de la persona, como saber si un elemento quedó marcado como favorito, dónde leer el total y qué ocurrió al buscar.
- **UI:** utiliza cambios visuales comprensibles: texto, color, bordes o iconos pueden indicar estados diferentes.
- **Retroalimentación:** cada interacción necesita una respuesta visible o audible. Un botón que cambia sin explicar su significado puede generar incertidumbre.
- **Estados de la interfaz:** el estado inicial, activo, actualizado y sin resultados deben reconocerse sin ambigüedad.
- **Tamaño de controles:** botones y campos deben tener objetivos táctiles cómodos y texto legible. Un control demasiado pequeño dificulta la interacción.
- **Jerarquía:** el contador, el buscador y los estados vacíos deben ubicarse donde el usuario espera encontrarlos.
- **Consistencia:** una acción similar debe producir una respuesta similar en todas las tarjetas.
- **Accesibilidad:** el estado no puede depender solo del color. Conviene combinar estilo con texto, iconos o atributos como `aria-live`.
- **Prevención de errores:** evita mensajes ambiguos y permite recuperar fácilmente la búsqueda o quitar una selección.

El estado técnico y la comunicación visual deben representar exactamente lo mismo.

### Antes de programar: piensa en la experiencia

Responde estas preguntas y registra tus decisiones:

1. ¿Cómo sabrá el usuario que un elemento fue agregado a favoritos?
2. ¿Cómo podrá identificar cuáles elementos ya están marcados?
3. ¿Dónde debería aparecer el contador de favoritos?
4. ¿Qué debería suceder cuando el usuario escribe en el buscador?
5. ¿Qué debería mostrar la interfaz cuando no encuentra resultados?
6. ¿Cómo evitarás que el contador y las tarjetas muestren información diferente?

### Requisitos obligatorios del entregable

#### A. Estado con `useState`
- Declarar como mínimo dos estados en `App.jsx`.
- Crear un estado para almacenar el texto de búsqueda.
- Crear un estado para almacenar los identificadores de los favoritos.
- Utilizar las funciones actualizadoras para modificar el estado.
- No utilizar `document.querySelector`, `getElementById` ni manipulación manual del DOM.

#### B. Favoritos y contador
- Incorporar un botón de favorito en cada `Card`.
- Permitir agregar y quitar elementos de favoritos.
- Cambiar el texto y el estilo del botón según su estado.
- Mostrar el total de favoritos en el `Header`.
- Mantener sincronizado el contador con los elementos marcados.
- Utilizar el identificador de cada elemento para reconocerlo.

#### C. Buscador controlado
- Convertir `SearchBar` en un campo controlado.
- Utilizar `value` y `onChange`.
- Filtrar los elementos en tiempo real por título.
- Ignorar diferencias entre mayúsculas y minúsculas.
- Mostrar un mensaje cuando no existan resultados.
- Permitir borrar el texto de búsqueda para recuperar todos los senderos.

#### D. Organización del estado y comunicación entre componentes
- Mantener el estado compartido en `App.jsx`.
- Enviar los valores y las funciones mediante `props`.
- `Card` debe recibir `esFavorito` y `onToggleFavorito`.
- `SearchBar` debe recibir `valor` y `onCambio`.
- `Header` debe recibir `totalFavoritos`.
- Calcular la lista filtrada durante el renderizado.
- No guardar la lista filtrada en otro `useState`.

#### E. Diseño y experiencia de usuario
- Definir una identidad visual propia para la guía, sin reutilizar estilos ni archivos de otros proyectos.
- Diferenciar claramente los estados activo e inactivo del favorito.
- Utilizar mensajes comprensibles.
- Garantizar que los botones tengan etiquetas claras.
- Mantener la legibilidad y adaptación responsive.
- Proporcionar retroalimentación visual ante cada interacción.

#### F. Git y publicación
- Utilizar un repositorio público en GitHub.
- Registrar mínimo tres commits descriptivos desde la terminal.
- No subir `node_modules`.
- Mantener organizado el proyecto.
- Publicar la aplicación en Vercel.
- Comprobar que la URL pública corresponda al último commit.

> **Alcance de esta actividad:** los favoritos se mantienen mientras la aplicación está abierta. No se requiere conservarlos después de recargar la página. La persistencia con `localStorage` se abordará posteriormente.

### Entregable de la tarea

El entregable es una guía de senderos interactiva cuyo estado compartido permite gestionar favoritos y buscar rutas. Debe demostrar que la interfaz refleja correctamente las acciones del usuario y que el contador, el buscador y las tarjetas permanecen sincronizados.

Debe incluir:

1. Enlace al repositorio público de GitHub.
2. Enlace a la aplicación publicada en Vercel.
3. Captura de la guía con senderos marcados como favoritos.
4. Captura del buscador mostrando resultados.
5. Captura del mensaje cuando no existen resultados.
6. Breve explicación de cómo utilizaste `useState` y cómo se comunican los componentes mediante `props`.

## Rúbrica de Evaluación (nota máxima: 5.0)

**Nota máxima: 5.0**

La rúbrica evalúa el uso de `useState`, los eventos y favoritos, el buscador controlado, la organización del estado y el despliegue. Cada criterio representa 1.0 punto.

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) | Puntaje |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **1. Uso de `useState`** | Utiliza mínimo dos estados, actualiza correctamente los valores y evita mutaciones o manipulación manual del DOM. | Funciona, pero presenta algún problema en la actualización del estado. | Utiliza variables normales o manipulación manual del DOM. | No presenta implementación. | **/1.0** |
| **2. Eventos y favoritos** | Permite agregar y quitar favoritos individualmente, muestra cambios visuales y mantiene sincronizado el contador. | Los favoritos funcionan, pero presenta inconsistencias visuales o en el contador. | El botón existe, pero no funciona correctamente. | No incluye favoritos. | **/1.0** |
| **3. Buscador controlado** | Utiliza `value` y `onChange`, filtra en tiempo real sin distinguir mayúsculas y muestra el estado sin resultados. | Filtra, pero presenta limitaciones o no informa cuando no encuentra resultados. | El campo no filtra o no actualiza correctamente su valor. | No incluye buscador funcional. | **/1.0** |
| **4. Organización del estado y props** | Mantiene el estado compartido en `App.jsx`, transmite valores y funciones mediante `props` y calcula la lista filtrada durante el render. | Funciona, pero duplica estados o distribuye incorrectamente la lógica. | Presenta una organización desordenada y los componentes no se comunican correctamente. | No presenta organización del estado. | **/1.0** |
| **5. Git y Vercel** | Repositorio público, mínimo tres commits descriptivos y publicación funcional actualizada. | Publicación funcional con problemas menores en el historial o actualización. | El despliegue falla o el repositorio está incompleto. | No entrega enlaces. | **/1.0** |
| **TOTAL** | | | | | **/5.0** |

> **Importante:** no se evaluará únicamente que los botones funcionen. También se evaluará que la información esté sincronizada y que el usuario comprenda visualmente el resultado de sus acciones.

---

### Fundamentos de aprendizaje

Al finalizar esta clase, el estudiante estará en capacidad de:

1. Comprender el concepto de estado en React.
2. Utilizar el hook `useState` para almacenar y actualizar información.
3. Manejar eventos mediante `onClick` y `onChange`.
4. Comprender la diferencia entre una variable de JavaScript y el estado de React.
5. Actualizar arreglos y objetos sin modificar directamente su contenido.
6. Compartir información entre componentes mediante `props`.
7. Comprender el concepto de *lifting state up*.
8. Implementar campos controlados y renderizado condicional.
9. Relacionar las interacciones de una interfaz con la retroalimentación y experiencia de usuario.

---

## Dinámica de clase: "Interfaces Interactivas con `useState`"

### Cronograma de la sesión

- **Duración:** 3 a 4 horas.

| Bloque | Actividad | Tiempo |
| :---: | :--- | :---: |
| **01** | ¿Por qué necesitamos estado? Demostración comparativa | 25 min |
| **02** | Laboratorio: `useState` y eventos | 35 min |
| **03** | Reto guiado: favoritos y actualización del contador | 45 min |
| **04** | Buscador controlado y filtrado de información | 35 min |
| **05** | Pruebas de experiencia de usuario y corrección de errores | 25 min |
| **06** | Git, publicación y cierre | 15 min |
| **Total** | | **180 min** |

> La hora adicional, cuando esté disponible, se utilizará para realizar pruebas entre estudiantes, mejorar los mensajes de retroalimentación y resolver problemas de implementación.

### Resultado esperado de la sesión

Al terminar, cada estudiante tendrá una guía de senderos en la que podrá buscar rutas, marcar favoritos y consultar el total de selecciones sin recargar la página.

---

## Fundamentos teóricos de la semana

### De interfaces estáticas a interfaces interactivas

En las clases anteriores construimos una interfaz y aprendimos a organizarla mediante componentes reutilizables. Sin embargo, hasta ahora la aplicación presentaba información principalmente estática.

Una aplicación interactiva debe responder a las acciones del usuario. Por ejemplo:

- Cuando una persona pulsa un botón, la interfaz debe responder.
- Cuando escribe en un campo, los resultados deben actualizarse.
- Cuando marca un favorito, debe existir una señal visual.
- Cuando cambia una selección, la información relacionada debe mantenerse sincronizada.

### ¿Qué es el estado?

El **estado** es información que una aplicación necesita conservar durante su funcionamiento y que puede cambiar como consecuencia de una interacción o de un proceso.

En React, cuando cambia el estado, React vuelve a ejecutar el componente correspondiente y actualiza la interfaz cuando es necesario. Podemos entenderlo mediante esta relación:

```text
Acción del usuario → Evento → Actualización del estado → Nueva representación de la interfaz
```

### JavaScript tradicional frente a React

| JavaScript tradicional | React |
| :--- | :--- |
| Se selecciona un elemento del DOM. | Se actualiza el estado. |
| Se modifica el contenido manualmente. | React actualiza la interfaz. |
| Se utilizan `addEventListener`. | Se utilizan eventos en JSX. |
| Se actualizan diferentes elementos manualmente. | Los componentes reciben información desde un estado compartido. |

En React buscamos que la interfaz sea una consecuencia del estado, en lugar de modificar manualmente cada elemento de la página.

---

### Fundamentos de `useState` y eventos

### ¿Qué es `useState`?

`useState` es un *hook* de React que permite declarar una variable de estado dentro de un componente funcional. Primero debemos importarlo:

```jsx
import { useState } from 'react'
```

Su estructura es:

```jsx
const [valor, setValor] = useState(valorInicial)
```

Donde:

- `valor`: contiene el estado actual.
- `setValor`: función que permite solicitar una actualización.
- `valorInicial`: valor con el que comienza el estado.

### Ejemplo 1. Contador básico

```jsx
import { useState } from 'react'

function Contador() {
  const [cuenta, setCuenta] = useState(0)

  return (
    <button
      onClick={() => setCuenta(cuenta + 1)}
    >
      Clics: {cuenta}
    </button>
  )
}

export default Contador
```

Cada vez que se pulsa el botón:

1. Se ejecuta el evento `onClick`.
2. Se llama a `setCuenta`.
3. React actualiza el estado.
4. React vuelve a ejecutar el componente.
5. La interfaz presenta el nuevo valor.

### Ejemplo 2. Comparación con una variable normal

```jsx
function Contador() {
  let cuenta = 0

  return (
    <button onClick={() => cuenta++}>
      Clics: {cuenta}
    </button>
  )
}
```

Este ejemplo no funciona como esperamos. La variable puede cambiar, pero React no recibe una solicitud de actualización de estado y no vuelve a representar el componente por ese cambio.

La diferencia fundamental no es que JavaScript no pueda modificar variables. La diferencia es que React necesita conocer qué información debe provocar una actualización de la interfaz.

### Actualización basada en el estado anterior

Cuando el nuevo valor depende del valor anterior, es recomendable utilizar una función:

```jsx
setCuenta((anterior) => anterior + 1)
```

Esta forma permite trabajar con el valor anterior más reciente.

### Reglas importantes de `useState`

- Los *hooks* deben utilizarse en el nivel superior del componente.
- No deben declararse dentro de condiciones, bucles o funciones anidadas.
- No debemos modificar directamente el valor del estado.
- Para solicitar una actualización debemos utilizar su función correspondiente.

---

### Eventos en React

Los eventos permiten que una interfaz responda a las acciones del usuario. Los más importantes para esta clase son:

| Evento | Función |
| :--- | :--- |
| `onClick` | Detecta un clic. |
| `onChange` | Detecta un cambio en un campo de entrada. |
| `onSubmit` | Detecta el envío de un formulario. |
| `onMouseEnter` | Detecta cuando el puntero entra en un elemento. |
| `onMouseLeave` | Detecta cuando el puntero sale de un elemento. |

### Ejemplo: botón interactivo

```jsx
function Boton() {
  function mostrarMensaje() {
    alert('Has pulsado el botón')
  }

  return (
    <button onClick={mostrarMensaje}>
      Presionar
    </button>
  )
}
```

### Pasar una función correctamente

Cuando necesitamos enviar información a una función, podemos utilizar una función flecha:

```jsx
<button onClick={() => mostrarMensaje(10)}>
  Presionar
</button>
```

No debemos escribir:

```jsx
<button onClick={mostrarMensaje(10)}>
  Presionar
</button>
```

La segunda forma ejecuta la función durante el renderizado, en lugar de esperar a que el usuario pulse el botón.

### El evento `onChange`

En un campo de texto podemos obtener el valor que escribe el usuario mediante `evento.target.value`:

```jsx
function CampoTexto() {
  const [texto, setTexto] = useState('')

  return (
    <input
      value={texto}
      onChange={(evento) => setTexto(evento.target.value)}
    />
  )
}
```

---

### Inmutabilidad: cómo actualizar arreglos y objetos

En React no debemos modificar directamente los arreglos u objetos que representan el estado. Debemos construir una nueva versión de la información y entregarla al *setter*.

### Agregar un elemento a un arreglo

```jsx
setFavoritos([...favoritos, nuevoId])
```

El operador *spread* (`...`) permite copiar los elementos existentes y agregar uno nuevo.

### Quitar un elemento

```jsx
setFavoritos(
  favoritos.filter((id) => id !== idEliminar)
)
```

`filter()` genera un nuevo arreglo con los elementos que cumplen una condición.

### Ejemplo de actualización incorrecta

```jsx
favoritos.push(nuevoId)
setFavoritos(favoritos)
```

Este patrón modifica el arreglo original y debe evitarse.

### ¿Por qué es importante?

La inmutabilidad facilita que React detecte los cambios y permite mantener una lógica de actualización más predecible.

---

### Estado compartido: *lifting state up*

En nuestra guía de senderos tenemos diferentes componentes:

- `Header` necesita conocer el total de favoritos.
- `Card` necesita saber si un elemento está marcado.
- `SearchBar` necesita conocer el texto que se está escribiendo.
- `App` necesita coordinar todas estas operaciones.

Si cada componente maneja su propio estado de manera independiente, podemos terminar con información duplicada o desincronizada. Por eso utilizamos el concepto de **lifting state up** (elevar el estado). Consiste en mover el estado hacia un componente padre común que pueda compartirlo con sus componentes hijos.

```text
App
├── Header
│   └── totalFavoritos
├── Main
│   ├── SearchBar
│   │   └── valor / onCambio
│   └── Catalog
│       └── Card
│           ├── esFavorito
│           └── onToggleFavorito
└── Footer
```

La información fluye desde el componente padre hacia los hijos mediante `props`. Las funciones que permiten actualizar la información también se transmiten mediante `props`. Datos y funciones bajan; las acciones de los componentes hijos comunican al padre qué debe actualizarse.

---

## Guía paso a paso

### Puntos de control

| Momento | Comprueba que... |
| :--- | :--- |
| Después de declarar el estado | El contador aislado se actualiza al usar su botón. |
| Después de implementar favoritos | Cada tarjeta alterna su favorito y el contador coincide con los elementos marcados. |
| Después de conectar el buscador | El valor del campo se controla con React y la búsqueda filtra sin mutar los datos. |
| Antes de publicar | Búsqueda, favoritos y estados vacíos funcionan juntos y la versión de Vercel está actualizada. |

### Construyendo la guía interactiva de senderos

### Paso 1. Crear un proyecto nuevo

Inicia una aplicación y un repositorio nuevos para esta tarea. No copies el directorio de plantas ni ningún otro proyecto:

```bash
npm create vite@latest rutas-senderismo -- --template react
cd rutas-senderismo
npm install
git init
npm run dev
```

Antes de conectar el estado, crea el archivo `src/data/items.js` con seis senderos ficticios y los componentes `Card`, `SearchBar`, `Header` y `Footer`. Por ejemplo:

```js
export const items = [
  { id: 1, titulo: 'Sendero del Río', categoria: 'Fácil', distancia: 3.2, imagen: '/img/rio.jpg', descripcion: 'Recorrido junto al río.' },
  { id: 2, titulo: 'Mirador del Roble', categoria: 'Moderado', distancia: 5.4, imagen: '/img/roble.jpg', descripcion: 'Subida hasta un mirador boscoso.' },
  { id: 3, titulo: 'Camino de la Cascada', categoria: 'Moderado', distancia: 4.1, imagen: '/img/cascada.jpg', descripcion: 'Ruta con una cascada al final.' },
  { id: 4, titulo: 'Travesía de la Montaña', categoria: 'Difícil', distancia: 9.8, imagen: '/img/montana.jpg', descripcion: 'Travesía de alta exigencia.' },
  { id: 5, titulo: 'Bosque de los Pinos', categoria: 'Fácil', distancia: 2.7, imagen: '/img/pinos.jpg', descripcion: 'Paseo corto entre pinos.' },
  { id: 6, titulo: 'Ruta del Lago', categoria: 'Moderado', distancia: 6.3, imagen: '/img/lago.jpg', descripcion: 'Vuelta panorámica alrededor del lago.' },
]
```

Guarda imágenes propias o con licencia adecuada en `public/img/`, o reemplaza las rutas por recursos autorizados.

### Paso 2. Crear un contador aislado

Antes de conectar la guía, vamos a comprender el estado mediante un ejercicio sencillo. Reemplaza temporalmente el contenido de `App.jsx`:

```jsx
import { useState } from 'react'

function App() {
  const [cuenta, setCuenta] = useState(0)

  return (
    <main>
      <h1>Mi primer estado en React</h1>

      <button
        onClick={() => setCuenta((anterior) => anterior + 1)}
      >
        Clics: {cuenta}
      </button>
    </main>
  )
}

export default App
```

Realiza las siguientes pruebas:

1. Pulsa el botón varias veces.
2. Observa cómo cambia el número.
3. Reemplaza temporalmente `useState` por una variable normal.
4. Comprueba qué sucede.
5. Restaura la versión con estado.

> **Pregunta:** ¿por qué React actualiza la interfaz cuando utilizamos `useState`, pero no cuando cambiamos una variable normal?

Cuando termines, vuelve a implementar la lista de senderos de este proyecto para continuar; no restaures ni copies archivos de otras clases.

### Paso 3. Declarar los estados en `App.jsx`

Vamos a utilizar dos estados:

- `busqueda`: almacena el texto que escribe el usuario.
- `favoritos`: almacena los identificadores de los elementos seleccionados.

```jsx
import { useState } from 'react'

function App() {
  const [busqueda, setBusqueda] = useState('')
  const [favoritos, setFavoritos] = useState([])

  return (
    <main>
      {/* Aquí construiremos la interfaz */}
    </main>
  )
}
```

Observa que `busqueda` comienza como una cadena vacía y `favoritos` como un arreglo vacío. No estamos guardando las tarjetas completas en `favoritos`: guardamos sus identificadores. Esto permite reconocer cada elemento de forma sencilla.

### Paso 4. Crear la función para agregar y quitar favoritos

Dentro de `App.jsx`, después de declarar los estados, agrega:

```jsx
function alternarFavorito(id) {
  setFavoritos((actuales) =>
    actuales.includes(id)
      ? actuales.filter((favId) => favId !== id)
      : [...actuales, id]
  )
}
```

¿Qué sucede?

1. Recibimos el identificador del elemento.
2. Revisamos si ya existe en el arreglo.
3. Si existe, lo quitamos.
4. Si no existe, lo agregamos.

La función permite que un mismo botón pueda agregar y quitar un favorito.

### Paso 5. Incorporar el botón en `Card`

Abre `src/components/Card.jsx` y amplía el componente para que reciba dos nuevas props: `esFavorito` y `onToggleFavorito`:

```jsx
import './Card.css'

function Card({
  titulo,
  categoria,
  distancia,
  imagen,
  descripcion,
  esFavorito,
  onToggleFavorito
}) {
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

        <p className="card__meta">{distancia} km · {categoria}</p>

        <p className="card__text">{descripcion}</p>

        <button
          type="button"
          className={`card__fav ${
            esFavorito ? 'card__fav--activo' : ''
          }`}
          onClick={onToggleFavorito}
          aria-pressed={esFavorito}
        >
          {esFavorito
            ? 'Quitar de favoritos'
            : 'Agregar a favoritos'}
        </button>
      </div>
    </article>
  )
}

export default Card
```

Ahora la tarjeta puede mostrar dos estados visuales:

- No está marcada: botón `"Agregar a favoritos"`.
- Está marcada: botón `"Quitar de favoritos"`.

El atributo `aria-pressed` comunica el estado del botón a tecnologías de asistencia.

### Paso 6. Convertir `SearchBar` en un campo controlado

Abre `src/components/SearchBar.jsx` y reemplaza su contenido por:

```jsx
import './SearchBar.css'

function SearchBar({ valor, onCambio, placeholder }) {
  return (
    <input
      className="search"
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

Un campo controlado tiene dos características:

- `value`: muestra el valor que está almacenado en el estado.
- `onChange`: comunica los cambios realizados por el usuario.

De esta manera, React controla el valor del campo.

### Paso 7. Mostrar el contador en `Header`

Abre `src/components/Header.jsx`:

```jsx
import './Header.css'

function Header({ titulo, subtitulo, totalFavoritos }) {
  return (
    <header className="header">
      <h1>{titulo}</h1>

      <p>{subtitulo}</p>

      <p className="header__counter">
        Favoritos: {totalFavoritos}
      </p>
    </header>
  )
}

export default Header
```

El contador no necesita tener un estado propio. Su valor se calcula utilizando la cantidad de elementos del arreglo de favoritos (`favoritos.length`). Así evitamos que el contador y las tarjetas puedan mostrar cantidades diferentes.

### Paso 8. Completar `App.jsx`

Conecta todos los componentes reemplazando el contenido de `src/App.jsx`:

```jsx
import './App.css'

import { useState } from 'react'

import Header from './components/Header'
import SearchBar from './components/SearchBar'
import Card from './components/Card'
import Footer from './components/Footer'

import { items } from './data/items'

function App() {
  const [busqueda, setBusqueda] = useState('')
  const [favoritos, setFavoritos] = useState([])

  function alternarFavorito(id) {
    setFavoritos((actuales) =>
      actuales.includes(id)
        ? actuales.filter((favId) => favId !== id)
        : [...actuales, id]
    )
  }

  const itemsFiltrados = items.filter((item) =>
    item.titulo
      .toLowerCase()
      .includes(busqueda.trim().toLowerCase())
  )

  return (
    <>
      <Header
        titulo="Senderos locales"
        subtitulo="Encuentra tu próxima ruta"
        totalFavoritos={favoritos.length}
      />

      <main className="container">
        <SearchBar
          valor={busqueda}
          onCambio={setBusqueda}
          placeholder="Buscar senderos..."
        />

        {itemsFiltrados.length === 0 ? (
          <p className="empty" role="status">
            No se encontraron resultados para: {busqueda}
          </p>
        ) : (
          <section
            className="grid"
            aria-label="Senderos disponibles"
          >
            {itemsFiltrados.map((item) => (
              <Card
                key={item.id}
                titulo={item.titulo}
                categoria={item.categoria}
                distancia={item.distancia}
                imagen={item.imagen}
                descripcion={item.descripcion}
                esFavorito={favoritos.includes(item.id)}
                onToggleFavorito={() =>
                  alternarFavorito(item.id)
                }
              />
            ))}
          </section>
        )}
      </main>

      <Footer>
        <p>Clase 03 - Estado y eventos | Nombre del estudiante</p>
      </Footer>
    </>
  )
}

export default App
```

¿Qué está sucediendo en este código?

1. **El estado de búsqueda (`const [busqueda, setBusqueda] = useState('')`):** almacena el texto que escribe el usuario.
2. **El estado de favoritos (`const [favoritos, setFavoritos] = useState([])`):** almacena los identificadores de los elementos marcados.
3. **El filtrado (`itemsFiltrados`):** compara el título de cada elemento con el texto escrito. `toLowerCase()` ignora diferencias entre mayúsculas y minúsculas, y `trim()` elimina espacios al inicio y al final.
4. **El total de favoritos (`totalFavoritos={favoritos.length}`):** el contador utiliza el tamaño del arreglo de favoritos.
5. **El estado individual de cada tarjeta (`esFavorito={favoritos.includes(item.id)}`):** comprueba si el identificador de esa tarjeta está dentro del arreglo.
6. **La función para cada tarjeta (`onToggleFavorito={() => alternarFavorito(item.id)}`):** envía el identificador correspondiente cuando el usuario pulsa el botón.

### Paso 9. Incorporar los estilos

Agrega las siguientes reglas a los archivos existentes:

**`src/components/Card.css`**

```css
.card__fav {
  width: 100%;
  margin-top: 1rem;
  padding: 0.6rem;
  background-color: transparent;
  color: #f8fafc;
  border: 1px solid #38bdf8;
  border-radius: 8px;
  font-size: 0.9rem;
  cursor: pointer;
}

.card__fav:hover {
  background-color: #334155;
}

.card__fav--activo {
  background-color: #38bdf8;
  color: #0f172a;
  font-weight: 700;
}

.card__fav:focus-visible {
  outline: 3px solid #facc15;
  outline-offset: 3px;
}
```

**`src/components/Header.css`**

```css
.header__counter {
  display: inline-block;
  margin-top: 1rem;
  padding: 0.3rem 0.9rem;
  background-color: #1e293b;
  border: 1px solid #334155;
  border-radius: 999px;
  color: #f8fafc;
  font-size: 0.85rem;
}
```

**`src/App.css`**

```css
.empty {
  margin-top: 2rem;
  text-align: center;
  color: #94a3b8;
  padding: 2rem;
}
```

Adapta estos estilos a la identidad visual que hayas construido en las clases anteriores.

---

### Diseño UX: retroalimentación y estados de interfaz

Una interfaz interactiva no debe limitarse a ejecutar acciones. También debe comunicar qué está sucediendo. En UX trabajamos con diferentes estados de una interfaz:

| Estado | Ejemplo en la guía de senderos | Respuesta visual |
| :--- | :--- | :--- |
| **Inicial** | No hay favoritos seleccionados. | Contador en cero. |
| **Activo** | Un elemento está marcado. | Botón cambia de texto y estilo. |
| **Actualizado** | Se agrega o elimina un favorito. | Contador refleja el cambio. |
| **Búsqueda** | El usuario escribe un término. | Se actualizan las tarjetas. |
| **Sin resultados** | No existe coincidencia. | Aparece un mensaje informativo. |

### Actividad de evaluación entre compañeros

Intercambia tu guía con otro estudiante y pídele que realice estas acciones sin recibir instrucciones:

1. Encuentra un elemento específico.
2. Agrégalo a favoritos.
3. Marca otros dos elementos.
4. Quita uno de los favoritos.
5. Busca un elemento que no exista.
6. Borra la búsqueda y recupera todos los senderos.

Observa:

- ¿Comprendió cómo marcar favoritos?
- ¿Identificó el contador?
- ¿Entendió que podía quitar un favorito?
- ¿Comprendió el mensaje de resultados vacíos?
- ¿Encontró dificultades al utilizar la interfaz?

Registra al menos dos observaciones y una mejora que implementarías.

---

### Paso 10. Git y publicación

Para mantener un historial claro, registra los avances mediante commits:

```bash
# 1. Proyecto nuevo de la guía de senderos
git add .
git commit -m "chore: crear base de la guia de senderos"

# 2. Después de implementar los favoritos
git add .
git commit -m "feat: implementar favoritos con useState"

# 3. Después de implementar el buscador
git add .
git commit -m "feat: agregar buscador controlado y filtrado"

# 4. Verificar y subir
git status
git branch -M main
git remote add origin https://github.com/TU_USUARIO/NOMBRE_DE_TU_REPO.git
git push -u origin main
```

> Si el repositorio remoto ya existe, no repitas el comando `git remote add origin`.

Después:

1. Ingresa a [Vercel](https://vercel.com/).
2. Selecciona **Add New → Project**.
3. Importa el repositorio.
4. Verifica la configuración de Vite.
5. Despliega y comprueba que favoritos, contador y búsqueda funcionen en producción.

## Otras alternativas técnicas y retos opcionales

Estos ejercicios permiten profundizar sin modificar los requisitos obligatorios:

- **Reto 1. Buscar por categoría:** modificar el filtrado para que también encuentre coincidencias en la categoría.
- **Reto 2. Ignorar tildes:** hacer que una búsqueda como `cafe` también encuentre `Café`:
  ```js
  const normalizar = (texto) =>
    texto
      .normalize('NFD')
      .replace(/[\u0300-\u036f]/g, '')
      .toLowerCase()
  ```
- **Reto 3. Mostrar solamente favoritos:** agregar un tercer estado booleano para permitir que el usuario consulte únicamente sus elementos favoritos.
- **Reto 4. Contador de resultados:** mostrar cuántos elementos coinciden con la búsqueda.
- **Reto 5. Estado vacío personalizado:** diseñar un mensaje más elaborado para cuando no existan resultados, incluyendo una recomendación para borrar el texto de búsqueda.
- **Reto 6. Persistencia:** investigar cómo conservar los favoritos después de recargar la página mediante `localStorage`. Este ejercicio requiere conocimientos adicionales de `useEffect`, que se estudiarán más adelante.

---

## Checklist de verificación y solución rápida de errores

### Checklist antes de entregar

### Desarrollo
- [ ] Declaré dos estados con `useState` en `App.jsx`.
- [ ] Comprendo la diferencia entre estado y variable normal.
- [ ] Los botones utilizan `onClick`.
- [ ] El buscador utiliza `onChange`.
- [ ] No modifico directamente el arreglo de favoritos.
- [ ] Cada tarjeta responde de forma independiente.
- [ ] El contador se actualiza correctamente.
- [ ] La búsqueda funciona en tiempo real.
- [ ] El mensaje sin resultados aparece correctamente.
- [ ] La lista filtrada se calcula durante el render.
- [ ] No utilizo manipulación manual del DOM.

### Diseño y experiencia de usuario
- [ ] Los estados activo e inactivo son visualmente diferentes.
- [ ] El contador es fácil de identificar.
- [ ] El buscador tiene una etiqueta accesible.
- [ ] Los mensajes son comprensibles.
- [ ] Los botones permiten identificar su acción.
- [ ] La interfaz mantiene su adaptación responsive.
- [ ] Realicé una prueba con otro usuario.

### Publicación
- [ ] Tengo un repositorio público.
- [ ] Registré mínimo tres commits descriptivos.
- [ ] No subí `node_modules`.
- [ ] La aplicación está publicada en Vercel.
- [ ] La versión publicada funciona correctamente.

### Entrega
- [ ] Enlace a GitHub.
- [ ] Enlace a Vercel.
- [ ] Captura de favoritos.
- [ ] Captura de búsqueda.
- [ ] Captura de resultados vacíos.
- [ ] Explicación del funcionamiento del estado.

### Prueba de aceptación antes de entregar

1. Marca dos elementos y quita uno; el botón de cada tarjeta y el contador deben coincidir.
2. Busca un título existente y otro que no exista; los resultados y el estado vacío deben ser correctos.
3. Borra la búsqueda y confirma que se restaure la colección completa.
4. Usa el buscador y los favoritos con teclado y verifica que la aplicación publicada funcione igual que localmente.

---

### Errores frecuentes

| Error | Causa probable | Solución |
| :--- | :--- | :--- |
| `useState is not defined` | Falta importar el *hook*. | Agregar `import { useState } from 'react'`. |
| La interfaz no cambia | Se utiliza una variable normal o se muta el estado. | Actualizar mediante el *setter* y crear un nuevo arreglo. |
| `Too many re-renders` | Se ejecuta el *setter* durante el render. | Pasar una función al evento. |
| El favorito marca todas las tarjetas | No se identifica cada elemento individualmente. | Utilizar `item.id`. |
| El contador no coincide | Se guarda el contador en otro estado. | Calcularlo con `favoritos.length`. |
| No puedo escribir en el buscador | Existe `value`, pero no se actualiza mediante `onChange`. | Conectar el evento con `setBusqueda`. |
| No aparecen resultados | Los nombres de las propiedades no coinciden. | Revisar `items.js` y la propiedad `titulo`. |
| El botón se ejecuta automáticamente | Se invoca la función durante el render. | Utilizar `onClick={() => alternarFavorito(item.id)}`. |
| El estado no se comparte | Cada componente tiene su propio estado independiente. | Elevar el estado a `App.jsx`. |


## Recursos y documentación

- React: estado y eventos: https://react.dev/learn/state-a-components-memory
- React: responder a eventos: https://react.dev/learn/responding-to-events
- React: listas y claves: https://react.dev/learn/rendering-lists
- React: compartir estado: https://react.dev/learn/sharing-state-between-components
- MDN: eventos DOM: https://developer.mozilla.org/docs/Web/API/Event
- Guía de usabilidad: https://www.nngroup.com/articles/

## Ejemplos en la industria

- Redes sociales: indican si una publicación fue guardada o marcada como favorita.
- Tiendas: actualizan contadores de carrito y muestran confirmaciones.
- Plataformas de streaming: permiten buscar y filtrar resultados sin salir de la página.
- Aplicaciones financieras: muestran cambios de estado y resumen inmediato tras una acción.

## Reflexión final

Responde:

1. ¿Qué diferencia práctica existe entre estado y una variable normal?
2. ¿Por qué conviene elevar el estado compartido al componente `App`?
3. ¿Qué información necesita comunicar el sistema después de marcar o quitar un favorito?
4. ¿Qué riesgos aparecen si el contador y la lista se calculan por separado?