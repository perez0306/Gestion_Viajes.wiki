## Identificación

| Campo | Información | 
| ------------- | ------------- | 
| Autor | Omar Pérez - 20/04/2021 |
| Nombre | Gestión lista de proveedores |
| Descripción | La aplicación me va a permitir hacer gestión a la lista de los proveedores de servicios de los viajes con el que cuenta la empresa|
| Datos de Entrada (Tipo) | Nombre proveedor (Str), id proveedor (int) tipo de servicio (Str), Lista productos (List[Str, double] => List[NombreProducto, Precio Producto]) |
| Datos de Salida (Tipo)| Objeto proveedor List|
| Actor | Diego Tiria |
| Requerimiento Base | RF_007 |
| Precondiciones | Se debe seleccionar botón gestión proveedores, elegir botón (añadir, eliminar o modificar)|
| Postcondiciones | Se realiza la opción seleccionada para modificar la lista de proveedores, volver interfaz principal|
| Mockup | Imagen|
 
## Flujo

| Actor | Sistema | 
| ------------- | ------------- | 
| 1. Añadir proveedor | Se añade proveedor a la lista de proveedores |
| 2. Eliminar proveedor| Se elimina proveedor a la lista de proveedores|
| 3. Modificar proveedor | Se modifica proveedor a la lista de proveedores|
| 4. Cancelar | No se realiza ningún cambio|
| 5. Aceptar | Se confirma los cambios a la lista de proveedores|


## Excepciones

| Paso | Solución | 
| ------------- | ------------- | 
| 6. No ingresas los datos completos | 6.1 No se realizan cambios en la lista|
| | 6.2 Mensaje en pantalla|
| 7. Tipo de datos incorrecto| 7.1 No se realizan cambios en la lista|
| | 7.2 Mensaje en pantalla|
