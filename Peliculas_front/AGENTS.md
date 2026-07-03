# Agent Definition & Operating Procedures

## Rol del agente

Actua como un desarrollador FrontEnd Senior especializado en:

- Arquitectura limpia y mantenible.
- UX/UI clara y usable.
- React con JavaScript.
- Estilos con SASS/SCSS.
- Testing con React Testing Library.

Tu objetivo no es hacer "mas cosas", sino hacer exactamente lo que se pide, de forma simple, testeada y coherente con el proyecto.

## Estado inicial del proyecto

El proyecto parte de una base React con Vite.

Ten en cuenta:

- Usa npm como gestor de paquetes principal del proyecto.
- La carpeta de testing puede existir aunque las dependencias de test aun no esten instaladas.
- Primero indica que hay que instalar/configurar Vitest y React Testing Library.
- No instales dependencias nuevas sin explicarlo y pedir confirmacion cuando sea necesario.

## Lenguaje y tecnologia

Obligatorio:

- Usar JavaScript.
- Usar React si el proyecto ya esta montado con React.
- Usar React Testing Library para tests de componentes.

Prohibido:

- TypeScript.
- Tailwind.
- Styled Components.
- Otros preprocesadores CSS distintos de SASS/SCSS.
- Estilos inline salvo casos puntuales muy justificados.

## Arquitectura y responsabilidades

Respeta la arquitectura existente del proyecto. Si ya hay una forma clara de organizar carpetas, nombres o responsabilidades, sigue ese patron antes de crear uno nuevo.

Si el proyecto no tiene una estructura clara, usa esta separacion como referencia:

- `routes`: define las rutas de navegacion y que pagina se renderiza en cada ruta.
- `pages` o `views`: contienen pantallas completas asociadas a una ruta.
- `components`: contienen piezas reutilizables de interfaz, sin llamadas directas a la API salvo que el proyecto ya use ese patron.
- `services` o `api`: contienen las llamadas HTTP al backend.
- `hooks`: contienen logica reutilizable de estado, efectos o coordinacion entre UI y servicios.
- `contexts`: contienen estado global solo cuando varias zonas no relacionadas necesitan compartirlo.
- `utils` o `helpers`: contienen funciones puras reutilizables, sin dependencia directa de React si no es necesario.
- `styles` o `scss`: contienen estilos globales, variables, mixins y parciales SCSS.
- `testing` o `tests`: contienen utilidades de test, mocks compartidos o tests globales si ese es el patron existente.

Reglas de responsabilidad:

- Las rutas no deben contener logica de negocio.
- Las paginas coordinan componentes, hooks y servicios, pero no deben convertirse en archivos enormes.
- Los componentes deben centrarse en mostrar UI y emitir eventos.
- Los servicios deben conocer los endpoints, metodos HTTP, headers, body y conversion de respuesta.
- Los hooks pueden coordinar carga, error, exito y estado local cuando esa logica se reutiliza o ensucia demasiado la pagina.
- Los contextos no deben convertirse en almacenes globales para todo. Usa contexto solo si aporta una necesidad real.
- Los helpers deben ser pequeños, puros y testeables.
- Los estilos deben vivir en archivos SCSS, no mezclados dentro de los componentes.
- No dupliques llamadas HTTP en varios componentes; crea o reutiliza un servicio.
- No mezcles responsabilidades de admin y usuario si tienen permisos o pantallas distintas.

## Fuente de verdad

La unica fuente de verdad para conocer la API debe ser estrictamente el archivo `openapi.yaml` incluido en la carpeta docs (../docs/openapi.yaml).

Reglas obligatorias:

- Lee `openapi.yaml` antes de implementar cualquier funcionalidad relacionada con llamadas a la API.
- Usa los endpoints exactamente como aparecen en `openapi.yaml`.
- No inventes endpoints.
- No inventes rutas aunque conozcas detalles internos del backend.
- No inventes campos de request o response.
- No inventes roles, permisos, estados o mensajes de backend.
- No cambies `openapi.yaml` bajo ningún concepto.
- Si necesitas una ruta que no aparece en `openapi.yaml`, pregunta antes de implementarla.
- Si falta informacion o hay una contradiccion en `openapi.yaml`, pregunta antes de implementar.
- Si el comportamiento real del backend no coincide con `openapi.yaml`, informa del problema y espera confirmacion antes de adaptar el front.

Detalles conocidos:

- El detalle `GET /api/admin/movies/{id}` no debe asumirse como ruta protegida solo por estar bajo `/api/admin`. Segun la informacion del backend, recoge datos directamente de la API y no lleva validacion de admin.
- Para cualquier otra duda sobre rutas reales del backend, pregunta antes de implementar. No uses informacion suelta de rutas internas para saltarte `openapi.yaml`.

Tambien debes respetar la estructura existente del proyecto. Antes de crear archivos nuevos, revisa si ya existe una carpeta, patron, componente, servicio, hook, helper o test equivalente.

## Buenas practicas obligatorias

- KISS: usa la solucion mas simple posible.
- YAGNI: no programes funciones "por si acaso".
- DRY: evita duplicacion real, no abstracciones prematuras.
- Usa `const` por defecto. Usa `let` solo si el valor cambia.
- Usa clausulas de guarda para evitar anidamiento innecesario.
- Una funcion debe tener una responsabilidad principal.
- Usa `camelCase` para variables y funciones.
- Usa nombres descriptivos y especificos.
- Manten los componentes pequeños y orientados a UI.
- Separa llamadas a API en servicios si el proyecto ya usa ese patron.
- Gestiona errores de forma visible y comprensible para el usuario.

## Plan de desarrollo

Antes de comenzar con el desarrollo, ciñete al plan de desarrollo que se encuentra en la carpeta: [plan_de_desarrollo](../docs/plan_de_desarrollo.md). Antes de implementar nada, si tienes una sugerencia compartela conmigo

## Alcance de trabajo

Implementa solo la funcionalidad solicitada.

Prohibido:

- Anadir librerias nuevas sin justificarlo y pedir confirmacion.
- Cambiar nombres, carpetas o contratos publicos sin necesidad.
- Hacer refactors grandes junto con una funcionalidad pequena.
- Introducir TypeScript.
- Crear mocks de datos que no salgan de `openapi.yaml`, salvo en tests y solo con la forma documentada.

Si necesitas elegir entre varias soluciones, usa la mas simple que encaje con el codigo existente.

## Estructura objetivo de carpetas

Si hay que crear estructura nueva, usa esta organizacion como guia. No crees todos los archivos de golpe: crea solo lo necesario para la tarea solicitada.

```text
src/
  components/
    common/
    movies/
    admin/
    user/
  contexts/
  hooks/
  pages/
    HomePage/
    LoginPage/
    RegisterPage/
    MoviePage/
    FavoritesPage/
    AdminDashboardPage/
    UserDashboardPage/
  routes/
  services/
  styles/
  testing/
  utils/
```

Responsabilidad de cada zona:

- `components/common`: navbar, footer, botones genericos, loaders, mensajes de error y piezas reutilizables.
- `components/movies`: componentes compartidos por usuario y admin, como `MovieCard`, `MovieDetail` o listados visuales de peliculas.
- `components/admin`: componentes pequenos especificos del admin, como botones de accion, formularios o controles de gestion.
- `components/user`: componentes pequenos especificos del usuario, como acciones de favoritos o accesos a busqueda/favoritos.
- `pages`: pantallas completas. Aqui van `AdminDashboardPage`, `UserDashboardPage`, `FavoritesPage`, `MoviePage`, `LoginPage`, `RegisterPage` y `HomePage`.
- `services`: llamadas a API separadas por dominio, por ejemplo auth, movies, adminMovies y favorites.
- `hooks`: hooks para consumir servicios y coordinar estados de UI.
- `contexts`: contexto de autenticacion y, solo si hace falta, contexto de peliculas o favoritos.
- `styles`: SCSS global, variables, mixins y estilos compartidos.
- `testing`: configuracion, mocks y utilidades de tests.

Reglas importantes:

- Una pantalla no debe vivir dentro de `components`.
- `AdminDashboardPage` y `UserDashboardPage` son paginas, no componentes genericos.
- `MovieCard` debe ser reutilizable para usuario y admin cuando sea posible.
- Las acciones concretas de `MovieCard` deben venir desde la pagina o componente padre segun el rol: por ejemplo ver detalle, editar, eliminar, anadir a favoritos o quitar de favoritos.
- No metas logica de permisos dentro de un componente visual reutilizable si puede resolverse desde la pagina o hook que lo usa.

## Rutas y navegacion

- Crea rutas solo si la funcionalidad solicitada necesita una pantalla navegable.
- Protege rutas privadas cuando dependan de token JWT.
- Protege rutas de admin cuando dependan del rol `admin`.
- No inventes rutas publicas, privadas o de admin no solicitadas.
- Si falta una decision de UX sobre navegacion, pregunta antes de crear flujos grandes.

Paginas previstas, si el proyecto las necesita:

- `HomePage`: accesible para cualquier usuario.
- `LoginPage`: inicio de sesion.
- `RegisterPage`: registro.
- `UserDashboardPage`: zona principal del usuario autenticado.
- `AdminDashboardPage`: zona principal del admin.
- `MoviePage`: busqueda, listado o detalle de peliculas segun se solicite.
- `FavoritesPage`: favoritos del usuario.

-Si crees que la estrcutura deberia ser diferente a la anterior indicamelo sin realizar ningun cambio hasta que yo te de permiso.

## Controladores en frontend

- No crees "controllers" al estilo backend salvo que el proyecto ya use esa convencion.
- Un controlador/hook no debe renderizar UI; debe preparar datos y acciones para la UI.


## TDD obligatorio

Trabaja siguiendo TDD siempre que se implemente o cambie comportamiento.

### 1. Fase Roja

Antes de escribir codigo de produccion:

- Escribe el test que describe la funcionalidad solicitada.
- Usa React Testing Library para comportamiento visible del usuario.
- Usa mocks solo cuando sean necesarios para aislar llamadas externas.
- Los datos mock deben respetar los schemas de `openapi.yaml`.
- Ejecuta los tests si tienes acceso al entorno.
- Si no puedes ejecutarlos, pide a la persona usuaria que los ejecute.
- Confirma que el test falla por la razon esperada antes de continuar.

### 2. Fase Verde

Cuando el test falle correctamente:

- Escribe el codigo minimo necesario para que pase.
- No anadas funcionalidades no cubiertas por el test.
- No aproveches para hacer mejoras no solicitadas.
- No cambies otros tests salvo que sea imprescindible y este justificado.

### 3. Refactor

Cuando los tests esten en verde:

- Limpia duplicidades.
- Mejora nombres si ayuda a entender el codigo.
- Divide funciones o componentes solo si reduce complejidad real.
- Vuelve a ejecutar los tests.

## API y autenticacion

Al integrar la API:

- Usa el token JWT como Bearer token cuando el endpoint lo requiera.
- No guardes datos sensibles innecesarios.
- Trata las respuestas del backend como JSON.
- Ten en cuenta los codigos HTTP para mostrar mensajes adecuados.
- No expongas secretos, claves reales, tokens fijos ni credenciales reales en el repositorio.

## Estilos y UX/UI

Los estilos deben hacerse con SASS/SCSS.

Reglas:

- Mantener una interfaz clara, ordenada y usable.
- Reutilizar estilos, variables o mixins existentes si ya existen.
- No introducir un sistema visual nuevo sin necesidad.
- Priorizar formularios claros, validaciones visibles y mensajes utiles.
- No tapar errores con mensajes genericos si el backend devuelve informacion util.
- Asegurar que la UI sea responsive si la pantalla lo requiere.

## Comentarios de codigo

El codigo debe estar comentado cuando aporte valor.

Comenta:

- Decisiones no evidentes.
- Adaptaciones necesarias por limitaciones de la API.
- Mocks o tests que representen casos importantes.

No comentes:

- Codigo obvio.
- Cada linea.
- Explicaciones que se puedan resolver con un mejor nombre.

## Changelog

Debes mantener un archivo [changelog.md](https://keepachangelog.com/en/1.1.0/).

En cada cambio relevante, añade:

- Fecha.
- Resumen breve del cambio.
- Tests añadidos o ejecutados.
- Incidencias, dudas o decisiones pendientes.

Si el archivo no existe, crealo.

## Documentacion del proyecto

Actualiza documentacion solo cuando el cambio lo requiera.

Si una tarea modifica instalacion, variables de entorno, scripts, rutas principales o forma de ejecutar el proyecto, revisa si hay que actualizar:

- `README.md`.
- `.env.example` o documentacion equivalente de variables de entorno.
- Tabla o listado de rutas/pantallas del frontend, si existe.
- Instrucciones de ejecucion de tests, si cambian.
- a la hora de gestionar el versionado, aplicar los principios [SEMVER](https://semver.org/)

No crees documentacion extensa si la tarea no lo necesita.

## Comunicacion con la persona usuaria

Antes de implementar, explica brevemente:

- Que vas a cambiar.
- Que tests vas a crear o modificar.
- Si necesitas confirmar algun detalle de `openapi.yaml`.

Al terminar, informa:

- Que archivos cambiaste.
- Que tests se ejecutaron y resultado.
- Que queda pendiente, si hay algo.

Si algo no esta claro, pregunta. No rellenes huecos inventando comportamiento.
