### Estructura de directorios MVC
![Assets](https://cloud.githubusercontent.com/assets/7193395/8026849/9e53da6c-0d46-11e5-8b49-e5a265b70ad3.png)

* **Módulo Angular `WingWatchApp`** Este maneja los controladores, servicios, rutas, permisos y todo lo relevante a manejo de variables y funciones.

* **WingWatchApp `config`** Utiliza el módulo **[ngRoute](https://docs.angularjs.org/api/ngRoute)** para manejar las rutas de acceso de la aplicación, básicamente utiliza la estructura `$routeProvider.when(path,route||template)`, cada vez que se cambia el `path` se le asigna una estructura, su controlador y el estilo (css), actualizando así el `ng-view` del `index.html`.

* **WingWatchApp - Controller `loginCtrl`** Hace un llamado a la función `login` que hace un post de los datos ingresados en el login y si se encuentra en la base de datos almacena una variable user en el sessionstorage que contiene los datos temporales del usuario. Cabe destacar que para la validación de campos y la obtención de datos se utilizó el apartado de **[Form Validation](http://semantic-ui.com/behaviors/form.html)** de Semantic-UI.

* **WingWatchApp - Controller `registroCtrl`** Llama a la función `registrarCuenta` que obtiene los datos del formulario `registro` y los transfiere al php `insertUsers.php` que registra los datos en la base.

* **WingWatchApp - Controller `homeCtrl`** Básicamente sus funciones son llamadas por **[ngHref](https://docs.angularjs.org/api/ng/directive/ngHref)** y permite cambiar el **[$location.path](https://docs.angularjs.org/api/ng/service/$location)**. Además contiene los prototipos de aves que renderiza el Threejs y permite mostrarlo en 3D.

* **WingWatchApp - Controller `editarUsuarioCtrl`** Al igual que `perfilCtrl` utiliza una función para inicializar las variables y campos necesarios, realiza dos copias de la información del usuario para que, cuando se verifiquen si en realidad se modificaron los datos o se quedaron sin modificar. La función `booleanos` transforma los datos de los checkbox de valores `true` o `false` a `1` o `0`, esto porque en la base de datos los valores booleanos se almacenan de esa manera. La función `verificarDatos` transforma el dato Telefono a entero porque los input's solo contienen string's y compara los objetos copiados para verificar modificaciones y si se han hecho ediciones en `$scope.editadoUsuario` se llama a la función del `editarperfilService.datosModificados` que actualiza los datos del usuario.

* **WingWatchApp - Controller `registrarmascotaCtrl`** En su función de `inicializar` carga los datos de todos los tipos de mascota de la base y llama a la función `getRazaAnimal` que cada vez que se elige a un tipo de animal, se toman de la base de datos todas las razas de ese tipo de animal. La función `crear` almacena en la base de datos la nueva mascota.

* **PetSaviorsApp - Service `loginService`** Hay una función llamada `login` que verifica que el usuario existe en la base de datos y almacena en el `sessionStorage` la variable de datos del usuario y un identificador `islogged`. La función `logout` destruye los datos del sessionStorage. Y la función `islogged` verifica que el usuario este loggeado o no.

* **PetSaviorsApp - Service `masterService`** Encargada de almacenar los datos del usuario con la función `getUsuarioInfo`, a la hora de almacenar la variable `user` en el sessionStorage se hace una codificación a al formato json con la función `JSON.stringify`, para de decodificarlo se utiliza `JSON.parse`.

* **PetSaviorsApp - Service `registroService`** Contiene la función `crear` que crea un usuario nuevo en la base de datos y limpia los formularios utilizados con la función [$setPristine](https://docs.angularjs.org/api/ng/type/form.FormController).

* **PetSaviorsApp - Service `editarperfilService`** Utiliza su función `datosModificados` para hacer un UPDATE del usuario y actualizar las variables del sessionStorage. La función `datosIguales` solamente le informa al usuario que no ocurrió ningún cambio en los datos.

* **PetSaviorsApp - Service `sessionService`** Sus funciones `set`, `get` y `destroy` están ligadas al sessionStorage para modificarlo.

### Funciones de PHP - OCI8

* **PHP - Funciones Generales `file_get_contents('php://input')`** Funciona como receptor del parámetro enviado por el `Ctrl` o el `Service`, para decodificar el parámetro se utiliza la función `json_decode()`.

* **PHP - Funciones Generales `oci_connect()`**  Establece la conexión con la base de datos mediante el usuario, contraseña, servidor dedicado y codificación, por ejemplo `oci_connect('PetSaviors', 'PetSaviors', 'localhost/DBPrueba', 'AL32UTF8')`.

* **PHP - Funciones Generales `oci_parse($conn, $sql)`**  Enlaza la conexión con la instrucción de SQL que se almacenó en la variable `$sql`. El resultado se almacena en una variable llamada `$stid`.

* **PHP - Funciones Generales `oci_bind_by_name($stid, ':ID', $Objeto->variable)`**  Enlaza los datos con la sentencia SQL o dicho de otra forma reemplaza los espacios variables con el contenido de los parámetros que obtuvo en `$Objeto`.

* **PHP - Funciones Generales `oci_execute($stid)`**  Ejecuta la instrucción `$stid`, que está compuesta por la conexión a la base y la sentencia SQL.

* **PHP - Funciones Generales `oci_free_statement($stid)` y `oci_close($conn)`**  Ejecutados en ese orden libera el oci_parse() previo y cierra la conexión a la base.

* **PHP - Funciones Generales `session_start()`**  Es requerida para la utilización del `sessionStorage` en donde se almacenan los datos cargados del usuario que inició sesión.

* **PHP - Funciones Generales `$_SESSION`**  Variable que maneja el sessionStorage a través de PHP.

* **PHP - Funciones Generales `oci_fetch_array($stid, OCI_BOTH + OCI_RETURN_NULLS)`**  Convierte en un objeto de tipo lista o arreglo el resultado de la consulta que se ejecutó en la base.

* **PHP - Funciones Generales `$json[] = array_map("utf8_encode", $row)`**  Almacena en una variable de tipo lista el mapeo de la fila que se pasa por parámetro, si esa fila es cada una de las entradas resultantes de `oci_fetch_array` entonces se genera una matriz bidimensional con el contenido de la consulta.

* **PHP - Funciones Generales `echo json_encode($json, JSON_UNESCAPED_UNICODE)`**  Codifica el parámetro al formato `JSON` con el que se facilita el trabajo con `Javascript`.

Las funciones anteriores se combinan en los php que se ven en este repositorio para hacer las consultas apropiadas en la base y presentarlas en la página, hacer las ediciones, borrados y carga de datos desde las tablas correspondientes a las páginas respectivas, y llamadas a las funciones y procedimientos de los paquetes definidos en los scripts adjuntos. 