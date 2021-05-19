## Identificación - Terminado

| Campo | Información | 
| ------------- | ------------- | 
| Autor | Omar Pérez - 20/04/2021 |
| Nombre | Abrir al archivo |
| Descripción | Se debe permitir abrir un archivo que contiene la información de los viajes realizados en la empresa. Este se abrirá en cualquier editor de texto con el que cuente el equipo. |
| Datos de Entrada (Tipo) | Nombre archivo (Str) |
| Datos de Salida (Tipo)| Archivo (.txt) |
| Actor | Diego Tiria |
| Requerimiento Base | RF_004 |
| Precondiciones | Debe existir el documento solicitado, se debe colocar el nombre exacto del documento. |
| Postcondiciones | Se muestra en pantalla en documento seleccionado |
| Mockup | ![imagen](https://user-images.githubusercontent.com/48537584/118069684-34e10700-b36a-11eb-90d5-158216c2d06e.png)|
 
## Flujo

| Actor | Sistema | 
| ------------- | ------------- | 
| 1. Botón abrir | Muestra en pantalla el documento de texto |

## Excepciones

| Paso | Solución | 
| ------------- | ------------- | 
| 2. No recibir un nombre para el archivo | 2.1 No abrir |
| | 2.2 Mensaje en pantalla |
| 3. Nombre incorrecto del archivo | 3.1 No abrir |
| | 3.2 Mensaje en pantalla |
