## Identificación

| Campo | Información | 
| ------------- | ------------- | 
| Autor | Omar Pérez - 20/04/2021 |
| Nombre | 	Abrir archivo |
| Descripción | Se debe permitir abrir un archivo que contiene la información de los viajes realizados en la empresa de igual manera se podrá cerrar el archivo con la información|
| Datos de Entrada (Tipo) | Nombre documento (Str)|
| Datos de Salida (Tipo)| Empleado (Str), Destino (Str), tiquetes (Str), alimentación (Str), otros (Str) |
| Actor | Diego Tiria |
| Requerimiento Base | RF_004 |
| Precondiciones | Seleccionar el botón para abrir archivos de viajes anteriores |
| Postcondiciones | Mostrar en una nueva interfaz la información del archivo seleccionado |
| Mockup | Imagen|
 
## Flujo

| Actor | Sistema | 
| ------------- | ------------- | 
| 1. Botón abrir archivo | Cargar en la interfaz la información del archivo seleccionado |

## Excepciones

| Paso | Solución | 
| ------------- | ------------- | 
| 2. No se selecciona ningún archivo| 2.1 No mostrar interfaz|
| |2.2. mensaje en pantalla| 
