## Identificación

| Campo | Información | 
| ------------- | ------------- | 
| Autor | Omar Pérez - 20/04/2021 |
| Nombre | Modificar archivo |
| Descripción | Una vez abierto el archivo con la información se puede modificar los campos del viaje en caso de que se requiere una corrección de lo gastado en el viaje|
| Datos de Entrada (Tipo) | Nombre documento (Str) Empleado (Str), Destino (Str), tiquetes (Str), alimentación (Str), otros (Str)|
| Datos de Salida (Tipo)| succesfuly |
| Actor | Diego Tiria |
| Requerimiento Base | RF_004 |
| Precondiciones | Se debe seleccionar un archivo, seleccionar el botón modificar |
| Postcondiciones | Mostrar en una nueva interfaz la información del archivo seleccionado para poder modificarla|
| Mockup | Imagen|
 
## Flujo

| Actor | Sistema | 
| ------------- | ------------- | 
| 1. Seleccionar botón modificar | Cargar en la interfaz la información del archivo seleccionado en sus correspondientes campos para poder realizar la modificación |
| 2. Seleccionar ítem para modificación | Permitir recibir datos por teclado para la modificación |
| 3. Confirmar modificación| Enviar mensaje de confirmación a la modificación |
| 4. Cancelar modificación| Regresar a los datos del archivo seleccionado|



## Excepciones

| Paso | Solución | 
| ------------- | ------------- | 
| 5. No se selecciona ningún archivo| 5.1 No permitir modificación|
| |5.2. mensaje en pantalla| 
| 6. Tipo de datos ingresados incorrectos | 6.1 No permitir modificación|
| |6.2. mensaje en pantalla| 
