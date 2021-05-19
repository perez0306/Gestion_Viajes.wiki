## Identificación - Terminado

| Campo | Información | 
| ------------- | ------------- | 
| Autor | Omar Pérez - 20/04/2021 |
| Nombre | Eliminar proveedor |
| Descripción | El usuario va a poder eliminar un proveedor de servicios para los viajes de la empresa. |
| Datos de Entrada (Tipo) | proveedor (Object) |
| Datos de Salida (Tipo)| proveedores (List<Object>)|
| Actor | Diego Tiria |
| Requerimiento Base | RF_006 |
| Precondiciones |Se debe haber accedido a la lista de proveedores, se debe presionar el botón eliminar|
| Postcondiciones | 	Se regresa a la lista actualizada de proveedores de servicios de los viajes  |
| Mockup |![imagen](https://user-images.githubusercontent.com/48537584/118070895-5fcc5a80-b36c-11eb-909e-c0a1f6cf9a52.png)|
 
## Flujo

| Actor | Sistema | 
| ------------- | ------------- | 
| 1. Eliminar proveedor | Se elimina proveedor de la lista de proveedores.|


## Excepciones

| Paso | Solución | 
| ------------- | ------------- | 
| 2. No se confirma eliminado | 2.1 No realizar modificación a la lista de proveedores|
