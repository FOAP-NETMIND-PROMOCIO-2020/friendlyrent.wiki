### Esquema de la aplicación

La aplicación facilita la interacción entre propietarios y usuarios de apartamentos. Da servicio diferencial a los dos perfiles básicos operativos, además del propio de administrador.,

Este esquema plasma la interacción de las tablas/colecciones donde se almacenan los datos generados por la aplicación.

### Funcionalidades del propietario:

* creación de apartamento nuevo.
* añadir comentarios del apartamento.
* añadir fotos descriptivas de las habitaciones.

### Funcionalidades del usuario:

* búsqueda de apartamentos según población, ciudad, coste alquiler y/o habitaciones.
* ver detalle de apartamento.
* dejar reseñas sobre un alquiler.
* obtener valoraciones de propietarios del apartamento.
...

### La base de datos se compone de las siguientes colecciones:

apartments: titulo, descripción, fotos, comentarios, precio, localización, baños, habitaciones, servicios.
users: email, nombre, comentarios.
bookings: idApartment, precio, duración, fecha inicio, fecha final.

![dbSchema](https://user-images.githubusercontent.com/7785182/90483930-cb62fd80-e135-11ea-8dad-2365dbb07764.JPG)