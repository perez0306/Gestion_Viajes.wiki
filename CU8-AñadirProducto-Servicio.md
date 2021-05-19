## Identificación  - Terminado

| Campo | Información | 
| ------------- | ------------- | 
| Autor | Omar Pérez - 20/04/2021 |
| Nombre | Añadir proveedor |
| Descripción | El usuario va a poder añadir un nuevo proveedor de servicios para los viajes de la empresa|
| Datos de Entrada (Tipo) | proveedor (Object) |
| Datos de Salida (Tipo)| proveedores (List<Object>) |
| Actor | Diego Tiria |
| Requerimiento Base | RF_006 |
| Precondiciones | Se debe haber accedido a la lista de proveedores, se debe presionar el botón añadir |
| Postcondiciones | Se regresa a la lista actualizada de proveedores de servicios de los viajes |
| Mockup | ![imagen](https://user-images.githubusercontent.com/48537584/118070794-2e538f00-b36c-11eb-952a-f7f53e2cfd40.png)|
 
## Flujo

| Actor | Sistema | 
| ------------- | ------------- | 
| 1. Añadir proveedor | Se agrega proveedor a la lista de proveedores |


## Excepciones

| Paso | Solución | 
| ------------- | ------------- | 
| 2. No se recibe el tipo de datos correcto | 2.1 No permitir agregar el proveedor|
||2.2 Mensaje en pantalla|
| 3. No se recibir datos con datos | 3.1 No permitir agregar el proveedor|
||3.2 Mensaje en pantalla|