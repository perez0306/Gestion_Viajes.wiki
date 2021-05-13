## Identificación

| Campo | Información | 
| ------------- | ------------- | 
| Autor | Omar Pérez - 20/04/2021 |
| Nombre | Valor proyectado |
| Descripción | El programa me va a permitir crear una proyección de lo que se tiene pensado gastar, al final este valor se podrá comparar con el valor realmente gastado.|
| Datos de Entrada (Tipo) | valor (double) |
| Datos de Salida (Tipo)| valorDiferencia (double) |
| Actor | Diego Tiria |
| Requerimiento Base | RF_005 |
| Precondiciones | Se debe crear un nuevo viaje, llenar el campo del valor proyecto  |
| Postcondiciones | Una vez el viaje haya sido llenado completamente comparar el valor real con el valor proyectado que se planteo al comienzo de la gestión|
| Mockup |![imagen](https://user-images.githubusercontent.com/48537584/118069915-a325c980-b36a-11eb-812c-b52cc9027f4c.png)|
 
## Flujo

| Actor | Sistema | 
| ------------- | ------------- | 
| 1. Input monto proyectado  | Almacenar el valor proyectado para ser comparado con el valor real que a tenido el viaje. |


## Excepciones

| Paso | Solución | 
| ------------- | ------------- | 
| 1. No recibir un tipo de dato correcto | 1.1 No almacenar el valor proyectado|
| |1.2. mensaje en pantalla| 
| 2. No recibir un valor en el input| 2.1 No almacenar el valor proyectado|
| |2.2. mensaje en pantalla| 
