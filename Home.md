# Inicio 
  Bienvenido al manual de usuario de la aplicación de gestión de espacios deportivos de 
  la UEM. Esta guía está diseñada para ayudarte a comprender cómo funciona la aplicación, 
  desde el inicio de sesión hasta la gestión de actividades.

## Presentación de la Aplicación.
   La aplicación permite a usuarios y monitores gestionar actividades deportivas: crear, 
   consultar, modificar y eliminar actividades, así como inscribirse o darse de baja en 
   ellas.

## Tipos de Usuarios.

* Usuario(Alumno): Puede consultar actividades disponibles, inscribirse y ver o cancelar sus inscripciones.
* Monitor(TAFD): Puede crear nuevas actividades, editar o eliminar las que haya creado, y consultar todas.

# Funciones del Usuario 
Los alumnos tienen acceso a un conjunto de funciones relacionadas con la consulta e inscripción en actividades deportivas. Estas funciones permiten a los estudiantes gestionar su participación en las actividades del polideportivo.

## Funcionalidades Disponibles:
* Consultar actividades disponibles:
Visualiza un listado de actividades activas con información básica: nombre, descripción, día, hora, sala y número de plazas disponibles.
* Inscribirse en una actividad:
Permite apuntarse a una actividad siempre que no se haya alcanzado el número máximo de inscritos. La inscripción queda registrada y se actualiza la disponibilidad.
* Ver mis actividades:
Muestra un listado personalizado con las actividades en las que el usuario está inscrito, indicando el día, hora y sala.
* Cancelar inscripción:
Permite al usuario darse de baja de una actividad a la que estaba inscrito. La actividad sigue existiendo, pero el usuario ya no aparecerá como inscrito.

# Funciones del Monitor(TAFD)
Los monitores tienen acceso a funciones avanzadas para crear, editar y eliminar actividades deportivas. Estas funciones están diseñadas para que los monitores gestionen sus sesiones prácticas con total autonomía.

## Funcionalidades Disponibles:

1. Crear nueva actividad:
El monitor puede añadir nuevas actividades indicando:
* Nombre de la actividad
* Descripción breve
* Sala (debe existir previamente)
* Día y hora (fecha futura, entre las 09:00 y las 21:00)
* Número máximo de alumnos

2. Consultar actividades:
El monitor puede visualizar todas las actividades registradas en la aplicación, no solo las suyas.

3. Modificar actividad:
Permite editar los datos de las actividades creadas por el propio monitor, en caso de necesitar ajustar información como hora, descripción o número de plazas.

4. Eliminar actividad:
Opción para borrar una actividad que haya sido creada por el monitor. Una vez eliminada, ya no estará disponible para inscripciones.

# Gestion de Salas
Las salas son espacios físicos donde se desarrollan las actividades deportivas. La gestión de salas está reservada exclusivamente para el monitor.

## Funcionalidades Disponibles para los Monitores:
* Crear una nueva sala:
Permite alañadir una sala al sistema indicando.
1. Nombre de la Sala.
2. Capacidad Máxima.

* Consultar salas existentes.
Muestra una lista con todas las salas creadas, incluyendo su capacidad.

# Pruebas de Realizadas.

## Pruebas de Acceso.
* Iniciar sesión con credenciales correctas como alumno y monitor.
* Rechazo de acceso con credenciales incorrectas.
* Diferenciación clara entre vistas de usuario y vistas de monitor.

## Pruebas de Usuario.
* Visualización correcta de actividades disponibles.
* Inscripción en actividades con plazas libres.
* Impedir inscripción si no hay plazas disponibles.
* Visualización de actividades inscritas correctamente.
* Cancelación de inscripción con actualización de plazas.

## Pruebas de Monitor.
* Creación de actividades con datos válidos.
* Validación de horarios.
* Asignación de salas ya creadas.
* Modificación y eliminación de actividades propias.
* No se permite editar o eliminar actividades de otros monitores.

# Prueba de Salas.
* Creación de Salas únicas.
* Consulta del listado de salas.
* Impedir creación de salas con nombre duplicado.