# Clase 03: Estado y Eventos con `useState`

## Objetivo

Aprender a gestionar el **estado** de una aplicación con `useState` y a manejar **eventos** (`onClick`, `onChange`) para que la interfaz reaccione al usuario. Sobre el catálogo construido en la Clase 02 se añaden tres elementos interactivos: un botón de favorito, un contador y un buscador por texto.

Esta clase marca la diferencia con el JavaScript que manipula el DOM a mano: en lugar de buscar nodos y cambiarlos uno por uno, en React se **cambia el estado** y la interfaz se actualiza como consecuencia.

---

## Tarea: Catálogo Interactivo con Favoritos y Búsqueda

Para esta entrega semanal, partirás del **catálogo de la Clase 02 (misma temática)** y lo convertirás en una interfaz interactiva: el usuario podrá marcar elementos como favoritos, ver cuántos lleva y filtrar el catálogo escribiendo en el buscador.

### Requisitos obligatorios del entregable

1. **Estado con `useState`:** Declarar como mínimo dos estados en `App.jsx`: uno para el texto de búsqueda y otro para los favoritos. No se permite manipular el DOM con `document.querySelector`, `getElementById` ni similares.
2. **Favoritos y contador:** Cada `Card` debe tener un botón que agregue o quite el elemento de favoritos, con un cambio visual claro (texto y estilo) que indique si está marcado. En el `Header` debe verse un **contador con el total de favoritos**, siempre sincronizado.
3. **Buscador por texto:** `SearchBar` debe ser un campo **controlado** (`value` + `onChange`) que filtre las tarjetas en tiempo real, sin distinguir mayúsculas de minúsculas, y que muestre un mensaje cuando no haya resultados.
4. **Organización del estado y props:** El estado vive en `App.jsx`. `Card` y `SearchBar` reciben los valores y las funciones por props (por ejemplo `esFavorito`, `onToggleFavorito`, `valor`, `onCambio`). La lista filtrada se calcula durante el render y no se guarda en otro estado.
5. **Git y despliegue:** Repositorio público con **mínimo 3 commits descriptivos** hechos desde terminal, sin `node_modules`, y despliegue en Vercel con la URL pública funcional reflejando el último commit.

---

## Rúbrica de Evaluación (nota máxima: 5.0)

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) | Puntaje |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **1. Uso de `useState`** | Mínimo 2 estados declarados con `useState`, setters usados correctamente, sin mutar arreglos (usa `filter` o *spread*) y sin manipulación manual del DOM. | Funciona, pero muta el estado directamente (`push`) o mezcla alguna manipulación manual del DOM. | Usa variables normales o `querySelector` y la interfaz no reacciona de forma confiable. | No presenta código modificado. | **/ 1.0** |
| **2. Eventos y favoritos** | El botón alterna agregar y quitar favorito con cambio visual claro. El contador del `Header` se actualiza y siempre coincide con las tarjetas marcadas. | El favorito funciona, pero no hay contador, el cambio visual es poco distinguible o el contador se desincroniza. | El botón existe pero no cambia nada, o marca todas las tarjetas a la vez. | No incluye botón de favorito. | **/ 1.0** |
| **3. Buscador controlado** | Campo controlado (`value` + `onChange`) que filtra en tiempo real sin distinguir mayúsculas y muestra un mensaje cuando no hay resultados. | Filtra, pero distingue mayúsculas o no muestra mensaje de resultados vacíos. | El campo no filtra o no permite escribir (`value` sin `onChange`). | No incluye buscador funcional. | **/ 1.0** |
| **4. Organización del estado y props** | El estado vive en `App.jsx`. `Card` recibe `esFavorito` y `onToggleFavorito` por props, sin estado duplicado. La lista filtrada se calcula en el render. | Funciona, pero duplica estado (guarda la lista filtrada en otro `useState`) o la tarjeta maneja su favorito de forma local e impide el contador global. | La lógica está desordenada o repetida y los componentes no se comunican por props. | No presenta organización de estado. | **/ 1.0** |
| **5. Git y Vercel** | Repositorio público limpio (sin `node_modules`), mínimo 3 commits semánticos y URL `*.vercel.app` que refleja el último commit. | Funciona, pero con commits genéricos (`subiendo tarea`), menos de 3 commits o una versión desactualizada en Vercel. | El build falla en Vercel, el proyecto es privado o los archivos se subieron manualmente desde la web de GitHub. | No entrega enlace al repositorio ni URL de despliegue. | **/ 1.0** |

---

## Dinámica de clase: "Una Interfaz que Responde"

* **Duración sugerida:** 90 a 120 minutos
* **Modalidad:** Demostración guiada + práctica paso a paso + reto individual en aula

### Cronograma de la sesión

1. **Bloque 1: Calentamiento, ¿por qué el estado? (15 min)**
   * Demostración: un contador hecho con una variable normal (`let`) no actualiza la pantalla. Comparación con el enfoque de JS puro (`querySelector`, `textContent`).
   * Idea central: **el estado cambia, React vuelve a dibujar la interfaz**.
2. **Bloque 2: Laboratorio guiado, `useState` y `onClick` (20 min)**
   * Preparación del proyecto a partir de la Clase 02.
   * Contador aislado con `useState` para entender la sintaxis, el re-render y la función actualizadora.
3. **Bloque 3: Reto práctico, favoritos (30 min)**
   * Estado `favoritos` en `App.jsx`, función para alternar y paso de funciones por props a `Card`.
   * *Checkpoint en aula:* verificar que cada tarjeta responde solo a su propio botón y que no hay mutaciones del arreglo.
4. **Bloque 4: Buscador controlado y filtrado (25 min)**
   * Campo controlado con `onChange`, filtrado en el render y mensaje de resultados vacíos.
5. **Bloque 5: Contador, Git, Vercel y cierre (20 min)**
   * Contador de favoritos en el `Header`, commits por etapas, `git push` y comprobación del despliegue automático.

---

## Fundamentos teóricos de la semana

### ¿Por qué necesitamos estado?

Una variable normal dentro de un componente se reinicia en cada renderizado y, aunque cambie, **React no se entera** y no actualiza la pantalla. El **estado** es la memoria de un componente: cuando cambia, React vuelve a ejecutar el componente y dibuja la interfaz con los valores nuevos.

| Aspecto | JavaScript puro | React con `useState` |
| :--- | :--- | :--- |
| **Actualizar la vista** | Buscar el nodo y modificarlo (`textContent`, `classList`) | Cambiar el estado; React vuelve a renderizar |
| **Fuente de verdad** | El propio DOM guarda los valores | El estado guarda los valores y la interfaz es su consecuencia |
| **Eventos** | `addEventListener` sobre un nodo | `onClick`, `onChange` directamente en el JSX |
| **Sincronizar varias partes** (lista y contador) | Actualizar cada nodo a mano | Todas las partes leen el mismo estado |

### `useState` paso a paso

```jsx
import { useState } from 'react'

function Contador() {
  const [cuenta, setCuenta] = useState(0)   // [valor actual, función para cambiarlo]

  return (
    <button onClick={() => setCuenta(cuenta + 1)}>
      Clics: {cuenta}
    </button>
  )
}
```

* `useState(0)` crea el estado con un valor inicial y devuelve un par: **el valor** y **la función que lo modifica**.
* Para cambiar el estado siempre se usa la función (`setCuenta`), nunca se asigna directamente.
* Cada vez que se llama al setter, React vuelve a ejecutar el componente con el valor nuevo.
* Los hooks (`useState` y los que vendrán) se llaman **siempre en el nivel superior del componente**, nunca dentro de `if`, bucles o funciones anidadas.
* Si el nuevo valor depende del anterior, conviene la forma con función: `setCuenta((anterior) => anterior + 1)`.

### Eventos en React

* Se escriben en camelCase y reciben una **función**: `onClick`, `onChange`, `onSubmit`.
* Se pasa la función, no su resultado: `onClick={alternar}` o `onClick={() => alternar(id)}`, **no** `onClick={alternar(id)}`, que se ejecutaría durante el render.
* En `onChange` de un campo de texto, el valor escrito está en `evento.target.value`.

### Inmutabilidad: no se modifica el estado, se reemplaza

Con arreglos y objetos nunca se usan métodos que los modifiquen en el lugar (`push`, `splice`, asignar a una propiedad). Se crea una copia nueva:

```jsx
// Agregar un elemento
setFavoritos([...favoritos, id])

// Quitar un elemento
setFavoritos(favoritos.filter((favId) => favId !== id))
```

React detecta el cambio porque recibe un arreglo **nuevo**; si modificas el original, la pantalla no se actualiza.

### Campos controlados

Un campo es **controlado** cuando su valor lo gobierna el estado: `value` muestra el estado y `onChange` lo actualiza. Así, el estado y lo que ve el usuario nunca se desincronizan.

```jsx
<input value={busqueda} onChange={(e) => setBusqueda(e.target.value)} />
```

### Estado derivado: no guardes lo que puedes calcular

Si un dato se puede calcular a partir de otro estado, **no lo guardes en un estado aparte**. Por ejemplo, la lista filtrada se calcula en cada render a partir de `items` y `busqueda`, y el total de favoritos es simplemente `favoritos.length`. Duplicar información en dos estados es la causa más común de datos desincronizados.

### Levantar el estado (*lifting state up*)

El buscador y el `Header` necesitan datos que dependen de las tarjetas. Cuando varios componentes comparten información, el estado se coloca en su **ancestro común** (aquí, `App`) y se reparte hacia abajo:

* **Los datos bajan por props** (`esFavorito`, `valor`, `totalFavoritos`).
* **Los eventos suben mediante funciones recibidas por props** (`onToggleFavorito`, `onCambio`).

### Renderizado condicional

Con un ternario (`condicion ? A : B`) o con `&&` se decide qué mostrar según el estado. Lo usamos para el mensaje de "sin resultados" y para el texto del botón de favorito.

---

## Guía paso a paso

### Paso 1: Preparar el proyecto a partir de la Clase 02

Crea una copia del proyecto de la Clase 02 con el nombre `clase03-react`, **sin** las carpetas `node_modules` ni `.git`, y repite el arranque:

```bash
cd clase03-react
npm install
npm run dev
git init
```

Así la entrega de la Clase 02 queda intacta en su propio repositorio y su URL de Vercel no cambia.

---

### Paso 2: Calentamiento con un contador aislado

Para entender el re-render, prueba primero esto en `App.jsx` (después lo borras):

```jsx
import { useState } from 'react'

function App() {
  const [cuenta, setCuenta] = useState(0)

  return (
    <button onClick={() => setCuenta((anterior) => anterior + 1)}>
      Clics: {cuenta}
    </button>
  )
}

export default App
```

Luego cambia `useState` por `let cuenta = 0` y `cuenta++` dentro del `onClick`, y comprueba que el valor cambia en memoria pero **la pantalla no se actualiza**. Restaura la versión con estado y borra la prueba antes de continuar.

---

### Paso 3: Estado y funciones en `App.jsx`

El estado vive en el ancestro común de todo lo que lo necesita. Guardamos solo los **ids** de los favoritos, no copias de los elementos.

```jsx
import { useState } from 'react'
import { items } from './data/items'

function App() {
  const [busqueda, setBusqueda] = useState('')
  const [favoritos, setFavoritos] = useState([])   // arreglo de ids

  function alternarFavorito(id) {
    setFavoritos((actuales) =>
      actuales.includes(id)
        ? actuales.filter((favId) => favId !== id)   // quitar
        : [...actuales, id]                          // agregar
    )
  }

  // Estado derivado: se calcula en cada render, no se guarda
  const itemsFiltrados = items.filter((item) =>
    item.titulo.toLowerCase().includes(busqueda.trim().toLowerCase())
  )

  // ... el return se completa en el Paso 7
}
```

---

### Paso 4: Botón de favorito en `Card`

`Card` no guarda nada: recibe si es favorito y qué hacer al pulsar el botón.

```jsx
import './Card.css'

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
    <article className="card">
      <img className="card__image" src={imagen} alt={`Imagen de ${titulo}`} />
      <div className="card__body">
        <span className="card__tag">{categoria}</span>
        <h3 className="card__title">{titulo}</h3>
        <p className="card__meta">{anio}</p>
        <p className="card__text">{descripcion}</p>

        <button
          type="button"
          className={`card__fav ${esFavorito ? 'card__fav--activo' : ''}`}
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

### Paso 5: Buscador controlado en `SearchBar`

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

---

### Paso 6: Contador de favoritos en `Header`

```jsx
import './Header.css'

function Header({ titulo, subtitulo, totalFavoritos }) {
  return (
    <header className="header">
      <h1>{titulo}</h1>
      <p>{subtitulo}</p>
      <p className="header__counter">Favoritos: {totalFavoritos}</p>
    </header>
  )
}

export default Header
```

---

### Paso 7: Completar `App.jsx`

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
    item.titulo.toLowerCase().includes(busqueda.trim().toLowerCase())
  )

  return (
    <>
      <Header
        titulo="Título de tu catálogo"
        subtitulo="Frase corta sobre la temática"
        totalFavoritos={favoritos.length}
      />

      <main className="container">
        <SearchBar
          valor={busqueda}
          onCambio={setBusqueda}
          placeholder="Buscar en el catálogo..."
        />

        {itemsFiltrados.length === 0 ? (
          <p className="empty">No se encontraron resultados para: {busqueda}</p>
        ) : (
          <section className="grid">
            {itemsFiltrados.map((item) => (
              <Card
                key={item.id}
                titulo={item.titulo}
                categoria={item.categoria}
                anio={item.anio}
                imagen={item.imagen}
                descripcion={item.descripcion}
                esFavorito={favoritos.includes(item.id)}
                onToggleFavorito={() => alternarFavorito(item.id)}
              />
            ))}
          </section>
        )}
      </main>

      <Footer>
        <p>Clase 03 - Estado y eventos | Tu nombre</p>
      </Footer>
    </>
  )
}

export default App
```

> **¿Por qué `onToggleFavorito={() => alternarFavorito(item.id)}`?** Porque necesitamos pasar el `id` al llamar la función. La flecha crea una función que se ejecuta solo cuando se hace clic. Escribir `onToggleFavorito={alternarFavorito(item.id)}` la ejecutaría durante el render.

---

### Paso 8: Estilos nuevos

Agrega estas reglas a los archivos CSS existentes.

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
}
```

---

### Paso 9: Git y Vercel

Haz un commit por cada etapa:

```bash
# 1. Base copiada de la Clase 02
git add .
git commit -m "chore: copiar base del catalogo de la clase 02"

# 2. Después de implementar los favoritos
git add .
git commit -m "feat: agregar favoritos con useState y contador"

# 3. Después de implementar el buscador
git add .
git commit -m "feat: agregar buscador controlado y mensaje sin resultados"

# 4. Conectar con el repositorio remoto y subir
git status    # node_modules NO debe aparecer
git branch -M main
git remote add origin https://github.com/TU_USUARIO/NOMBRE_DE_TU_REPO.git
git push -u origin main
```

Luego importa el repositorio en [vercel.com](https://vercel.com/) (*Add New... > Project*), verifica que el *Framework Preset* diga **Vite** y despliega.

---

## Otras alternativas técnicas y retos opcionales

1. **Buscar sin distinguir tildes:** normaliza el texto antes de comparar, para que "cafe" encuentre "Café":
   ```js
   const normalizar = (texto) =>
     texto.normalize('NFD').replace(/[\u0300-\u036f]/g, '').toLowerCase()
   ```
2. **Buscar en más campos:** filtra por `titulo` y también por `categoria`.
3. **Botón "Solo favoritos":** un tercer estado booleano que limita la lista a los elementos marcados.
4. **Guardar en un `Set`:** en lugar de un arreglo, se puede usar un `Set` de ids (recordando que también se reemplaza, no se muta).
5. **Estado local en `Card`:** un favorito guardado dentro de cada tarjeta funciona para un caso aislado, pero impide el contador global. Compáralo con el estado levantado a `App`.
6. **Persistencia:** que los favoritos sobrevivan al recargar la página requiere `localStorage` y el hook `useEffect`, que se verá más adelante.

---

## Checklist de verificación y solución rápida de errores

### Checklist antes de entregar

- [ ] Hay mínimo dos estados declarados con `useState` en `App.jsx`.
- [ ] Cada botón de favorito alterna solo su propia tarjeta y cambia su texto y estilo.
- [ ] El contador del `Header` coincide siempre con las tarjetas marcadas.
- [ ] El buscador filtra en tiempo real, sin distinguir mayúsculas, y muestra un mensaje cuando no hay resultados.
- [ ] La lista filtrada se calcula en el render (no hay un `useState` para ella).
- [ ] No se usa `document.querySelector` ni manipulación manual del DOM.
- [ ] Repositorio público con mínimo 3 commits desde terminal y sin `node_modules`.
- [ ] URL de Vercel activa reflejando el último commit.

### Errores frecuentes

* **`Too many re-renders`:** llamaste a un setter durante el render (por ejemplo `onClick={setCuenta(1)}`). Pasa una función: `onClick={() => setCuenta(1)}`.
* **El botón se ejecuta al cargar la página:** escribiste `onClick={alternarFavorito(item.id)}`. Falta la flecha: `onClick={() => alternarFavorito(item.id)}`.
* **El estado cambia pero la pantalla no:** estás mutando el arreglo (`favoritos.push(id)`). Crea uno nuevo con `[...favoritos, id]` o `filter`.
* **No puedo escribir en el buscador:** el input tiene `value` pero falta `onChange`, o `onChange` no actualiza el estado.
* **`useState is not defined`:** falta `import { useState } from 'react'` al inicio del archivo.
* **`Invalid hook call`:** `useState` está dentro de un `if`, un bucle, una función anidada o fuera de un componente. Debe ir en el nivel superior del componente.
* **`Cannot read properties of undefined (reading 'toLowerCase')`:** algún elemento de `items` no tiene la propiedad `titulo`. Revisa los nombres en `src/data/items.js`.
* **El contador no coincide con las tarjetas:** probablemente guardaste el total en un estado aparte. Calcúlalo con `favoritos.length`.