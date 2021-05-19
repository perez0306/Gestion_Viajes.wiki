## Identificación - Terminado

| Campo | Información | 
| ------------- | ------------- | 
| Autor | Omar Pérez - 20/04/2021 |
| Nombre | Modificar proveedor |
| Descripción | El usuario va a poder modificar un proveedor de servicios para los viajes de la empresa. |
| Datos de Entrada (Tipo) | proveedor (Object) |
| Datos de Salida (Tipo)| proveedores (List<Object>)|
| Actor | Diego Tiria |
| Requerimiento Base | RF_007 |
| Precondiciones | Se debe haber accedido a la lista de proveedores, se debe presionar el botón modificar.|
| Postcondiciones | Se regresa a la lista actualizada de proveedores de servicios de los viajes|
| Mockup | ![imagen](https://user-images.githubusercontent.com/48537584/118071016-91452600-b36c-11eb-93c9-c945d943f801.png)|
 
## Flujo

| Actor | Sistema | 
| ------------- | ------------- | 
| 1. Modificar proveedor | Se modifica proveedor a la lista de proveedores|



## Excepciones

| Paso | Solución | 
| ------------- | ------------- | 
| 2. No ingresa los datos completos | 2.1 No se realizan cambios en la lista|
| | 2.2 Mensaje en pantalla|
| 3. Tipo de datos incorrecto| 3.1 No se realizan cambios en la lista|
| | 3.2 Mensaje en pantalla|
