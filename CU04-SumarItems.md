## Identificación

| Campo | Información | 
| ------------- | ------------- | 
| Autor | Omar Pérez - 20/04/2021 |
| Nombre | Sumar ítems del viaje |
| Descripción | La aplicación va a sumar los ítems seleccionados del viajes para saber cuanto se va a gastar en el viaje |
| Datos de Entrada (Tipo) | Valor ítem (double) |
| Datos de Salida (Tipo)| Valor acumulado ítems (double) |
| Actor | Diego Tiria |
| Requerimiento Base | RF_002 |
| Precondiciones | Se debe abrir la aplicación, Haber agregado, modificado o eliminado un ítem para poder hacer la nueva suma del acumulado |
| Postcondiciones | Se debe modificar el valor acumulado que lleva el viaje laboral |
| Mockup | ![WhatsApp Image 2021-05-04 at 7 17 34 PM](https://user-images.githubusercontent.com/48537584/117085591-d5527e00-ad0f-11eb-993f-afe08845ec51.jpeg)
|
 
## Flujo

| Actor | Sistema | 
| ------------- | ------------- | 
| 1. Botón agregar ítem | Realizar nuevamente la suma con los ítems activos|
| 2. Botón eliminar ítem |Realizar nuevamente la suma con los ítems activos 
| 3. Botón modificar ítem | Realizar nuevamente la suma con los ítems activos|

## Excepciones

| Paso | Solución | 
| ------------- | ------------- | 
| 4. No tener un cambio en los ítems | 4.1 No sumar |

