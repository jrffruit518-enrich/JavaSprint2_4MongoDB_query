# Sprint2Tasca_S204 MongoDB queries
## Descripción - Enunciado del ejercicio

Este proyecto contiene consultas MongoDB para practicar la gestión de una colección de restaurantes en la ciudad de Nueva York.
La colección incluye información sobre:

restaurant_id, name, borough, cuisine

Dirección y ubicación geográfica (address.coord)

Calificaciones (grades)

El objetivo es realizar diferentes consultas para:

Filtrar restaurantes por barrio, tipo de cocina, puntuación o ubicación.

Ordenar resultados por nombre, cocina u otras propiedades.

Usar operadores MongoDB como $gt, $lt, $regex, $and, $or, $not y consultas sobre arrays.

Las consultas están contenidas en el archivo restaurants_query.json.

## Tecnologías Utilizadas

MongoDB (v5.0 o superior)

Mongo Shell, NoSQL Manager o MongoDB Compass

JSON para exportación de consultas

## Requisitos

Tener instalado MongoDB o acceso a un servicio de MongoDB (local o en la nube).

Conocimiento básico de consultas MongoDB y operadores de filtrado.

Poder importar el archivo JSON en la base de datos para ejecutar las consultas.

## Instalación

Clona este repositorio (reemplaza con tu URL real):

git clone https://github.com/jrffruit518-enrich/JavaSprint2_4MongoDB_query.git


Accede al directorio del proyecto:
```
cd JavaSprint2_4MongoDB_query
```

Abre el archivo restaurants_query.json o importa su contenido en tu MongoDB:
```
mongoimport --db nombre_de_tu_db --collection restaurants --file restaurants_query.json --jsonArray
```

## Ejecución

Abre tu Mongo Shell o cliente GUI.

Conéctate a la base de datos donde importaste la colección restaurants.

Ejecuta las consultas directamente desde el JSON o cópialas a tu entorno MongoDB.

Ejemplo en Mongo Shell:
```
use nombre_de_tu_db;
db.restaurants.find({});  // Muestra todos los documentos
```
## Despliegue

Este proyecto es un ejercicio educativo y no requiere despliegue en producción.
Solo se necesita un entorno MongoDB para ejecutar las consultas.

## Contribuciones

¡Las contribuciones son bienvenidas! Sigue estos pasos:

Haz un fork del repositorio.

Crea una nueva rama:
```
git checkout -b feature/nueva-consulta
```

Realiza tus cambios y haz commit:
```
git commit -m "Agrega nuevas consultas o mejoras"
```

Sube los cambios:
```
git push origin feature/nueva-consulta
```

Abre un Pull Request para revisión.