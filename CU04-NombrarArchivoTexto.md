## Identificación

| Campo | Información | 
| ------------- | ------------- | 
| Autor | Omar Pérez - 20/04/2021 |
| Nombre | Asignar nombre al archivo |
| Descripción | Una vez presionado el botón "guardar" al finalizar la gestión de un viaje, se solicitara al usuario un nombre para el archivo que contendrá la información del viaje. |
| Datos de Entrada (Tipo) | nombre (Str) |
| Datos de Salida (Tipo)| archivo (.txt) |
| Actor | Diego Tiria |
| Requerimiento Base | RF_003 |
| Precondiciones | Se debe abrir la aplicación, crear un viaje, terminar de diligenciar y gestionar el viaje, presionar el botón guardar |
| Postcondiciones | Se debe crear un archivo de texto con la información del viaje y el nombre asignado |
| Mockup | ![imagen](https://user-images.githubusercontent.com/48537584/118069167-48d83900-b369-11eb-9727-788f25ca5c59.png)|
 
## Flujo

| Actor | Sistema | 
| ------------- | ------------- | 
| 1. Botón guardar | Se solicita al usuario el nombre del archivo que guardara toda la información.|
| 2. Botón confirmar | Se genera el archivo de texto con el contenido |
 
## Excepciones

| Paso | Solución | 
| ------------- | ------------- | 
| 3. No confirmar guardado | 3.1 No guardar|
||3.2 Volver a la gestión del viaje |

