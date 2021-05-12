## Identificación

| Campo | Información | 
| ------------- | ------------- | 
| Autor | Omar Pérez - 20/04/2021 |
| Nombre | Asignar nombre al archivo |
| Descripción | Una vez confirmado los costos del viaje me debe permitir asignar un nombre al archivo de texto que contiene la información del viaje |
| Datos de Entrada (Tipo) | Nombre archivo (Str) |
| Datos de Salida (Tipo)| succesfuly |
| Actor | Diego Tiria |
| Requerimiento Base | RF_003 |
| Precondiciones | Se debe tener la información completa y confirmada del vieja, se debe seleccionar el botón guardar |
| Postcondiciones | Se muestra un mensaje de confirmación del guardado |
| Mockup | Imagen|
 
## Flujo

| Actor | Sistema | 
| ------------- | ------------- | 
| 1. Botón guardar | Guarda la información en el archivo |

## Excepciones

| Paso | Solución | 
| ------------- | ------------- | 
| 2. No recibir un nombre para el archivo | 2.1 No guardar |
| | 2.2 Mensaje en pantalla |
