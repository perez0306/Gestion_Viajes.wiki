## Identificación

| Campo | Información | 
| ------------- | ------------- | 
| Autor | Omar Pérez - 20/04/2021 |
| Nombre | Eliminar ítems del viaje |
| Descripción | La aplicación me va a permitir eliminar los ítems añadidos anteriormente. Se debe aclarar que se debe haber creado un mínimo un ítem para esta funcionalidad. |
| Datos de Entrada (Tipo) | item (Object) |
| Datos de Salida (Tipo)| Valor viaje (double) |
| Actor | Diego Tiria |
| Requerimiento Base | RF_001 |
| Precondiciones | Se debe abrir la aplicación, Seleccionar el botón para crear viaje y botón eliminar ítem |
| Postcondiciones | Se debe modificar el valor del ítem al acumulado que lleva el viaje |
| Mockup |![WhatsApp Image 2021-05-04 at 7 17 34 PM (1)](https://user-images.githubusercontent.com/48537584/117085556-c2d84480-ad0f-11eb-8bb2-9a7d489c5bad.jpeg)
|
 
## Flujo

| Actor | Sistema | 
| ------------- | ------------- | 
| 1. Botón iniciar viaje | Cargar interfaz que contiene ítems que se tienen seleccionados en ese momento |
| 2. Botón eliminar ítem | Actualizar el valor del ítem seleccionado en el acumulado que se lleva en el programa, mostrar en pantalla el valor actualizado del acumulado |

## Excepciones

| Paso | Solución | 
| ------------- | ------------- | 
| 3. Tipo de dato incorrecto | 3.1 No eliminar |
| |3.2. mensaje en pantalla| 
| 4. Datos vacíos | 4.1 No modificar |
| |4.2. mensaje en pantalla| 
| 5. Ítem no seleccionado anteriormente | 5.1 No eliminar |
| |5.2. mensaje en pantalla| 
