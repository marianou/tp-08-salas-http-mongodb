# Trabajo práctico 07
## Proyecto de partida y cambios
El proyecto de partida fue el Trabajo Práctico Nº 7 (tp-07-salas-mongodb), el cual es un programa que permite leer un catálogo de reservas de salas de estudios desde una base de datos en mongodb Atlas. 
Este programa permite leer el contenido de reservas, el cual es utilizado a traves del servidor express, para poder mostrar con distintos EndPoints como ser: 
* Listado de todas las reservas.
* Mostrar el detalle de una reserva seleccionada (especificada por id en el endpoint).
* Agregar una nueva reserva. 

A este programa de base "tp-07-salas-mongodb", se le agregó/modificó: 
* Archivo reservas.js dentro de la carpeta controladores.
* Archivo errores.js en la carpeta middleware.
* En modelos se agrego la variable "estado", con los valores posibles y el avlor por defecto. 
* Archivo reservas-api.js en la carpeta rutas.
* Archivo reservas-mongo.js en la carpeta servicios.
* Se modificó los archivos index.js, donde se reemplazo para la creación del Servicio el método crearServicioReservasMongo().
* En el archivo app.js se agregaron los métodos crearManejadorErrores() de la carpeta middleware, y crearRouterReservasApi() de la carpeta rutas para la creación de los endpoints definidos en rutas/reservas-api.js. 

Dentro de la carpeta scripts no hubio cambios.

## Versiones utilizadas
* "ejs": "^7.0.2",
* "express": "^5.3.0",
* "express-ejs-layouts": "^2.5.1",
* "mongoose": "^9.12.3",
* "morgan": "^1.12.1" 

## Configuración del entorno
Variables definidas en .env:
* PORT=3000
* NODE_ENV=development
* MONGODB_URI = "mongodb+srv://marianoubaid_db_user:QyzX6y3ffyNuBDYl@cluster0.9qb9hpr.mongodb.net/reservas_salas_u7"

Confirmación del uso de Atlas Free:
npm run comprobar

> comprobar
> node --env-file=.env scripts/comprobar-conexion.js

Conexión con MongoDB establecida.

## DNS
En el presente trabajo práctico, en el archivo base.datos.js, se agregó node:dns y se ejecutó
dns.setServers(["8.8.8.8", "1.1.1.1"]) antes de conectar.
DNS traduce nombres y permite consultar registros. Con una URI mongodb+srv:// , el driver consulta registros SRV para descubrir los servidores y TXT para obtener opciones. Una falla como querySrv ECONNREFUSED indica que falló esa consulta DNS; no demuestra que Atlas haya rechazado la contraseña. Los mensajes ENOTFOUND , ETIMEOUT o ESERVFAIL también requieren revisar host, DNS y red según la operación que falló.
La lista configura servidores DNS públicos para las consultas de resolución de este proceso Node.js: 8.8.8.8 y 1.1.1.1. No cambia el DNS de Windows, del navegador o de Compass, ni abre permisos en Atlas

## Comando de inicio:
* npm run start
Este comando ejecuta el sript definicio en el package.json:
* node --env-file=.env src/index.js

## Estructura por capas
tp-08-salas-http-mongodb/
* -- public/                   # conservar CSS y otros recursos
* -- scripts/
*   |-- comprobar-conexion.js  # permite comprobar conexión a base datos reservas_salas_u7 en MongoDB
*   |-- crear-reserva.js       # permite crear una reserva en la base datos reservas_salas_u7 en MongoDB
*   |-- listar-reservas.js     # permite listar las reservas de base datos reservas_salas_u7 en MongoDB
* -- views/                    # conservar layout y vistas
* -- src/
*   |-- index.js              # crea dependencias y arranca
*   |-- app.js                # configura Express y monta routers
*   |-- config/     
*       |-- base-datos.js    # conecta y desconecta a Base dde datos MongoDB
*       |-- entorno.js       # procesa process.env
*   |-- rutas/
*       |--reservas-api.js 
*       |--reservas.js
*   |-- controladores/reservas.js
*   |-- servicios/
*       |--reservas-mongo.js
*       |--reservas.js
*   |-- middleware/
*       |-- errores.js    # ID y tiempo
*       |-- solicitudes.js    # ID y tiempo
*       |-- reservas.js       # sección y validación
|-- modelos/
*       |-- reservas.js       # Definicion del esquema para el modelo de la reserva
* -- .env
* -- .gitignore
* -- eslint.config.js
* -- package.json
* -- package-lock.json
* -- README.md

## Tabla de Endpoints:
GET /api/reservas => estado 200  y arreglo
GET /api/reservas/:id => estado 200 y recurso
POST /api/reservas => estado 201, recurso guardado y Location
GET /api/reservas?sala=Sala%20Norte => estado 200 y coincidencias exactas
ID mal formado => estado 400 JSON
ID bien formado inexistente => estado 404 JSON
Creación inválida o JSON mal formado => estado 400 JSON, sin escritura
Fallo inesperado durante operación => estado 500 JSON, sin traza ni secreto

## JSON de ejemplo
{
  "estudiante": "Diego1",
  "email": "diego@example.com",
  "sala": "Sala Norte",
  "fecha": "2026-10-26",
  "turno": "Tarde",
  "personas": 5,
  "estado": "confirmada"
}

## Matriz de resultados
Listado vacío si la base es nueva => estado 200, []
Creación válida => estado201 y Location
Consulta por ID creado => estado 200, mismo recurso
Consulta tras reiniciar => estado 200, mismo ID
ID "1" => estado 400
ID válido inexistente => estado 404
Estudiante vacío o email sin @ => estado 400, cantidad sin aumento
Sala o turno no permitido => estado 400, cantidad sin aumento
Fecha vacía => estado 400
Personas 0, 7, 2.5 o "abc", por separado => estado 400
Personas true, arreglo u objeto => estado 400
POST sin cuerpo o JSON mal formado => estado 400 JSON
Campos extra estado o _id => No los asigna el cliente
Filtro exacto por sala => Solo coincidencias; sin coincidencias []
Sala repetida como parámetro => estado 400
Listar dos veces => Cantidad estable
Formulario válido / inválido => estado 302 / estado 400
Estado y sitio => Conteo persistente y vistas correctas
Fallo de arranque con URI ausente => No abre el puerto

## Prueba de reinicio
Al ejecutar nuevamente el comando npm run start, y acceder a los endpoints, se obtinene los mismos resultados que en la ejecución anterior.

## Límites de validación
* No se valida que la fecha tenga un formato correcto.

## Comparación con el TP 07
En este TP 08 se pudo ver en funcionamiento la interacción de la aplicación con la base de datos MongoDB Atlas, pudiendo recuperar las reservas, crear una nueva reserva, consultar por algun criterio y que devuelva las reservas que cumplan el mismo, todo esto tanto utilizando Postman como a traves del navegador web.

## Solicitudes Postman:
* GET - http://localhost:3000/api/reservas - Body: none - cabecera: application/json 
respuesta:
[
    {
        "id": "6b00af695542a4cf00ca8a64",
        "estudiante": "Homero Simpson",
        "email": "hsimpson@gmail.com",
        "sala": "Sala Norte",
        "fecha": "2026-10-27",
        "turno": "Mañana",
        "personas": 2
    },
    {
        "id": "6b03dc5f36d5acdd8ffe3707",
        "estudiante": "Lenny Lenard",
        "email": "llenard@gmail.com",
        "sala": "Sala Sur",
        "fecha": "2026-10-30",
        "turno": "Tarde",
        "personas": 3
    },
    {
        "id": "6b108a9e4ff7d7ffce608098",
        "estudiante": "Pedro Perez",
        "email": "pperez@gmail.com",
        "sala": "Sala Sur",
        "fecha": "2026-10-26",
        "turno": "Tarde",
        "personas": 1,
        "estado": "pendiente"
    },
    {
        "id": "6b108b754ff7d7ffce608099",
        "estudiante": "Mariano",
        "email": "mariano@gmail.com",
        "sala": "Sala Norte",
        "fecha": "2026-12-23",
        "turno": "Noche",
        "personas": 5,
        "estado": "pendiente"
    },
    {
        "id": "6b108ba74ff7d7ffce60809a",
        "estudiante": "Ana Ejemplo",
        "email": "ana@example.com",
        "sala": "Sala Norte",
        "fecha": "2026-10-21",
        "turno": "Mañana",
        "personas": 2,
        "estado": "pendiente"
    },
    {
        "id": "6b108c664ff7d7ffce60809b",
        "estudiante": "Diego",
        "email": "diego@example.com",
        "sala": "Sala Norte",
        "fecha": "2026-10-23",
        "turno": "Mañana",
        "personas": 3,
        "estado": "pendiente"
    },
    {
        "id": "6b108e1c4ff7d7ffce60809f",
        "estudiante": "Diego1",
        "email": "diego@example.com",
        "sala": "Sala Norte",
        "fecha": "2026-10-26",
        "turno": "Tarde",
        "personas": 5,
        "estado": "pendiente"
    },
    {
        "id": "6b109b6189418b0e6e61aa6a",
        "estudiante": "Diego2",
        "email": "diego2@example.com",
        "sala": "Sala Sur",
        "fecha": "2026-10-28",
        "turno": "Tarde",
        "personas": 5,
        "estado": "pendiente"
    },
    {
        "id": "6b109ba189418b0e6e61aa6b",
        "estudiante": "Diego2",
        "email": "diego2@example.com",
        "sala": "Sala Sur",
        "fecha": "2026-10-28",
        "turno": "Tarde",
        "personas": 5,
        "estado": "pendiente"
    }
] 
- estado: 200

* GET - http://localhost:3000/api/reservas?sala=Sala Norte - Params: sala=Sala Norte - cabecera: application/json - 
respuesta: Listado de reservas que tenga asiganda la Sala Norte
[
    {
        "id": "6b00af695542a4cf00ca8a64",
        "estudiante": "Homero Simpson",
        "email": "hsimpson@gmail.com",
        "sala": "Sala Norte",
        "fecha": "2026-10-27",
        "turno": "Mañana",
        "personas": 2
    },
    {
        "id": "6b108b754ff7d7ffce608099",
        "estudiante": "Mariano",
        "email": "mariano@gmail.com",
        "sala": "Sala Norte",
        "fecha": "2026-12-23",
        "turno": "Noche",
        "personas": 5,
        "estado": "pendiente"
    },
    {
        "id": "6b108ba74ff7d7ffce60809a",
        "estudiante": "Ana Ejemplo",
        "email": "ana@example.com",
        "sala": "Sala Norte",
        "fecha": "2026-10-21",
        "turno": "Mañana",
        "personas": 2,
        "estado": "pendiente"
    },
    {
        "id": "6b108c664ff7d7ffce60809b",
        "estudiante": "Diego",
        "email": "diego@example.com",
        "sala": "Sala Norte",
        "fecha": "2026-10-23",
        "turno": "Mañana",
        "personas": 3,
        "estado": "pendiente"
    },
    {
        "id": "6b108e1c4ff7d7ffce60809f",
        "estudiante": "Diego1",
        "email": "diego@example.com",
        "sala": "Sala Norte",
        "fecha": "2026-10-26",
        "turno": "Tarde",
        "personas": 5,
        "estado": "pendiente"
    }
]
- estado: 200

* POST - http://localhost:3000/api/reservas - 
Body :
{
  "estudiante": "Diego2",
  "email": "diego2@example.com",
  "sala": "Sala Sur",
  "fecha": "2026-10-28",
  "turno": "Tarde",
  "personas": 5,
  "estado": "confirmada"
}
cabecera: application/json - 
respuesta: 
{
    "id": "6b109b6189418b0e6e61aa6a",
    "estudiante": "Diego2",
    "email": "diego2@example.com",
    "sala": "Sala Sur",
    "fecha": "2026-10-28",
    "turno": "Tarde",
    "personas": 5,
    "estado": "pendiente"
}

- 201 created

* GET - http://localhost:3000/api/reservas/6b109ba189418b0e6e61aa6b - Body: none - cabecera: application/json
respuesta: 
{
    "id": "6b109ba189418b0e6e61aa6b",
    "estudiante": "Diego2",
    "email": "diego2@example.com",
    "sala": "Sala Sur",
    "fecha": "2026-10-28",
    "turno": "Tarde",
    "personas": 5,
    "estado": "pendiente"
} 
- estado: 200

* Se dejó de importarse del servicio en memoria, ya que no trabaja con los datos guardados en la base de datos MongoDB Atlas, al importar y utilizar el esquema (Schema)  de reservas, que define la estructura y reglas de los datos. Se establecen los tipos de datos de cada campo (como String, Number, Boolean o ObjectId), valores por defecto, validaciones, etc. 



