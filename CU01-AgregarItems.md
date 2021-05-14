## Identificación

| Campo | Información | 
| ------------- | ------------- | 
| Autor | Omar Pérez - 20/04/2021 |
| Nombre | Agregar ítems proyectados del viaje |
| Descripción | La aplicación me va a permitir añadir ítems de lo gastado en el viaje. Cada ítem es el servicio o producto que uso el empleado en el viaje.|
| Datos de Entrada (Tipo) | nombreItem (str) precio(double) |
| Datos de Salida (Tipo)| Valor viaje (double)|
| Actor | Diego Tiria |
| Requerimiento Base | RF_001 |
| Precondiciones | Se debe abrir la aplicación, Seleccionar el botón para crear viaje y botón agregar ítem, tener los datos completamente cargados para cada dato de entrada |
| Postcondiciones | Se debe ir dando el valor final cada vez que se agregue un ítem  |
| Mockup | ![imagen](https://user-images.githubusercontent.com/48537584/118068446-0104e200-b368-11eb-933c-31e323278a20.png)|
 
## Flujo

| Actor | Sistema | 
| ------------- | ------------- | 
| 1. Botón iniciar viaje | Cargar interfaz que contiene ítems en cada dato de entrada |
| 2. Botón agregar ítem | Calcular la suma del valor acumulado que se llevaba con el del ítem |

## Excepciones

| Paso | Solución | 
| ------------- | ------------- | 
| 3. Los datos son vacíos | 3.1 No almacenar|
| |3.2. mensaje en pantalla| 
| 4. Tipo de dato incorrecto | 4.1 No almacenar|
| |4.2. mensaje en pantalla| 
