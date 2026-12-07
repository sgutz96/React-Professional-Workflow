# Clase 05: Listas, Renderizado Condicional y Formularios (con JSON y fundamentos de UX/UI)

## Ficha rápida

- **Duración:** sesión sugerida de 90 a 120 minutos; completa la práctica guiada y luego desarrolla la entrega a tu ritmo.
- **Conocimientos previos:** sistema de diseño, CSS Modules, estado y eventos (Clases 03–04).
- **Punto de partida:** proyecto nuevo creado con Vite; no reutilices archivos ni datos de otras clases.
- **Herramientas:** React, Vite, JSON, CSS Modules, Visual Studio Code, Git, GitHub y Vercel.
- **Resultado esperado:** catálogo con al menos 10 datos JSON, filtros combinados, estados vacíos y valoración accesible por elemento.

## Tabla de contenidos

- [Objetivo](#objetivo)
- [Tarea](#tarea-catálogo-con-filtros-estados-vacíos-y-valoración-con-estrellas)
- [Fundamentos UX/UI](#fundamentos-uxui)
- [Rúbrica de evaluación](#rúbrica-de-evaluación-nota-máxima-de-50)
- [Dinámica de clase](#dinámica-de-clase-de-un-archivo-json-a-una-interfaz-viva)
- [Fundamentos teóricos](#fundamentos-teóricos-de-la-semana)
- [Guía paso a paso](#guía-paso-a-paso)
- [Alternativas y retos opcionales](#otras-alternativas-técnicas-y-retos-opcionales)
- [Checklist y solución de errores](#checklist-de-verificación-y-solución-rápida-de-errores)
- [Recursos y documentación](#recursos-y-documentación)
- [Ejemplos en la industria](#ejemplos-en-la-industria)
- [Reflexión final](#reflexión-final)

## Objetivo

Aprender a **generar una interfaz a partir de una colección de datos en formato JSON** (listas con `map` y `key`), a decidir qué mostrar según el estado (**renderizado condicional**, filtros y estados vacíos) y a recibir información del usuario mediante **formularios con componentes controlados**. Casi toda aplicación muestra colecciones de datos y recibe información del usuario: esta clase cubre ambos casos con las prácticas correctas.

En esta clase crearás desde cero un catálogo de películas de ciencia ficción. Se genera desde un archivo JSON, incorpora filtros por género y año, comunica con claridad cuándo no hay datos o resultados y permite valorar cada película con estrellas mediante un formulario. Todo bajo criterios de **UX/UI** para listas, filtros, estados vacíos y formularios.

---

## Tarea: Catálogo con Filtros, Estados Vacíos y Valoración con Estrellas

Para esta entrega semanal, crearás un **proyecto nuevo: un catálogo de películas de ciencia ficción**, con identidad visual propia, datos JSON, filtros combinados, estados vacíos bien diseñados y un formulario de valoración. La temática es distinta a la agenda cultural de la Clase 04.

> **Desde cero:** crea una aplicación y un repositorio nuevos. No copies componentes, estilos, datos ni archivos de las clases anteriores. Aplica nuevamente los conocimientos de React, diseño responsive y accesibilidad.

## Fundamentos UX/UI

Las listas y los formularios son momentos en los que la interfaz debe reducir la incertidumbre y ayudar al usuario a tomar decisiones.

- **UX:** las personas necesitan saber cuántos elementos existen, cuándo un filtro cambió los resultados y qué hacer cuando no aparece información.
- **UI:** combina títulos, controles, contador, estados vacíos y mensajes de confirmación con una estructura visual consistente.
- **Jerarquía:** coloca primero el buscador y los filtros más relevantes, luego el contador y finalmente la colección.
- **Tamaño tipográfico:** usa tamaños mayores para títulos y estados vacíos, tamaños legibles para etiquetas y opciones, y tamaños menores solo para información secundaria.
- **Espaciado:** separa los controles del área de resultados y agrupa los campos que pertenecen a una misma acción.
- **Estados vacíos:** explica qué pasó y ofrece una acción clara. No basta con mostrar una cuadrícula vacía.
- **Formularios:** cada campo necesita una etiqueta visible, una relación explícita con su mensaje de error y una confirmación comprensible.
- **Accesibilidad:** usa mensajes anunciables, navegación con teclado, radios operables y objetivos táctiles de al menos 44 px.
- **Prevención de errores:** valida antes de guardar, conserva los valores ingresados y muestra qué dato debe corregirse.

UX/UI debe ser parte de la decisión técnica: el estado vacío, el filtro y el formulario no son solo datos, también son respuestas visuales.

### Requisitos obligatorios del entregable

1. **Datos en JSON y renderizado de la lista:** Guardar la colección en `src/data/items.json` con **mínimo 10 elementos**, un esquema consistente (mismos campos, `id` único, tipos correctos) e importarla en `App.jsx`. Renderizar la lista con `.map()` y `key={item.id}`. Si tu temática no usa "género", reemplázalo por la categoría que corresponda.
2. **Filtros combinados:** Filtro por **género** y por **año** que funcionen junto con un buscador controlado implementado en este proyecto. Las opciones de cada filtro se generan a partir de los datos (no se escriben a mano), incluyen la opción "Todos", y la interfaz muestra un contador de resultados ("Mostrando X de Y") y un botón para limpiar los filtros.
3. **Estados vacíos y renderizado condicional:** Distinguir el caso "el catálogo no tiene datos" del caso "ningún elemento coincide con los filtros". El mensaje debe explicar qué pasó y ofrecer una acción (limpiar filtros). Cada tarjeta muestra "Sin valoración todavía" cuando aún no fue valorada.
4. **Formulario de valoración con estrellas:** Cada tarjeta permite abrir un formulario controlado con puntaje de 1 a 5 estrellas y un comentario opcional (máximo 140 caracteres). Debe validar (el puntaje es obligatorio), mostrar el mensaje de error junto al campo, confirmar cuando se guarda y mostrar la valoración en la tarjeta. Las valoraciones se guardan en el estado de `App`. Debe ser operable con teclado, con etiquetas visibles y objetivos táctiles de **mínimo 44 px**. El informe de accesibilidad de Lighthouse debe ser de **90 o más**.
5. **Git y despliegue:** Repositorio público con **mínimo 4 commits descriptivos** hechos desde terminal, sin `node_modules`, y despliegue en Vercel con la URL pública funcional reflejando el último commit.

---

### Entregable de la tarea

El entregable es un proyecto independiente: un catálogo de películas alimentado por JSON, con filtros combinados, estados vacíos y formularios de valoración. Debe demostrar que puedes construir desde cero una interfaz dinámica, validable y accesible.

Debe incluir:

1. El proyecto publicado en Vercel y el enlace al repositorio público.
2. Una colección JSON válida con al menos 10 elementos y tipos de datos consistentes.
3. Buscador y filtros combinados con contador y acción para limpiar resultados.
4. Estados vacíos diferenciados y formularios de valoración controlados y accesibles.
5. Evidencias de Lighthouse, capturas de la interfaz y documentación del proceso.

## Rúbrica de Evaluación (nota máxima: 5.0)

La rúbrica evalúa los datos JSON, los filtros combinados, los estados vacíos, el formulario de valoración y el proceso de Git y despliegue. Cada criterio representa 1.0 punto.

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) | Puntaje |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **1. Datos JSON y listas** | `items.json` válido con mínimo 10 elementos y esquema consistente (`id` único, tipos correctos). Se importa en `App.jsx` y se renderiza con `.map()` y `key={item.id}`. | JSON correcto, pero con menos de 10 elementos, tipos inconsistentes (por ejemplo el año como texto) o datos declarados dentro de JavaScript. | JSON inválido, tarjetas escritas a mano o `key` basada en el índice con errores visibles. | No presenta datos ni lista. | **/ 1.0** |
| **2. Filtros combinados** | Filtros por género, año y búsqueda funcionando a la vez. Opciones generadas desde los datos, opción "Todos", contador "Mostrando X de Y" y botón para limpiar. Sin mutar los datos originales. | Cada filtro funciona por separado pero no se combinan, o las opciones están escritas a mano. | Los filtros no filtran, comparan mal los tipos (año como texto contra número) o alteran el arreglo original. | No incluye filtros. | **/ 1.0** |
| **3. Estados vacíos y renderizado condicional** | Distingue "no hay datos" de "no hay resultados". El mensaje explica qué ocurrió y ofrece una acción. Muestra "Sin valoración todavía". Usa correctamente ternarios, `&&` y variables, y anuncia los cambios (`role="status"` o `aria-live`). | Un único mensaje genérico, sin acción o sin anunciar. | Pantalla en blanco cuando no hay resultados, o aparecen `0`, `undefined` o `null` en la interfaz. | No maneja estados vacíos. | **/ 1.0** |
| **4. Formulario de valoración** | Formulario controlado con estrellas (radios con etiquetas) y comentario. `onSubmit` con `preventDefault`, validación con mensaje junto al campo, contador de caracteres, confirmación al guardar y valoración visible en la tarjeta. Operable con teclado, objetivos de 44 px o más y Lighthouse de accesibilidad igual o mayor a 90. | Funciona, pero sin validación, con etiquetas no asociadas a los campos o sin soporte de teclado. | La página se recarga al enviar, los campos no son controlados o las estrellas de una tarjeta afectan a otras. | No incluye formulario. | **/ 1.0** |
| **5. Git y Vercel** | Repositorio público limpio (sin `node_modules`), mínimo 4 commits semánticos y URL `*.vercel.app` que refleja el último commit. | Funciona, pero con commits genéricos (`subiendo tarea`), menos de 4 commits o una versión desactualizada en Vercel. | El build falla en Vercel, el proyecto es privado o los archivos se subieron manualmente desde la web de GitHub. | No entrega enlace al repositorio ni URL de despliegue. | **/ 1.0** |

---

## Dinámica de clase: "De un Archivo JSON a una Interfaz Viva"

* **Duración sugerida:** 90 a 120 minutos
* **Modalidad:** Análisis guiado de datos + práctica paso a paso + reto individual en aula

### Cronograma de la sesión

1. **Bloque 1: Anatomía de una colección JSON y crítica UX de listas (15 min)**
   * Revisión de un JSON de ejemplo: ¿qué campos tiene?, ¿hay `id` repetidos?, ¿el año es número o texto?
   * Crítica en parejas de listas y filtros de aplicaciones conocidas: ¿qué hacen bien cuando no hay resultados?
2. **Bloque 2: Laboratorio guiado, JSON, `map` y `key` (20 min)**
   * Creación de `items.json` y renderizado con `key={item.id}`.
   * Demostración del error clásico: cambiar la `key` por el índice, abrir un formulario en una tarjeta y filtrar la lista.
3. **Bloque 3: Reto práctico, filtros y estados vacíos (30 min)**
   * Opciones de filtro generadas desde los datos, filtrado combinado y componente de estado vacío.
   * *Checkpoint en aula:* comprobar que los filtros se combinan, que "Todos" funciona con el año (tipos) y que el mensaje de "sin resultados" ofrece una acción.
4. **Bloque 4: Formulario controlado con estrellas (30 min)**
   * Estrellas accesibles con radios, validación, mensajes de error y confirmación.
5. **Bloque 5: Revisión UX/accesibilidad, Git, Vercel y cierre (20 min)**
   * Recorrido con teclado y Lighthouse, commits por etapas y despliegue.

---

## Fundamentos teóricos de la semana

### Los datos en formato JSON

**JSON** (*JavaScript Object Notation*) es el formato de texto estándar para intercambiar datos. Una colección se representa como un **arreglo de objetos**, y es exactamente la forma en que llegan los datos de casi cualquier API.

```json
[
  {
    "id": 1,
    "titulo": "Nombre del elemento 1",
    "genero": "Drama",
    "anio": 2024,
    "imagen": "/img/item-1.jpg",
    "descripcion": "Descripción corta."
  }
]
```

JSON parece un objeto de JavaScript, pero es más estricto:

| Aspecto | Objeto de JavaScript | JSON |
| :--- | :--- | :--- |
| **Claves** | Pueden ir sin comillas (`{ id: 1 }`) | Siempre entre comillas dobles (`{ "id": 1 }`) |
| **Texto** | Comillas simples, dobles o comillas invertidas | Solo comillas dobles |
| **Coma final** | Permitida | Provoca un error |
| **Comentarios** | Permitidos | No existen |
| **Valores permitidos** | Cualquiera (funciones, `undefined`, etc.) | Texto, número, booleano, `null`, arreglo u objeto |

**Cómo diseñar un buen esquema de datos**

* **Un `id` único y estable en cada elemento.** Será la `key` de la lista y la clave de las valoraciones. Nunca se reutiliza ni cambia.
* **Mismos campos en todos los elementos.** Si un elemento no tiene un dato, pon `null` o una cadena vacía; no omitas el campo en unos y lo uses en otros.
* **Tipos consistentes.** El año es un número (`2024`), no un texto (`"2024"`). Los filtros y los ordenamientos dependen de ello.
* **Valores repetidos escritos igual.** `"Drama"` y `"drama"` serían dos géneros distintos en el filtro.
* **Datos separados del estado.** El JSON es la fuente de verdad **inmutable** del catálogo; lo que cambia con el usuario (favoritos, valoraciones) vive en el estado.

**Cómo se usa en Vite:** un archivo `.json` se importa como cualquier módulo y entrega directamente el arreglo.

```jsx
import items from './data/items.json'
```

**Cómo validar el JSON:** el editor subraya los errores de sintaxis, y desde Git Bash puedes comprobar que se lee bien y que los `id` no se repiten (los dos números impresos deben coincidir):

```bash
node -e "const d=require('./src/data/items.json'); console.log(d.length, new Set(d.map(i=>i.id)).size)"
```

**Un adelanto del mundo real:** cuando los datos vengan de una API, llegarán con esta misma forma y se pedirán con `fetch`. La interfaz que construyas hoy seguirá funcionando igual; solo cambiará de dónde salen los datos y habrá que gestionar los estados de carga y error (se verá más adelante con `useEffect`).

```js
// Solo como referencia, no se usa en esta clase
fetch('https://api.ejemplo.com/items')
  .then((respuesta) => respuesta.json())
  .then((datos) => console.log(datos))
```

---

### Listas: `map`, `key` y los métodos de arreglos

Para mostrar una colección se transforma cada dato en un elemento de JSX con `.map()`. Los demás métodos de arreglos permiten preparar la lista **antes** de dibujarla, sin modificar el original:

| Método | Qué hace | Uso en el catálogo |
| :--- | :--- | :--- |
| `map` | Transforma cada elemento | Dato a `<Card />` |
| `filter` | Deja solo los que cumplen una condición | Búsqueda y filtros |
| `find` | Devuelve el primer elemento que cumple | Buscar un elemento por `id` |
| `some` / `every` | Responde si alguno o todos cumplen | Comprobar si hay algún favorito |
| `sort` | Ordena (**modifica el arreglo original**) | Se usa sobre una copia: `[...lista].sort(...)` |
| `Set` | Conjunto sin repetidos | Géneros y años únicos para los filtros |

```jsx
// Los métodos se encadenan: primero se prepara la lista y al final se dibuja
{items
  .filter((item) => item.anio >= 2020)
  .map((item) => <Card key={item.id} {...} />)}
```

**La prop `key`: reglas**

* Debe ser **única entre hermanos** (no necesita serlo en toda la aplicación) y **estable** en el tiempo.
* Se toma del dato (`item.id`), **no del índice** y nunca de `Math.random()`.
* Se escribe en el elemento que devuelve `map`. No llega al componente como prop.
* El índice solo es aceptable si la lista es estática y jamás cambia de orden ni de tamaño.

> **¿Por qué importa?** React usa la `key` para saber qué elemento es cuál entre dos renderizados. Con `key={index}`, al filtrar la lista, la tarjeta que pasa a la primera posición hereda el estado de la que estaba ahí antes (un formulario abierto, un texto escrito). Es un error que se ve en la pantalla y que se reproduce en el Bloque 2.

---

### Renderizado condicional

Decidir **qué mostrar según el estado** es la base de una interfaz que responde. Las técnicas, de más simple a más completa:

| Técnica | Cuándo usarla | Ejemplo |
| :--- | :--- | :--- |
| **Ternario** | Dos alternativas | `{valoracion ? 'Editar valoración' : 'Valorar'}` |
| **`&&`** | Mostrar algo o nada | `{hayFiltros && <Boton>Limpiar filtros</Boton>}` |
| **Variable con `if` / `else if`** | Tres o más casos | `let contenido` según haya datos, resultados o no |
| **Retorno anticipado** | Un componente que a veces no muestra nada | `if (!datos) return null` |
| **Clase condicional** | Cambios visuales según estado | `` `${styles.fav} ${activo ? styles.favActivo : ''}` `` |

> **Trampa del `&&` con números:** `{total && <p>Hay resultados</p>}` muestra un **`0` en pantalla** cuando `total` vale 0, porque `0` es "falso" pero React sí lo dibuja. Usa una comparación explícita: `{total > 0 && <p>...</p>}`.

Una lista tiene varios estados posibles y cada uno merece su propio diseño: **cargando**, **error**, **vacía** (sin datos), **sin resultados** (hay datos, pero el filtro los oculta) y **con datos**. Hoy trabajamos los tres últimos.

---

### Estado local frente a estado compartido

| Estado | ¿Quién lo necesita? | ¿Dónde vive? |
| :--- | :--- | :--- |
| `mostrandoForm` (formulario abierto o cerrado) | Solo la tarjeta | **En `Card`** (estado local) |
| `puntaje` y `comentario` mientras se escribe | Solo el formulario | **En `FormularioValoracion`** (estado local) |
| `valoraciones` (resultado guardado) | La lista y cualquier resumen | **En `App`** (estado compartido) |
| `busqueda`, `genero`, `anio` | Filtros, lista y contador | **En `App`** |

**Regla práctica:** mantén el estado lo más cerca posible de donde se usa y sube al ancestro común solo cuando otros componentes lo necesiten.

---

### Formularios con componentes controlados

Un campo es **controlado** cuando su valor lo gobierna el estado de React. Se cumple siempre el mismo ciclo: el usuario escribe, `onChange` actualiza el estado y el campo muestra el estado.

| Campo | Propiedad que muestra el estado | Dónde está el valor en el evento |
| :--- | :--- | :--- |
| `input` de texto, `textarea`, `select` | `value` | `evento.target.value` |
| `input type="radio"` | `checked` | `evento.target.value` |
| `input type="checkbox"` | `checked` | `evento.target.checked` |

* **Envío:** el formulario se maneja con `onSubmit`. Hay que llamar a `evento.preventDefault()` para evitar que el navegador recargue la página.
* **Un botón `type="submit"`** dentro del `<form>` permite enviar con clic o con la tecla `Enter`.
* **Validación:** se comprueban los datos al enviar y, si falla, se guarda un mensaje en el estado y se muestra junto al campo.
* **Estado del formulario:** con varios campos, puedes guardar un objeto y usar un solo manejador con el atributo `name`: `setDatos({ ...datos, [evento.target.name]: evento.target.value })`.
* **Todo campo necesita una `label`** asociada (`htmlFor` y `id`). Para los grupos de opciones (como las estrellas) se usa `fieldset` y `legend`.
* **Identificadores únicos:** si el mismo formulario aparece en varias tarjetas, los `id` y los `name` no pueden repetirse. El hook **`useId()`** genera identificadores únicos para cada instancia. Sin él, todas las estrellas de la página compartirían el mismo grupo de radios.

---

### Fundamentos de UX/UI para listas, filtros y estados vacíos

**Listas y catálogos**

* **Escaneabilidad:** el usuario recorre una lista con la vista, no la lee completa. Las tarjetas deben tener tamaño y estructura uniformes (imagen con proporción fija, título, metadato, texto), de modo que el ojo encuentre siempre cada dato en el mismo lugar. Es el principio de **consistencia** y **repetición**.
* **Densidad adecuada:** demasiada información por tarjeta satura; muy poca obliga a abrir cada elemento. Muestra lo necesario para decidir.
* **Colecciones grandes:** a partir de unas 20 o 30 tarjetas conviene paginar o usar un botón "Cargar más". El scroll infinito dificulta llegar al pie de página y complica la navegación con teclado.
* **Orden predecible:** años de más reciente a más antiguo, géneros en orden alfabético. Un orden arbitrario obliga a buscar.

**Filtros**

* **Valor por defecto "Todos":** el filtro no debe dejar al usuario sin resultados desde el inicio.
* **Resultado inmediato y visible:** la lista cambia al instante y un contador ("Mostrando 4 de 12") confirma el efecto (**visibilidad del estado del sistema**).
* **Filtros activos a la vista y fáciles de quitar:** nadie debe preguntarse por qué faltan elementos. Un botón "Limpiar filtros" resuelve el problema de raíz (**control y libertad del usuario**).
* **Elige el control según la cantidad de opciones:** pocas opciones (hasta unas 5), botones o *chips* visibles; muchas opciones, un `select`. Menos decisiones simultáneas favorecen la **Ley de Hick**.
* **Ley de Postel** (sé flexible con lo que recibes): la búsqueda ignora mayúsculas, espacios sobrantes y, como reto, tildes.

**Estados vacíos**

Un estado vacío es una oportunidad de guiar al usuario, no un error. Un buen mensaje responde tres preguntas:

1. **¿Qué pasó?** "No encontramos resultados."
2. **¿Por qué?** "Ningún elemento coincide con la búsqueda y los filtros actuales."
3. **¿Qué puedo hacer?** Un botón "Limpiar filtros".

| Caso | Mensaje de ejemplo | Acción |
| :--- | :--- | :--- |
| El catálogo no tiene datos | "Todavía no hay elementos en el catálogo." | Ninguna, o volver más tarde |
| Los filtros no encuentran nada | "Ningún elemento coincide con tu búsqueda." | Limpiar filtros |
| Elemento sin valoración | "Sin valoración todavía" | Valorar |

Cuida el **tono** (amable, concreto, sin culpar al usuario) y evita mensajes genéricos como "No hay nada" u "Ocurrió un error". En listas que dependen de una API, además existen los estados de **carga** (un *skeleton*, es decir, una silueta gris de la tarjeta, evita saltos en el diseño) y de **error** (explica qué falló y ofrece "Reintentar").

---

### Fundamentos de UX/UI para formularios

* **Etiquetas siempre visibles:** el `placeholder` desaparece al escribir, no reemplaza a la `label`.
* **Marca lo opcional** ("Comentario (opcional)") en lugar de marcar lo obligatorio con símbolos poco claros.
* **Prevención de errores (Nielsen):** restringe lo que se puede escribir (`maxLength`) y muestra el límite con un contador (0/140).
* **Mensajes de error útiles:** junto al campo, con texto que explica **cómo corregir** ("Elige un puntaje de 1 a 5 estrellas") y no solo con color rojo. Se anuncian a los lectores de pantalla con `role="alert"`.
* **Momento de la validación:** al enviar, y limpiar el error en cuanto el usuario corrige el campo. Regañar a alguien mientras escribe por primera vez genera frustración.
* **Conserva lo escrito** cuando hay un error. Perder el comentario escrito es el peor momento de un formulario.
* **Botones con verbos claros:** "Guardar valoración" es mejor que "Enviar". Distingue la acción principal (color primario) de la secundaria (contorno).
* **Confirma el resultado (feedback):** una vez guardada, el usuario debe ver que funcionó (mensaje y valoración visible en la tarjeta).
* **Permite corregir:** la valoración se puede editar. Es el principio de control y libertad del usuario.

**El patrón de estrellas (valoración)**

* Es un patrón conocido (**Ley de Jakob**): el usuario sabe cómo usarlo sin instrucciones.
* **No dependas solo del color:** estrella llena (`★`) y vacía (`☆`) se distinguen por **forma**, y el texto "4 de 5" confirma el valor.
* **Objetivos táctiles de al menos 44 px** por estrella (**Ley de Fitts**): son pequeños y adyacentes, uno de los lugares donde más se falla en móvil.
* **Accesible por teclado:** se construye con `input type="radio"` (con `Tab` se entra al grupo y con las flechas se cambia el valor), no con `div` clicables.
* **El nombre accesible de cada opción** es "3 de 5", no "estrella".

---

### Accesibilidad aplicada a esta clase

* `label` con `htmlFor` e `id` en cada campo; `fieldset` y `legend` para el grupo de estrellas.
* `role="alert"` para errores y `role="status"` o `aria-live="polite"` para cambios no urgentes (contador de resultados, mensaje de guardado). El contenedor debe existir **antes** de que cambie su contenido para que se anuncie.
* `aria-describedby` para vincular un campo con su mensaje de error.
* Contenido que no es solo visual: las estrellas de solo lectura tienen un `aria-label` ("Valoración: 4 de 5").
* Foco visible en todos los controles, incluidas las estrellas ocultas visualmente (el `input` queda accesible, solo se oculta su apariencia).
* Contraste AA también en los nuevos colores (error, éxito, estrella). Verifícalo con tu paleta.

**Herramientas:** Lighthouse, el panel de contraste de DevTools, navegación solo con teclado (`Tab`, `Shift + Tab`, flechas, `Enter`, `Espacio`) y, opcionalmente, un lector de pantalla (NVDA en Windows, VoiceOver en macOS y iOS).

---

## Guía paso a paso

### Puntos de control

| Momento | Comprueba que... |
| :--- | :--- |
| Después de preparar el JSON | Los datos son válidos, comparten el mismo esquema y tienen IDs únicos. |
| Después de implementar los filtros | Género, año y búsqueda se combinan; el contador y la acción para limpiar son correctos. |
| Después de integrar valoración | La validación, el mensaje, la confirmación y la valoración guardada corresponden a la tarjeta correcta. |
| Antes de publicar | Los estados vacíos se distinguen y se verificó accesibilidad, teclado y Lighthouse. |

### Paso 1: Crear un proyecto nuevo

Inicia una aplicación y un repositorio nuevos para el catálogo de películas. No copies los archivos ni el repositorio de otras clases:

```bash
npm create vite@latest cine-ciencia-ficcion -- --template react
cd cine-ciencia-ficcion
npm install
git init
npm run dev
```

---

### Paso 2: Datos en JSON (`src/data/items.json`)

Crea `src/data/items.json` (ten presente las reglas del formato: comillas dobles, sin coma final, sin comentarios) y completa **mínimo 10 películas de ciencia ficción**. Incluye `genero` y un `anio` de tipo **número**. Repite los géneros y los años entre varios elementos, para que los filtros tengan sentido.

```json
[
  {
    "id": 1,
    "titulo": "Órbita de ceniza",
    "genero": "Drama",
    "anio": 2024,
    "imagen": "/img/orbita-ceniza.jpg",
    "descripcion": "Una tripulación investiga una señal en los límites del sistema solar."
  },
  {
    "id": 2,
    "titulo": "Los jardines de Marte",
    "genero": "Aventura",
    "anio": 2023,
    "imagen": "/img/jardines-marte.jpg",
    "descripcion": "Una comunidad intenta cultivar alimentos en una colonia marciana."
  }
]
```

Como este proyecto inicia limpio, no necesitas crear `items.js`. Valida `items.json` con el comando de los fundamentos; los dos números impresos deben ser iguales.

---

### Paso 3: Tokens nuevos

Agrega al final del bloque `:root` de `src/styles/tokens.css`:

```css
  /* Estados y valoración */
  --color-error: #fca5a5;
  --color-exito: #86efac;
  --color-estrella: #facc15;
```

Verifica el contraste de estos colores contra tu color de superficie y de fondo, y ajústalos si tu paleta es distinta.

---

### Paso 4: Componentes base: `Boton` y `EstadoVacio`

**`src/components/Boton.jsx`** (un botón reutilizable con dos variantes; `...resto` pasa cualquier otra prop, como `onClick`, al `<button>`):

```jsx
import styles from './Boton.module.css'

function Boton({ children, variante = 'secundario', type = 'button', ...resto }) {
  return (
    <button
      type={type}
      className={`${styles.boton} ${styles[variante]}`}
      {...resto}
    >
      {children}
    </button>
  )
}

export default Boton
```

**`Boton.module.css`**

```css
.boton {
  min-height: var(--objetivo-minimo);
  padding: var(--espacio-2) var(--espacio-4);
  border-radius: var(--radio-sm);
  font-size: var(--texto-sm);
  font-weight: var(--peso-medio);
  cursor: pointer;
  transition: background-color var(--transicion), transform var(--transicion);
}

.boton:active {
  transform: scale(0.98);
}

.boton:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.primario {
  background-color: var(--color-primario);
  color: var(--color-sobre-primario);
  border: 1px solid var(--color-primario);
}

.primario:hover {
  filter: brightness(1.1);
}

.secundario {
  background-color: transparent;
  color: var(--color-texto);
  border: 1px solid var(--color-borde);
}

.secundario:hover {
  background-color: var(--color-borde);
}
```

**`src/components/EstadoVacio.jsx`** (el contenido extra, como un botón de acción, llega por `children`):

```jsx
import styles from './EstadoVacio.module.css'

function EstadoVacio({ titulo, mensaje, children }) {
  return (
    <div className={styles.vacio} role="status">
      <h2 className={styles.titulo}>{titulo}</h2>
      <p className={styles.mensaje}>{mensaje}</p>
      {children}
    </div>
  )
}

export default EstadoVacio
```

**`EstadoVacio.module.css`**

```css
.vacio {
  margin-top: var(--espacio-8);
  padding: var(--espacio-8) var(--espacio-4);
  text-align: center;
  background-color: var(--color-superficie);
  border: 1px dashed var(--color-borde);
  border-radius: var(--radio-md);
}

.titulo {
  font-size: var(--texto-xl);
}

.mensaje {
  margin: var(--espacio-2) 0 var(--espacio-6);
  color: var(--color-texto-suave);
}
```

---

### Paso 5: Filtros (`src/components/Filtros.jsx`)

Los `select` son campos controlados: `value` muestra el estado y `onChange` lo actualiza. Las opciones se generan con `map` a partir de las listas que recibe por props.

```jsx
import styles from './Filtros.module.css'
import Boton from './Boton'

function Filtros({
  generos,
  anios,
  genero,
  anio,
  onGenero,
  onAnio,
  onLimpiar,
  hayFiltros,
}) {
  return (
    <div className={styles.filtros}>
      <div className={styles.campo}>
        <label htmlFor="filtro-genero">Género</label>
        <select
          id="filtro-genero"
          value={genero}
          onChange={(evento) => onGenero(evento.target.value)}
        >
          <option value="todos">Todos</option>
          {generos.map((g) => (
            <option key={g} value={g}>
              {g}
            </option>
          ))}
        </select>
      </div>

      <div className={styles.campo}>
        <label htmlFor="filtro-anio">Año</label>
        <select
          id="filtro-anio"
          value={anio}
          onChange={(evento) => onAnio(evento.target.value)}
        >
          <option value="todos">Todos</option>
          {anios.map((a) => (
            <option key={a} value={a}>
              {a}
            </option>
          ))}
        </select>
      </div>

      {hayFiltros && <Boton onClick={onLimpiar}>Limpiar filtros</Boton>}
    </div>
  )
}

export default Filtros
```

**`Filtros.module.css`**

```css
.filtros {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-end;
  justify-content: center;
  gap: var(--espacio-4);
  margin-top: var(--espacio-4);
}

.campo {
  display: flex;
  flex: 1 1 9rem;
  flex-direction: column;
  gap: var(--espacio-1);
  max-width: 14rem;
}

.campo label {
  color: var(--color-texto-medio);
  font-size: var(--texto-sm);
}

.campo select {
  width: 100%;
  min-height: var(--objetivo-minimo);
  padding: var(--espacio-2) var(--espacio-3);
  background-color: var(--color-superficie);
  color: var(--color-texto);
  border: 1px solid var(--color-borde);
  border-radius: var(--radio-sm);
  font-size: var(--texto-base);
}
```

---

### Paso 6: Estrellas de solo lectura y de entrada

**`src/components/Estrellas.jsx`** (muestra una valoración guardada; aquí el índice como `key` es aceptable porque las 5 estrellas son fijas y nunca cambian de orden):

```jsx
import styles from './Estrellas.module.css'

const TOTAL = 5

function Estrellas({ valor }) {
  return (
    <span className={styles.estrellas} role="img" aria-label={`Valoración: ${valor} de ${TOTAL}`}>
      {Array.from({ length: TOTAL }, (_, indice) => (
        <span
          key={indice}
          className={indice < valor ? styles.llena : ''}
          aria-hidden="true"
        >
          {indice < valor ? '★' : '☆'}
        </span>
      ))}
    </span>
  )
}

export default Estrellas
```

**`Estrellas.module.css`**

```css
.estrellas {
  display: inline-flex;
  gap: var(--espacio-1);
  color: var(--color-texto-suave);
  font-size: var(--texto-lg);
}

.llena {
  color: var(--color-estrella);
}
```

**`src/components/EstrellasInput.jsx`** (grupo de radios: accesible por teclado, con `fieldset` y `legend`; cada opción tiene un texto visible solo para lectores de pantalla):

```jsx
import styles from './EstrellasInput.module.css'

const OPCIONES = [1, 2, 3, 4, 5]

function EstrellasInput({ nombre, valor, onCambio, idError }) {
  return (
    <fieldset className={styles.grupo} aria-describedby={idError}>
      <legend className={styles.leyenda}>Tu puntaje</legend>
      <div className={styles.estrellas}>
        {OPCIONES.map((n) => (
          <label
            key={n}
            className={`${styles.estrella} ${n <= valor ? styles.activa : ''}`}
          >
            <input
              type="radio"
              name={nombre}
              value={n}
              checked={valor === n}
              onChange={() => onCambio(n)}
              className={styles.radio}
            />
            <span className={styles.icono} aria-hidden="true">
              {n <= valor ? '★' : '☆'}
            </span>
            <span className={styles.soloLectores}>{n} de 5</span>
          </label>
        ))}
      </div>
    </fieldset>
  )
}

export default EstrellasInput
```

**`EstrellasInput.module.css`**

```css
.grupo {
  border: 0;
}

.leyenda {
  margin-bottom: var(--espacio-1);
  font-size: var(--texto-sm);
  font-weight: var(--peso-medio);
}

.estrellas {
  display: flex;
}

.estrella {
  position: relative;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: var(--objetivo-minimo);
  min-height: var(--objetivo-minimo);
  color: var(--color-texto-suave);
  font-size: var(--texto-xl);
  cursor: pointer;
}

.activa {
  color: var(--color-estrella);
}

/* El radio queda oculto a la vista, pero sigue siendo accesible con teclado */
.radio {
  position: absolute;
  width: 1px;
  height: 1px;
  opacity: 0;
}

.icono {
  padding: 0 var(--espacio-1);
  border-radius: var(--radio-sm);
}

.radio:focus-visible + .icono {
  outline: 3px solid var(--color-primario);
  outline-offset: 2px;
}

.soloLectores {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip: rect(0 0 0 0);
  white-space: nowrap;
}
```

---

### Paso 7: Formulario de valoración (`src/components/FormularioValoracion.jsx`)

El formulario tiene su propio estado local (`puntaje`, `comentario`, `error`). Cuando el usuario guarda, entrega el resultado a la tarjeta mediante `onGuardar`.

```jsx
import { useId, useState } from 'react'
import EstrellasInput from './EstrellasInput'
import Boton from './Boton'
import styles from './FormularioValoracion.module.css'

const MAX_COMENTARIO = 140

function FormularioValoracion({ valoracionInicial, onGuardar, onCancelar }) {
  const id = useId()   // identificadores únicos para cada formulario
  const [puntaje, setPuntaje] = useState(valoracionInicial?.puntaje ?? 0)
  const [comentario, setComentario] = useState(valoracionInicial?.comentario ?? '')
  const [error, setError] = useState('')

  function cambiarPuntaje(nuevo) {
    setPuntaje(nuevo)
    setError('')   // el error desaparece en cuanto el usuario corrige
  }

  function manejarEnvio(evento) {
    evento.preventDefault()   // evita que el navegador recargue la página

    if (puntaje === 0) {
      setError('Elige un puntaje de 1 a 5 estrellas antes de guardar.')
      return
    }

    setError('')
    onGuardar({ puntaje, comentario: comentario.trim() })
  }

  return (
    <form className={styles.formulario} onSubmit={manejarEnvio}>
      <EstrellasInput
        nombre={`${id}-puntaje`}
        valor={puntaje}
        onCambio={cambiarPuntaje}
        idError={error ? `${id}-error` : undefined}
      />
      <p className={styles.puntajeTexto}>
        {puntaje === 0 ? 'Sin puntaje' : `${puntaje} de 5`}
      </p>

      {error && (
        <p id={`${id}-error`} className={styles.error} role="alert">
          {error}
        </p>
      )}

      <div className={styles.campo}>
        <label htmlFor={`${id}-comentario`}>Comentario (opcional)</label>
        <textarea
          id={`${id}-comentario`}
          value={comentario}
          onChange={(evento) => setComentario(evento.target.value)}
          maxLength={MAX_COMENTARIO}
          rows={3}
        />
        <p className={styles.contador}>
          {comentario.length}/{MAX_COMENTARIO}
        </p>
      </div>

      <div className={styles.acciones}>
        <Boton type="submit" variante="primario">
          Guardar valoración
        </Boton>
        <Boton onClick={onCancelar}>Cancelar</Boton>
      </div>
    </form>
  )
}

export default FormularioValoracion
```

> `valoracionInicial?.puntaje ?? 0` significa: "si existe una valoración previa, usa su puntaje; si no, usa 0". Permite que el mismo formulario sirva para crear y para editar.

**`FormularioValoracion.module.css`**

```css
.formulario {
  display: flex;
  flex-direction: column;
  gap: var(--espacio-3);
  padding: var(--espacio-3);
  background-color: var(--color-fondo);
  border: 1px solid var(--color-borde);
  border-radius: var(--radio-sm);
}

.campo {
  display: flex;
  flex-direction: column;
  gap: var(--espacio-1);
}

.campo label {
  font-size: var(--texto-sm);
  font-weight: var(--peso-medio);
}

.campo textarea {
  padding: var(--espacio-2) var(--espacio-3);
  background-color: var(--color-superficie);
  color: var(--color-texto);
  border: 1px solid var(--color-borde);
  border-radius: var(--radio-sm);
  font-size: var(--texto-base);
  resize: vertical;
}

.contador {
  align-self: flex-end;
  color: var(--color-texto-suave);
  font-size: var(--texto-xs);
}

.puntajeTexto {
  color: var(--color-texto-medio);
  font-size: var(--texto-sm);
}

.error {
  color: var(--color-error);
  font-size: var(--texto-sm);
}

.acciones {
  display: flex;
  flex-wrap: wrap;
  gap: var(--espacio-2);
}
```

---

### Paso 8: Integrar la valoración en `Card`

`Card` guarda dos estados **locales** (si el formulario está abierto y si se acaba de guardar) y recibe por props la valoración y la función para guardarla.

```jsx
import { useState } from 'react'
import Estrellas from './Estrellas'
import FormularioValoracion from './FormularioValoracion'
import Boton from './Boton'
import styles from './Card.module.css'

function Card({
  titulo,
  genero,
  anio,
  imagen,
  descripcion,
  esFavorito,
  onToggleFavorito,
  valoracion,
  onGuardarValoracion,
}) {
  const [mostrandoForm, setMostrandoForm] = useState(false)
  const [guardada, setGuardada] = useState(false)

  function abrirFormulario() {
    setGuardada(false)
    setMostrandoForm(true)
  }

  function manejarGuardar(nuevaValoracion) {
    onGuardarValoracion(nuevaValoracion)
    setMostrandoForm(false)
    setGuardada(true)
  }

  return (
    <article className={styles.card}>
      <img className={styles.image} src={imagen} alt={`Imagen de ${titulo}`} />
      <div className={styles.body}>
        <span className={styles.tag}>{genero}</span>
        <h3 className={styles.title}>{titulo}</h3>
        <p className={styles.meta}>{anio}</p>
        <p className={styles.text}>{descripcion}</p>

        <div className={styles.valoracion}>
          {valoracion ? (
            <>
              <Estrellas valor={valoracion.puntaje} />
              {valoracion.comentario && (
                <p className={styles.comentario}>{valoracion.comentario}</p>
              )}
            </>
          ) : (
            <p className={styles.sinValoracion}>Sin valoración todavía</p>
          )}
          {/* El contenedor siempre existe para que el cambio se anuncie */}
          <p className={styles.exito} role="status">
            {guardada ? 'Valoración guardada' : ''}
          </p>
        </div>

        {mostrandoForm ? (
          <FormularioValoracion
            valoracionInicial={valoracion}
            onGuardar={manejarGuardar}
            onCancelar={() => setMostrandoForm(false)}
          />
        ) : (
          <Boton onClick={abrirFormulario}>
            {valoracion ? 'Editar valoración' : 'Valorar'}
          </Boton>
        )}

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

Agrega estas reglas a `Card.module.css`:

```css
.valoracion {
  display: flex;
  flex-direction: column;
  gap: var(--espacio-2);
}

.sinValoracion {
  color: var(--color-texto-suave);
  font-size: var(--texto-sm);
}

.comentario {
  color: var(--color-texto-medio);
  font-size: var(--texto-sm);
}

.exito {
  color: var(--color-exito);
  font-size: var(--texto-sm);
}
```

---

### Paso 9: `App.jsx` completo

Las listas de opciones de los filtros se calculan **fuera del componente**, porque los datos no cambian. El resto de la lógica es estado y datos derivados.

```jsx
import { useState } from 'react'
import styles from './App.module.css'
import Header from './components/Header'
import SearchBar from './components/SearchBar'
import Filtros from './components/Filtros'
import EstadoVacio from './components/EstadoVacio'
import Boton from './components/Boton'
import Card from './components/Card'
import Footer from './components/Footer'
import items from './data/items.json'

// Opciones de filtro generadas desde los datos (se calculan una sola vez)
const generos = [...new Set(items.map((item) => item.genero))].sort((a, b) =>
  a.localeCompare(b, 'es')
)
const anios = [...new Set(items.map((item) => item.anio))].sort((a, b) => b - a)

function App() {
  const [busqueda, setBusqueda] = useState('')
  const [genero, setGenero] = useState('todos')
  const [anio, setAnio] = useState('todos')
  const [favoritos, setFavoritos] = useState([])
  const [valoraciones, setValoraciones] = useState({})   // { [id]: { puntaje, comentario } }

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

  function limpiarFiltros() {
    setBusqueda('')
    setGenero('todos')
    setAnio('todos')
  }

  // Estado derivado: se calcula en cada render, no se guarda
  const hayFiltros = busqueda !== '' || genero !== 'todos' || anio !== 'todos'
  const texto = busqueda.trim().toLowerCase()

  const itemsFiltrados = items.filter((item) => {
    const coincideTexto = item.titulo.toLowerCase().includes(texto)
    const coincideGenero = genero === 'todos' || item.genero === genero
    // El valor de un select siempre es texto: se convierte a número para comparar
    const coincideAnio = anio === 'todos' || item.anio === Number(anio)
    return coincideTexto && coincideGenero && coincideAnio
  })

  // Renderizado condicional con tres casos
  let contenido
  if (items.length === 0) {
    contenido = (
      <EstadoVacio
        titulo="Todavía no hay elementos"
        mensaje="El catálogo no tiene datos para mostrar por ahora."
      />
    )
  } else if (itemsFiltrados.length === 0) {
    contenido = (
      <EstadoVacio
        titulo="No encontramos resultados"
        mensaje="Ningún elemento coincide con tu búsqueda y los filtros actuales. Prueba con otros criterios."
      >
        <Boton variante="primario" onClick={limpiarFiltros}>
          Limpiar filtros
        </Boton>
      </EstadoVacio>
    )
  } else {
    contenido = (
      <section className={styles.grid}>
        {itemsFiltrados.map((item) => (
          <Card
            key={item.id}
            titulo={item.titulo}
            genero={item.genero}
            anio={item.anio}
            imagen={item.imagen}
            descripcion={item.descripcion}
            esFavorito={favoritos.includes(item.id)}
            onToggleFavorito={() => alternarFavorito(item.id)}
            valoracion={valoraciones[item.id]}
            onGuardarValoracion={(valoracion) => guardarValoracion(item.id, valoracion)}
          />
        ))}
      </section>
    )
  }

  return (
    <>
      <Header
        titulo="Título de tu catálogo"
        subtitulo="Frase corta sobre la temática"
        totalFavoritos={favoritos.length}
      />

      <main className={styles.container}>
        <SearchBar
          valor={busqueda}
          onCambio={setBusqueda}
          placeholder="Buscar en el catálogo..."
        />

        <Filtros
          generos={generos}
          anios={anios}
          genero={genero}
          anio={anio}
          onGenero={setGenero}
          onAnio={setAnio}
          onLimpiar={limpiarFiltros}
          hayFiltros={hayFiltros}
        />

        <p className={styles.resultados} aria-live="polite">
          Mostrando {itemsFiltrados.length} de {items.length} elementos
        </p>

        {contenido}
      </main>

      <Footer>
        <p>Clase 05 - Listas, condicionales y formularios | Tu nombre</p>
      </Footer>
    </>
  )
}

export default App
```

En `App.module.css` elimina la clase `.empty` (ahora el estado vacío es un componente) y agrega:

```css
.resultados {
  margin-top: var(--espacio-4);
  color: var(--color-texto-suave);
  font-size: var(--texto-sm);
  text-align: center;
}
```

---

### Paso 10: Revisión de UX/UI y accesibilidad

1. **Prueba de la `key`:** en una prueba temporal, cambia `key={item.id}` por `key={index}`, abre el formulario de la primera tarjeta, filtra por un género y observa en qué tarjeta queda abierto. Restaura `key={item.id}`.
2. **Filtros:** combina género, año y búsqueda. Cambia a "Todos" y comprueba que el año funciona (si no, revisa la conversión con `Number`).
3. **Estados vacíos:** busca algo que no existe. ¿El mensaje dice qué pasó y qué hacer? Vacía temporalmente el JSON (`[]`) para ver el otro estado vacío.
4. **Teclado:** recorre todo con `Tab`. En las estrellas, entra con `Tab` y cambia el valor con las flechas. Envía el formulario con `Enter`.
5. **Valoraciones independientes:** valora una tarjeta y comprueba que las demás no cambian (si cambian, revisa `useId` y `name`).
6. **Móvil:** a 360 px, comprueba que los filtros se acomodan en varias filas y que las estrellas se pueden tocar con el pulgar.
7. **Lectura de pantalla o simulación:** el contador de resultados y los mensajes de guardado y error deben anunciarse. Si dispones de un lector, pruébalo.
8. **Lighthouse:** accesibilidad de 90 o más en modo móvil.

---

### Paso 11: Git y Vercel

Haz un commit por cada etapa:

```bash
# 1. Proyecto nuevo de películas
git add .
git commit -m "chore: crear base del catalogo de peliculas"

# 2. Datos en JSON
git add .
git commit -m "feat: crear datos JSON y renderizar la lista con key por id"

# 3. Filtros y estados vacíos
git add .
git commit -m "feat: agregar filtros por genero y anio con estados vacios"

# 4. Formulario de valoración
git add .
git commit -m "feat: agregar formulario de valoracion con estrellas"

# 5. Ajustes de accesibilidad y subida
git add .
git commit -m "fix: mejorar accesibilidad y ux del formulario y los filtros"
git status    # node_modules NO debe aparecer
git branch -M main
git remote add origin https://github.com/TU_USUARIO/NOMBRE_DE_TU_REPO.git
git push -u origin main
```

Luego importa el repositorio en [vercel.com](https://vercel.com/) (*Add New... > Project*), verifica que el *Framework Preset* diga **Vite** y despliega.

---

## Otras alternativas técnicas y retos opcionales

1. **Ordenar la lista:** un `select` "Ordenar por" (título, año, valoración). Recuerda que `sort` modifica el arreglo: ordena una copia con `[...itemsFiltrados].sort(...)`.
2. **Buscar sin tildes:** normaliza el texto antes de comparar con `normalize('NFD').replace(/[\u0300-\u036f]/g, '')`.
3. **Filtro de solo favoritos o solo valorados:** un tercer estado o un `checkbox` controlado (recuerda que usa `checked` y `evento.target.checked`).
4. **Valoración promedio:** calcula con `reduce` el promedio de las valoraciones guardadas y muéstralo en el `Header`.
5. **Un solo manejador para varios campos:** si el formulario crece, guarda un objeto en el estado y usa el atributo `name` con una propiedad calculada: `[evento.target.name]: evento.target.value`.
6. **Filtros como botones (*chips*):** con pocos géneros, reemplaza el `select` por botones con `aria-pressed`.
7. **Paginación o "Cargar más":** muestra los primeros 8 elementos y un botón que suma 8 más.
8. **Simular la carga:** un estado `cargando` y un *skeleton* con CSS, para practicar los estados de una lista antes de conectar una API.
9. **Persistencia:** guardar favoritos y valoraciones en `localStorage` con `JSON.stringify` y `JSON.parse` requerirá `useEffect` y se verá más adelante.

---

## Checklist de verificación y solución rápida de errores

### Checklist antes de entregar

- [ ] `src/data/items.json` es válido, tiene mínimo 10 elementos, `id` únicos y tipos consistentes (año como número).
- [ ] La lista se renderiza con `.map()` y `key={item.id}`, sin advertencias en consola.
- [ ] Los filtros de género y año se generan desde los datos y funcionan junto con el buscador.
- [ ] Hay contador "Mostrando X de Y" y botón para limpiar los filtros.
- [ ] Se distinguen los estados "sin datos" y "sin resultados", este último con una acción.
- [ ] Cada tarjeta muestra "Sin valoración todavía" o su valoración con estrellas.
- [ ] El formulario es controlado, valida, muestra el error junto al campo, confirma al guardar y no recarga la página.
- [ ] Las estrellas se operan con teclado, miden 44 px o más y las valoraciones de las tarjetas son independientes.
- [ ] Lighthouse de accesibilidad de 90 o más.
- [ ] Repositorio público con mínimo 4 commits desde terminal y sin `node_modules`.
- [ ] URL de Vercel activa reflejando el último commit.

### Prueba de aceptación antes de entregar

1. Verifica el JSON: mínimo 10 elementos, IDs únicos y año con tipo consistente.
2. Prueba cada filtro por separado y en combinación; limpia los filtros y confirma que regresen todos los elementos.
3. Prueba tanto el catálogo sin datos como una búsqueda sin coincidencias; cada caso debe mostrar el mensaje apropiado y una acción útil.
4. Envía una valoración válida y otra incompleta; debe guardarse la primera y mostrarse el error asociado al campo en la segunda.
5. Opera filtros y estrellas con teclado y revisa la puntuación de Lighthouse exigida.

### Errores frecuentes

* **`Unexpected token` o la aplicación no compila al importar el JSON:** el archivo tiene un error de sintaxis, como una coma final, comillas simples o un comentario. Revisa con el editor o con el comando de validación.
* **`Each child in a list should have a unique "key" prop`:** falta `key` en el elemento que devuelve `map`. En los `<option>` de los filtros, la `key` va en la propia `<option>`.
* **`Encountered two children with the same key`:** hay `id` repetidos en el JSON. Compruébalo con el comando de validación.
* **El filtro por año nunca encuentra nada:** compara un número del JSON con el texto que entrega el `select`. Convierte con `Number(anio)` (o guarda el año como texto en ambos lados).
* **Aparece un `0` en la pantalla:** usaste `&&` con un número (`{total && ...}`). Usa `{total > 0 && ...}`.
* **El formulario se abre en la tarjeta equivocada al filtrar:** la `key` es el índice. Cámbiala por `item.id`.
* **Al valorar una tarjeta se marcan las estrellas de todas:** los radios comparten el mismo `name`. Genera un nombre único por formulario con `useId`.
* **La página se recarga al enviar el formulario:** falta `evento.preventDefault()` en `onSubmit`.
* **No puedo escribir en el campo, o aparece un aviso de campo no controlado:** el campo tiene `value` sin `onChange`, o pasa de `undefined` a un valor. Inicializa siempre el estado con un valor (`''`, `0`).
* **`Cannot read properties of undefined (reading 'puntaje')`:** se leyó `valoracion.puntaje` cuando aún no hay valoración. Usa `valoracion?.puntaje` o renderiza condicionalmente.
* **La lista original cambia de orden después de ordenar:** `sort` modifica el arreglo. Ordena una copia: `[...lista].sort(...)`.
* **El mensaje de guardado o de error no se anuncia:** el elemento con `role="status"` aparece junto con su contenido. Deja el contenedor siempre presente y cambia solo su texto.
* **Las estrellas no muestran foco:** el estilo del foco debe aplicarse al elemento visible (`.radio:focus-visible + .icono`), porque el `input` está oculto.

---

## Recursos y documentación

- JSON: https://developer.mozilla.org/docs/Learn_web_development/Core/Scripting/JSON
- React: renderizado de listas: https://react.dev/learn/rendering-lists
- React: renderizado condicional: https://react.dev/learn/conditional-rendering
- React: formularios controlados: https://react.dev/reference/react-dom/components/input
- MDN: validación de formularios: https://developer.mozilla.org/docs/Learn_web_development/Extensions/Forms/Form_validation
- WCAG: errores y etiquetas: https://www.w3.org/WAI/WCAG21/Understanding/error-identification.html

## Ejemplos en la industria

- Catálogos de alojamiento: combinan búsqueda, ubicación, fechas y filtros.
- Tiendas en línea: muestran contador de resultados y estados vacíos con acciones claras.
- Plataformas de series y películas: permiten filtros por género y año.
- Aplicaciones de reseñas: usan formularios de estrellas con validación y confirmación.

## Reflexión final

Responde:

1. ¿Qué diferencia encontraste entre un estado vacío por falta de datos y un estado sin coincidencias?
2. ¿Cómo evita el código que los formularios controlados pierdan su valor?
3. ¿Por qué el usuario necesita feedback cuando ocurre un error o se guarda una valoración?
4. ¿Qué criterio utilizaste para priorizar claridad frente a cantidad de opciones en los filtros?