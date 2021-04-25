## Identificación

| Campo | Información | 
| ------------- | ------------- | 
| Autor | Omar Pérez - 20/04/2021 |
| Nombre | Asignar nombre al archivo |
| Descripción | Una vez confirmado los costos del viaje me debe permitir asignar un nombre al archivo de texto que contiene la información del viaje |
| Datos de Entrada (Tipo) | Nombre documento (Str)|
| Datos de Salida (Tipo)| succesfuly |
| Actor | Diego Tiria |
| Requerimiento Base | RF_003 |
| Precondiciones | Se debe abrir la aplicación, Seleccionar el botón para crear viaje y botón eliminar ítem |
| Postcondiciones | Se debe restar el valor del item al acumulado que lleva el viaje |
| Mockup | Imagen|
 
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
