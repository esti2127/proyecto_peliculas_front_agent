1. Preparacion inicial
# Leer AGENTS.md
# Leer el openapi.yaml con el backend en ../docs/openapi.yaml si se trabaja desde Peliculas_front
# Leer este plan en ../docs/plan_de_desarrollo.md si se trabaja desde Peliculas_front.
# Recopilar los endpoints disponibles desde openapi.yaml.
# Revisar package.json y compararlo con las dependencias necesarias.
# Si falta alguna dependencia, proponer su instalacion explicando el motivo.
# Esperar confirmacion antes de instalar dependencias.

# Dependencias previsibles:sass, para estilos SCSS.react-router, para rutas del frontend.vitest, para tests.<!-- test de integración --> @testing-library/react, para tests de componentes.@testing-library/user-event, para interacciones de usuario en tests.@testing-library/jest-dom, para matchers de DOM.jsdom, para entorno de test.

# El proyecto usa npm como gestor de paquetes. No usar comandos yarn salvo que el proyecto cambie expresamente de gestor.

2. Definir datos esperados desde OpenAPI

# Antes de implementar cada modulo, definir los datos esperados segun ../docs/openapi.yaml.

# Revisar:
- Campos del login.
- Campos del registro.
- Campos de usuario devueltos por autenticacion.
- Campos de una pelicula local.
- Campos de una pelicula externa si aparece en el contrato
- Campos del formulario de admin para crear pelicula
- Campos del formulario de admin para editar pelicula
- Datos necesarios para favoritos.
- Posibles errores y codigos HTTP de cada endpoint.
- No inventar campos, rutas, roles ni respuestas. Si algo no aparece en openapi.yaml, preguntar antes de implementarlo

3. Crear estructura base de carpetas

# Crear solo las carpetas necesarias segun avance el desarrollo. No crear archivos vacios o carpetas que no se vayan a usar todavia.

# Estructura objetivo:
# src/  
# components/    
# common/    
# movies/    
# admin/    
# user/  
# contexts/  
# hooks/  
# pages/    
# HomePage/    
# LoginPage/    
# RegisterPage/    
# MoviePage/    
# FavoritesPage/    
# AdminDashboardPage/    
# UserDashboardPage/  
# routes/  
# services/  
# styles/    
# base/    
# components/    
# pages/  
# testing/  
# utils/

# Reglas:

- Las paginas van en pages.
- Los componentes reutilizables van en components.
- Las llamadas HTTP van en services.
- Los hooks gestionan estado de React, carga, error y exito.
- Los contextos solo se crean si hay necesidad real de estado global.
- Los estilos nuevos se crean en SCSS.
  
4. Configuracion de testing
   
# Configurar Vitest.
# Configurar React Testing Library.
# Configurar jsdom.
# Crear utilidades base en src/testing si hacen falta
# Crear script test en package.json.

# Aplicar TDD por cada modulo:
- Red: crear o actualizar tests que fallen por la razon esperada.
- Green: implementar el codigo minimo necesario.
- Refactor: limpiar manteniendo los tests en verde.

5. Crear capa base de conexion con la API

# Crear una utilidad base para centralizar las llamadas HTTP con fetch.
# Debe encargarse de:
- Usar la URL base de la API.
- Preparar headers comunes.
- Añadir token Bearer cuando sea necesario.
- Tratar respuestas JSON.
- Gestionar errores comunes.
- No ocultar errores utiles que deban mostrarse al usuario.
- Separar servicios por dominio:
  - authService
  - moviesService
  - adminMoviesService
  - favoritesService
  
- Usar useFetch solo si hace falta gestionar estado de React como data, loading y error. No convertir useFetch en una solucion obligatoria para todo.

6. Sesion y autenticacion global

# Crear gestion de sesion solo cuando se implemente autenticacion.

- Debe cubrir:
  - Guardar token en localStorage.
  - Guardar solo datos minimos del usuario si el backend los devuelve.
  - No guardar password ni informacion sensible innecesaria.
  - Leer la sesion al cargar la app.
  - Cerrar sesion limpiando token y usuario.
  - Validar rol para rutas admin.
  - Crear AuthContext si se necesita compartir sesion, usuario o rol entre varias zonas de la aplicacion.

7. Rutas y navegacion

# Instalar/configurar react-router si no existe.
# Crear rutas publicas.
# Crear rutas privadas de usuario.
# Crear rutas privadas de administrador.
# Redirigir a login cuando una ruta requiera autenticacion y no haya usuario autenticado.
# Mostrar mensaje claro de acceso denegado cuando el usuario este autenticado pero no tenga permisos.
# Paginas previstas:
- HomePage: accesible para cualquier usuario.
- LoginPage: inicio de sesion.
- RegisterPage: registro.
- UserDashboardPage: zona principal del usuario autenticado
- AdminDashboardPage: zona principal del admin.
- MoviePage: busqueda, listado o detalle de peliculas segun se solicite
- FavoritesPage: favoritos del usuario.
- Crear un Navbar general al inicio. Dividirlo por rol mas adelante.

8. Auth

# Registro

- Revisar endpoint de registro en ../docs/openapi.yaml.
- Crear tests en fase Red.
- Crear RegisterPage.
- Crear RegisterForm.
- Capturar datos del formulario.
- Enviar datos mediante authService.
- Guardar token y datos minimos del usuario si el backend los devuelve.
- Gestionar errores visibles.
- Refactorizar manteniendo tests en verde.
- Login
- Revisar endpoint de login en ../docs/openapi.yaml
- Crear tests en fase Red.
- Crear LoginPage.
- Crear LoginForm.
- Capturar email y password.
- Enviar datos mediante authService.
- Guardar token y datos minimos del usuario.
- Gestionar errores visibles.
- Refactorizar manteniendo tests en verde.

9. Admin

# Desarrollar Admin antes que Peliculas puede tener sentido porque el administrador gestiona las peliculas que luego vera el usuario.

- Revisar endpoints de administracion en ../docs/openapi.yaml.
- Seguir flujo TDD.
- Crear AdminDashboardPage.
- Crear componentes especificos de admin solo cuando hagan falta.
- Mostrar lista de peliculas si el endpoint existe en el contrato.
- Crear formulario para crear peliculas.
- Crear flujo para actualizar peliculas.
- Crear flujo para eliminar peliculas.
- Usar multipart/form-data cuando openapi.yaml lo indique.
- Gestionar carga, errores y exito.
- No usar endpoints que no aparezcan en openapi.yaml.

10. Peliculas

# Revisar endpoints de peliculas en ../docs/openapi.yaml.
# Seguir flujo TDD
# Crear MoviePage.
<!-- A esto de aqui abajo echale un vistazo -->
# Crear buscador/listado/detalle solo si la tarea lo requiere.
# Crear componentes reutilizables en components/movies.
# MovieCard debe ser reutilizable para usuario y admin cuando sea posible.
# Las acciones deben venir desde la pagina o componente padre segun el rol:
# Ver detalle.
# Editar.
# Eliminar.
# Anadir a favoritos.
# Quitar de favoritos.
# No meter logica de permisos dentro de MovieCard si se puede resolver desde la pagina o hook que la usa.

11. Favoritos

# Revisar endpoints de favoritos en ../docs/openapi.yaml.
# Seguir flujo TDD.
# Crear FavoritesPage.
# Mostrar peliculas favoritas del usuario.
# Permitir eliminar favoritos si el endpoint existe en openapi.yaml.
# Gestionar carga, error y exito.
# Si se necesita guardar favoritos y el endpoint no aparece en openapi.yaml, preguntar antes de implementarlo.

12. Contextos y hooks

# Contextos recomendados:
- AuthContext, solo si varias zonas de la aplicación necesitan compartir el estado de autenticación (usuario, rol o sesión activa).
# Evitar:
- Un contexto global de peliculas con todas las funcionalidades si no hay necesidad real.
# Preferir:
- services para llamadas API.
- hooks para coordinar estado de React.
- contexts solo para estado global transversal.

13. Estilos Sass

# Crear estructura SCSS cuando se empiece a trabajar estilos:
- src/styles/
-   base/  
-   components/  
-   pages/
  
# Incluir si hace falta:
- Variables.
- Estilos globales base (box-sizing, body, tipografia, elementos multimedia y formularios).
- Estilos base.
- Estilos por componente.
- Estilos por pagina.
- Evitar estilos inline.
- No crear nuevos estilos en CSS plano.

14. Revision final por modulo
# Antes de dar por terminada una fase:
- Ejecutar tests con npm test cuando el script este configurado.
- Ejecutar lint con npm run lint si el proyecto tiene ESLint configurado.- Ejecutar build con npm run build.
- Revisar responsive y enfoque mobile first.
- Actualizar changelog.md.

15. Changelog y documentacion
- Mantener changelog.md.
- En cada cambio relevante, añadir:
  - Fecha.
  - Resumen del cambio.
  - Tests creados o ejecutados.
  - Incidencias o dudas.
  
- Actualizar README.md solo si cambian:
  - Instalacion.
  - Scripts.
  - Variables de entorno.
  - Forma de ejecutar el proyecto.
  - Flujo principal de uso.
  
- Flujo resumido de trabajo
- Revisar AGENTS.md, package.json y ../docs/openapi.yaml.
- Revisar el modulo que se va a implementar.
- Definir datos esperados desde OpenAPI.
- Crear tests que fallen.
- Ejecutar fase Red.
- Implementar codigo minimo.
- Ejecutar fase Green.
- Refactorizar.
- Ejecutar los tests de nuevo.
- Añadir estilos SCSS si corresponde.
- Ejecutar revision final.
- Actualizar changelog.md.
  
