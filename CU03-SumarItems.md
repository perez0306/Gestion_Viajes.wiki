## Identificación

| Campo | Información | 
| ------------- | ------------- | 
| Autor | Omar Pérez - 20/04/2021 |
| Nombre | Eliminar ítems del viaje |
| Descripción | La aplicación me va a permitir eliminar los ítems del viaje laboral antes elegidos, en caso de ser necesario eliminar un ítem del viaje |
| Datos de Entrada (Tipo) | Identificador viaje (int)|
| Datos de Salida (Tipo)| Valor viaje (double |
| Actor | Diego Tiria |
| Requerimiento Base | RF_001 |
| Precondiciones | Se debe abrir la aplicación, Seleccionar el botón para crear viaje y botón eliminar ítem |
| Postcondiciones | Se debe restar el valor del item al acumulado que lleva el viaje |
| Mockup |![WhatsApp Image 2021-05-04 at 7 17 34 PM (2)](https://user-images.githubusercontent.com/48537584/117085527-b0f6a180-ad0f-11eb-8b3b-8aa26f6e3cdc.jpeg)
|
 
## Flujo

| Actor | Sistema | 
| ------------- | ------------- | 
| 1. Botón iniciar viaje | Cargar interfaz que contiene ítems que se tienen seleccionados en ese momento |
| 2. Botón eliminar ítem | Restar el valor del ítem al acumulado que se llevaba, mostrar en pantalla el valor actualizado |

## Excepciones

| Paso | Solución | 
| ------------- | ------------- | 
| 3. Ítem no seleccionado anteriormente | 3.1 No eliminar|
| |3.2. mensaje en pantalla| 
