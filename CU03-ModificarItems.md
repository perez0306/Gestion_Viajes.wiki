## Identificación

| Campo | Información | 
| ------------- | ------------- | 
| Autor | Omar Pérez - 20/04/2021 |
| Nombre | Modificar ítems del viaje |
| Descripción | La aplicación me va a permitir modificar los ítems del viaje laboral antes elegidos, para realizar posibles cambios en el plan de viaje |
| Datos de Entrada (Tipo) | Empleado (Str), Destino (Str), tiquetes (Str), alimentación (Str), otros (Str)|
| Datos de Salida (Tipo)| Valor viaje (double) |
| Actor | Diego Tiria |
| Requerimiento Base | RF_001 |
| Precondiciones | Se debe abrir la aplicación, Seleccionar el botón para crear viaje y botón modificar ítem |
| Postcondiciones | Se debe modificar el valor del ítem al acumulado que lleva el viaje |
| Mockup |![WhatsApp Image 2021-05-04 at 7 17 34 PM (1)](https://user-images.githubusercontent.com/48537584/117085556-c2d84480-ad0f-11eb-8bb2-9a7d489c5bad.jpeg)
|
 
## Flujo

| Actor | Sistema | 
| ------------- | ------------- | 
| 1. Botón iniciar viaje | Cargar interfaz que contiene ítems que se tienen seleccionados en ese momento |
| 2. Botón modificar ítem | Actualizar el valor del ítem seleccionado al acumulado que se llevaba, mostrar en pantalla el valor actualizado del acumulado |

## Excepciones

| Paso | Solución | 
| ------------- | ------------- | 
| 3. Tipo de dato incorrecto | 3.1 No modificar |
| |3.2. mensaje en pantalla| 
| 4. Datos vacíos | 4.1 No modificar |
| |4.2. mensaje en pantalla| 
| 5. Ítem no seleccionado anteriormente | 5.1 No modificar |
| |5.2. mensaje en pantalla| 
