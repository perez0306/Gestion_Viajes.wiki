## Identificación

| Campo | Información | 
| ------------- | ------------- | 
| Autor | Omar Pérez - 20/04/2021 |
| Nombre | Registrar fecha de modificación |
| Descripción | Cada vez que se requiere modificar un archivo con la información de los viajes se debe guardar su fecha de modificación|
| Datos de Entrada (Tipo) | Nombre documento (Str) |
| Datos de Salida (Tipo)| succesfuly |
| Actor | Diego Tiria |
| Requerimiento Base | RF_005 |
| Precondiciones | Se debió haber selecciona un archivo, botón modificar, confirmar cambios de la modificación |
| Postcondiciones | Se regresa a la lista de archivos del historial de los viajes |
| Mockup | Imagen|
 
## Flujo

| Actor | Sistema | 
| ------------- | ------------- | 
| 1. Confirmar guardado del archivo | Se tomara la hora y fecha actual del sistema para dejarlo en el archivo como ultima modificación |


## Excepciones

| Paso | Solución | 
| ------------- | ------------- | 
| 2. No se recibe modificación de ningún archivo de viajes| 2.1 No tomar hora y fecha del sistema|
