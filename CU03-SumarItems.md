## Identificación

| Campo | Información | 
| ------------- | ------------- | 
| Autor | Omar Pérez - 20/04/2021 |
| Nombre | Sumar ítems del viaje |
| Descripción | La aplicación va a sumar cada vez que se agregue o elimine un ítem del viaje, teniendo siempre el monto actualizado de lo se va a gastar en el viaje |
| Datos de Entrada (Tipo) | ítems (List<Object>)|
| Datos de Salida (Tipo)| Valor viaje (double) |
| Actor | Diego Tiria |
| Requerimiento Base | RF_002 |
| Precondiciones | Se debe abrir la aplicación, crear un nuevo viaje en el programa y agregar o eliminar mínimo un ítem del viaje.|
| Postcondiciones | Se debe realizar la suma con los valores de los nuevos ítems modificados. |
| Mockup |![imagen](https://user-images.githubusercontent.com/48537584/118068720-7b356680-b368-11eb-9326-5d13051dea9a.png)|
 
## Flujo

| Actor | Sistema | 
| ------------- | ------------- | 
| 1. Botón iniciar viaje | Cargar interfaz que contiene ítems que se tienen seleccionados en ese momento |
| 2. Actualización de los ítems | Se debe calcular el nuevo total de los gastos del viaje |

## Excepciones

| Paso | Solución | 
| ------------- | ------------- | 
| 3. Ítem no seleccionado anteriormente | 3.1 No sumar|

