### Estructura de directorios MVC
![Assets](https://cloud.githubusercontent.com/assets/7193395/8026849/9e53da6c-0d46-11e5-8b49-e5a265b70ad3.png)

* **Módulo Angular `WingWatchApp`** Este maneja los controladores, servicios, rutas, permisos y todo lo relevante a manejo de variables y funciones.

* **WingWatchApp `config`** Utiliza el módulo **[ngRoute](https://docs.angularjs.org/api/ngRoute)** para manejar las rutas de acceso de la aplicación, básicamente utiliza la estructura `$routeProvider.when(path,route||template)`, cada vez que se cambia el `path` se le asigna una estructura, su controlador y el estilo (css), actualizando así el `ng-view` del `index.html`.

* **WingWatchApp - Controller `loginCtrl`** Hace un llamado a la función `login` que hace un post de los datos ingresados en el login y si se encuentra en la base de datos almacena una variable user en el sessionstorage que contiene los datos temporales del usuario. Cabe destacar que para la validación de campos y la obtención de datos se utilizó el apartado de **[Form Validation](http://semantic-ui.com/behaviors/form.html)** de Semantic-UI.

* **WingWatchApp - Controller `registroCtrl`** Llama a la función `registrarCuenta` que obtiene los datos del formulario `registro` y los transfiere al php `insertUsers.php` que registra los datos en la base.

* **WingWatchApp - Controller `homeCtrl`** Básicamente sus funciones son llamadas por **[ngHref](https://docs.angularjs.org/api/ng/directive/ngHref)** y permite cambiar el **[$location.path](https://docs.angularjs.org/api/ng/service/$location)**. Además contiene los prototipos de aves que renderiza el Threejs y permite mostrarlo en 3D.

* **WingWatchApp - Controller `editarUsuarioCtrl`** Para el registro y la edición del perfil se utilizó la api **[ngImgCrop](https://github.com/alexk111/ngImgCrop)** que recorta la imagen y la almacena en formato `base64`.
La función realiza dos copias de la información del usuario para que, cuando se verifiquen si en realidad se modificaron los datos o se quedaron sin modificar. La función `editarCuenta` realiza la comparación del `hash` con el hash original del usuario. El hash es una combinación entre el `apodo` y la `contraseña` del usuario que encripta los datos en formato MD5. Para que el usuario pueda editar su información es necesario que ingrese su contraseña para guardar los cambios, esa contraseña se concatena con el apodo original del usuario y se verifica la encriptación de esos datos.

### Funciones de PHP - Mysqli

* **PHP - Funciones Generales `file_get_contents('php://input')`** Funciona como receptor del parámetro enviado por el `Ctrl` o el `Service`, para decodificar el parámetro se utiliza la función `json_decode()`.

* **PHP - Funciones Generales `mysqli('localhost', 'my_user', 'my_password', 'my_db');`**  Establece la conexión con la base de datos mediante el usuario, contraseña y servidor dedicado.

* **PHP - Funciones Generales `$mysqli->prepare("SENTENCIA SQL");`**  Enlaza la conexión con la instrucción de SQL. El resultado se almacena en una variable llamada `$stmt`.

* **PHP - Funciones Generales `bind_param(string $types, $n--variables);`**  Enlaza los datos con la sentencia SQL o dicho de otra forma reemplaza los espacios variables con el contenido de los parámetros que se obtienen.

* **PHP - Funciones Generales `$stmt->execute();`**  Ejecuta la instrucción `$stmt`, que está compuesta por la conexión a la base y la sentencia SQL.

* **PHP - Funciones Generales `$result->close();` y `$mysqli->close();`**  Ejecutados en ese orden libera el $result previo y cierra la conexión a la base.

* **PHP - Funciones Generales `$result->fetch_assoc()`**  Convierte en un objeto de tipo lista o arreglo el resultado de la consulta que se ejecutó en la base.

Las funciones anteriores se combinan en los php que se ven en este repositorio para hacer las consultas apropiadas en la base y presentarlas en la página, hacer las ediciones, borrados y carga de datos desde las tablas correspondientes a las páginas respectivas, y llamadas a las funciones y procedimientos de los paquetes definidos en los scripts adjuntos. 