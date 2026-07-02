# instalacion de dependencias necesaria para el proyecto
# organizacion de archivos en carpetas 
# Diseño de función fetch para recoger peliculas en carpeta de hooks con gestion de errores

# Crear las rutas correspondientes a cada pagina 
# Crea un componente navbar general (mas adelante dividiremos el navbar segun el rol)
# En el App.jsx añade el navbar general y las rutas y asegurate de que el navbar se pinte en todas las paginas
# Añade el App.jsx en main.jsx envuelto por una etiqueta de StrictMode para poder detectar mejor los bugs
# Añade una funcion basica en cada componente para despues poder probar que las rutas funcionan correctamente desde el navbar

## Crea el componente de registro y asegurate de que al registrarse, el usuario reciba un token

1. Creación de primer fase de testeo (red) para que falle. 
2. Usa un high order component o un useFetch en caso de que fuera necesario
3. Escribe el codigo de produccion basico para que el test pase (green)
4. Refactoriza (refactor) el codigo anterior y asegurate de que siga funcionando
5. Crea un formulario para el usuario y captura los datos que escriba
6. (si tienes en cuenta los endpoints, el back deberia comprobar que el email que el usuario ha escrito no existe ya en la bbdd y hashear la contraseña)
7. Guarda esos datos en local

## Crea el componente de login y asegurate de que al loguearse, el usuario reciba un token

1. Creación de primer fase de testeo (red) para que falle. 
2. Usa un high order component o un useFetch en caso de que fuera necesario
3. Escribe el codigo de produccion basico para que el test pase (green)
4. Refactoriza (refactor) el codigo anterior y asegurate de que siga funcionando
5. Crea un formulario para el usuario para que pueda loguearse 
6. (el back deberia comparar el email del formulario con el de la bbdd para permitirle entrar en la web)

## Componente adminDashboard
1. Crea una funcion asincrona para para realizar una peticion a la bbdd para que se pinte la lista de todas las peliculas

## Componente pelicula
   
## Crea un movieContext con su movieProvider
1. (En este contexto almacenaremos todas las funcionalidades correspondientes a las peliculas)


