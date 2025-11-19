Booker API es una API RESTful educativa construida con CodeIgniter 4 para gestionar reservas de un restaurante ficticio. El objetivo de este proyecto es enseñar, paso a paso, cómo levantar una API sin frontend, modelar una base de datos en SQLite, exponer endpoints CRUD y validarlos con Postman dentro de un entorno GitHub Codespaces.

La historia comienza en un Codespace con PHP 8.3 y Composer 2.8. Primero se creó el esqueleto con CodeIgniter 4 (v4.6.3) y, como suele ocurrir en entornos remotos, apareció un problema clásico: la extensión intl no estaba habilitada en la instalación de PHP que usa Composer dentro del contenedor. La solución fue enlazar el módulo adecuado y activar la extensión en el directorio de extensiones de la instalación activa de PHP. Tras habilitar intl y ejecutar Composer, el framework quedó completamente instalado y listo para el desarrollo.

Para la base de datos se eligió SQLite por su sencillez y porque guarda todo en un único archivo. Se configuró el entorno de CodeIgniter mediante el archivo .env en modo development y se apuntó la conexión a un archivo writable/database/booker.db. La configuración se validó con el servidor de desarrollo y con las migraciones, que se recrearon cuando fue necesario hasta lograr que la tabla de reservas apareciera correctamente en el esquema. Esta decisión favorece la reproducibilidad en cursos y tutoriales, elimina la necesidad de administrar un servidor de base de datos y permite versionar las migraciones como contrato de la estructura de datos.

El arranque del servidor de desarrollo se hizo con spark serve en el puerto 8080 y, desde la vista de puertos de Codespaces, se obtuvo la dirección pública para probar desde el navegador y desde Postman. La primera verificación fue una petición GET a /reservations que devolvió una lista vacía, confirmando que el enrutado y el controlador estaban activos. En el camino apareció un 404 buscando un controlador llamado Reservations; esto ocurrió porque al definir un recurso REST con el helper de rutas, CodeIgniter intenta inferir el controlador. La solución consistió en declarar explícitamente el controlador correcto en la definición del recurso para que las rutas apunten a App\Controllers\ReservationController.

La arquitectura sigue el patrón habitual de CodeIgniter 4. El controlador ReservationController extiende ResourceController para disponer de los métodos estándar index, show, create, update y delete que responden en JSON con códigos HTTP apropiados. El modelo ReservationModel define la tabla, la clave primaria, los campos permitidos, timestamps, soft deletes y las reglas de validación para cada campo, incluyendo formatos de fecha y hora, correos válidos y cantidades positivas de personas. La estructura de datos incluye el identificador, el nombre del cliente, el email, el teléfono, la fecha, la hora, el número de personas, la mesa asignada, el estado y las marcas temporales, además de un deleted_at para borrado lógico. La tabla se crea con una migración versionada que permite reconstruir el esquema en cualquier entorno y explica cada tipo y decisión técnica en términos compatibles con SQLite.

Las pruebas se realizaron con Postman mediante una colección que usa una variable de entorno base_url apuntando a la URL pública del Codespace. Con esa variable fue posible ejecutar el recorrido completo: crear una reserva con POST, consultarla con GET por id, actualizarla con PUT y finalmente eliminarla con DELETE, además de validar respuestas de error y reglas de validación cuando los datos no cumplían el formato esperado.

La siguiente secuencia de capturas documenta los hitos principales del desarrollo y las decisiones tomadas. Se muestran tal como se capturaron en el proceso para que quien lea pueda reproducir y contrastar cada paso sin depender de material externo.

![Servidor de desarrollo iniciado con spark en el puerto 8080](screenshots/launch_spark_serve.png)

La configuración del entorno se realizó editando el archivo .env para activar el modo development y para declarar la conexión SQLite, apuntando al archivo booker.db dentro de writable. Esta elección enfatiza un flujo de trabajo seguro y portable, donde las credenciales no se versionan y el entorno gobierna la configuración.

![Edición del archivo .env para configurar SQLite y el modo development](screenshots/nano_env.png)

Durante la fase de enrutado se validaron las rutas generadas para el recurso de reservas. Es importante observar que el recurso REST debe asociarse explícitamente al controlador ReservationController para evitar que el router infiera un nombre distinto.

![Inspección de rutas generadas para el recurso de reservas](screenshots/spark_routes.png)

Las migraciones desempeñaron un papel clave para fijar el contrato de la base de datos. Al ejecutar la migración de la tabla reservations, se comprobó la creación del esquema en el archivo SQLite y se pudo continuar con el desarrollo del modelo y del controlador sabiendo que la estructura persistente era estable y versionada.

![Migración de la tabla de reservas aplicada correctamente](screenshots/migration_reservation_table.png)

Antes de ajustar las rutas, el primer intento sobre /reservations devolvió un 404 porque el router buscaba un controlador pluralizado diferente. Este incidente se dejó adrede en la narrativa porque refleja un caso real de depuración en CodeIgniter y muestra cómo una definición explícita del controlador en la ruta resource resuelve el conflicto.

![404 inicial al solicitar el recurso de reservas antes de corregir la ruta](screenshots/404_error.png)

Para validar la API se configuró Postman con un entorno llamado Codespace Development que contiene una variable base_url con la dirección pública del Codespace. A partir de ahí, todas las peticiones de la colección apuntan a {{base_url}} y se vuelven portables entre máquinas y sesiones.

![Configuración de la variable base_url en el entorno de Postman](screenshots/postman_basu-url_enivorment.png)

La primera comprobación consistió en listar las reservas cuando aún no existían datos. Esta petición confirmó el wiring del router, el controlador y la conexión a la base de datos mediante una respuesta JSON vacía.

![Listado de reservas vacío al inicio del proyecto](screenshots/postman_get_reservation_when-empty.png)

Después se creó la primera reserva con POST enviando un cuerpo JSON con nombre del cliente, email, teléfono, fecha, hora, número de personas, mesa asignada y estado. La respuesta 201 con el objeto creado y sus timestamps verificó que el modelo aplica las reglas de validación y que los timestamps se gestionan de forma automática.

![Creación de una reserva con POST y respuesta 201](screenshots/postman_post_create_reservation.png)

Con la reserva creada, se consultó por identificador para obtener los detalles y corroborar que el registro persistía correctamente en la base de datos.

![Consulta de una reserva por id con respuesta 200](screenshots/postman_get_200_reservation-by-id.png)

El siguiente paso fue actualizar la reserva con PUT para cambiar el horario, el número de personas y el estado. La respuesta 200 y el updated_at modificado evidencian que el flujo de actualización funciona y que el controlador devuelve el recurso actualizado en JSON.

![Actualización de una reserva con PUT y confirmación del estado](screenshots/postman_put_200_update-reservation-status.png)

Para completar el CRUD se eliminó la reserva con DELETE. El proyecto implementa soft deletes, por lo que la fila no desaparece físicamente y futuras consultas por id devuelven 404, respetando las mejores prácticas de borrado lógico en aplicaciones donde interesa conservar el historial.

![Eliminación de una reserva con DELETE y respuesta 200](screenshots/postman_del_200_delete-reservation-by-id.png)

La narrativa también registra escenarios negativos. Se disparó una validación por email inválido para constatar que el backend responde con códigos y mensajes coherentes. Estos casos son imprescindibles para enseñar cómo se manejan errores de entrada y para que Postman actúe como documentación ejecutable.

![Respuesta 400 por email inválido en la creación de reservas](screenshots/postman_400_error_mail-invalid_test-data-validation.png)

Igualmente se verificó el 404 al consultar un identificador inexistente, lo que demuestra que el controlador maneja adecuadamente los recursos no encontrados y mantiene la semántica HTTP.

![Respuesta 404 al consultar una reserva inexistente por id](screenshots/postman_404_get-reservation-by-id_not-found.png)

En un último experimento se forzó un error de servidor al enviar un estado vacío, registrado como referencia en el ciclo de pruebas para discutir cómo mejorar los mensajes y reforzar las reglas de validación en el modelo y, si hiciera falta, con validadores personalizados.

![Error 500 forzado para estudiar el manejo de errores](screenshots/postman_post_error_500_force_error_empty-state-value.png)

Quien desee replicar el proyecto en otro Codespace puede seguir la misma secuencia: crear el esqueleto con Composer, habilitar la extensión intl si fuera necesario en la instalación activa de PHP del contenedor, instalar dependencias, configurar .env con la ruta del archivo SQLite, ejecutar migraciones y lanzar el servidor de desarrollo. Para acceder desde el navegador o desde Postman, es suficiente con abrir el puerto 8080 del Codespace y copiar la dirección pública que ofrece la pestaña de puertos. La colección de Postman recomienda usar una variable base_url para no hardcodear rutas.

Si se quiere revisar el código, los puntos de entrada más relevantes están en app/Controllers/ReservationController.php para el controlador REST, en app/Models/ReservationModel.php para el modelo y validaciones, en app/Database/Migrations para la definición de la tabla y en app/Config/Routes.php para el mapeo del recurso. La base de datos se encuentra en writable/database/booker.db y se crea automáticamente con las migraciones. Los endpoints expuestos responden a GET, GET por identificador, POST, PUT y DELETE sobre /reservations, devolviendo JSON con códigos de estado acordes a la operación solicitada.

A lo largo del desarrollo se consultó únicamente la documentación oficial: el manual de CodeIgniter 4 para instalación, rutas RESTful, modelos y migraciones; la documentación de Composer para la gestión de dependencias; y la referencia de SQLite para tipos y peculiaridades del motor. Esta política evita reproducir fragmentos desactualizados y garantiza que cada paso sea conforme a las guías de los proyectos mantenidos por sus desarrolladores.

Para ejecutar localmente dentro de Codespaces se utiliza el servidor embebido de CodeIgniter. El siguiente comando arranca la aplicación y expone el puerto 8080, que Codespaces publica como una dirección accesible desde el navegador y desde Postman.

```bash
php spark serve --port 8080
```

Si la aplicación no arranca por falta de la extensión intl en el contenedor, se soluciona habilitando el módulo en la instalación activa de PHP y repitiendo la instalación de dependencias. Si la migración no crea la tabla, se revisa la configuración del .env, se asegura el uso de una ruta absoluta al archivo SQLite cuando se ejecuta desde CLI y se vuelve a aplicar la migración hasta que el esquema aparezca en el archivo booker.db.

El resultado final es una API RESTful clara y autocontenida, lista para ser extendida con autenticación, paginación, filtros por fecha y mesa, y pruebas automatizadas. Lo fundamental queda recogido en este documento y en las capturas que ilustran la evolución real del proyecto para facilitar su aprendizaje y su posterior adaptación.