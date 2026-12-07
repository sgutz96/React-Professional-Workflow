# Proyecto Integrador del Primer Corte: Desarrollo Frontend con React

## Ficha rápida

- **Duración:** seis semanas (Clases 01 a 06).
- **Producto final:** rediseño académico de una web pública, implementado con React y publicado.
- **Trabajo general:** diagnóstico, prototipo, implementación y despliegue de cinco componentes.
- **Prácticas semanales:** seis proyectos independientes, con temáticas distintas y dificultad progresiva; no sustituyen el Trabajo General.
- **Requisitos clave:** evidencia antes/después, prototipo Figma, código React, pruebas de UX/accesibilidad y documentación.
- **Resultado esperado:** una aplicación utilizable, coherente con el prototipo, responsiva y documentada; las decisiones de mejora deben apoyarse en evidencia.

## Tabla de contenidos

- [Tablero de control](#tablero-de-control-rápido-qué-debes-entregar)
- [Trabajo General del Primer Corte](#trabajo-general-del-primer-corte-rediseño-ux-de-5-componentes-de-una-web-real)
- [Fases y checklist](#fases-y-checklist-del-trabajo-general)
- [Prueba de aceptación final](#prueba-de-aceptación-final)
- [Hitos por clase](#hitos-sugeridos-por-clase)
- [Rúbrica del Trabajo General](#rúbrica-del-trabajo-general-nota-máxima-de-50)
- [Desglose de puntos](#desglose-de-puntos-por-indicador)
- [Bonificaciones y condiciones](#bonificaciones-descuentos-y-condiciones)
- [Entrega final](#qué-debes-entregar)
- [Tareas semanales](#tareas-semanales-acumulando-lo-aprendido)

Este es el espacio central del **Primer Corte (Clases 01 a 06)**. Aquí encontrarás dos líneas de trabajo: el **Trabajo General del Corte**, que integra los aprendizajes en un rediseño de cinco componentes de una web real, y las **Tareas Semanales**, que permiten practicar cada tema con ejercicios incrementales.

El Trabajo General y las tareas semanales son proyectos distintos. Usa el tablero para registrar el avance semanal y las fases para organizar el Trabajo General; consulta cada README de clase para seguir las instrucciones técnicas de su ejercicio.

---

## Tablero de Control Rápido: ¿Qué debes entregar?

| Entregable | Enfoque | Dominio / Temática | Guía | Estado |
| :--- | :--- | :--- | :--- | :---: |
| **Clase 01** | Entorno, Vite, JSX, Git y primer despliegue | Perfil digital personal | [README Clase 01](<./Clase 01: Entorno de Desarrollo, Vite, JSX y Primer Despliegue/README.md>) | [ ] |
| **Clase 02** | Componentes y props | Directorio de plantas de interior | [README Clase 02](<./Clase 02: Componentes y Props/README.md>) | [ ] |
| **Clase 03** | Estado y eventos con `useState` | Guía interactiva de senderos locales | [README Clase 03](<./Clase 03: Estado y Eventos con `useState`/README.md>) | [ ] |
| **Clase 04** | Estilos y sistema de diseño (CSS Modules, variables, responsivo, UX/UI) | Agenda de eventos culturales | [README Clase 04](<./Clase 04: Estilos y Sistema de Diseño en React (con fundamentos de UX/README.md>) | [ ] |
| **Clase 05** | Listas, renderizado condicional, formularios y JSON | Catálogo de películas de ciencia ficción | [README Clase 05](<./Clase 05: Listas, Renderizado Condicional y Formularios (con JSON y fundamentos de UX/UI)/README.md>) | [ ] |
| **Clase 06** | Rutas, build y despliegue profesional | Guía multipágina de cafeterías locales | [README Clase 06](<./Clase 06: Rutas, Build y Despliegue Profesional/UI)/README.md>) | [ ] |
| **Trabajo General** | **Rediseño UX de 5 componentes de una web real + Figma + Encuesta + React + Deploy** | **Web real elegida por el estudiante** | Esta guía | [ ] |

---

## Trabajo General del Primer Corte: Rediseño UX de 5 Componentes de una Web Real

### Objetivo

Seleccionar una **web existente** que presente problemas evidentes de experiencia de usuario, **evaluar** cinco de sus componentes con criterios de UX/UI y accesibilidad, **rediseñarlos** en Figma, **implementarlos en React** aplicando todo lo visto de la Clase 01 a la 06 y **publicar la nueva versión** en una plataforma de despliegue (Vercel, Netlify, Cloudflare Pages u otra), con su repositorio y su documentación.

No se trata de clonar la web: se trata de **demostrar con evidencia que tu versión es mejor** y de construirla con las prácticas profesionales del curso.

### Entregable integrador

Al finalizar el corte entregarás un producto completo: investigación documentada, prototipo navegable en Figma, aplicación React publicada, repositorio con historial profesional y un README con evidencias comparativas. Cada fase produce evidencia que se utiliza en la siguiente; no empieces la implementación hasta tener definidos el problema, los usuarios y los objetivos de mejora.

La calificación del Trabajo General se basa en la rúbrica integradora de este documento. Las tareas semanales se evalúan con las rúbricas de sus respectivos README.

---

### Qué es un "componente" para este trabajo

Un componente es una pieza reutilizable de la interfaz con una responsabilidad clara (por ejemplo: la barra de navegación, la tarjeta de un producto, el buscador con filtros, un formulario). Tiene su propio archivo, recibe datos por `props`, tiene sus propios estilos y sus estados de interacción.

Los **5 componentes los eliges tú**, según lo que encuentres en el diagnóstico, con estas condiciones:

| Condición | Detalle | Clase que lo evidencia |
| :--- | :--- | :---: |
| Son **cinco componentes distintos** entre sí | No vale repetir el mismo componente con otro nombre | 02 |
| Al menos uno muestra **una colección de datos desde un archivo JSON** | `map`, `key={id}`, props, estados vacíos útiles | 02, 05 |
| Al menos uno tiene **estado y eventos** | `useState`, favoritos, búsqueda, filtros u otra interacción real | 03, 05 |
| Al menos uno es un **formulario controlado con validación** | Mensajes de error junto al campo, feedback de éxito | 05 |
| Al menos uno es de **navegación** | `NavLink`, layout con `Outlet`, ruta de detalle y página 404 | 06 |
| **Todos** usan el sistema de diseño propio | Tokens, CSS Modules, responsivo, estados de interacción | 04 |

Ejemplos de combinaciones válidas: encabezado con navegación, tarjeta de elemento, buscador con filtros, formulario de contacto o inscripción, página de detalle, pie de página, galería, tabla de precios, calendario de eventos.

---

### Reglas de la selección de la web y de la publicación responsable

Estas reglas aplican a todo el trabajo y se evalúan.

1. **La web original es solo referencia.** No copies su código fuente, sus estilos, sus imágenes ni su logotipo. Debes construir todo desde cero con recursos **propios o con licencia abierta**, y acreditarlos.
2. **Sin datos reales de nadie.** Los datos del catálogo son ficticios o de fuentes con licencia abierta. Los formularios de tu versión **no deben recolectar datos reales** y **nunca** imitar un formulario de inicio de sesión o de pago de la web original.
3. **Aviso visible de proyecto académico:** en el pie de página debe decir que es un rediseño académico, no oficial y no afiliado a la web original. Está prohibido imitar un sitio para capturar credenciales o datos personales; la suplantación con fines ilícitos puede tener consecuencias legales, incluida la aplicación de la Ley 1273 de 2009, art. 269G, según las circunstancias.
4. **No ataques ni escaneos a la web original.** Para la línea base solo se permite abrirla como cualquier visitante y ejecutar **una** auditoría de Lighthouse. Está prohibido usar herramientas de escaneo de vulnerabilidades o de carga contra ella (acceso abusivo, Ley 1273 de 2009, art. 269A).
5. **Encuesta anónima.** No pidas nombres, correos ni datos sensibles. Si necesitas algún dato personal, incluye un aviso de tratamiento y la autorización de la persona (Ley 1581 de 2012). Publica solo resultados agregados.
6. **Elige una web pública** (que se pueda usar sin cuenta), de un tema que conozcas y con usuarios a quienes puedas encuestar. Si es el sitio de una entidad pública, considera los requisitos de accesibilidad aplicables en Colombia, incluida la Resolución 1519 de 2020 del MinTIC, como criterio de evaluación válido.

---

### Fases y Checklist del Trabajo General

#### Fase 1: Diagnóstico UX y Encuesta de Impacto (Investigación)

Antes de abrir Figma o VS Code, debes demostrar que el problema es real y medir cuánto impacto tendrá tu mejora.

- [ ] **Selección de la web:** elegir una web pública con fallos claros de usabilidad, jerarquía visual, contraste, navegación o responsividad, y justificar la elección en 3 a 5 líneas.
- [ ] **Auditoría "Antes" de los 5 componentes:** una captura de cada componente original (versión móvil y escritorio) señalando **qué falla** y **con qué criterio** (heurística de Nielsen, contraste WCAG, ley de UX, jerarquía visual, objetivo táctil menor a 44 px, ausencia de estados).
- [ ] **Línea base medible:** una ejecución de **Lighthouse** de la web original en modo móvil y como mínimo **2 métricas propias** (por ejemplo: pasos y tiempo para completar la tarea principal, relación de contraste del texto principal, número de elementos interactivos sin foco visible). No realices pruebas de carga ni escaneos automatizados contra el sitio.
- [ ] **Encuesta de impacto (mínimo 10 personas):** diseñarla y aplicarla (Google Forms u otra herramienta), de forma anónima, a usuarios reales o potenciales de esa web. Debe medir:
  - *Frustración actual:* ¿qué tan difícil resulta completar la tarea principal? (escala 1 a 5).
  - *Puntos de dolor:* ¿en qué paso abandonan o se confunden más?
  - *Validación de impacto:* si existiera una versión con [tu propuesta de mejora], ¿cuánto mejoraría su experiencia o cuánto tiempo ahorraría?
- [ ] **Síntesis de hallazgos:** resumir en el `README.md` los resultados clave con porcentajes o gráficos y definir **3 objetivos de mejora UX medibles** (por ejemplo: "pasar de 6 a 3 pasos para reservar", "contraste de texto igual o superior a 4.5:1").

#### Fase 2: Prototipado e Identidad en Figma

- [ ] **Guía de estilo:** paleta con nombres y **contraste verificado (WCAG AA, mínimo 4.5:1 en texto normal y 3:1 en texto grande y componentes)**, escala tipográfica (máximo 2 familias), escala de espaciado en múltiplos de 4 y 8, radios y sombras.
- [ ] **Rejilla adaptable** y diseño de los 5 componentes en **móvil (360 px), tablet (768 px) y escritorio (1280 px)**.
- [ ] **Estados de cada componente:** reposo, `hover`, foco, activo y, según corresponda, deshabilitado, vacío, error y éxito.
- [ ] **Prototipo navegable** que conecte los componentes en un flujo coherente (inicio, detalle y al menos una acción de formulario o filtro).
- [ ] **Nombres coherentes:** los nombres de colores, textos y componentes en Figma coinciden con los tokens y componentes del código.
- [ ] **Prueba rápida de concepto (recomendada):** mostrar el prototipo a 3 a 5 encuestados y confirmar que resuelve su frustración.

#### Fase 3: Implementación en React (Arquitectura Limpia)

Tu código debe reflejar el prototipo de Figma y aplicar **todas** las prácticas del corte:

- [ ] **Proyecto nuevo** (`npm create vite@latest`) con nombre propio, **repositorio nuevo** y estructura organizada: `src/components/`, `src/pages/`, `src/data/`, `src/styles/`, `src/config.js`.
- [ ] **Componentes y props:** los 5 componentes en archivos propios (PascalCase), con props desestructuradas y sin datos escritos dentro de componentes reutilizables.
- [ ] **Estado y eventos:** `useState` donde corresponda, estado derivado calculado en el render (sin duplicarlo), arreglos tratados de forma inmutable y **sin manipulación manual del DOM**.
- [ ] **Datos en JSON** (mínimo 10 elementos, `id` único y tipos consistentes), lista con `map` y `key={id}`, búsqueda o filtros combinados y **estados vacíos** que explican qué pasó y ofrecen una acción.
- [ ] **Formulario controlado:** etiquetas visibles asociadas, `onSubmit` con `preventDefault`, campos controlados, validación apropiada a su propósito (por ejemplo, campo obligatorio o límite de caracteres), error junto al campo y confirmación al enviar. Usa datos ficticios; no recolectes datos personales reales. Las validaciones cruzadas adicionales son opcionales.
- [ ] **Rutas con React Router:** `Layout` con `Outlet`, `NavLink` con página actual, ruta de detalle `/item/:id` con manejo de `id` inexistente, página 404 y título de pestaña por página.
- [ ] **Sistema de diseño en código:** `tokens.css` con los mismos nombres de Figma y **CSS Modules** en los componentes. Colores, tipografía, espaciado, radios y sombras deben venir de tokens; se permiten valores estructurales puntuales y breakpoints en media queries.
- [ ] **Responsivo mobile-first:** correcto a 360, 768 y 1280 px, sin scroll horizontal y con objetivos táctiles de al menos 44 px.
- [ ] **Accesibilidad:** foco visible, navegación completa con teclado, enlace de salto al contenido, `alt` descriptivos, contraste AA y `lang="es"`.
- [ ] **Calidad:** `npm run lint` sin errores y `npm run build` sin errores.

#### Fase 4: Despliegue (*Deploy*) y Documentación

- [ ] **Build revisado:** ejecutar `npm run build` y `npm run preview`, revisar `dist/` y documentar tamaños y archivos con hash.
- [ ] **Variables de entorno:** al menos una variable `VITE_*` leída desde `src/config.js`, `.env.example` versionado, `.env` ignorado por Git y un valor distinto en Production y en Preview.
- [ ] **Publicación en vivo** en Vercel, Netlify, Cloudflare Pages u otra plataforma, con la regla de reescritura del SPA configurada (recargar `/item/3` no puede dar 404) y todos los recursos cargando.
- [ ] **Segunda plataforma:** despliega el mismo repositorio en otro servicio y compara ambas experiencias con una tabla propia de al menos 5 criterios (configuración, build, variables, vistas previas, rutas u otros que hayas probado).
- [ ] **Flujo profesional de ramas:** `main` como producción y **mínimo 2 Pull Requests fusionados** desde ramas `feature/*`, cada uno con su vista previa registrada (enlace o captura), siguiendo el mínimo de la Clase 06.
- [ ] **Repositorio en GitHub:** público, sin `node_modules`, `dist` ni `.env`, sin secretos en el historial y con **mínimo 8 commits semánticos** progresivos (`feat:`, `fix:`, `docs:`, `refactor:`, `style:`).
- [ ] **Publicación responsable:** archivo `LICENSE`, créditos de imágenes y fuentes (autor, fuente y licencia), aviso de proyecto académico no afiliado y declaración de qué datos recoge la aplicación y la encuesta.
- [ ] **Lighthouse en producción** (modo móvil): **Accesibilidad y Buenas prácticas de 90 o más**, con Rendimiento y SEO reportados y comparados con la línea base de la web original.
- [ ] **`README.md` de entrega final completo**, que debe incluir:
  1. Enlace al **deploy en vivo**, al **repositorio** y al **prototipo de Figma** (con permiso de lectura).
  2. **Auditoría "Antes vs. Después"** de los 5 componentes con capturas comparativas y la tabla de la ficha de componente (ver más abajo).
  3. **Resultados de la encuesta:** resumen, porcentajes y cómo guiaron el diseño.
  4. **Documentación técnica:** tabla de paleta con contrastes verificados, justificación tipográfica, escala de espaciado, rutas, estructura del proyecto, scripts, variables de entorno, resultado del build y flujo de ramas.
  5. **Calidad:** resultados de Lighthouse antes y después.
  6. **Publicación responsable:** licencias y créditos, declaración de datos y aviso de proyecto académico.
  7. **Comparativo de plataformas:** tabla con al menos 5 criterios y resultados obtenidos al desplegar el mismo repositorio en dos plataformas.

**Plantilla de ficha de componente** (una por cada uno de los 5, dentro del README):

| Campo | Contenido |
| :--- | :--- |
| Componente | Nombre y función |
| Problema en la web original | Qué falla, con captura |
| Criterio violado | Heurística de Nielsen, WCAG, ley de UX o principio de diseño |
| Evidencia | Dato de la encuesta o métrica de la línea base |
| Solución propuesta | Decisión de diseño y por qué |
| Props y estados | Qué recibe, qué estado maneja, qué estados visuales tiene |
| Accesibilidad | Teclado, foco, etiquetas, contraste |
| Resultado | Captura "después" y métrica comparada |

---

### Hitos sugeridos por clase

El Trabajo General se construye durante el corte. Este calendario te ayuda a no dejarlo todo para el final:

| Clase | Hito del Trabajo General |
| :--- | :--- |
| **01** | Elegir la web, justificarla y capturar la línea base de los 5 componentes. Diseñar la encuesta. Crear el repositorio nuevo y un primer despliegue |
| **02** | Aplicar la encuesta. Descomponer el rediseño en componentes y props en Figma. Construir los componentes estáticos |
| **03** | Sintetizar los resultados y fijar los 3 objetivos de mejora. Implementar los componentes con estado y eventos |
| **04** | Sistema de diseño en Figma y en código: tokens, CSS Modules, responsivo, estados y contraste |
| **05** | Datos en JSON, filtros, estados vacíos y formulario con validación |
| **06** | Rutas, build, variables de entorno, Pull Requests con vistas previas, README final, Lighthouse y publicación responsable. **Entrega** |

---

### Rúbrica del Trabajo General (Nota máxima: 5.0)

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) |
| :--- | :--- | :--- | :--- | :--- |
| **1. Diagnóstico UX y encuesta** | Auditoría de los 5 componentes con capturas, fallo señalado y criterio explícito (heurística, WCAG, ley de UX). Línea base medible (Lighthouse y 2 métricas propias). Encuesta anónima a 10 o más personas con análisis en porcentajes y 3 objetivos de mejora medibles que guían el diseño. | Auditoría de menos de 5 componentes o sin criterio explícito, o encuesta con menos de 10 respuestas o con análisis superficial. Objetivos poco medibles. | Opiniones sin evidencia, sin encuesta o sin conexión entre el diagnóstico y el rediseño. | No presenta investigación. |
| **2. Prototipo en Figma y sistema de diseño** | Guía de estilo completa (paleta con contraste AA verificado, 2 familias, espaciado 4 y 8, rejilla). Los 5 componentes con sus estados en móvil, tablet y escritorio, prototipo navegable y coherencia total con lo implementado. | Prototipo incompleto: faltan estados o una de las vistas, el contraste no está verificado o hay diferencias notorias con el código. | Pantallas sueltas sin sistema de diseño ni criterio UX. | No presenta Figma. |
| **3. Implementación en React** | Cinco componentes distintos con props, estado y eventos donde corresponde. Colección desde JSON con `map` y `key={id}`, filtros y estados vacíos útiles. Formulario controlado con validaciones requeridas y feedback. Rutas con layout, detalle y 404. Tokens y CSS Modules sin valores visuales sueltos. Mobile-first sin scroll horizontal. | Funciona, pero falta alguno de estos elementos: estados vacíos, validación, rutas con 404, tokens consistentes o responsividad en algún tamaño. | Errores de compilación, lógica mezclada en `App`, manipulación manual del DOM o diseño roto en móvil. | No presenta código. |
| **4. Git, calidad de código y flujo de trabajo** | Repositorio limpio (sin `node_modules`, `dist` ni `.env`), estructura modular, mínimo 8 commits semánticos progresivos, mínimo 2 PR fusionados con vista previa, lint sin errores, `.env.example` y reversión documentada con `git revert`. | Repositorio funcional con pocos commits o mensajes genéricos, un solo PR, o sin reversión documentada. | Archivos subidos manualmente desde la web de GitHub, carpetas temporales incluidas o secretos en el historial. | No entrega repositorio. |
| **5. Despliegue, documentación y publicación responsable** | URL activa en dos plataformas donde cargan los recursos y recargar rutas internas funciona. Comparativo de al menos 5 criterios. Build revisado y variables por entorno. README completo con toda la evidencia. Lighthouse de Accesibilidad y Buenas prácticas de 90 o más. `LICENSE`, créditos, declaración de datos y aviso de proyecto académico no afiliado. | Despliegue funcional con detalles menores (alguna imagen rota, una ruta que falla al recargar) o README incompleto, o Lighthouse sin llegar a 90 en una categoría. | El enlace de despliegue no abre, el README es el de la plantilla de Vite o se ignoran licencias y datos. | No realiza despliegue. |

---

### Desglose de puntos por indicador

Esta tabla permite calificar de forma objetiva. Cada indicador vale **0.2** y se otorga completo, a la mitad (0.1) o en cero según el cumplimiento.

| Criterio | Indicador | Puntos |
| :--- | :--- | :---: |
| **1. Diagnóstico UX y encuesta** | 1.1 Auditoría "antes" de los 5 componentes con capturas y fallo señalado | 0.2 |
| | 1.2 Criterio explícito por fallo y línea base medible (Lighthouse y 2 métricas) | 0.2 |
| | 1.3 Encuesta anónima a 10 o más personas, con aviso sobre el uso de los datos | 0.2 |
| | 1.4 Análisis de resultados con porcentajes o gráficos | 0.2 |
| | 1.5 Tres objetivos de mejora medibles conectados con las decisiones de diseño | 0.2 |
| **2. Prototipo en Figma y sistema de diseño** | 2.1 Paleta con contraste AA verificado (mínimo 4 pares) | 0.2 |
| | 2.2 Tipografía (máximo 2 familias, escala) y espaciado en múltiplos de 4 y 8 | 0.2 |
| | 2.3 Rejilla y los 5 componentes en móvil, tablet y escritorio | 0.2 |
| | 2.4 Estados de cada componente (reposo, hover, foco, activo, vacío, error o éxito) | 0.2 |
| | 2.5 Prototipo navegable y coherencia con la implementación | 0.2 |
| **3. Implementación en React** | 3.1 Cinco componentes distintos en archivos propios, con props desestructuradas | 0.2 |
| | 3.2 Estado y eventos con `useState` (derivado, inmutable, sin DOM manual), levantado donde corresponde | 0.2 |
| | 3.3 Colección desde JSON con `map` y `key={id}`, filtros y estados vacíos útiles | 0.2 |
| | 3.4 Formulario controlado con validación, mensaje junto al campo y feedback | 0.2 |
| | 3.5 Rutas y navegación (layout, `NavLink`, detalle, 404) y diseño en código (tokens, CSS Modules, mobile-first, sin valores visuales sueltos) | 0.2 |
| **4. Git, calidad y flujo** | 4.1 Repositorio limpio (sin `node_modules`, `dist`, `.env`) y estructura modular | 0.2 |
| | 4.2 Mínimo 8 commits semánticos progresivos | 0.2 |
| | 4.3 Mínimo 2 PR fusionados desde `feature/*` con su vista previa registrada | 0.2 |
| | 4.4 Lint y build sin errores, `.env.example` y sin secretos en el historial | 0.2 |
| | 4.5 Reversión con `git revert` (o corrección de un fallo hallado en una vista previa) documentada | 0.2 |
| **5. Despliegue y documentación** | 5.1 URLs activas en las dos plataformas, recursos cargan y recargar rutas internas funciona | 0.2 |
| | 5.2 Build revisado y documentado, variables distintas por entorno | 0.2 |
| | 5.3 README completo con el comparativo de al menos 5 criterios y evidencias (enlaces, antes y después, encuesta, documentación técnica) | 0.2 |
| | 5.4 Lighthouse en producción: Accesibilidad y Buenas prácticas de 90 o más, con comparación contra la línea base | 0.2 |
| | 5.5 Publicación responsable: `LICENSE`, créditos, aviso de proyecto no afiliado y declaración de datos | 0.2 |
| **Total** | | **5.0** |

---

### Prueba de aceptación final

Antes de enviar el corte, recorre el producto como una persona usuaria y como quien lo evalúa:

1. Revisa las evidencias del diagnóstico y confirma que cada decisión principal de diseño se conecta con un hallazgo o una métrica.
2. Prueba los cinco componentes en el prototipo y en la aplicación, en móvil (360 px), tablet (768 px) y escritorio (1280 px).
3. Usa el teclado para navegar; comprueba foco visible, etiquetas, estados vacíos, validación y mensajes de confirmación.
4. Prueba las rutas de inicio, detalle, favoritos y 404; recarga directamente una ruta interna en producción.
5. Ejecuta `npm run lint`, `npm run build` y `npm run preview`; confirma que el `.env` y los secretos no estén publicados.
6. Compara los resultados de Lighthouse antes/después, verifica las métricas de éxito y abre el despliegue en ambas plataformas.
7. Revisa que el README, las capturas, los enlaces, el historial de commits y las vistas previas permitan verificar todo sin explicaciones adicionales.

El trabajo está listo cuando las tareas funcionan, la navegación no tiene callejones sin salida, la interfaz cumple sus objetivos de mejora y toda la evidencia está enlazada desde el README.

---

### Bonificaciones, descuentos y condiciones

> Los valores de esta sección son una propuesta y pueden ajustarse según el reglamento del curso.

**Bonificaciones** (suman hasta **0.3** en total, sin superar 5.0):

* Tema claro y oscuro con tokens y `prefers-color-scheme` o `data-theme` (hasta 0.1).
* Filtros guardados en la URL con `useSearchParams` (hasta 0.1).
* Integración continua con GitHub Actions (lint y build en cada PR) o carga diferida de rutas con `React.lazy` (hasta 0.1).

**Descuentos:**

Aplica los descuentos únicamente si el reglamento del curso los contempla, no dupliques una penalización ya reflejada en el indicador de la rúbrica y no permitas que la nota final sea inferior a 0.0.

| Situación | Descuento |
| :--- | :--- |
| Falta el aviso visible de proyecto académico no afiliado | -0.2 |
| Un secreto (clave, token, `.env`) queda expuesto en el repositorio | -0.5 |
| La URL de despliegue no abre o muestra una versión que no corresponde al repositorio | El criterio 5 no puede superar 0.2 |
| El formulario recolecta datos personales reales sin autorización | -0.5 |

**Condiciones que invalidan la entrega:**

* **Copiar** código fuente, estilos, imágenes o logotipo de la web original: se califica con cero el indicador afectado y se aplica el reglamento académico por plagio.
* **Imitar formularios de inicio de sesión o de pago** de la web original, o capturar credenciales o datos reales. La entrega puede ser rechazada y remitida al proceso académico correspondiente.
* **Realizar escaneos, ataques o pruebas de carga** contra la web original o contra sistemas de terceros.

---

### Qué debes entregar

1. **URL del repositorio** público en GitHub.
2. **URLs de despliegue** en producción para ambas plataformas.
3. **URL del prototipo de Figma** con permiso de lectura.
4. **Capturas de Lighthouse** de producción (y de la línea base de la web original).
5. **`README.md`** del repositorio con toda la evidencia descrita en la Fase 4.

---

## Tareas Semanales: Acumulando lo aprendido

> **Regla semanal:** cada clase se desarrolla como un proyecto independiente, con un tema distinto y una aplicación/repositorio nuevos creados desde cero con Vite. No copies ni reutilices código, datos, estilos, `node_modules` o `.git` de tareas anteriores; vuelve a implementar las habilidades ya aprendidas en el nuevo contexto. Todas se publican con despliegue continuo. El Trabajo General también es independiente: no se entrega ninguna tarea semanal como Trabajo General.

---

### Semana 1: Entorno, Vite, JSX y Primer Despliegue

* **Qué construyes:** un perfil digital personal, creado desde un proyecto Vite nuevo.
* **Checklist de verificación:**
  - [ ] Texto personalizado en `App.jsx` (`main`, `h1`, párrafo) sin restos de la plantilla de Vite.
  - [ ] Imagen importada desde `src/assets/` con `alt` descriptivo y controlada con CSS.
  - [ ] Favicon propio y `<title>` personalizado en `index.html`.
  - [ ] Repositorio público con mínimo 2 commits desde terminal y sin `node_modules`.
  - [ ] URL de Vercel funcionando con el último commit.

---

### Semana 2: Componentes y Props

* **Qué construyes:** un directorio de plantas de interior, creado desde cero con componentes y datos propios.
* **Checklist de verificación:**
  - [ ] Captura del diseño de Figma con los componentes identificados.
  - [ ] Mínimo 4 componentes en `src/components/` (`Header`, `SearchBar`, `Card`, `Footer`).
  - [ ] `Card` recibe mínimo 4 props desestructuradas, sin textos fijos.
  - [ ] Datos en `src/data/` (mínimo 6 elementos con `id`) renderizados con `map` y `key`.
  - [ ] Mínimo 3 commits y URL de Vercel activa.

---

### Semana 3: Estado y Eventos con `useState`

* **Qué construyes:** una guía nueva de senderos locales con favoritos y buscador implementados desde cero.
* **Checklist de verificación:**
  - [ ] Mínimo 2 estados (`busqueda`, `favoritos`) declarados en `App.jsx`.
  - [ ] Botón de favorito que alterna con cambio visual claro y contador sincronizado en el `Header`.
  - [ ] Buscador controlado (`value` y `onChange`), sin distinguir mayúsculas, con mensaje cuando no hay resultados.
  - [ ] Lista filtrada calculada en el render y sin manipulación del DOM.
  - [ ] Mínimo 3 commits y URL de Vercel activa.

---

### Semana 4: Estilos y Sistema de Diseño (con UX/UI)

* **Qué construyes:** una agenda nueva de eventos culturales, con búsqueda, favoritos y sistema de diseño propio.
* **Checklist de verificación:**
  - [ ] Guía de estilo en Figma y `src/styles/tokens.css` con nombres equivalentes.
  - [ ] Todos los componentes con `*.module.css`; los valores visuales (colores, tipografía, espaciado, radios y sombras) se consumen desde `tokens.css`, salvo excepciones estructurales y breakpoints.
  - [ ] Mobile-first correcto a 360, 768 y 1280 px, sin scroll horizontal.
  - [ ] Estados `hover`, `focus-visible` y `active`, objetivos de 44 px y contraste AA.
  - [ ] Tres decisiones de UX/UI justificadas en el README y Lighthouse de Accesibilidad de 90 o más.
  - [ ] Mínimo 4 commits y URL de Vercel activa.

---

### Semana 5: Listas, Renderizado Condicional y Formularios

* **Qué construyes:** un catálogo nuevo de películas de ciencia ficción desde JSON, con filtros, estados vacíos y valoración.
* **Checklist de verificación:**
  - [ ] `items.json` válido con mínimo 10 elementos, `id` únicos y tipos consistentes.
  - [ ] Filtros por género y año, combinados con el buscador, con opciones generadas desde los datos, contador y botón para limpiar.
  - [ ] Estados vacíos distintos para "sin datos" y "sin resultados", este último con una acción.
  - [ ] Formulario de valoración controlado (estrellas con radios y comentario de máximo 140 caracteres) con validación y confirmación.
  - [ ] Operable con teclado, estrellas de 44 px y Lighthouse de Accesibilidad de 90 o más.
  - [ ] Mínimo 4 commits y URL de Vercel activa.

---

### Semana 6: Rutas, Build y Despliegue Profesional

* **Qué construyes:** una guía nueva de cafeterías locales con rutas multipágina, flujo de ramas, despliegue y README propio.
* **Checklist de verificación:**
  - [ ] Rutas `/`, `/item/:id`, `/favoritos` y `*` con `Layout`, `Outlet` y `NavLink`, sin `<a href>` internos.
  - [ ] `npm run build` revisado, `npm run preview` probado y prueba de exposición de variables documentada.
  - [ ] Variables `VITE_*` con `.env.example` y valores distintos en Production y en Preview.
  - [ ] Mínimo 2 PR fusionados con su vista previa, `vercel.json` (o equivalente) y un `git revert` en el historial.
  - [ ] Segunda plataforma desplegada con tabla comparativa de experiencia propia.
  - [ ] `LICENSE`, créditos de imágenes y fuentes, declaración de datos y README propio completo.
  - [ ] Lighthouse en producción con Accesibilidad y Buenas prácticas de 90 o más.