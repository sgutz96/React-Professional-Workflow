# Clase 01: Entorno de desarrollo, Vite, JSX y primer despliegue

## Ficha rápida

- **Duración:** sesión de 3 a 4 horas; trabajo autónomo estimado de 2 a 3 horas.
- **Conocimientos previos:** uso básico del computador y navegación web; no se requiere experiencia previa con React.
- **Punto de partida:** proyecto nuevo creado con Vite.
- **Herramientas:** Node.js, npm, Visual Studio Code, Git, GitHub y cuenta de Vercel.
- **Resultado esperado:** una página personalizada con React, adaptable a móvil y escritorio, publicada y accesible mediante una URL.

## Tabla de contenidos

- [Objetivo](#objetivo)
- [Tarea](#tarea)
- [Fundamentos UX/UI](#fundamentos-uxui)
- [Rúbrica de evaluación](#rúbrica-de-evaluación-nota-máxima-de-50)
- [Dinámica de clase](#dinámica-de-clase-mi-primera-experiencia-digital-con-react)
- [Fundamentos teóricos](#fundamentos-teóricos-de-la-semana)
- [Guía paso a paso](#guía-paso-a-paso)
- [Alternativas y retos opcionales](#otras-alternativas-técnicas-y-retos-opcionales)
- [Checklist y solución de errores](#checklist-de-verificación-y-solución-rápida-de-errores)
- [Recursos y documentación](#recursos-y-documentación)
- [Ejemplos en la industria](#ejemplos-en-la-industria)
- [Reflexión final](#reflexión-final)

## Objetivo

Construir y publicar una primera experiencia web utilizando React y Vite, aplicando fundamentos de diseño visual, jerarquía de información, semántica HTML y experiencia de usuario.

## Tarea

### Perfil digital personal con React

> **Entrega individual · Trabajo autónomo fuera de clase**
>
> **Tiempo estimado:** 2 a 3 horas de trabajo autónomo.

### ¿Qué vas a desarrollar?

Construirás desde cero una landing page de presentación personal o portafolio inicial. Este será un proyecto independiente; las demás clases tendrán proyectos nuevos con temáticas distintas.

La página debe presentar quién eres, qué estás aprendiendo y una forma segura de conocer más sobre tu trabajo. No uses datos personales sensibles.

No se trata únicamente de diseñar una tarjeta visualmente atractiva. Debes construir una interfaz que comunique información de manera clara y que responda a las necesidades de un usuario específico.

## Fundamentos UX/UI

Antes de escribir código o elegir colores, debes comprender cómo una persona percibe y usa la interfaz.

- **UX (experiencia de usuario):** estudia cómo una persona encuentra información, comprende el contenido y completa una acción. Una interfaz puede verse bien y, aun así, ser confusa si obliga a adivinar qué hacer.
- **UI (interfaz de usuario):** define cómo se presentan visualmente los elementos: jerarquía, tipografía, color, iconos, botones y espaciado.
- **Jerarquía visual:** indica qué elemento debe verse primero, cuál contiene la información principal y cuál corresponde a una acción secundaria.
- **Tamaño y escala tipográfica:** el tamaño de la letra comunica importancia. El título principal debe destacar, los subtítulos deben organizar secciones y el texto de lectura debe mantener una medida cómoda.
- **Contraste:** diferencia claramente el texto de su fondo y ayuda a identificar bordes, enlaces y controles. Un contenido con poco contraste puede ser difícil de leer.
- **Espaciado:** separa elementos relacionados y evita que la interfaz parezca saturada. El espacio también sirve para agrupar información sin necesidad de líneas o cajas adicionales.
- **Diseño responsive:** la interfaz se adapta a teléfonos, tablets y escritorio. Una versión móvil no debe perder contenido ni obligar al usuario a desplazarse horizontalmente.
- **Accesibilidad:** permite que personas con diferentes capacidades naveguen y comprendan la interfaz mediante texto alternativo, buen contraste, etiquetas, teclado y tamaños táctiles adecuados.

Estas decisiones deben justificarse: no se elige un tamaño, color o separación solo por gusto. Cada elección ayuda a organizar la información y mejorar la comprensión.

### Antes de programar: piensa en la experiencia

Responde estas preguntas y registra tus decisiones antes de empezar a codificar:

1. ¿Quién es el usuario al que está dirigida tu interfaz?
2. ¿Qué información necesita encontrar?
3. ¿Cuál es el elemento más importante de la composición?
4. ¿Qué acción o información debería identificar primero?
5. ¿Cómo garantizarás que la interfaz sea legible en dispositivos móviles?

### Requisitos obligatorios del entregable

#### A. Estructura y contenido
- Crear una aplicación con React y Vite.
- Personalizar el componente `App.jsx`.
- Eliminar los textos y elementos de demostración de Vite.
- Utilizar etiquetas semánticas como `main`, `h1`, `p` y `section`, cuando corresponda.
- Presentar un título, categoría o subtítulo y descripción.

#### B. Recursos gráficos
- Incorporar al menos una imagen representativa.
- Organizarla dentro de `src/assets/` o `public/`.
- Utilizar el atributo `alt` descriptivo.
- Controlar dimensiones y proporciones mediante CSS.
- Evitar deformaciones y desbordamientos.

#### C. Diseño y experiencia de usuario
- Definir una jerarquía visual.
- Utilizar tipografía y colores coherentes.
- Garantizar legibilidad y contraste.
- Adaptar la interfaz a escritorio y dispositivos móviles.
- Mantener una composición visual consistente.

#### D. Configuración HTML
- Personalizar el título de la pestaña (`<title>`).
- Reemplazar el favicon de Vite por uno relacionado con la temática.
- Configurar el idioma del documento en español (`lang="es"`).

#### E. Control de versiones
- Crear un repositorio público en GitHub.
- Utilizar Git desde la terminal.
- Registrar al menos dos commits descriptivos.
- Mantener el `.gitignore`.
- No subir la carpeta `node_modules`.

#### F. Publicación
- Desplegar el proyecto en Vercel.
- Comprobar que la aplicación funcione en producción.
- Verificar que las imágenes y el favicon carguen correctamente.
- Entregar la URL pública.

### Entregable de la tarea

El entregable es una primera aplicación React completa y publicada. Su objetivo es demostrar que puedes configurar el entorno, construir una interfaz comprensible, organizar el código básico y publicar una versión accesible desde GitHub y Vercel.

Debe incluir:

1. Enlace al repositorio de GitHub.
2. Enlace a la aplicación publicada en Vercel.
3. Captura de pantalla de la interfaz en escritorio.
4. Captura de pantalla de la interfaz en móvil.
5. Breve justificación de las decisiones de diseño y del usuario al que está dirigida.

## Rúbrica de Evaluación (nota máxima: 5.0)

**Nota máxima: 5.0**

La rúbrica evalúa por separado la estructura React, el diseño visual, la experiencia de usuario, el uso de Git y la publicación. Cada criterio representa 1.0 punto; el resultado final se obtiene al sumar los cinco criterios.

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | Puntaje |
| :--- | :--- | :--- | :--- | :---: |
| **1. Estructura y código React** | JSX limpio, estructura semántica y contenido personalizado. Comprende la organización básica del proyecto. | Interfaz funcional con algunos problemas de estructura o contenido. | Mantiene gran parte de la plantilla de Vite o presenta errores importantes. | **/1.0** |
| **2. Diseño visual y composición** | Jerarquía clara, buena tipografía, color, composición y tratamiento de imágenes. | Diseño funcional, pero con inconsistencias visuales o problemas de proporción. | Composición desorganizada, ilegible o incompleta. | **/1.0** |
| **3. Experiencia de usuario y accesibilidad** | La interfaz responde a una audiencia identificada, tiene contenido comprensible, buen contraste y adaptación móvil. | Identifica al usuario, pero presenta dificultades de legibilidad, adaptación o accesibilidad. | No existe una intención clara de diseño orientada al usuario. | **/1.0** |
| **4. Git y GitHub** | Repositorio organizado, al menos dos commits descriptivos y uso correcto de Git desde terminal. | Repositorio funcional con historial limitado o poco descriptivo. | Subida manual o repositorio incompleto. | **/1.0** |
| **5. Publicación y funcionamiento** | Vercel publica la última versión correctamente y todos los recursos funcionan. | Publicación disponible con algunos problemas menores. | No existe publicación funcional o el despliegue presenta errores. | **/1.0** |
| **TOTAL** | | | | **/5.0** |

> **Importante:** la evaluación considera tanto el resultado visual como la calidad del código, las decisiones de diseño y el proceso de desarrollo.

---

### Fundamentos de aprendizaje

Al finalizar esta clase, el estudiante estará en capacidad de:

1. Comprender el entorno de desarrollo frontend y el papel de React en la construcción de interfaces.
2. Configurar un proyecto utilizando Node.js, npm y Vite.
3. Identificar la estructura básica de una aplicación React y comprender el funcionamiento de JSX.
4. Construir una primera interfaz web aplicando principios de jerarquía visual, semántica y experiencia de usuario.
5. Comprender el flujo básico de control de versiones con Git y GitHub.
6. Publicar una aplicación web mediante Vercel.

---

## Dinámica de clase: "Mi Primera Experiencia Digital con React"

### Cronograma de la sesión

- **Duración:** 3 a 4 horas.

| Bloque | Actividad | Tiempo |
| :---: | :--- | :---: |
| **01** | Introducción al desarrollo web moderno y React | 30 min |
| **02** | Configuración del entorno y anatomía del proyecto | 40 min |
| **03** | Diseño y construcción de la primera interfaz | 75 min |
| **04** | GitHub y publicación en Vercel | 25 min |
| **05** | Revisión, pruebas y retroalimentación | 20 min |

> La hora adicional, cuando esté disponible, se utilizará para debugging, profundización y pruebas de usabilidad.

---

## Fundamentos teóricos de la semana

### Del diseño al desarrollo web

### ¿Qué es el desarrollo frontend?

El desarrollo frontend comprende la construcción de la parte de una aplicación con la que interactúa directamente el usuario. Se apoya principalmente en tres tecnologías:

- **HTML:** estructura y significado del contenido.
- **CSS:** presentación visual y adaptación a diferentes pantallas.
- **JavaScript:** lógica y comportamiento de la interfaz.

React permite organizar la interfaz mediante componentes y describir cómo debe representarse según los datos disponibles.

### ¿Por qué trabajar con React?

React facilita:

- La creación de componentes reutilizables.
- La composición de interfaces.
- La separación de responsabilidades.
- La actualización de interfaces a partir de datos y estados.
- La organización de proyectos que evolucionan y crecen.

React no reemplaza HTML, CSS ni JavaScript. Se apoya en ellos.

### ¿Qué es Vite?

Vite es una herramienta de desarrollo frontend que permite iniciar proyectos, ejecutar un servidor local y generar una versión optimizada para producción. En esta asignatura utilizaremos Vite como entorno de desarrollo para React.

---

### Fundamentos de diseño y experiencia de usuario

Antes de escribir código debemos comprender qué estamos construyendo.

### Diseño centrado en el usuario

Una interfaz debe facilitar que una persona encuentre información, comprenda su contenido y realice las acciones que necesita. En esta primera actividad trabajaremos cinco principios:

1. **Jerarquía visual:** destacar la información más importante.
2. **Consistencia:** mantener criterios visuales comunes.
3. **Legibilidad:** facilitar la lectura del contenido.
4. **Accesibilidad:** evitar barreras de interacción y comprensión.
5. **Diseño responsive:** adaptar la interfaz a diferentes dispositivos.

### Ejercicio de observación

Antes de comenzar la implementación, analiza dos interfaces web y responde:

- ¿Qué elemento llama primero la atención?
- ¿Cómo está organizada la información?
- ¿Es fácil identificar el propósito de la página?
- ¿Qué problemas de usabilidad encuentras?
- ¿Qué mejorarías?

---

## Guía paso a paso

### Puntos de control

| Momento | Comprueba que... |
| :--- | :--- |
| Después de crear el proyecto | Vite inicia y puedes abrir la aplicación en el navegador. |
| Después de construir la interfaz | El contenido propio aparece, la imagen tiene `alt` y el diseño se adapta a móvil. |
| Antes de publicar | El título, favicon, idioma, repositorio y despliegue están configurados. |

### Construyendo la primera aplicación

### Paso 1. Verificar las herramientas

```bash
node -v
npm -v
git --version
```

Verifica que las versiones sean compatibles con la versión de Vite utilizada.

### Paso 2. Crear el proyecto

```bash
npm create vite@latest clase01-react -- --template react
cd clase01-react
npm install
npm run dev
```

Abre la dirección local que muestra la terminal.

### Paso 3. Comprender la estructura del proyecto

```text
clase01-react/
├── node_modules/
├── public/
│   └── favicon.png
├── src/
│   ├── assets/
│   ├── App.css
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── .gitignore
├── index.html
└── package.json
```

Identifica la responsabilidad de cada archivo y carpeta:

- `index.html`: documento HTML inicial.
- `main.jsx`: punto de entrada de React.
- `App.jsx`: componente principal.
- `App.css`: estilos de la interfaz.
- `index.css`: estilos globales.
- `public/`: recursos estáticos.
- `src/assets/`: recursos importados desde el código.
- `package.json`: dependencias y scripts.

### Paso 4. Comprender JSX

JSX permite escribir estructuras similares a HTML dentro de JavaScript.

```jsx
function App() {
  return (
    <main>
      <h1>Mi primera aplicación React</h1>
      <p>Estoy construyendo mi primera experiencia digital.</p>
    </main>
  )
}

export default App
```

Identifica:

- Declaración del componente.
- Estructura de retorno.
- Elementos JSX.
- Uso de `className`.
- Exportación del componente.

### Paso 5. Construir la interfaz

Crea una tarjeta o landing page utilizando:

- Un título principal.
- Un subtítulo.
- Una imagen.
- Una descripción.
- Una estructura visual coherente.

```jsx
import './App.css'
import portada from './assets/portada.jpg'

function App() {
  return (
    <main className="card">
      <span className="badge">Mi proyecto</span>

      <h1>Tu nombre o nombre de tu perfil</h1>

      <p className="subtitle">
        Categoría o frase representativa
      </p>

      <img
        src={portada}
        alt="Descripción de la imagen"
        className="card-image"
      />

      <p className="description">
        Descripción de tu propuesta digital.
      </p>
    </main>
  )
}

export default App
```

### Paso 6. Estilizar con CSS

Trabaja con:

- Tipografía.
- Colores.
- Espaciado.
- Bordes.
- Imágenes.
- Ancho máximo.
- Adaptación responsive.

Conserva `index.css` para los estilos globales y utiliza `App.css` para los estilos específicos de la interfaz.

### Paso 7. Personalizar metadatos y favicon

Modifica el título de la página y el ícono en `index.html`. Comprende la diferencia entre el contenido de la aplicación React y el documento HTML que la contiene.

### Paso 8. Publicar el proyecto

Inicializa Git, crea commits descriptivos, conecta el repositorio de GitHub y despliega en Vercel.

```bash
git init
git status
git add .
git commit -m "feat: crear primera interfaz con React"
```

Después de crear el repositorio remoto:

```bash
git branch -M main
git remote add origin URL_DE_TU_REPOSITORIO
git push -u origin main
```

Conecta el repositorio a Vercel y comprueba el resultado.

---

### Fundamentos de visibilidad web: SEO y GEO

### SEO — Search Engine Optimization

Conjunto de prácticas que facilitan que los motores de búsqueda comprendan, rastreen e indexen el contenido de una página. En esta clase revisaremos:

- Etiqueta `title`.
- Meta `description`.
- Encabezados semánticos.
- Texto alternativo de imágenes.
- Idioma del documento.
- Rendimiento y adaptación móvil.

### GEO — Generative Engine Optimization

Concepto relacionado con la estructuración y claridad de los contenidos para facilitar su comprensión por sistemas de búsqueda y respuesta basados en inteligencia artificial. Lo abordaremos como contexto complementario, sin asumir que una práctica específica garantiza que una página sea citada por estos sistemas.

---

## Otras alternativas técnicas y retos opcionales

### Herramientas
- Node.js
- Visual Studio Code
- Vite
- React
- Git
- GitHub
- Vercel

### Documentación para profundizar
- React — Quick Start
- Vite — Getting Started
- MDN — HTML
- MDN — CSS
- GitHub — Git Handbook
- WCAG — W3C

## Checklist de verificación y solución rápida de errores

### Checklist antes de entregar

Antes de enviar tu trabajo, verifica:

### Desarrollo
- [ ] La aplicación funciona con `npm run dev`.
- [ ] Comprendo la función de `App.jsx` y `main.jsx`.
- [ ] Eliminé el contenido de demostración de Vite.
- [ ] La imagen carga correctamente.
- [ ] No tengo errores importantes en la consola.

### Diseño y UX
- [ ] La interfaz tiene una jerarquía visual clara.
- [ ] El contenido corresponde a una audiencia definida.
- [ ] La tipografía y los colores son legibles.
- [ ] La interfaz se adapta a escritorio y móvil.
- [ ] Las imágenes tienen texto alternativo.

### Publicación
- [ ] Tengo un repositorio público en GitHub.
- [ ] Tengo al menos dos commits descriptivos.
- [ ] No subí `node_modules`.
- [ ] Tengo una URL funcional en Vercel.
- [ ] La versión publicada corresponde a mis últimos cambios.

### Entrega
- [ ] Enlace al repositorio.
- [ ] Enlace a Vercel.
- [ ] Captura de escritorio.
- [ ] Captura móvil.
- [ ] Justificación de diseño y usuario.

### Prueba de aceptación antes de entregar

1. Ejecuta `npm run dev` y comprueba que la página carga sin errores.
2. Revisa la interfaz en una ventana móvil y otra de escritorio; no debe aparecer desplazamiento horizontal involuntario.
3. Comprueba que el contenido, la imagen, el título de pestaña y el favicon sean propios del proyecto.
4. Abre la URL de Vercel y verifica que muestre la misma versión que el repositorio.

### Errores frecuentes

| Error | Posible causa | Solución |
| :--- | :--- | :--- |
| `npm run dev` no inicia | Node.js o npm no están instalados o configurados | Ejecutar `node -v`, `npm -v` y volver a instalar las dependencias con `npm install`. |
| Aparece la plantilla de Vite | No se reemplazó `App.jsx` o no se guardaron los cambios | Personalizar el componente y eliminar los archivos o textos de demostración. |
| La imagen no carga | La ruta no coincide con `public/` o `src/assets/` | Verificar la ubicación del archivo y usar una ruta compatible con Vite. |
| El título o favicon no cambian | Los metadatos no se actualizaron en `index.html` | Modificar `<title>`, `<link rel="icon">` y limpiar la caché del navegador. |
| El despliegue muestra una versión antigua | Vercel no recibió el último `git push` | Confirmar el commit en GitHub y volver a desplegar o esperar el despliegue automático. |
| `node_modules/` aparece en Git | Falta o está mal configurado `.gitignore` | Agregar `node_modules/` y retirar archivos rastreados con los comandos de Git correspondientes. |

---

## Recursos y documentación

- React: https://react.dev/
- Vite: https://vite.dev/
- MDN Web Docs: https://developer.mozilla.org/
- Git: https://git-scm.com/doc
- GitHub Docs: https://docs.github.com/
- Vercel Docs: https://vercel.com/docs
- WCAG: https://www.w3.org/WAI/standards-guidelines/wcag/

## Ejemplos en la industria

- Portafolios profesionales: comunican identidad y trabajos mediante una jerarquía sencilla.
- Sitios de cafés o restaurantes: destacan información esencial como nombre, ubicación y menú.
- Plataformas audiovisuales: usan categorías y tarjetas visuales para facilitar la exploración.
- Perfil de personaje o producto: presenta una imagen principal, datos clave y una descripción breve.

## Reflexión final

Responde:

1. ¿Qué aprendiste sobre el flujo completo desde el código hasta una URL pública?
2. ¿Qué decisión de diseño mejora más la comprensión de tu interfaz?
3. ¿Qué parte del proyecto fue más difícil de configurar?
4. ¿Qué cambiarías después de probar la aplicación en móvil y escritorio?