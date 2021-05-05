## Identificación

| Campo | Información | 
| ------------- | ------------- | 
| Autor | Omar Pérez - 20/04/2021 |
| Nombre | Agregar ítems del viaje |
| Descripción | La aplicación me va a permitir registrar los ítems del viaje laboral, donde se va a registrar que empleado va a viajar, destino, tiquetes, alimentación|
| Datos de Entrada (Tipo) | Empleado (Str), Destino (Str), tiquetes (Str), alimentación (Str), otros (Str)|
| Datos de Salida (Tipo)| Valor viaje (double)|
| Actor | Diego Tiria |
| Requerimiento Base | RF_001 |
| Precondiciones | Se debe abrir la aplicación, Seleccionar el botón para crear viaje y botón agregar ítem, tener los datos completamente cargados para cada dato de entrada |
| Postcondiciones | Se debe ir dando el valor final cada vez que se agregue un ítem  |
| Mockup | https://github.com/perez0306/Gestion_Viajes/issues/1#issue-875941722 |
 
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
